---
node: s12b
title: USART 串口（标准库版）：从乱码到 printf 与中断接收
type: practice
duration: 100
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：用三根线连通 USB-TTL 和板子；用 115200 波特率收发；用 `printf` 打印；用中断接收一行命令并回显；看到乱码/空白/只出一个字符时，知道各查哪一处。
:::

::: note 这一课不需要配合视频
原理（寄存器与时序）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 串口助手一片空白，什么都收不到——TX/RX 没交叉，或者没共地。
- 收到一堆乱码 `�` ——两边波特率不一致。
- 丢字符、只收到头尾个别字符——发送没等 `TXE`，新字符把 `DR` 里的旧值覆盖了。
- 能发不能收——接收中断没开，或者 NVIC 没配。

---

## 1. 串口为什么只需要两根线

UART 是**异步**通信：没有时钟线，双方靠"约好的速度"（波特率）各自计时。所以必须满足两个条件：

1. **速度一样**：都 115200，差一点就乱码。
2. **交叉连接**：我的发送（TX）接你的接收（RX），反过来也一样。

一帧数据的格式（本课用最常见的 8N1）：

```
空闲(高) 起始位(0)  D0 D1 D2 D3 D4 D5 D6 D7  停止位(1)
         1 位       8 位数据（低位先发）        1 位
```

波特率 115200 时，每一位约 **8.68µs**，一个字节（10 位）约 **86.8µs**。

### 1.1 一帧 8N1 的位序：起始位 0 → 8 位数据低位在先 → 停止位 1

"8N1" 三个字符的意思是：**8 位数据、无校验（N）、1 位停止位**。一帧共 10 位，位序和电平是定死的：

| 位序 | 电平 | 长度 | 作用 |
| --- | --- | --- | --- |
| 空闲 | 高（1） | 不定 | 没说话时线一直是高 |
| 起始位 | **低（0）** | 1 位 | 由高跳到低，通知对方"注意，要开始了" |
| D0 | 数据最低位 | 1 位 | **低位先发** |
| D1 ～ D7 | 往高位走 | 7 位 | 依次到最高位 |
| 停止位 | **高（1）** | 1 位 | 把线拉回高，表示这一帧结束 |

以 `'A'`（ASCII `0x41` = `0b0100_0001`）为例，线上实际是：

```
空闲   起始  D0  D1  D2  D3  D4  D5  D6  D7  停止
 1      0    1   0   0   0   0   0   1   0   1
```

几个容易踩的细节：

- **低位先发（LSB first）**：`0x41` 的 D0 是 1，所以起始位之后第一个数据位是 1。按"从左往右抄二进制"去理解会觉得数据反了——UART 就是这么规定的。
- **空闲是高电平**：所以"线没接/接反"时对方看到的是持续高 = 一直空闲，一个字节都收不到（这就是"一片空白"的物理原因）。
- **停止位必须是高**：接收方在停止位期间检查电平，若为低说明帧错位（framing error）。
- 这 10 位不用你一位一位去拨：写一个字节进 `DR`，硬件把它装进移位寄存器按上面的顺序推出；接收侧反过来，采完 8 位数据把字节放进 `DR` 并置 `RXNE`。

### 1.2 每位 8.68µs：时间是怎么算出来的

波特率 = **每秒传多少位**，注意它和"每秒多少字节"差了 10 倍：

$$\text{一位的时间} = \frac{1}{115200} \approx 8.68\,\mu s$$

- 一帧 10 位 → $10 \times 8.68 \approx 86.8\,\mu s$，即一个字节约 **87µs**；
- 一行 20 个字符 → 约 **1.7ms**（后面练习 3 就是算这笔账）；
- 反过来：示波器量到一位 8.68µs 就是 115200，量到 104µs 就是 9600。**乱码时先量一位宽度，比反复改波特率快。**

---

## 2. 115200 是怎么配出来的

$$\text{USARTDIV} = \frac{72\,000\,000}{16\times115200} = 39.0625$$

标准库的 `USART_BaudRate = 115200` 会自动算出 `BRR = 0x271`（整数 39、小数 0.0625×16=1）并写进去，你不用手算。但要知道两件事：

