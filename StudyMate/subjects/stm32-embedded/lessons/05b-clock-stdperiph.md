---
node: s5b
title: 时钟系统（标准库版）：8MHz 怎么变成 72MHz
type: practice
duration: 90
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：说清 HSI / HSE / PLL 三者关系；知道 AHB=72MHz、APB2=72MHz、APB1=36MHz 为什么这么分；看懂工程里 `SystemInit()` 已经帮你配好了时钟；自己写一份 RCC 配置并验证主频；出现"所有东西慢 9 倍""串口全乱码"时知道是时钟问题。
:::

::: note 这一课不需要配合视频
原理（RCC_CR / RCC_CFGR 的每一位、PLL 倍频编码、总线上限与定时器 ×2 规则）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 延时、闪烁、串口波特率全部慢约 9 倍——芯片实际跑在 **HSI 8MHz**，不是 72MHz。
- 串口全是乱码，但接线和波特率都对——主频和代码里假设的不一致。
- 定时器周期总是差一倍——APB1 定时器有 ×2 倍频，忘了算。
- 程序卡在 `while (RCC_GetFlagStatus(RCC_FLAG_PLLRDY) == RESET)`——PLL 没锁存，通常是 HSE 没起振。

---

## 1. 四个时钟源，各管什么

| 时钟源 | 频率 | 来源 | 用途 |
| --- | --- | --- | --- |
| **HSI** | 8MHz | 芯片内部 RC | 上电默认；HSE 坏了还能跑 |
| **HSE** | 8MHz | 板上的晶振 | 精确，72MHz 靠它 |
| **LSI** | 约 40kHz | 内部 RC | 独立看门狗、RTC |
| **LSE** | 32.768kHz | 外部小晶振 | RTC 走时 |

**HSI 是"能跑但不准"的备胎**：RC 振荡器随温度漂移，做串口通信会乱码。所以正常工程都用 HSE。

---

## 2. 从 8MHz 到 72MHz 的路线

```
HSE 8MHz ──► PLL ×9 ──► SYSCLK 72MHz
                            │
              ┌─────────────┼──────────────┐
           AHB /1        APB2 /1        APB1 /2
           72MHz         72MHz          36MHz
        (DMA/内存)   (GPIO/USART1/SPI1) (TIM2~4/USART2/I2C)
                                          │ ×2（定时器专用倍频）
                                       定时器 72MHz
```

三个必须记住的分频限制：

| 总线 | 上限 | 本课配置 | 超了会怎样 |
| --- | --- | --- | --- |
| AHB | 72MHz | /1 = 72MHz | 芯片不稳定 |
| APB2 | 72MHz | /1 = 72MHz | GPIO/串口异常 |
| APB1 | **36MHz** | /2 = 36MHz | 超过 36MHz 行为不可靠，可能死机或外设异常 |

::: note 为什么 APB1 上的定时器还是 72MHz
APB1 被 2 分频后，如果分频系数不为 1，定时器时钟会自动 **×2**，所以 TIM2/3/4 仍然是 72MHz。

这一条是算 PSC 的关键：`72MHz / 7200 = 10kHz` 里的 72MHz 就是这么来的。忘了 ×2，算出来的周期会差一倍。
:::

### 2.1 RCC_CR：开关位和"就绪"位是两套

`RCC->CR` 里，**你只能写"开/关"那一位，就绪位是硬件写的**：

| 位 | 名字 | 谁写 | 含义 |
| --- | --- | --- | --- |
| bit0 | `HSION` | 软件 | 开内部 8MHz RC |
| bit1 | `HSIRDY` | 硬件 | 内部 RC 稳定了（上电后几乎立刻） |
| bit16 | `HSEON` | 软件 | 开外部晶振 |
| bit17 | `HSERDY` | 硬件 | 晶振起振完成——**要等几毫秒** |
| bit18 | `HSEBYP` | 软件 | 旁路模式：外部直接灌方波，不用晶振 |
| bit24 | `PLLON` | 软件 | 开 PLL |
| bit25 | `PLLRDY` | 硬件 | PLL 锁定完成 |

