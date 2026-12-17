---
node: s15c
title: DMA 搬运（标准库版）：ADC 采 100 次，CPU 一次都不用管
type: practice
duration: 100
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：让 ADC 连续采样、由 DMA 自动把结果搬进数组；主循环随时取用平均值；说清"外设地址固定、内存地址递增、循环模式"三个关键设置；出现"数据不动""只搬一个""全 0"时知道查哪。
:::

先看四个现象：

- 数组一直是 0——DMA 没使能，或通道选错。
- 只有第一个数在变——DMA 没开循环模式，搬完一轮就停。
- 数据全是 4095 或全 0——ADC 没启动，或引脚接错。
- 程序还是卡——你还在用中断方式读 ADC，只是把 DMA 配上了。

---

## 1. DMA 解决什么问题

s15b 的写法是"读一次 → 等转换 → 再读一次"。要采 100 个点，CPU 就要等 100 次。

DMA（Direct Memory Access，直接存储器访问）是芯片里的一个"搬运工"：

```
ADC 每次转换完 → 产生请求 → DMA 自动把 DR 的值搬到内存数组
                              ↑ CPU 完全不参与
```

| | 轮询 | 中断 | DMA |
| --- | --- | --- | --- |
| CPU 参与每次转换 | 是 | 是 | **否** |
| 适合场景 | 偶尔读一次 | 中低速 | 连续、高速、多通道 |
| 100 点采样的 CPU 时间 | 100 × 5.67µs | 100 × 中断开销 | 接近 0 |

---

## 2. 三个必须配对的东西

DMA 搬运要回答三个问题，配错任何一个都不动：

| 问题 | 对应设置 | 本课的值 |
| --- | --- | --- |
| 从哪搬？ | `DMA_PeripheralBaseAddr` | `&ADC1->DR`（外设数据寄存器） |
| 搬到哪？ | `DMA_MemoryBaseAddr` | 数组首地址 |
| 搬多少、怎么搬？ | `DMA_BufferSize` + 地址递增 + 数据宽度 | 100 个半字，外设固定、内存递增 |

还有两个容易漏的：

- **方向**：`DMA_DIR_PeripheralSRC` 表示"外设是源"，即外设 → 内存。
- **循环**：`DMA_Mode_Circular` 搬满 100 个后自动回到开头，永远不停。

::: note 为什么数据宽度必须是 HalfWord
ADC 结果是 12 位，存在 16 位寄存器里。DMA 按 `HalfWord`（16 位）搬正好一个数；设成 `Byte` 只会搬低 8 位，看到的值永远小于 256。
:::

---

## 3. 接线：沿用 s15b 的电位器

- 电位器两端接 **3.3V / GND**，中间抽头接 **PA0**；
- 串口按 s12b 接 **PA9 / PA10 / GND**。

本课不新增接线。

---

## 4. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `RCC_AHBPeriph_DMA1` | `ENABLE` | DMA 挂在 AHB 总线上 | 不打开：DMA 完全不工作，数组全 0 |
| `DMA_PeripheralBaseAddr` | `(uint32_t)&ADC1->DR` | 数据从 ADC 数据寄存器来 | 写错地址：搬到的是别的东西 |
| `DMA_MemoryBaseAddr` | 数组地址 | 目标缓冲区 | 写常量地址：搬到非法内存，HardFault |
| `DMA_DIR` | `PeripheralSRC` | 外设 → 内存 | 反过来：把数组内容写进 ADC |
| `DMA_BufferSize` | `100` | 一次搬 100 个 | 写 0：DMA 不启动 |
| `DMA_PeripheralInc` | `Disable` | ADC 的 DR 地址固定 | 使能：第二次就搬到不存在的寄存器 |
| `DMA_MemoryInc` | `Enable` | 数组要一个个往后放 | 不使能：100 个数据全挤在 `buf[0]` |
| `DMA_PeripheralDataSize` | `HalfWord` | 16 位数据 | 设 `Byte`：只搬低 8 位 |
| `DMA_Mode` | `Circular` | 搬满自动回到开头 | 用 `Normal`：只搬一轮就停 |
| `ADC_ContinuousConvMode` | `ENABLE` | 要连续产生数据 | 关闭：只转换一次，DMA 只搬一个 |
| `ADC_DMACmd` | `ENABLE` | 让 ADC 发出 DMA 请求 | 不配：DMA 配好了但没人触发 |
| 启动顺序 | 先 DMA 后 ADC | ADC 一启动就可能来请求 | 反了：前几个数据丢失 |

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `adc_dma.h`、`adc_dma.c` | `Hardware\` | ADC1 + DMA1_CH1 配置、缓冲区定义 |
| `adc_dma_app.h`、`adc_dma_app.c` | `App\` | 求平均、换算毫伏 |
| `usart.c/.h`、`delay.c/.h` | `Hardware\` / `System\` | 打印（本课给全） |
| `main.c` | `User\` | 每 500ms 打印一次 |

---

## 6. 完整代码

**文件：`Hardware\adc_dma.h`**

```c
#ifndef __ADC_DMA_H
#define __ADC_DMA_H