- 除法有**误差**，误差超过约 2%～3% 就会开始丢字节；115200 的误差很小，放心用。
- 改主频（比如以后用 HSI 8MHz）**必须重新初始化串口**，否则全是乱码。

| 波特率 | USARTDIV | BRR |
| --- | --- | --- |
| 9600 | 468.75 | `0x1D4C` |
| 115200 | 39.0625 | `0x0271` |

### 2.1 USART1 挂在哪条总线上，有哪几个寄存器

USART1 挂在 **APB2**，和 GPIO 同一条总线，时钟 **72MHz**。这就是开时钟那一句为什么是：

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_USART1 | RCC_APB2Periph_GPIOA, ENABLE);
```

它等价于把 `RCC->APB2ENR` 的 **bit14（USART1EN）** 和 **bit2（IOPAEN）** 置 1。

USART1 的基地址是 `0x4001_3800`，本课真正会用到的寄存器只有四个：

| 寄存器 | 偏移 | 干什么 | 本课用到的位 |
| --- | --- | --- | --- |
| `SR` | `+0x00` | 状态 | `TXE`(bit7) 发送寄存器空、`TC`(bit6) 整帧发完、`RXNE`(bit5) 收到一个字节、`ORE`(bit3) 溢出丢数据 |
| `DR` | `+0x04` | 数据 | **写 = 发送，读 = 接收**，同一个地址两个方向 |
| `BRR` | `+0x08` | 波特率 | 高 12 位整数 + 低 4 位小数 |
| `CR1` | `+0x0C` | 控制 | `UE`(bit13) 总开关、`RXNEIE`(bit5) 接收中断使能、`TE`(bit3) 发送使能、`RE`(bit2) 接收使能 |

另外 `CR2`（`+0x10`）管停止位，`CR3`（`+0x14`）管硬件流控，本课都是 0。

两个标志别混：

- **`TXE` = 1**：`DR` 空了，可以写下一个字节——**发送时等这个**；
- **`TC` = 1**：连移位寄存器里最后一位也发完了——**要确认"整帧真出去了"（如 RS485 收发切换）才等这个**。

### 2.2 BRR 的整数 + 小数编码：115200 为什么是 0x271

`BRR` 里塞的是一个**带小数的分频值** `USARTDIV`：

| 位 | 含义 |
| --- | --- |
| bit15 ～ bit4（12 位） | `DIV_Mantissa`：整数部分 |
| bit3 ～ bit0（4 位） | `DIV_Fraction`：小数部分，单位是 1/16 |

所以编码方式是：

$$\text{BRR} = (\text{整数} \ll 4) \;|\; \text{round}(\text{小数} \times 16)$$

代入 115200（默认 16 倍过采样）：

$$\text{USARTDIV} = \frac{72\,000\,000}{16 \times 115200} = 39.0625$$

- 整数 39 = `0x27`；
- 小数 $0.0625 \times 16 = 1$ = `0x1`；
- 拼起来 `(0x27 << 4) | 0x1 = 0x271`。

9600 同理：$72\,000\,000 / (16\times9600) = 468.75$ → 整数 468 = `0x1D4`、小数 $0.75\times16 = 12$ = `0xC` → `0x1D4C`。

为什么是 16 倍：接收方不是每位只采一个点，而是把每个位宽 16 等分、**在位的中间取 3 个点按多数表决**。所以两边时钟差一点也能对上——这就是"误差 2%～3% 还能正常收发"的来源。

---

## 3. 接线：三根线，必须交叉

<svg class="diagram" viewBox="0 0 460 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="串口接线：PA9 接模块 RXD，PA10 接模块 TXD，GND 共地">
  <rect class="box" x="8" y="8" width="444" height="234" rx="12"/>

  <rect class="box" x="20" y="60" width="120" height="120" rx="8"/>
  <text class="label" x="80" y="82" font-size="12" text-anchor="middle">STM32</text>
  <text class="sub" x="30" y="108" font-size="11">PA9（TX）</text>
  <text class="sub" x="30" y="136" font-size="11">PA10（RX）</text>
  <text class="sub" x="30" y="164" font-size="11">GND</text>

  <rect class="box" x="300" y="60" width="140" height="120" rx="8"/>
  <text class="label" x="370" y="82" font-size="12" text-anchor="middle">USB-TTL 模块</text>
  <text class="sub" x="312" y="108" font-size="11">RXD</text>
  <text class="sub" x="312" y="136" font-size="11">TXD</text>
  <text class="sub" x="312" y="164" font-size="11">GND</text>

  <line stroke="#2c3e50" x1="140" y1="104" x2="300" y2="104"/>
  <line stroke="#2c3e50" x1="140" y1="132" x2="300" y2="132"/>
  <line stroke="#2c3e50" x1="140" y1="160" x2="300" y2="160"/>
  <text class="sub" x="220" y="99" font-size="10" text-anchor="middle">TX → RXD</text>
  <text class="sub" x="220" y="127" font-size="10" text-anchor="middle">RX ← TXD</text>
  <text class="sub" x="220" y="155" font-size="10" text-anchor="middle">GND 共地</text>

  <text class="sub" x="20" y="204" font-size="11">TX 接对方 RX、RX 接对方 TX——同名的 TX 对 TX 一定收不到</text>
  <text class="sub" x="20" y="224" font-size="11">模块由 USB 供电，只接这三根，不要再接 VCC</text>
</svg>

::: note 接线 3 步
1. **PA9（TX）** → 模块 **RXD**；
2. **PA10（RX）** → 模块 **TXD**；
3. **GND** → 模块 **GND**（不共地，收到的全是乱码）。
:::

::: warn 接错会看到什么
- **TX 接 TX、RX 接 RX**：串口助手完全空白。
- **没接 GND**：能收到，但全是乱码，改波特率也没用。
- **把 5V 电源接到引脚**：PA9/PA10 本身是 5V 容忍（FT）脚，5V 信号电平一般不会打坏，但**不能把 5V 电源往引脚上加**；另外不少 USB-TTL 模块的 TTL 侧是 5V 电平，接线前先看模块丝印上的电平跳线。
- **拿 RS232 转接头直接接**：RS232 是 ±12V，一定烧引脚，必须用 USB-TTL（TTL 电平）。
:::

---

## 4. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `USART_BaudRate` | `115200` | 和串口助手保持一致 | 乱码（差一点也乱） |
| `USART_WordLength` | `8b` | 一个字节 8 位 | 设成 9b：数据错位、乱码 |
| `USART_StopBits` | `1` | 最常用 | 改成 2：对方按 1 位收，字节边界错 |
| `USART_Parity` | `No` | 8N1 的 N | 开校验：多一位，另一边没开就乱码 |
| `USART_Mode` | `Tx \| Rx` | 收发都要 | 只写 `Tx`：能发不能收 |
| `GPIO_Mode`（PA9） | `AF_PP` | TX 由 USART 外设驱动 | 写 `Out_PP`：数据发不出去 |
| `GPIO_Mode`（PA10） | `IPU` | RX 空闲为高，上拉更稳 | 配 `Out_PP`：读不到对方数据 |
| `USART_Cmd` | `ENABLE` | 不使能，外设不工作 | 完全没反应 |
| `USART_ITConfig` + `NVIC` | 都开 | 中断接收必须两级都开 | 能发不能收 |

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `usart.h` | `Hardware\` | 串口驱动接口 |
| `usart.c` | `Hardware\` | 引脚、波特率、中断、收发 |
| `uart_app.h`、`uart_app.c` | `App\` | 收一行、回显的业务 |
| `stm32f10x_it.c` | `User\` | `USART1_IRQHandler` 中断入口 |
| `main.c` | `User\` | 初始化 + 打印一句 |

::: warn 本课新用到的库文件：`stm32f10x_usart.c`
本课的 `USART_Init`、`USART_Cmd`、`USART_SendData`、`USART_ITConfig` 都在 `stm32f10x_usart.c` 里。右键 `Library` 组 → `Add Existing Files` 把它挂进去（05b/11b 已挂过的不用重复加），否则编译能过、链接报 `Undefined symbol USART_Init`。
:::

::: warn `printf` 需要勾选 MicroLIB
魔术棒 → `Target` → 勾 **Use MicroLIB**。不勾，程序可能卡在 `printf` 里（半主机模式等待调试器），现象是"发不出、也不跑"。
:::

### 5.1 `printf` 是怎么走到串口上的（fputc 与 MicroLIB）

C 库的 `printf` 本身**不知道怎么输出字符**，它只负责把数字、字符串格式化，然后对每个字符调一次 `fputc`：

```
printf("AB %d", 12)
  └→ fputc('A', stdout) → fputc('B', …) → fputc(' ', …) → fputc('1', …) → fputc('2', …)