所以"打开"不等于"能用"。`RCC_WaitForHSEStartUp()` 干的就是反复读 `HSERDY`，超时没等到就返回 `ERROR`。

`RCC_DeInit()` 会把 `RCC->CR`、`CFGR`、`CIR` 恢复成复位值（它**不碰** `APB1ENR`/`APB2ENR`/`AHBENR`，已经开好的 GPIO/串口时钟不会被关掉），效果是：

- `HSION = 1`、`PLLON = 0`、`SW = 00` → **系统时钟退回 HSI 8MHz**；
- HSE、PLL、CSS 全部关闭，等待下一次重新配置。

`Clock_Config72M()` 仍然要放在所有外设初始化**之前**：改 SYSCLK 会让已经按旧频率配好的波特率、定时器周期全部失效（库只会对之后才配置的外设按新时钟计算），所以先把主频定下来，再配外设。

### 2.2 RCC_CFGR：倍频、分频、时钟源全在这一个寄存器里

| 位 | 字段 | 取值 | 本课要填 |
| --- | --- | --- | --- |
| bit1～0 | `SW` | `00`=HSI、`01`=HSE、`10`=PLL | `10`（用 PLL 当系统时钟） |
| bit3～2 | `SWS` | **只读**，当前真正生效的源 | 切换成功后硬件写成 `10` |
| bit7～4 | `HPRE` | AHB 分频，`0xxx` = 不分频 | `0000`（/1 = 72MHz） |
| bit10～8 | `PPRE1` | APB1 分频，`0xx`=/1、`100`=/2、`101`=/4… | `100`（/2 = 36MHz） |
| bit13～11 | `PPRE2` | APB2 分频，编码同上 | `000`（/1 = 72MHz） |
| bit16 | `PLLSRC` | `0`=HSI/2、`1`=HSE | `1`（用 HSE） |
| bit17 | `PLLXTPRE` | `0`=HSE、`1`=HSE/2 | `0`（8MHz 直接进 PLL） |
| bit21～18 | `PLLMUL` | 倍频系数，见下表 | `0111`（×9） |
| bit26～24 | `MCO` | MCO 引脚（PA8）输出哪个时钟 | 本课不管 |

`PLLMUL` 的编码不是"写几就是几倍"，记这几个就够：

| 想要的倍频 | `PLLMUL` |
| --- | --- |
| ×2 | `0000` |
| ×6 | `0100` |
| ×8 | `0110` |
| **×9** | **`0111`** |
| ×16 | `1110` |

**8MHz → 72MHz 的完整填写结果**（对照上表逐位拼出来）：

```
PLLSRC=1, PLLXTPRE=0, PLLMUL=0111  →  8MHz × 9 = 72MHz
SW=10, HPRE=0000, PPRE1=100, PPRE2=000
→ RCC->CFGR 最终 ≈ 0x001D0402
```

如果你的工程在调试器里看到 `RCC->CFGR` 不是这个值，时钟一定没按预期配好。

### 2.3 为什么分频要这么分：总线上限 + 定时器 ×2 规则

| 总线 | 上限 | 本课 | 挂在上面的东西 |
| --- | --- | --- | --- |
| AHB | 72MHz | 72MHz | 内存、DMA |
| APB2 | 72MHz | 72MHz | GPIO、USART1、SPI1、ADC、EXTI |
| APB1 | **36MHz** | 36MHz | TIM2～4、USART2、I2C、PWR |

而定时器实际拿到的时钟，按这条规则决定：

$$\text{TIMxCLK} = \begin{cases} \text{PCLKx} & \text{APBx 预分频} = 1 \\ 2 \times \text{PCLKx} & \text{APBx 预分频} \neq 1 \end{cases}$$

