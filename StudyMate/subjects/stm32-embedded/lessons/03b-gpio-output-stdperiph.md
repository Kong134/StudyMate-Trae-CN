---
node: s3b
title: GPIO 输出（标准库版）：从板载 LED 到外接 LED
type: practice
duration: 120
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：用标准库让一个引脚输出高/低电平；算出 LED 该串多大电阻；分清推挽和开漏；知道"代码没错但灯不亮"时先查哪三处。
:::

::: note 这一课不需要配合视频
原理（GPIO 寄存器、时钟、推挽/开漏）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看三个现象：

- 程序烧进去了，灯一点反应都没有——引脚搞错了，或者 GPIO 时钟没开。
- 灯亮了但很暗——电阻太大，或者用了开漏却没加上拉。
- 编译报 `undefined symbol LED_Init`——文件写好了，但没加进工程。

---

## 1. 一个引脚能干什么

引脚内部有上下两只 MOS 开关管，串联在 3.3V 和 GND 之间，两种"用法"决定它的性格：

| 模式 | 能做什么 | 典型用途 |
| --- | --- | --- |
| **推挽**（Push-Pull） | 能主动输出高，也能主动拉低 | 点灯、驱动数字器件 |
| **开漏**（Open-Drain） | **只能主动拉低**，输出高要靠外部上拉电阻 | I2C、5V 器件、多个设备共用一根线 |

本课点灯用**推挽**。开漏的坑记住一句就够：**配成开漏又不接上拉，灯要么不亮，要么很暗。**

输出模式下，代码里一共就四个地方要填对：

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `RCC_APB2PeriphClockCmd` | `ENABLE` | 不开时钟，后面写的配置全无效 | 灯完全不亮，怎么改引脚都没用 |
| `GPIO_Mode` | `GPIO_Mode_Out_PP` | 推挽能主动输出高和低 | 配成 `Out_OD` 又不接上拉：灯不亮或很暗 |
| `GPIO_Pin` | `GPIO_Pin_0` | 对应你实际插的脚（PB0） | 插 PB0、代码写 `Pin_1`：灯不亮 |
| `GPIO_Speed` | `GPIO_Speed_50MHz` | 决定翻转速度上限 | 点灯看不出来；高频翻转时上升沿变缓 |

### 1.1 引脚在芯片里到底在哪

STM32F103C8T6 有 A、B、C 三个 GPIO 端口，每个端口 **16 个引脚**，每个端口对应一块固定的内存地址：

| 端口 | 基地址 | 本课用到的脚 |
| --- | --- | --- |
| GPIOA | `0x4001_0800` | PA0 ～ PA15 |
| GPIOB | `0x4001_0C00` | PB0 ～ PB15（外接 LED 用 PB0） |
| GPIOC | `0x4001_1000` | PC13 ～ PC15（C8T6 只引出这 3 个，板载 LED 在 PC13） |

"操作引脚"不是一句魔法，就是**往这几个地址写数**。标准库函数只是把"算地址 + 置位"包成了函数名。

### 1.2 为什么第一句永远是开时钟

STM32 为了省电，每个外设的时钟默认是**关着的**。时钟没开时：

- 你写进去的配置**不生效**；
- 你读回来的寄存器**全是 0**。

所以任何 GPIO 代码的第一句都是开时钟。GPIOA/B/C 挂在 APB2 总线上，对应的使能位在 `RCC->APB2ENR`：

| 外设 | 使能位 | 标准库宏 |
| --- | --- | --- |
| GPIOA | bit 2 | `RCC_APB2Periph_GPIOA` |
| GPIOB | bit 3 | `RCC_APB2Periph_GPIOB` |
| GPIOC | bit 4 | `RCC_APB2Periph_GPIOC` |
| AFIO（复用功能） | bit 0 | `RCC_APB2Periph_AFIO` |

所以 `RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);` 这一句，等价于：

```c
RCC->APB2ENR |= (1 << 3);   /* 把 bit3 置 1，打开 GPIOB 时钟 */
```

### 1.3 五个寄存器，管着引脚的一生

每个端口都有这么一组寄存器（偏移量相同，基地址不同）：