```

所以"重定向 printf"从来不是改 `printf`，而是**把 `fputc` 换掉**：你自己写一个 `fputc`，函数体里调 `USART1_SendByte`，链接器就会用你的版本替掉库里那个。这就是 `usart.c` 末尾那段：

```c
int fputc(int ch, FILE *f)
{
    (void)f;
    USART1_SendByte((uint8_t)ch);
    return ch;
}
```

- 签名必须是 `int fputc(int ch, FILE *f)`，`FILE` 来自 `#include <stdio.h>`（`usart.h` 里已经 include 了）；
- 返回值要原样返回 `ch`，返回别的值库会认为"写失败"，`printf` 可能提前收工；
- 只重定向了输出，所以 `scanf` 仍然不能用——收数据我们走中断，不靠 `scanf`；
- `printf` 的"速度"就等于串口速度：打印 20 个字符要 20 × 87µs ≈ 1.7ms，它是个**会阻塞**的函数。

**MicroLIB 是干什么的**：Keil 默认的 C 库把输出接到了**半主机（semihosting）**——字符不是发给串口，而是通过调试器发给电脑上的 IDE。没连调试器时，程序会在 `printf` 里**一直等**，现象就是"串口一个字节都没有、程序像卡死"。勾上 **Use MicroLIB** 后换成精简库，它不做半主机，只老老实实调你的 `fputc`，就通了。