| 定时器 | 所在总线 | PCLK | 预分频 | 定时器时钟 |
| --- | --- | --- | --- | --- |
| TIM1 | APB2 | 72MHz | /1 | 72MHz |
| TIM2 / 3 / 4 | APB1 | 36MHz | /2 | **36 × 2 = 72MHz** |

规则不是"贴心"，是硬件补偿：设计者知道 APB1 必须降频，但又不想让定时器的分辨率和 APB1 一起变差，所以干脆给它补一个 ×2。**算 PSC 时一律按 72MHz 算**（TIM1～TIM4 都是），这就是"忘了 ×2 会差一倍"的根源。

### 2.4 切换时钟源为什么要等 `SWS` 确认

`SW` 只是"我请求用 PLL"，真正切换要等：当前时钟周期走完、目标时钟稳定。这段时间里芯片还跑在旧时钟上。

`SWS` 是**只读的实际状态位**，所以流程必须是：

```c
RCC_SYSCLKConfig(RCC_SYSCLKSource_PLLCLK);   /* 写 SW = 10：提出请求 */
while (RCC_GetSYSCLKSource() != 0x08) {}     /* 读 SWS，等硬件确认真切了 */
```

`RCC_GetSYSCLKSource()` 返回的就是 `SWS` 两位左移后的值：`0x00`=HSI、`0x04`=HSE、`0x08`=PLL。

不等会怎样：紧接着去初始化串口，串口按"以为的 72MHz"算 `BRR`，而硬件可能还在 HSI 上跑——打印出来是乱码，而且是**偶发**的乱码，最难查。

### 2.5 `RCC_CIR` 是干什么的（本课不用）

`RCC->CIR` 是时钟的"中断与标志"寄存器：里面有 `HSIRDYF`、`HSERDYF`、`PLLRDYF`、`LSIRDYF`、`LSERDYF`、`CSSF` 六个标志，以及各自的中断使能位。

其中值得记住的是 **CSS（Clock Security System）**：使能后，一旦 HSE 停振，硬件会自动把系统时钟切回 HSI，并置 `CSSF`。本课没开 CSS，所以 HSE 坏了的表现是"卡在等 `HSERDY`"，而不是自动降级。

### 2.6 逐行讲 `Clock_Config72M()`

```c
RCC_DeInit();
```
把 `CR`/`CFGR`/`CIR` 恢复复位值：回 HSI 8MHz、关 HSE 和 PLL。它**不会**动 `APB1ENR`/`APB2ENR`/`AHBENR`，之前开的外设时钟仍然开着。

```c
RCC_HSEConfig(RCC_HSE_ON);                        /* RCC->CR bit16 HSEON = 1 */
if (RCC_WaitForHSEStartUp() != SUCCESS)           /* 反复读 CR bit17 HSERDY */
{
    SystemCoreClockUpdate();
    return 1;
}
```
典型起振时间几毫秒，所以这一句会"停"一下，这是正常的。返回 `ERROR` 通常是：晶振没焊、负载电容不对、板子用的是无源晶振但代码当成了有源。

```c
FLASH_SetLatency(FLASH_Latency_2);                /* FLASH->ACR 的 LATENCY = 010 */
FLASH_PrefetchBufferCmd(FLASH_PrefetchBuffer_Enable);   /* ACR 的 PRFTBE = 1 */
```
72MHz 下 Flash 一个周期读不完，必须插 2 个等待周期。**必须在提频之前设**，否则切换那一刻取指就出错。

```c
RCC_HCLKConfig(RCC_SYSCLK_Div1);    /* CFGR.HPRE  = 0000 → AHB  72MHz */
RCC_PCLK2Config(RCC_HCLK_Div1);     /* CFGR.PPRE2 = 000  → APB2 72MHz */
RCC_PCLK1Config(RCC_HCLK_Div2);     /* CFGR.PPRE1 = 100  → APB1 36MHz */
```
注意 `RCC_PCLK2Config` / `RCC_PCLK1Config` 的参数名字也叫 `RCC_HCLK_DivX`——它们分的是 HCLK，不是"APB2 再分 APB1"。