| 寄存器 | 名字 | 管什么 | 一句话记法 |
| --- | --- | --- | --- |
| `CRL` | 端口配置低 | PA0～PA7 每脚 4 位：模式 + 输出类型 | **低 8 个脚怎么工作** |
| `CRH` | 端口配置高 | PA8～PA15 每脚 4 位 | **高 8 个脚怎么工作** |
| `ODR` | 输出数据 | 32 位寄存器，低 16 位对应 16 个脚当前输出电平（高 16 位保留） | **现在输出什么** |
| `IDR` | 输入数据 | 32 位寄存器，低 16 位对应 16 个脚当前读到的电平（高 16 位读为 0） | **外面是什么电平** |
| `BSRR` | 位设置/清除 | 低 16 位写 1 置高，高 16 位写 1 拉低 | **只想改一个脚，不动别人** |

`CRL` 的关键：一个脚占 4 位，高 2 位 `CNF` 决定"怎么用"，低 2 位 `MODE` 决定"输出多快"。

| 配置 | CNF | MODE | 4 位值 |
| --- | --- | --- | --- |
| 推挽输出，50MHz | `00` | `11` | `0b0011` = `0x3` |
| 开漏输出，50MHz | `01` | `11` | `0b0111` = `0x7` |
| 上拉/下拉输入 | `10` | `00` | `0b1000` = `0x8` |

PC13 在 **CRH** 里（第 13 号脚落在高 8 位那组）：它占 CRH 的 bit 20～23。

### 1.4 推挽和开漏，电路上差在哪

引脚内部是两只 MOS 管，**串联**在 3.3V 和 GND 之间，中间那个点就是引脚：

```
        3.3V
         │
      ┌──┴──┐   P-MOS（上管）
      │     │
      └──┬──┘
         ├──────→ 引脚
      ┌──┴──┐   N-MOS（下管）
      │     │
      └──┬──┘
         │
        GND
```

- **推挽**：两只管都能开。要输出高，开上管、关下管，引脚被**主动接到 3.3V**；要输出低，开下管、关上管，引脚被**主动接到 GND**。所以它能"推"也能"拉"。
- **开漏**：上管被**永久禁用**，只剩下面那只管。输出 0 时下管导通，把引脚拉到 GND；输出 1 时下管也关断，引脚**悬空**——既不接 3.3V 也不接 GND，电平由外面的上拉电阻决定。

这就是"开漏只能拉低、不能主动输出高"的物理原因。也正因为输出 1 是"松手"而不是"顶上去"，多个开漏引脚接在同一根线上不会打架——I2C 就是这么工作的（s13b 再展开）。

---

## 2. 为什么必须串电阻

LED 不是电阻，它导通后两端电压几乎不变（红色约 2V），剩下的电压全落在电阻上。不串电阻，电流会大到烧 LED 或烧引脚。

$$\text{电阻} = \frac{3.3\text{V} - 2.0\text{V}}{3\text{mA}} \approx 430\,\Omega \;\rightarrow\; \text{取常用的 } 470\,\Omega$$

- 470Ω 时电流约 **2.8mA**，灯够亮，引脚很安全（单个 IO 上限 25mA）。
- 用 1kΩ 也能亮，只是暗一些。

---

## 3. 第一步：先点板载 LED（一根线都不用接）

板子上自带一只 LED，接在 **PC13**，**低电平点亮**（写 0 亮，写 1 灭）。先用它验证"工具链是通的"，不引入接线问题。

::: warn PC13 只适合验证，不适合做实验
PC13 属于备份域，官方限制**最大 3mA、速度 2MHz**，驱动能力很弱。所以第一课用它点一下就行，真正做实验请用外接 LED（下面第二步）。
:::

---

## 4. 第二步：外接 LED 到 PB0