（不勾 MicroLIB 也能做，但要额外写 `#pragma import(__use_no_semihosting)` 和 `_sys_exit` 等一堆桩函数，新手不必走这条。）

---

## 6. 接收中断：一个字节的旅程

串口收数据和点灯最大的不同：**你不知道它什么时候来**。所以接收必须靠中断，而中断里做的事必须越短越好。一个字节从线上到你的 `line[]`，走的是这条链：

```
线上电平变化
   ↓ 硬件采样完整一帧（起始 + 8 数据 + 停止）
DR ← 收到的字节，SR 的 RXNE 由硬件置 1
   ↓ 外设级使能：CR1 的 RXNEIE = 1
外设向 NVIC 发中断请求
   ↓ 内核级使能：NVIC_Init 里 NVIC_IRQChannelCmd = ENABLE
跳进 USART1_IRQHandler
   ↓ usart 层：读 USART_ReceiveData(USART1) → 读 DR
硬件自动清 RXNE（不用手动清）
   ↓
uart_app 层：UART_RxCallback(ch) 把字节攒进 line[]
```

四个必须记住的点：

1. **读 `DR` 会自动清 `RXNE`**。`RXNE` 的含义就是"`DR` 里有新数据"，数据被读走，标志自然消失。不要在没读 `DR` 时手动 `USART_ClearFlag` 清 `RXNE`——标志没了但旧数据还留在 `DR` 里，下一字节到来时会把它覆盖掉，表现为丢字节。
2. **必须在下一个字节到来前把 `DR` 读走**。115200 下你只有 **87µs**。超时未读，新来的字节进不了 `DR`（`DR` 保留旧值），硬件置位 `ORE`（溢出），新字节丢失——这是"能收几个字，然后开始乱/丢了"的典型原因。清 `ORE` 的办法是读 `SR` 再读 `DR`。
3. **`USART_GetITStatus` 和 `USART_GetFlagStatus` 不是一回事**。前者判断"该中断源**使能了** 且 标志置位"，同时读 `CR1` 的 `RXNEIE` 和 `SR` 的 `RXNE`，是中断里该用的；后者只读 `SR`，不管使能位。
4. **`USART_ITConfig` 和 `NVIC_Init` 两级都要开**。外设级（`CR1.RXNEIE`）决定"外设要不要举手"，内核级（NVIC）决定"CPU 认不认这只手"。只开一级，中断永远进不来。

### 6.1 为什么不能在中断里发长字符串

`USART1_SendByte` 里那个 `while` 是**原地等硬件**。在中断里发 30 个字符：

$$30 \times 86.8\,\mu s \approx 2.6\,ms$$