```c
RCC_PLLConfig(RCC_PLLSource_HSE_Div1, RCC_PLLMul_9);   /* PLLSRC=1, PLLXTPRE=0, PLLMUL=0111 */
RCC_PLLCmd(ENABLE);                                   /* CR.PLLON = 1 */
while (RCC_GetFlagStatus(RCC_FLAG_PLLRDY) == RESET) {}  /* 等 CR.PLLRDY = 1，约几十 µs */
```

```c
RCC_SYSCLKConfig(RCC_SYSCLKSource_PLLCLK);   /* CFGR.SW = 10 */
while (RCC_GetSYSCLKSource() != 0x08) {}     /* 等 CFGR.SWS = 10 */
```

```c
SystemCoreClockUpdate();
return 0;
```
`SystemCoreClock` 是库里的全局变量，`SysTick_Config()`、延时函数等读它；改了硬件时钟却不更新它，这些函数仍按 8MHz 算。注意 `USART_Init()` 不读它——它自己调 `RCC_GetClocksFreq()` 从 `RCC->CFGR` 现场算出 PCLK。

---

## 3. 工程里其实已经配好了

标准库工程启动时，启动文件会先调 `SystemInit()`（在 `system_stm32f10x.c` 里），它做的事就是：

1. 打开 HSE
2. 配 PLL ×9
3. 切换 SYSCLK 到 PLL
4. 配 AHB/APB1/APB2 分频
5. 设置 Flash 等待周期（72MHz 需要 **2 个等待周期**）

**所以 `main()` 里不需要再配时钟**——这也是为什么你之前点灯、跑定时器都对。

那为什么还要学这一课？三个理由：

1. 出现"慢 9 倍"时你要知道去查 `SystemInit`；
2. 以后要改成 48MHz、或者换 8MHz 以外的晶振，必须自己改；
3. 面试会问"72MHz 是怎么来的"。

---

## 4. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `FLASH_SetLatency` | `FLASH_Latency_2` | 72MHz 必须 2 个等待周期 | 设 0：Flash 读不过来，跑飞或 HardFault |
| `FLASH_PrefetchBufferCmd` | `Enable` | 预取缓冲，提升取指效率 | 不开：能跑但慢 |
| `RCC_HCLKConfig` | `Div1` | AHB 上限就是 72MHz | 设 Div2：全系统变 36MHz |
| `RCC_PCLK1Config` | `Div2` | APB1 上限 36MHz | 设 Div1：APB1 超频，外设异常甚至死机 |
| `RCC_PCLK2Config` | `Div1` | APB2 可到 72MHz | 设 Div2：APB2 外设（GPIO/SPI1/USART1）最高速度减半；库仍按实际 PCLK2 算 BRR，波特率不会错 |
| `RCC_PLLSource` | `HSE_Div1` | 8MHz 直接进 PLL | 选 `HSE_Div2` 再 ×9：只有 36MHz |
| `RCC_PLLMul` | `Mul_9` | 8×9=72MHz | 写 `Mul_8`：64MHz，串口乱码 |
| `RCC_SYSCLKSource` | `PLLCLK` | 最终用 PLL 输出 | 留在 HSI：整机 8MHz，慢 9 倍 |
| `SystemInit` 里的 HSE | 必须起振 | 晶振坏了回落到 HSI | 8MHz 运行，所有时间差 9 倍 |

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `clock.h`、`clock.c` | `System\` | 手动配置 72MHz（理解用，也可用于改频率） |
| `usart.h`、`usart.c` | `Hardware\` | 打印实际主频（本课给全） |
| `main.c` | `User\` | 打印 `SystemCoreClock`，验证主频 |

工程自带的 `system_stm32f10x.c`（`Start\` 里）不要改，它是启动用的。

::: warn 本课新用到的库文件：`stm32f10x_usart.c`
s2b 建的工程里 `Library` 组只有 `gpio.c`、`rcc.c`、`misc.c`，而本课的 `usart.c` 调用了 `USART_Init` 等函数。把 `Library\stm32f10x_usart.c` 右键 `Library` 组 → `Add Existing Files` 挂进去，否则编译能过、链接报 `Undefined symbol USART_Init`。
:::

---

## 6. 完整代码

**文件：`System\clock.h`**

```c
#ifndef __CLOCK_H
#define __CLOCK_H

