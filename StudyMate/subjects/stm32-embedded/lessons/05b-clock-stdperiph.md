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

先看四个现象：

- 延时、闪烁、串口波特率全部慢约 9 倍——芯片实际跑在 **HSI 8MHz**，不是 72MHz。
- 串口全是乱码，但接线和波特率都对——主频和代码里假设的不一致。
- 定时器周期总是差 8 倍——APB1 定时器有 ×2 倍频，忘了算。
- 程序卡在 `while (RCC_GetFlagStatus(RCC_FLAG_PLLRDY) == RESET)`——PLL 没锁存，通常是 HSE 没起振。

---

## 1. 三个时钟源，各管什么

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
| APB1 | **36MHz** | /2 = 36MHz | 超过 36MHz 直接锁死 |

::: note 为什么 APB1 上的定时器还是 72MHz
APB1 被 2 分频后，如果分频系数不为 1，定时器时钟会自动 **×2**，所以 TIM2/3/4 仍然是 72MHz。

这一条是算 PSC 的关键：`72MHz / 7200 = 10kHz` 里的 72MHz 就是这么来的。忘了 ×2，算出来的周期会差一倍。
:::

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
| `RCC_PCLK2Config` | `Div1` | APB2 可到 72MHz | 设 Div2：GPIO 翻转变慢、串口波特率算错 |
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
- **为什么最后要 `SystemCoreClockUpdate()`？** `SystemCoreClock` 是库里的全局变量，串口、延时都读它。改了时钟不更新，库还以为你是 8MHz。
:::

---

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 所有时间都慢 9 倍 | HSE 没起振，跑在 HSI 8MHz | 打印 `SystemCoreClock`，看是 8000000 还是 72000000 |
| 串口乱码但接线正确 | 主频与波特率假设不一致 | 同上；确认先配时钟后开串口 |
| APB1 外设全异常 | `RCC_PCLK1Config` 用了 Div1（72MHz 超限） | 改 `Div2` |
| 定时器周期差一倍 | 忘了 APB1 定时器 ×2 倍频 | 按 72MHz 重算 PSC |
| 卡在等 `PLLRDY` | PLL 输入不对 / Flash 等待周期没设 | 检查是否先 `FLASH_SetLatency(2)` |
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
APB1 会跑 72MHz，超过 **36MHz** 上限。后果：I2C、USART2、TIM2~4 行为异常，甚至整片死机。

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