这 2.6ms 里 CPU 什么都干不了：主循环停着，其他中断（包括下一个字节的接收中断）全被压住。更糟的是对方可能还在继续发，`DR` 没人读 → `ORE` 溢出 → 丢数据。中断本该是"87µs 内处理完就退出"的地方。

正确结构是**中断只搬运，发送放主循环**：

```
中断：读 DR → 塞进环形缓冲区（几十纳秒，不等待）
主循环：从缓冲区取字节 → USART1_SendByte（该等就等，不耽误别人）
```

本课回显最多一行十几个字（约 1.3ms），能接受；等做命令行、传文件时就必须改成上面的结构。

---

## 7. 完整代码

**文件：`Hardware\usart.h`**

```c
#ifndef __USART_H
#define __USART_H

#include "stm32f10x.h"
#include <stdio.h>

void    USART1_Init(uint32_t baud);
void    USART1_SendByte(uint8_t byte);
void    USART1_SendString(const char *str);

#endif
```

**文件：`Hardware\usart.c`**

```c
#include "usart.h"

void USART1_Init(uint32_t baud)
{
    GPIO_InitTypeDef  GPIO_InitStructure;
    USART_InitTypeDef USART_InitStructure;
    NVIC_InitTypeDef  NVIC_InitStructure;

    /* 1. USART1 和 GPIOA 都挂在 APB2 */
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_USART1 | RCC_APB2Periph_GPIOA, ENABLE);

    /* 2. PA9 = TX：复用推挽，交给 USART1 驱动 */
    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_AF_PP;
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_9;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    /* 3. PA10 = RX：上拉输入，空闲时是高电平 */
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_10;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    /* 4. 8N1，收发都开 */
    USART_InitStructure.USART_BaudRate            = baud;
    USART_InitStructure.USART_WordLength          = USART_WordLength_8b;
    USART_InitStructure.USART_StopBits            = USART_StopBits_1;
    USART_InitStructure.USART_Parity              = USART_Parity_No;
    USART_InitStructure.USART_HardwareFlowControl = USART_HardwareFlowControl_None;
    USART_InitStructure.USART_Mode                = USART_Mode_Tx | USART_Mode_Rx;
    USART_Init(USART1, &USART_InitStructure);

    /* 5. 接收中断：外设级 + 内核级，两个都要开 */
    USART_ITConfig(USART1, USART_IT_RXNE, ENABLE);

    NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);
    NVIC_InitStructure.NVIC_IRQChannel                   = USART1_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority        = 2;
    NVIC_InitStructure.NVIC_IRQChannelCmd                = ENABLE;
    NVIC_Init(&NVIC_InitStructure);

    /* 6. 使能串口 */
    USART_Cmd(USART1, ENABLE);
}

void USART1_SendByte(uint8_t byte)
{
    USART_SendData(USART1, byte);
    /* 等发送寄存器空，才能写下一个字节；不等就会覆盖 */
    while (USART_GetFlagStatus(USART1, USART_FLAG_TXE) == RESET)
    {
    }
}

void USART1_SendString(const char *str)
{
    while (*str != '\0')
    {
        USART1_SendByte((uint8_t)*str);
        str++;
    }
}

/* printf 重定向：把 printf 的字符一个个丢给串口 */
int fputc(int ch, FILE *f)
{
    (void)f;
    USART1_SendByte((uint8_t)ch);
    return ch;
}
```

**文件：`App\uart_app.h`**

```c
#ifndef __UART_APP_H
#define __UART_APP_H

#include "stm32f10x.h"

void UART_RxCallback(uint8_t ch);   /* 由中断服务函数调用 */

#endif
```

**文件：`App\uart_app.c`**

```c
#include "uart_app.h"
#include "usart.h"

void UART_RxCallback(uint8_t ch)
{
    static char    line[32];
    static uint8_t idx = 0;

    if (ch == '\r' || ch == '\n')          /* 收到回车：一行结束 */
    {
        if (idx > 0)
        {
            line[idx] = '\0';
            USART1_SendString("收到：");
            USART1_SendString(line);
            USART1_SendString("\r\n");
            idx = 0;
        }
    }
    else if (idx < sizeof(line) - 1)       /* 防止写越界 */
    {
        line[idx++] = (char)ch;
    }
}
```