#include "stm32f10x.h"

#define ADC_BUF_LEN   100

extern uint16_t g_adc_buf[ADC_BUF_LEN];   /* DMA 自动填满的缓冲区 */

void ADC_DMA_Init(void);

#endif
```

**文件：`Hardware\adc_dma.c`**

```c
#include "adc_dma.h"

uint16_t g_adc_buf[ADC_BUF_LEN];

void ADC_DMA_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;
    ADC_InitTypeDef  ADC_InitStructure;
    DMA_InitTypeDef  DMA_InitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA | RCC_APB2Periph_ADC1, ENABLE);
    RCC_AHBPeriphClockCmd(RCC_AHBPeriph_DMA1, ENABLE);      /* DMA 在 AHB */
    RCC_ADCCLKConfig(RCC_PCLK2_Div6);                       /* 12MHz */

    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_0;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    /* ---------- DMA1 通道 1：ADC1 专用 ---------- */
    DMA_DeInit(DMA1_Channel1);
    DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)&ADC1->DR;
    DMA_InitStructure.DMA_MemoryBaseAddr     = (uint32_t)g_adc_buf;
    DMA_InitStructure.DMA_DIR                = DMA_DIR_PeripheralSRC;         /* 外设→内存 */
    DMA_InitStructure.DMA_BufferSize         = ADC_BUF_LEN;
    DMA_InitStructure.DMA_PeripheralInc      = DMA_PeripheralInc_Disable;     /* DR 地址固定 */
    DMA_InitStructure.DMA_MemoryInc          = DMA_MemoryInc_Enable;          /* 数组递增 */
    DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_HalfWord;
    DMA_InitStructure.DMA_MemoryDataSize     = DMA_MemoryDataSize_HalfWord;
    DMA_InitStructure.DMA_Mode               = DMA_Mode_Circular;             /* 循环搬运 */
    DMA_InitStructure.DMA_Priority           = DMA_Priority_Medium;
    DMA_InitStructure.DMA_M2M                = DMA_M2M_Disable;
    DMA_Init(DMA1_Channel1, &DMA_InitStructure);
    DMA_Cmd(DMA1_Channel1, ENABLE);                          /* 先开 DMA */

    /* ---------- ADC1：连续转换 ---------- */
    ADC_InitStructure.ADC_Mode               = ADC_Mode_Independent;
    ADC_InitStructure.ADC_ScanConvMode       = DISABLE;
    ADC_InitStructure.ADC_ContinuousConvMode = ENABLE;       /* 转完立刻转下一个 */
    ADC_InitStructure.ADC_ExternalTrigConv   = ADC_ExternalTrigConv_None;
    ADC_InitStructure.ADC_DataAlign          = ADC_DataAlign_Right;
    ADC_InitStructure.ADC_NbrOfChannel       = 1;
    ADC_Init(ADC1, &ADC_InitStructure);

    ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_55Cycles5);

    ADC_DMACmd(ADC1, ENABLE);                                /* 允许 ADC 发 DMA 请求 */
    ADC_Cmd(ADC1, ENABLE);

    /* 校准（顺序必须是这样） */
    ADC_ResetCalibration(ADC1);
    while (ADC_GetResetCalibrationStatus(ADC1) == SET)
    {
    }
    ADC_StartCalibration(ADC1);
    while (ADC_GetCalibrationStatus(ADC1) == SET)
    {
    }

    ADC_SoftwareStartConvCmd(ADC1, ENABLE);                  /* 最后才启动转换 */
}
```

**文件：`App\adc_dma_app.h`**

```c
#ifndef __ADC_DMA_APP_H
#define __ADC_DMA_APP_H

#include "stm32f10x.h"

uint16_t ADC_DMA_GetAverageRaw(void);
uint16_t ADC_DMA_GetAverageMillivolt(void);

#endif
```

**文件：`App\adc_dma_app.c`**

```c
#include "adc_dma_app.h"
#include "adc_dma.h"

uint16_t ADC_DMA_GetAverageRaw(void)
{
    uint32_t sum = 0;
    uint16_t i;

    for (i = 0; i < ADC_BUF_LEN; i++)
    {
        sum += g_adc_buf[i];
    }
    return (uint16_t)(sum / ADC_BUF_LEN);
}