<svg class="diagram" viewBox="0 0 460 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="外接 LED 接线：PB0 经 470 欧电阻接 LED 到 GND">
  <rect class="box" x="8" y="8" width="444" height="234" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">外接 LED：PB0 → 470Ω → LED → GND</text>
  <text class="sub" x="20" y="52" font-size="11">高电平点亮：写 1 亮，写 0 灭</text>

  <rect class="box acc" x="20" y="90" width="96" height="46" rx="6"/>
  <text class="label" x="68" y="118" font-size="13" text-anchor="middle">PB0</text>

  <line stroke="#2c3e50" x1="116" y1="113" x2="150" y2="113"/>
  <rect x="150" y="99" width="56" height="28" fill="none" stroke="#2c3e50"/>
  <text class="sub" x="178" y="118" font-size="11" text-anchor="middle">470Ω</text>
  <line stroke="#2c3e50" x1="206" y1="113" x2="246" y2="113"/>

  <path d="M246 97 L246 129 L276 113 Z" fill="none" stroke="#c0392b"/>
  <line stroke="#c0392b" x1="276" y1="97" x2="276" y2="129"/>
  <line stroke="#2c3e50" x1="276" y1="113" x2="330" y2="113"/>

  <line stroke="#2c3e50" x1="330" y1="113" x2="330" y2="150"/>
  <line stroke="#2c3e50" x1="310" y1="150" x2="350" y2="150"/>
  <line stroke="#2c3e50" x1="318" y1="158" x2="342" y2="158"/>
  <line stroke="#2c3e50" x1="326" y1="166" x2="334" y2="166"/>
  <text class="sub" x="330" y="184" font-size="11" text-anchor="middle">GND</text>

  <text class="sub" x="20" y="204" font-size="11">LED 长脚是正极，接电阻一侧；短脚是负极，接 GND</text>
  <text class="sub" x="20" y="224" font-size="11">面包板上从 PB0 引一根线，中间串电阻，再进 LED 长脚</text>
</svg>

::: note 接线 4 步
1. **PB0** → 470Ω 一端；
2. 470Ω 另一端 → **LED 长脚**（正极）；
3. **LED 短脚**（负极）→ **GND**；
4. ST-Link 四根线照旧（3V3 / SWDIO / SWCLK / GND），烧录。
:::

::: warn 接错会看到什么
- **LED 装反**（长脚接 GND）：完全不亮，调换两个脚即可。
- **不串电阻**：电流过大，LED 发烫、寿命骤减，甚至烧掉引脚。
- **接 3.3V 而不是 GND**：变成低电平点亮，程序里写 1 反而灭。
- **接了 PA0 却按 PB0 写程序**：不亮，先核对丝印和代码里的引脚。
:::

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `led.h` | `Hardware\` | 引脚宏 + 接口声明 |
| `led.c` | `Hardware\` | 初始化与开关灯 |
| `blink.h`、`blink.c` | `App\` | 闪灯节奏（业务） |
| `main.c` | `User\` | 只做初始化 + 调度 |
| `delay.c/.h` | `System\` | 延时，s2b 已建好 |

建完 `led.c`、`blink.c` 后：右键 `Hardware` / `App` 组 → `Add Existing Files`；魔术棒 → `C/C++` → `Include Paths` 加上 `..\Hardware`、`..\App`（工程文件在 `Project\` 下，相对路径以它为准）。

---

## 6. 完整代码

**文件：`Hardware\led.h`**

```c
#ifndef __LED_H
#define __LED_H

#include "stm32f10x.h"

/* 换引脚只改这三行；板载 LED 用 GPIOC / Pin_13，低电平点亮，还要对调 On/Off（见本节末） */
#define LED_PORT   GPIOB
#define LED_PIN    GPIO_Pin_0
#define LED_RCC    RCC_APB2Periph_GPIOB

void LED_Init(void);
void LED_On(void);
void LED_Off(void);
void LED_Toggle(void);

#endif
```

**文件：`Hardware\led.c`**

```c
#include "led.h"

void LED_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;

    /* 1. 先开 GPIO 时钟：忘了这一句，后面全白配 */
    RCC_APB2PeriphClockCmd(LED_RCC, ENABLE);

    /* 2. 配成推挽输出，速度 50MHz（点灯用 2MHz 也够，习惯写 50MHz） */
    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_Out_PP;
    GPIO_InitStructure.GPIO_Pin   = LED_PIN;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(LED_PORT, &GPIO_InitStructure);

    /* 3. 上电先灭，避免"一通电就亮"的误会 */
    GPIO_ResetBits(LED_PORT, LED_PIN);
}

void LED_On(void)
{
    GPIO_SetBits(LED_PORT, LED_PIN);      /* 输出高 */
}

void LED_Off(void)
{
    GPIO_ResetBits(LED_PORT, LED_PIN);    /* 输出低 */
}