**文件：`User\stm32f10x_it.c`**（在原有文件末尾追加）

```c
#include "stm32f10x_it.h"
#include "uart_app.h"

void USART1_IRQHandler(void)
{
    if (USART_GetITStatus(USART1, USART_IT_RXNE) != RESET)   /* 真的收到了一个字节 */
    {
        uint8_t ch = (uint8_t)USART_ReceiveData(USART1);     /* 读 DR 会自动清 RXNE */
        UART_RxCallback(ch);                                 /* 交给 App 层处理 */
    }
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "usart.h"

int main(void)
{
    USART1_Init(115200);

    printf("STM32 串口就绪，波特率 115200\r\n");
    printf("随便打一行字，按回车试试\r\n");

    while (1)
    {
        /* 收数据全靠中断，主循环空着 */
    }
}
```

::: note 为什么这样写（四个你可能想问的地方）
- **为什么发一个字节要等 `TXE`？** 发送寄存器只有一个，上一个还没搬进移位寄存器就写新的，会丢字节。等 `TXE=1` 表示"可以放下了"。
- **为什么接收要在中断里读？** 主循环不知道数据什么时候来。中断是"来了才处理"，而且必须在下一字节到来前把 `DR` 读走，否则会溢出丢数据。
- **为什么 `line` 和 `idx` 用 `static`？** 中断每次只给你一个字节，必须把"这一行已经攒了什么"存在函数外面，下次接着攒。
- **为什么读 `DR` 不用手动清标志？** 标准库里读 `USART_ReceiveData()` 会访问 `DR`，硬件在读完 `DR` 后自动清 `RXNE`，再清反而可能丢掉下一个字节。
:::

---

## 代码逐行讲：每个函数改了哪个寄存器

先看总表，再逐条拆：

| 代码 | 实际动作 | 寄存器 |
| --- | --- | --- |
| `RCC_APB2PeriphClockCmd(USART1 \| GPIOA, ENABLE)` | APB2ENR 的 bit14、bit2 置 1 | `RCC->APB2ENR` |
| `GPIO_Init(GPIOA, PA9, AF_PP)` | 写 PA9 那 4 位 = `0xB` | `GPIOA->CRH`（bit4～7） |
| `GPIO_Init(GPIOA, PA10, IPU)` | 写 PA10 那 4 位 = `0x8` | `GPIOA->CRH`（bit8～11） |
| `USART_Init(USART1, &结构体)` | 算 `USARTDIV` 写 BRR；设字长/校验/停止位 | `USART1->BRR`、`CR1`、`CR2` |
| `USART_ITConfig(USART1, USART_IT_RXNE, ENABLE)` | `CR1` 的 bit5（RXNEIE）置 1 | `USART1->CR1` |
| `NVIC_Init(&结构体)` | 置使能位、写优先级 | `NVIC->ISER[1]`、`NVIC->IP[...]` |
| `USART_Cmd(USART1, ENABLE)` | `CR1` 的 bit13（UE）置 1 | `USART1->CR1` |
| `USART_SendData(USART1, b)` | 写 DR（自动清 `TXE`） | `USART1->DR` |
| `USART_GetFlagStatus(USART1, FLAG_TXE)` | 读 SR 的 bit7 | `USART1->SR` |
| `USART_ReceiveData(USART1)` | 读 DR（自动清 `RXNE`） | `USART1->DR`、`SR` |
| `USART_GetITStatus(USART1, IT_RXNE)` | 读 `CR1` bit5 与 `SR` bit5 | `CR1`、`SR` |
| `fputc()` | **不碰任何寄存器**，只转调 `USART1_SendByte` | — |

下面按 `USART1_Init` 的 6 步、发送函数、中断服务函数依次过。

### 第 1 步：开时钟

```c
RCC->APB2ENR |= (1 << 14);   /* USART1EN */
RCC->APB2ENR |= (1 << 2);    /* IOPAEN  */
```

- 用 `|=` 而不是 `=`：APB2ENR 里还有 GPIOB、AFIO、ADC 等一堆使能位，直接赋值会把它们全关掉。
- 漏了 bit14 的现象很典型：引脚配得对、`USART_Cmd` 也调了，但发出去什么都没有、读回来全是 0——外设时钟没开，寄存器根本不通电。