uint16_t ADC_DMA_GetAverageMillivolt(void)
{
    uint32_t raw = ADC_DMA_GetAverageRaw();
    return (uint16_t)(raw * 3300 / 4096);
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
void USART1_SendString(const char *str);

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

void USART1_SendString(const char *str)
{
    while (*str != '\0')
    {
        USART1_SendByte((uint8_t)*str);
        str++;
    }
}

int fputc(int ch, FILE *f)
{
    (void)f;
    USART1_SendByte((uint8_t)ch);
    return ch;
}
```

**文件：`System\delay.h`**

```c
#ifndef __DELAY_H
#define __DELAY_H

#include "stm32f10x.h"

void Delay_ms(uint32_t ms);

#endif
```

**文件：`System\delay.c`**

```c
#include "delay.h"

void Delay_ms(uint32_t ms)
{
    uint32_t i;
    while (ms-- > 0)
    {
        for (i = 0; i < 7200; i++)
        {
            __NOP();
        }
    }
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "adc_dma.h"
#include "adc_dma_app.h"
#include "usart.h"
#include "delay.h"

int main(void)
{
    USART1_Init(115200);
    ADC_DMA_Init();

    printf("DMA 连续采样：100 点平均\r\n");

    while (1)
    {
        printf("avg = %4dmV\r\n", ADC_DMA_GetAverageMillivolt());
        Delay_ms(500);
    }
}
```

::: note 为什么这样写（四个你可能想问的地方）
- **为什么先 `DMA_Cmd` 再启动 ADC？** ADC 一旦开始转换就会立刻发 DMA 请求。DMA 没开，前几个数据就丢了；顺序反过来最安全。
- **为什么用循环模式而不是搬完中断？** 本课只想"随时拿到最近 100 个点的平均"，循环模式最简单，永远有一份新鲜数据。要"精确 100 点做一次处理"，才用 `Normal` + 传输完成中断。
- **为什么求平均放在主循环？** 100 次加法对 CPU 是微秒级，主循环做就行。真要做到"完全不让 CPU 搬数"，连求和都交给 DMA 是不现实的——DMA 只会搬，不会算。
- **为什么不担心读到"半新半旧"的数据？** 会有一点：平均里可能混了几个旧点。要求严格时用双缓冲（搬完一半/全部时切换），本课先不引入。
:::

---

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 数组全是 0 | `RCC_AHBPeriph_DMA1` 没开；`DMA_Cmd` 没调用 | 看 `DMA1_Channel1->CNDTR` 是否在减小 |
| 只有 `buf[0]` 有值 | `DMA_MemoryInc_Disable` | 改成 `Enable` |
| 只搬了一轮就停 | `DMA_Mode_Normal` | 改 `Circular` |
| 值都小于 256 | 数据宽度设成 `Byte` | 改 `HalfWord` |
| 全 4095 或全 0 | 抽头接 3.3V/GND，或 PA0 没配 `AIN` | 用万用表量 PA0 |
| 进 HardFault | `DMA_MemoryBaseAddr` 写成了常数地址 | 用数组名取地址 |
| 第一个数总是 0 | 先启动 ADC 后开 DMA | 调换顺序 |
| 平均值抖动大 | 采样时间太短 | 改 `55Cycles5` |

---

## 8. 练习

::: exercise 练习 1：看搬运进度
怎么知道 DMA 搬了多少个了？
:::
::: answer
读 `DMA1_Channel1->CNDTR`：它是"还剩多少个没搬"。

已搬个数 = `ADC_BUF_LEN - CNDTR`。循环模式下它会从 100 减到 0，再回到 100。
:::

::: exercise 练习 2：改成搬 200 个
要改几处？
:::
::: answer
三处必须一致：
1. `ADC_BUF_LEN` 改成 200；
2. 数组大小自动跟着变（因为用的是宏）；
3. `DMA_BufferSize = ADC_BUF_LEN` 已经是宏，不用改。

如果只改数组不改 `BufferSize`，多出来的部分永远是 0。
:::

::: exercise 练习 3：两路 ADC
想同时采 PA0 和 PA1，DMA 怎么配？
:::
::: answer
1. `ADC_ScanConvMode = ENABLE`，`ADC_NbrOfChannel = 2`；
2. 用 `ADC_RegularChannelConfig` 配两个规则通道（rank 1 和 2）；
3. 缓冲区长度 = 2 × 采样轮数，DMA 仍然是"外设固定、内存递增"。

顺序固定：先 PA0 后 PA1，交错存放。
:::

::: selfcheck 自检
- [ ] 我知道 DMA 只搬不算，求和/换算仍要 CPU
- [ ] 我知道 ADC1 对应 DMA1 通道 1
- [ ] 我知道外设地址固定、内存地址递增
- [ ] 我知道 12 位 ADC 要用 `HalfWord`
- [ ] 我知道循环模式和普通模式的区别
- [ ] 我知道必须先开 DMA 再启动 ADC
:::