#include "stm32f10x.h"

/* 返回 0 = 成功切到 72MHz；1 = HSE 起振失败，仍在 HSI 8MHz */
uint8_t Clock_Config72M(void);

#endif
```

**文件：`System\clock.c`**

```c
#include "clock.h"

uint8_t Clock_Config72M(void)
{
    /* 1. 复位 RCC 到默认状态 */
    RCC_DeInit();

    /* 2. 开 HSE 并等它稳定（晶振起振需要几毫秒） */
    RCC_HSEConfig(RCC_HSE_ON);
    if (RCC_WaitForHSEStartUp() != SUCCESS)
    {
        SystemCoreClockUpdate();   /* 同步全局变量：此时仍是 8MHz */
        return 1;                  /* HSE 坏了，别硬切 PLL */
    }

    /* 3. 72MHz 必须先把 Flash 等待周期设成 2 */
    FLASH_SetLatency(FLASH_Latency_2);
    FLASH_PrefetchBufferCmd(FLASH_PrefetchBuffer_Enable);

    /* 4. 三条总线的分频：AHB 72M、APB2 72M、APB1 36M */
    RCC_HCLKConfig(RCC_SYSCLK_Div1);
    RCC_PCLK2Config(RCC_HCLK_Div1);
    RCC_PCLK1Config(RCC_HCLK_Div2);

    /* 5. PLL：HSE 8MHz × 9 = 72MHz */
    RCC_PLLConfig(RCC_PLLSource_HSE_Div1, RCC_PLLMul_9);
    RCC_PLLCmd(ENABLE);

    /* 6. 等 PLL 锁定 */
    while (RCC_GetFlagStatus(RCC_FLAG_PLLRDY) == RESET)
    {
    }

    /* 7. 把系统时钟切到 PLL */
    RCC_SYSCLKConfig(RCC_SYSCLKSource_PLLCLK);
    while (RCC_GetSYSCLKSource() != 0x08)   /* 0x08 = PLL 已成为系统时钟 */
    {
    }

    /* 8. 更新全局变量 SystemCoreClock = 72000000 */
    SystemCoreClockUpdate();
    return 0;
}
```

**文件：`Hardware\usart.h`**

```c
#ifndef __USART_H
#define __USART_H

#include "stm32f10x.h"
#include <stdio.h>

void USART1_Init(uint32_t baud);
void USART1_SendByte(uint8_t byte);

#endif
```

**文件：`Hardware\usart.c`**

```c
#include "usart.h"

void USART1_Init(uint32_t baud)
{
    GPIO_InitTypeDef  GPIO_InitStructure;
    USART_InitTypeDef USART_InitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_USART1 | RCC_APB2Periph_GPIOA, ENABLE);

    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_AF_PP;
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_9;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_10;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    USART_InitStructure.USART_BaudRate            = baud;
    USART_InitStructure.USART_WordLength          = USART_WordLength_8b;
    USART_InitStructure.USART_StopBits            = USART_StopBits_1;
    USART_InitStructure.USART_Parity              = USART_Parity_No;
    USART_InitStructure.USART_HardwareFlowControl = USART_HardwareFlowControl_None;
    USART_InitStructure.USART_Mode                = USART_Mode_Tx;
    USART_Init(USART1, &USART_InitStructure);

    USART_Cmd(USART1, ENABLE);
}

void USART1_SendByte(uint8_t byte)
{
    USART_SendData(USART1, byte);
    while (USART_GetFlagStatus(USART1, USART_FLAG_TXE) == RESET)
    {
    }
}