### 第 2 步：PA9 为什么必须是 `AF_PP`

`GPIO_Mode_AF_PP` = **复用推挽**：`CNF = 10`、`MODE = 11`，4 位是 `0b1011` = `0xB`。PA9 属于高 8 位，落在 `CRH` 的 bit4～7。

`GPIO_Init` 做的事等价于：

```c
uint32_t tmp = GPIOA->CRH;
tmp &= ~(0xF << 4);   /* 清掉 PA9 那 4 位 */
tmp |=  (0xB << 4);   /* 复用推挽 50MHz */
GPIOA->CRH = tmp;
```

**为什么不能用 `Out_PP`**：普通推挽输出时引脚由 `ODR` 控制，USART 内部的移位输出根本接不到引脚上——症状是"程序在跑，线上一点波形都没有"。复用模式才是把外设的输出端接到引脚。

### 第 3 步：PA10 为什么是 `IPU`

`GPIO_Mode_IPU` = **上拉输入**：`CNF = 10`、`MODE = 00`，4 位是 `0b1000` = `0x8`，写在 `CRH` 的 bit8～11。

- 输入模式在 F1 上**不需要**专门的"复用输入"配置，USART 的接收端一直挂在引脚上；
- 配上拉是为了空闲时线稳稳是高电平；配成 `Out_PP` 则引脚被自己的输出驱动顶着，读不到对方的数据。

### 第 4 步：`USART_Init` 一次写了三个寄存器

| 结构体成员 | 落到哪 | 值 |
| --- | --- | --- |
| `USART_BaudRate = 115200` | `BRR` | `0x271`（39.0625 编码，见 2.2） |
| `USART_WordLength_8b` | `CR1` bit12（M） | 0 |
| `USART_Parity_No` | `CR1` bit10（PCE） | 0 |
| `USART_StopBits_1` | `CR2`（STOP） | `00` |
| `USART_Mode_Tx \| Rx` | `CR1` bit3（TE）、bit2（RE） | 都置 1 |
| `USART_HardwareFlowControl_None` | `CR3` | 0 |

注意：`USART_Init` **不置 `UE`**，它只是把参数装好。所以后面还必须有一步 `USART_Cmd`。

### 第 5 步：中断两级使能

```c
USART1->CR1 |= (1 << 5);   /* RXNEIE：USART_ITConfig 的实际动作 */
```

NVIC 那部分是内核寄存器，不在 USART 里：

```c
NVIC->ISER[1] = (1 << 5);  /* USART1_IRQn = 37 → 37-32 = 5，落在 ISER[1] 的 bit5 */
NVIC->IP[37]  = ...;       /* 抢占 1、子优先级 2 编码进高 4 位 */
```

`ISER[0]` 管 0～31 号，`ISER[1]` 管 32～63 号，USART1 是 37 号，所以是第二组。`NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2)` 决定"4 个优先级位怎么切分给抢占/子优先级"，本课切成 2:2。

### 第 6 步：`USART_Cmd(USART1, ENABLE)`

```c
USART1->CR1 |= (1 << 13);   /* UE = 1 */
```

`UE = 0` 时收发状态机停着，`SR` 不更新；`BRR`/`CR1`/`CR2` 仍然可以写。**标准做法就是先在 `UE = 0` 时把参数配好，最后再置 `UE`**——`USART_Init()` 正是这么干的；`UE = 1` 之后再改波特率等参数可能产生毛刺或短暂错误帧。

### 发送函数：`USART1_SendByte`

```c
USART_SendData(USART1, byte);                                  /* USART1->DR = byte */
while (USART_GetFlagStatus(USART1, USART_FLAG_TXE) == RESET)   /* 读 SR 的 bit7 */
{
}
```

- 写 `DR` 会由硬件自动清 `TXE`：因为 `DR` 又被填满了；
- 循环在等 `TXE` 重新变 1，含义是"上一个字节已经搬进移位寄存器，`DR` 可以再放一个"；
- 严格写法是"先等 `TXE` 再写"，本课是"先写再等"——第一次写时 `TXE` 本来就是 1，效果等价；但要注意**最后一字节是否真正发完只能用 `TC` 判断**，`TXE` 只保证 `DR` 空；
- `USART1_SendString` 就是拿 `str++` 逐个调它，所以发 N 个字符的耗时 ≈ N × 87µs。