void LED_Toggle(void)
{
    /* 标准库没有 Toggle 函数：先读当前输出，再取反写回 */
    uint8_t level = GPIO_ReadOutputDataBit(LED_PORT, LED_PIN);
    GPIO_WriteBit(LED_PORT, LED_PIN, (BitAction)(1 - level));
}
```

**文件：`System\delay.h`**（s2b 已建过，这里列全，保证本课代码能直接编译）

```c
#ifndef __DELAY_H
#define __DELAY_H

#include "stm32f10x.h"

void Delay_ms(uint32_t ms);
void Delay_us(uint32_t us);

#endif
```

**文件：`System\delay.c`**

```c
#include "delay.h"

/*
 * 粗略延时：靠空循环消耗时间，不精确。
 * 72MHz 主频下约 7200 次循环 ≈ 1ms，换主频要重新标定。
 */
void Delay_ms(uint32_t ms)
{
    uint32_t i;
    while (ms--)
    {
        for (i = 0; i < 7200; i++)
        {
            __NOP();          /* 空操作，防止编译器把空循环优化掉 */
        }
    }
}

void Delay_us(uint32_t us)
{
    uint32_t i;
    while (us--)
    {
        for (i = 0; i < 7; i++)
        {
            __NOP();
        }
    }
}
```

**文件：`App\blink.h`**

```c
#ifndef __BLINK_H
#define __BLINK_H

void Blink_Task(void);   /* 主循环里反复调用 */

#endif
```

**文件：`App\blink.c`**

```c
#include "blink.h"
#include "led.h"
#include "delay.h"