int fputc(int ch, FILE *f)
{
    (void)f;
    USART1_SendByte((uint8_t)ch);
    return ch;
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "clock.h"
#include "usart.h"

int main(void)
{
    uint8_t result;

    /* 工程启动时 SystemInit 已经配过 72MHz。
       这里再配一次是为了让你看清每一步，也顺便验证 HSE 是否正常。 */
    result = Clock_Config72M();

    USART1_Init(115200);   /* 注意：必须先有正确时钟，波特率才准 */

    if (result == 0)
    {
        printf("时钟配置成功，当前主频 %lu MHz\r\n", SystemCoreClock / 1000000);
    }
    else
    {
        printf("HSE 起振失败，当前主频 %lu MHz（应为 8）\r\n", SystemCoreClock / 1000000);
    }

    while (1)
    {
    }
}
```

::: note 为什么这样写（四个你可能想问的地方）
- **为什么先配时钟再初始化串口？** 波特率是用当前主频算出来的。先开串口、后改主频，波特率就错了，现象是"能打印但全是乱码"。
- **为什么配 PLL 之前先设 Flash 等待周期？** 72MHz 下 Flash 来不及一个周期读一次。先设好再提频，顺序反了会在切换瞬间取指失败。
- **为什么 HSE 失败就返回、不继续切 PLL？** PLL 的输入必须是稳定时钟。HSE 没起来还切 PLL，芯片会停在异常状态，连串口都打不出来。返回错误、留在 HSI，你还能打印提示。
- **为什么最后要 `SystemCoreClockUpdate()`？** `SystemCoreClock` 是库里的全局变量，`SysTick_Config()`、延时等函数读它（`USART_Init()` 例外，它自己从 `RCC->CFGR` 现场算 PCLK）。改了时钟不更新，库还以为你是 8MHz。
:::

---

## 代码逐行讲：每个函数改了哪个寄存器

先看总表：

| 函数 | 一句话职责 | 真正动到的硬件 | 写错最先出现的现象 |
| --- | --- | --- | --- |
| `Clock_Config72M()` | 8MHz → 72MHz | `RCC->CR`、`RCC->CFGR`、`FLASH->ACR`、`SystemCoreClock` | 慢 9 倍 / 卡死 / 跑飞 |
| `USART1_Init()` | 115200 打印 | `APB2ENR` bit2/14、`GPIOA->CRH`、`USART1->BRR/CR1` | 乱码或不打印 |
| `USART1_SendByte()` | 发一个字节 | 写 `USART1->DR`，轮询 `SR.TXE` | 丢字节、死等 |
| `fputc()` | 把 `printf` 接到串口 | 同上（重定向） | `printf` 无输出 |
| `main()` | 先配时钟再开串口 | 不改寄存器，只决定顺序 | 波特率错，全是乱码 |

### `Clock_Config72M()`：14 步全表

| 步骤 | 对应寄存器 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| 1. `RCC_DeInit()` | `CR`/`CFGR`/`CIR` 复位（不动 `APBxENR`/`AHBENR`） | 从确定状态开始 | 放在外设初始化之后：主频被改回 8MHz，已配好的波特率/定时周期全错 |
| 2. `RCC_HSEConfig(ON)` | `CR.HSEON = 1` | 用晶振而不是内部 RC | 不开：PLL 没输入，后面白配 |
| 3. 等 `HSERDY` | 读 `CR.HSERDY` | 起振要几毫秒 | 不等：PLL 用未稳定的时钟，可能锁定失败 |
| 4. `FLASH_SetLatency(2)` | `FLASH->ACR.LATENCY = 010` | 72MHz 下 Flash 来不及一周期读一次 | 保持 0：跑飞、HardFault |
| 5. `FLASH_PrefetchBufferCmd` | `ACR.PRFTBE = 1` | 预取缓冲提升取指效率 | 不开：能跑但偏慢 |
| 6. `RCC_HCLKConfig(Div1)` | `CFGR.HPRE = 0000` | AHB 上限就是 72MHz | 写 Div2：整机 36MHz |
| 7. `RCC_PCLK2Config(Div1)` | `CFGR.PPRE2 = 000` | APB2 可到 72MHz | 写 Div2：APB2 外设最高速度减半（库仍按实际 PCLK2 算 BRR，不会乱码） |
| 8. `RCC_PCLK1Config(Div2)` | `CFGR.PPRE1 = 100` | APB1 上限 36MHz | 写 Div1：超频，I2C/USART2/TIM2 异常 |
| 9. `RCC_PLLConfig(HSE_Div1, Mul_9)` | `CFGR.PLLSRC=1`、`PLLXTPRE=0`、`PLLMUL=0111` | 8×9 = 72MHz | 选 `HSE_Div2`：只有 36MHz |
| 10. `RCC_PLLCmd(ENABLE)` | `CR.PLLON = 1` | 启动 PLL | 不开：后面等 `PLLRDY` 永远等不到 |
| 11. 等 `PLLRDY` | 读 `CR.PLLRDY` | 锁定要几十 µs | 不等：切过去可能不稳 |
| 12. `RCC_SYSCLKConfig(PLLCLK)` | `CFGR.SW = 10` | 提出"用 PLL" | 不写：仍跑 HSI 8MHz，慢 9 倍 |
| 13. 等 `SWS == 0x08` | 读 `CFGR.SWS` | 确认硬件真切过去了 | 不等：接着算波特率会算错 |
| 14. `SystemCoreClockUpdate()` | 改 RAM 里的 `SystemCoreClock` | `SysTick_Config()`、延时等函数读它 | 不更新：这些函数仍按 8MHz 算 |

典型`RCC->CFGR`终值：`0x001D0402`（`SW=10`、`HPRE=0000`、`PPRE1=100`、`PPRE2=000`、`PLLSRC=1`、`PLLMUL=0111`）。

### `main()`

```c
result = Clock_Config72M();   /* 先时钟 */
USART1_Init(115200);          /* 再串口 */
```

- **做什么**：只决定顺序，不直接写寄存器。
- **为什么这个顺序**：`USART_Init()` 内部会调 `RCC_GetClocksFreq()`，从 `RCC->CFGR` 现场算出 PCLK2 再写 `USART1->BRR`。先配时钟、再开串口，算出来的 BRR 才对应 72MHz；反过来写，串口会按当时的旧时钟（8MHz）算 BRR，之后切到 72MHz 又不会自动重算，结果全是乱码。
- **写错会怎样**：反过来调用 → 能打印但全是乱码；而且改了时钟后串口也不会自动重算 `BRR`。

### `USART1_Init()`

| 做什么 | 对应寄存器 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| 开 USART1 + GPIOA 时钟 | `RCC->APB2ENR` bit14 / bit2 | 外设默认无时钟 | 不打印也不报错 |
| PA9 复用推挽 | `GPIOA->CRH` bit4～7 = `0xB` | TX 由片上外设驱动 | 配普通输出：波形不对，收不到数据 |
| PA10 上拉输入 | `GPIOA->CRH` bit8～11 = `0x8` | RX 空闲为高 | 悬空：收到乱码 |
| 波特率 115200 | `USART1->BRR`（由 PCLK2 算出） | 收发双方必须一致 | 主频错 → BRR 错 → 乱码 |
| 8N1 | `USART1->CR1`（`M`=0）、`CR2.STOP`=00 | 最常用格式 | 位数/停止位不符：全乱码 |
| `USART_Cmd(ENABLE)` | `CR1.UE = 1` | 不开，寄存器写了也不发 | 完全没输出 |

### `USART1_SendByte()` / `fputc()`

```c
USART_SendData(USART1, byte);                          /* 写 DR，启动发送 */
while (USART_GetFlagStatus(USART1, USART_FLAG_TXE) == RESET) {}   /* 等 SR.TXE */
```

- **做什么**：往 `USART1->DR` 写一个字节，然后等发送寄存器空。
- **为什么轮询 `TXE` 而不是 `TC`**：`TXE` 表示"数据已经从 DR 搬进移位寄存器，可以放下一个"，`TC` 表示"整帧发完"，前者效率高。
- **写错会怎样**：不等 `TXE` 连续写 → 后一个字节覆盖前一个，输出缺字符；`fputc` 没重定向到 `USART1` → `printf` 一个字都不出来（还要勾 MicroLIB）。

---

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 所有时间都慢 9 倍 | HSE 没起振，跑在 HSI 8MHz | 打印 `SystemCoreClock`，看是 8000000 还是 72000000 |
| 串口乱码但接线正确 | 主频与波特率假设不一致 | 同上；确认先配时钟后开串口 |
| APB1 外设全异常 | `RCC_PCLK1Config` 用了 Div1（72MHz 超限） | 改 `Div2` |
| 定时器周期差一倍 | 忘了 APB1 定时器 ×2 倍频 | 按 72MHz 重算 PSC |
| 卡在等 `PLLRDY` | PLL 输入没起振 / PLL 源或倍频配错 | 检查 HSE 是否就绪、`RCC_PLLConfig` 的源与倍频 |
| 程序跑飞、HardFault | Flash 等待周期为 0 却在 72MHz | 改 `FLASH_Latency_2` |
| 换 12MHz 晶振后波特率不对 | 仍按 8MHz 算 PLL 与波特率 | 改 `PLLMul` 与波特率参数 |
| 打印 72000000 但灯闪得不对 | 延时用空循环估算，未按 72MHz 标定 | 改用 s6b 的 SysTick 延时 |

---

## 8. 练习

::: exercise 练习 1：改成 48MHz
HSE 8MHz，要 48MHz，PLL 倍频选多少？APB1 怎么分？
:::
::: answer
- `RCC_PLLMul_6`（8 × 6 = 48MHz）
- AHB `/1` = 48MHz
- APB2 `/1` = 48MHz
- APB1 `/2` = 24MHz（未超 36MHz 上限）

Flash 等待周期改成 `FLASH_Latency_1`（48MHz 只需 1 个等待周期）。
:::

::: exercise 练习 2：为什么不能 APB1 不分频
把 `RCC_PCLK1Config` 改成 `RCC_HCLK_Div1` 会怎样？
:::
::: answer
APB1 会跑 72MHz，超过 **36MHz** 上限。后果：I2C、USART2、TIM2～4 行为异常，甚至整片死机。

STM32 不会给你报错——它只是"工作在不该工作的频率"。这是新手最容易忽略的坑之一。
:::

::: exercise 练习 3：怎么确认真的 72MHz
除了打印变量，还有什么更硬的验证？
:::
::: answer
三种：
1. 用示波器量 **MCO 引脚（PA8）**，把 SYSCLK 输出到引脚上直接看频率；
2. 让定时器输出 1kHz PWM，用示波器/逻辑分析仪量（s10b 已做过）；
3. 用串口发固定长度数据，按时间算实际波特率。

打印 `SystemCoreClock` 只证明"变量是 72000000"，不证明"硬件真的跑 72MHz"，所以第 1、2 种更可靠。
:::

::: selfcheck 自检
- [ ] 我知道 HSI 8MHz、HSE 8MHz、PLL ×9 = 72MHz
- [ ] 我知道 AHB/APB2 可到 72MHz，APB1 上限 36MHz
- [ ] 我知道 APB1 上的定时器会自动 ×2，仍是 72MHz
- [ ] 我知道 72MHz 需要 2 个 Flash 等待周期
- [ ] 我知道 HSE 起振失败会回落 HSI，现象是"慢 9 倍"
- [ ] 我知道配时钟必须在初始化串口之前
:::