### 中断服务函数：`USART1_IRQHandler`

```c
if (USART_GetITStatus(USART1, USART_IT_RXNE) != RESET)   /* CR1.RXNEIE && SR.RXNE */
{
    uint8_t ch = (uint8_t)USART_ReceiveData(USART1);     /* 读 DR，硬件清 RXNE */
    UART_RxCallback(ch);                                 /* 立刻交出去 */
}
```

三行的分工：

1. **判来源**：串口可以有好几种中断（接收、发送空、空闲、溢出），进来先问"是哪一个"；
2. **取数据**：`USART_ReceiveData` 做的是 `return (uint16_t)(USART1->DR & 0x1FF);`，读的那一瞬间 `RXNE` 就被硬件清掉了；
3. **尽快返回**：真正的业务（攒行、回显）放在 App 层，但**回显本身还是在中断上下文里执行的**——所以只适合回一小段，见 6.1。

### `fputc`：唯一的"非寄存器"函数

它一行寄存器都不碰，作用只是把 C 库吐出来的字符转交给 `USART1_SendByte`。想验证重定向有没有生效：只写 `printf("x");`，如果串口助手收到 `x`，说明 `fputc` 被链接进去了；如果程序卡住不动，就是 MicroLIB 没勾（见 5.1）。

---

## 8. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 一片空白，什么都不收 | TX/RX 没交叉；或代码里没调 `USART1_Init` | 把 PA9 直接短到 PA10 自测（自发自收） |
| 全是乱码 | 波特率不一致（最常见）；或没共地 | 两边都设 115200 8N1，接上 GND |
| 丢字符、只收到头尾个别字符 | 发送时没等 `TXE`（新字节覆盖 `DR` 旧值） | 检查 `USART1_SendByte` 里的 while |
| 能发不能收 | `USART_ITConfig` 或 `NVIC_Init` 漏了 | 在 `USART1_IRQHandler` 打断点 |
| 收到一次后再也收不到 | 中断里没读 `DR`，`RXNE` 一直挂着 | 确认调用了 `USART_ReceiveData` |
| `printf` 无输出，程序像卡住 | 没勾 Use MicroLIB（半主机等待） | 魔术棒 → Target → 勾 MicroLIB |
| 中文乱码，英文正常 | 串口助手编码不是 UTF-8 | 把助手编码改成 UTF-8 |
| 发烫或引脚损坏 | 接了 RS232 的 ±12V 电平 | 只用 USB-TTL，别接 DB9 直连 |

---

## 9. 练习

::: exercise 练习 1：改波特率
要用 9600，改哪里？要不要改别的地方？
:::
::: answer
只改 `USART1_Init(9600);` 这一处，串口助手也改成 9600。

库会自动算出 `BRR = 0x1D4C`（468.75）。不需要改引脚、不需要改中断配置。
:::

::: exercise 练习 2：回显单个字符
不攒整行，收到什么立刻发回什么，怎么改？
:::
::: answer
```c
void UART_RxCallback(uint8_t ch)
{
    USART1_SendByte(ch);     /* 收到就回发 */
}
```
注意这是在**中断里**发送，一个字符约 87µs，能接受；如果要发长字符串，应改成"存缓冲区 + 主循环发送"。
:::

::: exercise 练习 3：为什么中断里不能长时间发送
在 `UART_RxCallback` 里 `USART1_SendString("一段很长的话...")` 会有什么问题？
:::
::: answer
115200 下每个字符约 87µs，30 个字就是 **2.6ms**，这期间主程序和其他中断全被冻住；同时对方可能还在发数据，`DR` 来不及读就会**溢出丢字节**。

正确做法：中断里只把字节塞进环形缓冲区，主循环慢慢发。
:::

::: selfcheck 自检
- [ ] 我能说出 TX/RX 为什么必须交叉、为什么必须共地
- [ ] 我知道 8N1 一帧有几位，115200 下一位约多少微秒
- [ ] 我知道 PA9 配 `AF_PP`、PA10 配 `IPU`
- [ ] 我知道发一个字节要等 `TXE`
- [ ] 我知道中断里要用 `static` 保存"半行数据"
- [ ] 看到乱码，我知道先查波特率和共地
:::
