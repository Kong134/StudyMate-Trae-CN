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

先看四个现象：

- 串口助手一片空白，什么都收不到——TX/RX 没交叉，或者没共地。
- 收到一堆乱码 `�` ——两边波特率不一致。
- 只收到第一个字符，后面没了——发送没等 `TXE`，字符被覆盖。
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

---

## 2. 115200 是怎么配出来的

$$\text{USARTDIV} = \frac{72\,000\,000}{16\times115200} = 39.0625$$

标准库的 `USART_BaudRate = 115200` 会自动算出 `BRR = 0x271`（整数 39、小数 0.0625×16=1）并写进去，你不用手算。但要知道两件事：

- 除法有**误差**，误差超过约 2%~3% 就会开始丢字节；115200 的误差很小，放心用。
- 改主频（比如以后用 HSI 8MHz）**必须重新初始化串口**，否则全是乱码。

| 波特率 | USARTDIV | BRR |
| --- | --- | --- |
| 9600 | 468.75 | `0x1D4C` |
| 115200 | 39.0625 | `0x0271` |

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

::: warn `printf` 需要勾选 MicroLIB
魔术棒 → `Target` → 勾 **Use MicroLIB**。不勾，程序可能卡在 `printf` 里（半主机模式等待调试器），现象是"发不出、也不跑"。
:::

---

## 6. 完整代码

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

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 一片空白，什么都不收 | TX/RX 没交叉；或代码里没调 `USART1_Init` | 把 PA9 直接短到 PA10 自测（自发自收） |
| 全是乱码 | 波特率不一致（最常见）；或没共地 | 两边都设 115200 8N1，接上 GND |
| 只收到第一个字符 | 发送时没等 `TXE` | 检查 `USART1_SendByte` 里的 while |
| 能发不能收 | `USART_ITConfig` 或 `NVIC_Init` 漏了 | 在 `USART1_IRQHandler` 打断点 |
| 收到一次后再也收不到 | 中断里没读 `DR`，`RXNE` 一直挂着 | 确认调用了 `USART_ReceiveData` |
| `printf` 无输出，程序像卡住 | 没勾 Use MicroLIB（半主机等待） | 魔术棒 → Target → 勾 MicroLIB |
| 中文乱码，英文正常 | 串口助手编码不是 UTF-8 | 把助手编码改成 UTF-8 |
| 发烫或引脚损坏 | 接了 RS232 的 ±12V 电平 | 只用 USB-TTL，别接 DB9 直连 |

---

## 8. 练习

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