void Blink_Task(void)
{
    LED_Toggle();
    Delay_ms(500);        /* 亮 500ms、灭 500ms → 1 秒一个来回 */
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "led.h"
#include "blink.h"

int main(void)
{
    LED_Init();           /* 引脚怎么配，全在驱动里 */

    while (1)
    {
        Blink_Task();     /* 业务逻辑，一行调用 */
    }
}
```

::: note 如果先用板载 LED 验证
把 `led.h` 里三行改成：

```c
#define LED_PORT   GPIOC
#define LED_PIN    GPIO_Pin_13
#define LED_RCC    RCC_APB2Periph_GPIOC
```

再把 `LED_On()` 里的 `GPIO_SetBits` 和 `LED_Off()` 里的 `GPIO_ResetBits` **互换**——因为 PC13 是**低电平点亮**。**还有 `LED_Init()` 最后那一行也要改**：`GPIO_ResetBits` 换成 `GPIO_SetBits`，否则上电瞬间灯就是亮的（低电平=亮）。
:::

---

::: note 为什么这样写（四个你可能想问的地方）
- **为什么用 `LED_PORT`/`LED_PIN` 宏，不直接写 `GPIOB, GPIO_Pin_0`？** 换引脚只改头文件一行，`led.c` 一个字都不用动。
- **为什么自己写 `LED_Toggle`？** 标准库没有提供现成的翻转函数，只能读输出寄存器再取反写回。
- **为什么 `LED_Init()` 最后先 `ResetBits`？** 上电时寄存器是复位值（低），显式写一次是为了让"初始状态"写在代码里，不靠运气。
- **为什么不用 `GPIO_Mode_Out_OD`？** 开漏只能拉低，输出高要靠外部上拉；点灯用推挽最直接。
:::

## 6.1 代码逐行讲：每个函数到底改了哪个寄存器

先看总表，再逐条拆：

| 标准库调用 | 实际动作 | 对应寄存器 |
| --- | --- | --- |
| `RCC_APB2PeriphClockCmd(LED_RCC, ENABLE)` | 把 APB2ENR 的对应位置 1 | `RCC->APB2ENR` |
| `GPIO_Init(LED_PORT, &结构体)` | 算出这个脚在 CRL 还是 CRH，改它那 4 位，其他位不动 | `GPIOx->CRL/CRH` |
| `GPIO_SetBits(LED_PORT, LED_PIN)` | 往 BSRR 低 16 位写 1 | `GPIOx->BSRR` |
| `GPIO_ResetBits(LED_PORT, LED_PIN)` | 往 BRR 写 1（或 BSRR 高 16 位） | `GPIOx->BRR` / `BSRR` |
| `GPIO_ReadOutputDataBit(...)` | 读 ODR 的第 n 位 | `GPIOx->ODR` |
| `GPIO_WriteBit(...)` | 按参数调 SetBits 或 ResetBits | 同上 |

### 第 1 句：`RCC_APB2PeriphClockCmd(LED_RCC, ENABLE)`

```c
RCC->APB2ENR |= (1 << 3);   /* LED_RCC 是 GPIOB 时，实际就是这一句 */
```

- 为什么用 `|=` 而不是 `=`：APB2ENR 里还有别的外设使能位，直接赋值会把它们全关掉。
- 为什么必须先做：时钟没开，后面写 CRL 无效、读 IDR 恒为 0。

### 第 2～4 句：填结构体

```c
GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_Out_PP;    /* 推挽输出 */
GPIO_InitStructure.GPIO_Pin   = LED_PIN;             /* 哪几个脚 */
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;    /* 输出速度档 */
```

结构体本身**不碰硬件**，它只是一个"配置清单"。真正写寄存器的是下一句 `GPIO_Init`。

- `GPIO_Mode_Out_PP` → 库内部写成 `CNF=00, MODE=11`（即 4 位 `0x3`）；
- 若改成 `GPIO_Mode_Out_OD` → 写成 `CNF=01, MODE=11`（`0x7`），上管被禁用；
- `GPIO_Speed` 决定的是**输出级翻转的斜率**（2/10/50MHz 三档），不是"信号频率上限"。点灯三档都能用，只有高速通信才需要高档位。

### 第 5 句：`GPIO_Init(LED_PORT, &GPIO_InitStructure)`

这个函数做的事，等价于下面这段"手写版"（以 PB0 推挽输出为例）：

```c
uint32_t tmp = GPIOB->CRL;
tmp &= ~(0xF << 0);        /* 清掉 PB0 那 4 位（bit3~bit0） */
tmp |=  (0x3 << 0);        /* 写入 0x3：推挽输出 50MHz */
GPIOB->CRL = tmp;          /* 写回 */
```

三个要点：

1. **必须先读再改**：CRL 一个寄存器装了 8 个脚的配置，直接 `=` 会把其他 7 个脚一起改掉。
2. **算位置**：脚号 0～7 在 CRL，8～15 在 CRH；每脚占 4 位，所以位移是 `(脚号 % 8) * 4`。
3. 只配一个脚时，其余位保持原样——这就是"改一个脚不影响别人"。

### 第 6 句：`GPIO_ResetBits(LED_PORT, LED_PIN)`

```c
GPIOB->BRR = GPIO_Pin_0;    /* BRR：写 1 复位（输出低），写 0 无影响 */
```

为什么用 BSRR/BRR 而不用 `GPIOB->ODR &= ~1`？因为后者是"读—改—写"三步，如果中断里也在改同一个端口，可能被插进来导致丢操作。BSRR/BRR 是**一条写指令完成**，硬件保证原子性。

对照记忆：

| 想做的事 | 写法 | 效果 |
| --- | --- | --- |
| 只把 PB0 拉高 | `GPIOB->BSRR = GPIO_Pin_0` | PB0=1，其他不变 |
| 只把 PB0 拉低 | `GPIOB->BRR = GPIO_Pin_0` | PB0=0，其他不变 |
| 拉低 PB0（用 BSRR） | `GPIOB->BSRR = GPIO_Pin_0 << 16` | 高 16 位写 1 = 复位 |

### 第 7 句：`LED_On` / `LED_Off`

```c
void LED_On(void)  { GPIO_SetBits(LED_PORT, LED_PIN);   }
void LED_Off(void) { GPIO_ResetBits(LED_PORT, LED_PIN); }
```

注意：这两个函数名是**按"外接 LED 高电平点亮"命名的**。如果你改成板载 PC13（低电平点亮），要把这两个函数内部对调——`LED_On` 里写 `GPIO_ResetBits`。这就是为什么换引脚不只是改宏，还要检查极性。

### 第 8 句：`LED_Toggle` 为什么要读一下再写

```c
uint8_t level = GPIO_ReadOutputDataBit(LED_PORT, LED_PIN);
GPIO_WriteBit(LED_PORT, LED_PIN, (BitAction)(1 - level));
```

标准库里没有"翻转"函数，所以只能：

1. 读 `ODR` 拿到当前输出电平（注意：读的是**输出寄存器**，不是 `IDR` 输入寄存器）；
2. 取反；
3. 写回去。

`(BitAction)` 是强制类型转换，因为 `GPIO_WriteBit` 的第三个参数是枚举类型 `BitAction`（`Bit_RESET`/`Bit_SET`），直接传 `int` 会报警告。

### 第 9～10 句：`Delay_ms` 里的 `__NOP()`

```c
for (i = 0; i < 7200; i++) { __NOP(); }
```

- `__NOP()` 是一条"什么都不做"的汇编指令，占一个时钟周期；
- 如果循环体是空的，编译器会认为"这个循环没副作用"，**直接删掉**，延时就不存在了；
- 7200 次 ≈ 1ms 是 72MHz 下的**经验值**，不是精确值，受编译优化等级影响。

需要精确延时就别用它——s6b 用 SysTick 做真正的 1ms 节拍。

---

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 灯完全不亮 | 没调 `LED_Init()`；或 `RCC_APB2PeriphClockCmd` 漏了 | 先量 PB0 电压，写 1 时应约 3.3V |
| 编译报 `undefined symbol LED_Init` | `led.c` 没加进 `Hardware` 组 | 右键组 → `Add Existing Files` |
| 报 `cannot open source input file "led.h"` | `Include Paths` 没加 `..\Hardware` | 魔术棒 → C/C++ → Include Paths |
| 灯常亮不闪 | `while(1)` 里没调 `Blink_Task()`；或 `Delay_ms` 里没真正延时 | 单步看是否卡在延时函数 |
| 灯很暗 | 电阻过大；或误配成 `GPIO_Mode_Out_OD` 且没上拉 | 换 470Ω；模式改回 `Out_PP` |
| 板载灯写 1 反而灭 | PC13 是低电平点亮 | 互换 On/Off 里的 `SetBits`/`ResetBits` |
| 点灯正常，但高频翻转时波形变差 | `GPIO_Speed` 配成了 2MHz | 点灯看不出来，示波器看上升沿；改 `GPIO_Speed_50MHz` |

---

## 8. 开漏到底什么时候用（先记住场景）

- **能主动输出低，输出高要靠外部上拉**，所以接 5V 器件时不会被 3.3V 灌电流。
- **多个设备共用一根线**：I2C 的 SDA/SCL 就是开漏 + 上拉，谁都能拉低，谁都不硬拉高，才不会短路。

本课先不用，等学到 I2C 再回来看这一节。

---

## 9. 练习

::: exercise 练习 1：算电阻
想让 LED 电流约 5mA，红色 LED 压降 2V，3.3V 供电，串多大电阻？
:::
::: answer
(3.3 − 2.0) ÷ 0.005 = 260Ω，取标准值 **270Ω**。电流越大越亮，但别超过引脚 25mA 的上限。
:::

::: exercise 练习 2：改节奏
要点亮 100ms、熄灭 900ms（"心跳"效果），`Blink_Task()` 怎么改？
:::
::: answer
```c
void Blink_Task(void)
{
    LED_On();
    Delay_ms(100);
    LED_Off();
    Delay_ms(900);
}
```
`LED_Toggle()` 只能做等亮等灭；要不对等，就直接用 On/Off + 两个不同延时。
:::

::: exercise 练习 3：为什么不亮
同学把 `GPIO_Mode_Out_PP` 写成了 `GPIO_Mode_Out_OD`，其余全对，也没有外接上拉。现象是什么？
:::
::: answer
**灯不亮**（或极暗）。

开漏只能主动拉低，输出"高"时引脚其实是悬空的，没有上拉就没有 3.3V，LED 得不到电压。点灯一律用 `Out_PP`。
:::

::: selfcheck 自检
- [ ] 我能说出推挽和开漏的区别，以及开漏必须配上拉
- [ ] 我能算出点灯该串多大电阻，并说出为什么
- [ ] 我知道 GPIO 时钟不开，配置全部无效
- [ ] 我知道 `GPIO_SetBits` / `GPIO_ResetBits` / `GPIO_WriteBit` 各干什么
- [ ] 报 `undefined symbol` 和 `cannot open source input file` 时，我知道分别查哪里
- [ ] 我能不看代码，说出 `LED_Init()` 的三个步骤
:::
