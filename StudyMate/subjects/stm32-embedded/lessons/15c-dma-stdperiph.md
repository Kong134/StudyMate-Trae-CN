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

::: note 这一课不需要配合视频
原理（DMA1 通道映射、CCR/CNDTR/CPAR/CMAR 每个位、启动顺序）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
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

### 2.1 DMA1 的通道是硬件写死的，不能随便挑

DMA1 有 7 个通道，每个通道**固定**接哪些外设请求，是芯片内部连好的，改不了。选错通道 = 请求永远不来 = 数组永远是 0。

| 通道 | 主要请求源（F103 中等容量） |
| --- | --- |
| **DMA1_Channel1** | **ADC1**、TIM2_CH3、TIM4_CH1 |
| **DMA1_Channel2** | **SPI1_RX**、USART3_TX、TIM1_CH1、TIM2_UP、TIM3_CH3 |
| DMA1_Channel3 | SPI1_TX、USART3_RX、TIM1_CH2、TIM3_CH4、TIM3_UP |
| **DMA1_Channel4** | **USART1_TX**、SPI2_RX、I2C2_TX、TIM1_CH4、TIM1_TRIG、TIM1_COM、TIM4_CH2 |
| DMA1_Channel5 | USART1_RX、SPI2_TX、I2C2_RX、TIM1_UP、TIM2_CH1、TIM4_CH3 |
| DMA1_Channel6 | USART2_RX、I2C1_TX、TIM1_CH3、TIM3_CH1 |
| DMA1_Channel7 | USART2_TX、I2C1_RX、TIM2_CH2、TIM2_CH4、TIM4_UP |

所以本课 **ADC1 必须用通道 1**；以后做串口 DMA 发送就是 **USART1_TX → 通道 4**，SPI1 接收是 **通道 2**。这张表建议直接记住三行（1/2/4），够用到毕业。

DMA1 挂在 **AHB** 总线上，所以开时钟用的是 `RCC_AHBPeriphClockCmd`，不是 APB2。

### 2.2 五个寄存器：搬什么、搬多少、搬完没

每个通道有自己独立的一组寄存器，`DMA1_Channel1` 展开就是基址 `0x4002_0008` 起的一块：

| 寄存器 | 全名 | 管什么 |
| --- | --- | --- |
| `CCR` | 配置寄存器 | 使能、方向、循环、地址递增、数据宽度、优先级、中断使能 |
| `CNDTR` | 传输数量 | 还要搬多少个；每搬一个自动减 1 |
| `CPAR` | 外设地址 | 从哪儿搬（或搬到哪儿，看方向） |
| `CMAR` | 内存地址 | 搬到哪儿（或从哪儿搬） |
| `ISR` / `IFCR` | 中断状态 / 清除 | 全局、传输完成、半传输、传输出错四类标志；**IFCR 写 1 清除** |

`CCR` 的关键位（本课的值都在里面）：

| 位 | 名字 | 本课 | 含义 | 写错会怎样 |
| --- | --- | --- | --- | --- |
| bit0 | `EN` | 1 | 通道使能 | 0：完全不动，`CNDTR` 不减 |
| bit1 | `TCIE` | 0 | 传输完成中断 | 1 但没写 ISR：会一直进中断 |
| bit4 | `DIR` | 0 | 0 = 外设→内存；1 = 内存→外设 | 写反：把数组内容灌进 ADC |
| bit5 | `CIRC` | 1 | 循环模式 | 0：搬满 100 个就停 |
| bit6 | `PINC` | 0 | 外设地址递增 | 1：第二次就搬到不存在的寄存器 |
| bit7 | `MINC` | 1 | 内存地址递增 | 0：100 个数全挤在 `buf[0]` |
| bit8~9 | `PSIZE` | `01` | 外设数据宽度：00=8 位、01=16 位、10=32 位 | 与 ADC 宽度不符：值被截断或越界 |
| bit10~11 | `MSIZE` | `01` | 内存数据宽度，同上 | 同上 |
| bit12~13 | `PL` | `01` | 优先级：低/中/高/最高 | 多通道抢总线时低优先级会被饿死 |
| bit14 | `MEM2M` | 0 | 内存到内存 | 本课不能开，开了就不看外设请求了 |

`CNDTR` 有两个"身份"：**写它 = 设定总搬运量；读它 = 还剩多少没搬**。所以"已经搬了几个"就是 `ADC_BUF_LEN - CNDTR`。

### 2.3 为什么外设地址固定、内存地址必须递增

```
CPAR = 0x4001244C  ← ADC1->DR，每次都是这同一个地址
CMAR = &buf[0]     → &buf[1] → &buf[2] → … 每搬一个自动 +2（HalfWord）
```

- `ADC1->DR` **只有一个**。ADC 每次转换完就把结果写进这个寄存器，DMA 来读的时候地址当然不变。所以 `PINC = Disable`。
- 数组要的是 `buf[0]`、`buf[1]`……一百个不同位置，所以 `MINC = Enable`。

如果 `PINC` 误开了：第二次读的地址变成 `0x4001244E`，那是 `DR` 的高 16 位（保留位，读回 0），不是别的寄存器；之后每次再加 2 读到的是保留区，`buf` 里会变成一堆 0。

### 2.4 为什么宽度必须是 HalfWord（以及开成 Word 会怎么炸）

| 设置 | 每次搬几个字节 | 100 个点的后果 |
| --- | --- | --- |
| `Byte` | 1 | 只拿到 `DR` 的低 8 位，值永远 < 256 |
| **`HalfWord`** | 2 | 正好一个 12 位采样值，`uint16_t` 数组刚好装下 |
| `Word` | 4 | 100 次 = 400 字节，而 `uint16_t buf[100]` 只有 200 字节 → **写穿数组，踩坏后面的变量** |

`Word` 这一档特别阴：程序可能还能跑，但莫名其妙改变量、HardFault，查半天查不到。看到"数组只有 100 个元素但写到了 400 字节"，就该想到这里。

### 2.5 循环模式与那几个标志位

`CNDTR` 从 100 开始，每搬一个减 1：

| 时刻 | `CNDTR` | 标志 |
| --- | --- | --- |
| 搬了 50 个 | 50 | `HTIF`（半传输）置 1 |
| 搬了 100 个 | 0 | `TCIF`（传输完成）置 1 |
| 循环模式（本课） | 自动重装回 100 | 继续搬，永远不停 |
| 普通模式 | 停在 0，`EN` 被硬件清 0 | 要重新写 `CNDTR` 再 `EN` 才能再搬 |

- 本课 `TCIE = 0`，所以这些标志只是躺在 `ISR` 里，没人管也不影响搬运。
- 想"精确采满 100 点做一次处理"，就用 `Normal` + 打开 `TCIE`，在中断里处理。
- `HTIF` 是双缓冲的钥匙：搬完前半时切换读指针，避免读到"半新半旧"的数组。

### 2.6 启动顺序为什么必须是"先 DMA 后 ADC"

ADC 一旦开始连续转换，每转完一个就立刻发一次 DMA 请求。而 DMA 通道 `EN = 0` 时，**请求会被直接丢弃，不会排队等**。

| 顺序 | 结果 |
| --- | --- |
| 先 `DMA_Cmd(ENABLE)` 再启动 ADC | 第一个数据就有人接，一个不丢 |
| 先启动 ADC 再 `DMA_Cmd` | 最早的几个转换结果丢了（请求被丢弃），从使能 DMA 之后的第一个转换开始依次写 `buf[0]`、`buf[1]`……；数据整体晚几个采样，不会留 0 |

所以代码里的固定次序是：

```
配 DMA → DMA_Cmd(ENABLE) → 配 ADC → ADC_DMACmd(ENABLE) → ADC_Cmd(ENABLE)
      → 校准（RSTCAL → 等 → CAL → 等）→ ADC_SoftwareStartConvCmd
```

校准必须放在 `ADC_Cmd(ENABLE)` 之后，因为校准需要 ADC 已经上电。

### 2.7 逐行讲 ADC_DMA_Init

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA | RCC_APB2Periph_ADC1, ENABLE);
RCC_AHBPeriphClockCmd(RCC_AHBPeriph_DMA1, ENABLE);      /* → RCC->AHBENR bit0 */
RCC_ADCCLKConfig(RCC_PCLK2_Div6);                       /* → RCC->CFGR 的 ADCPRE = 10 */
```
三条时钟缺一不可：GPIOA 和 ADC1 在 APB2，DMA1 在 AHB。ADC 时钟 = 72MHz / 6 = **12MHz**（上限 14MHz）。

```c
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;   /* GPIOA->CRL bit0~3 = CNF=00,MODE=00 */
```

```c
DMA_DeInit(DMA1_Channel1);                      /* 把该通道 CCR/CNDTR 复位成默认值 */
DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)&ADC1->DR;   /* → CPAR */
DMA_InitStructure.DMA_MemoryBaseAddr     = (uint32_t)g_adc_buf;   /* → CMAR */
DMA_InitStructure.DMA_DIR                = DMA_DIR_PeripheralSRC; /* → CCR.DIR = 0 */
DMA_InitStructure.DMA_BufferSize         = ADC_BUF_LEN;           /* → CNDTR = 100 */
DMA_InitStructure.DMA_PeripheralInc      = DMA_PeripheralInc_Disable; /* → CCR.PINC = 0 */
DMA_InitStructure.DMA_MemoryInc          = DMA_MemoryInc_Enable;      /* → CCR.MINC = 1 */
DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_HalfWord; /* → CCR.PSIZE = 01 */
DMA_InitStructure.DMA_MemoryDataSize     = DMA_MemoryDataSize_HalfWord;     /* → CCR.MSIZE = 01 */
DMA_InitStructure.DMA_Mode               = DMA_Mode_Circular;     /* → CCR.CIRC = 1 */
DMA_InitStructure.DMA_Priority           = DMA_Priority_Medium;   /* → CCR.PL = 01 */
DMA_InitStructure.DMA_M2M                = DMA_M2M_Disable;       /* → CCR.MEM2M = 0 */
DMA_Init(DMA1_Channel1, &DMA_InitStructure);
DMA_Cmd(DMA1_Channel1, ENABLE);                                 /* → CCR.EN = 1 */
```
结构体本身不碰硬件，`DMA_Init` 才把上面这些位一次性写进 `CCR`，并把 `CNDTR` 装成 100。

```c
ADC_InitStructure.ADC_ContinuousConvMode = ENABLE;    /* → ADC1->CR2.CONT = 1 */
ADC_InitStructure.ADC_ExternalTrigConv   = ADC_ExternalTrigConv_None;  /* → CR2.EXTSEL = SWSTART */
ADC_InitStructure.ADC_DataAlign          = ADC_DataAlign_Right;        /* → CR2.ALIGN = 0 */
ADC_Init(ADC1, &ADC_InitStructure);
ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_55Cycles5);
/* → SQR1/SQR2/SQR3 排规则组顺序，SMPR2 设采样时间 */
```
采样 55.5 个周期 + 转换 12.5 个周期 = 68 个 ADC 时钟 ≈ **5.67µs** 一个点。

```c
ADC_DMACmd(ADC1, ENABLE);   /* → ADC1->CR2.DMA = 1：允许 ADC 发 DMA 请求 */
ADC_Cmd(ADC1, ENABLE);      /* → ADC1->CR2.ADON = 1：ADC 上电 */
```

```c
ADC_ResetCalibration(ADC1);                       /* → CR2.RSTCAL = 1 */
while (ADC_GetResetCalibrationStatus(ADC1) == SET) {}   /* 等 RSTCAL 由硬件清 0 */
ADC_StartCalibration(ADC1);                       /* → CR2.CAL = 1 */
while (ADC_GetCalibrationStatus(ADC1) == SET) {}        /* 等 CAL 由硬件清 0 */
```

```c
ADC_SoftwareStartConvCmd(ADC1, ENABLE);   /* → CR2.SWSTART = 1，开始连续转换 */
```
从这一句起，ADC 每 5.67µs 产生一个数，DMA 自动搬走，CPU 完全不用管。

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

::: warn 本课新用到的库文件：`stm32f10x_adc.c`、`stm32f10x_dma.c`、`stm32f10x_usart.c`
本课的 `ADC_Init` 在 `stm32f10x_adc.c`、`DMA_Init`/`DMA_Cmd` 在 `stm32f10x_dma.c`、`USART_Init` 在 `stm32f10x_usart.c` 里。右键 `Library` 组 → `Add Existing Files` 把缺的挂进去（15b 已挂过 adc/usart 的只需补 `dma.c`），否则编译能过、链接报 `Undefined symbol DMA_Init`。
:::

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
- **为什么先 `DMA_Cmd` 再启动 ADC？** ADC 一旦开始转换就会立刻发 DMA 请求。DMA 没开，前几个数据就丢了；所以必须先开 DMA 再启动 ADC，顺序反过来就会丢前几个采样。
- **为什么用循环模式而不是搬完中断？** 本课只想"随时拿到最近 100 个点的平均"，循环模式最简单，永远有一份新鲜数据。要"精确 100 点做一次处理"，才用 `Normal` + 传输完成中断。
- **为什么求平均放在主循环？** 100 次加法对 CPU 是微秒级，主循环做就行。真要做到"完全不让 CPU 搬数"，连求和都交给 DMA 是不现实的——DMA 只会搬，不会算。
- **为什么不担心读到"半新半旧"的数据？** 会有一点：平均里可能混了几个旧点。要求严格时用双缓冲（搬完一半/全部时切换），本课先不引入。
:::

---

## 代码逐行讲：每个函数改了哪个寄存器

先看总表：

| 函数 | 一句话职责 | 真正动到的硬件 | 写错最先出现的现象 |
| --- | --- | --- | --- |
| `USART1_Init()` | 115200 打印 | `APB2ENR` bit2/14、`GPIOA->CRH`、`USART1->BRR/CR1` | 乱码或不打印 |
| `ADC_DMA_Init()` | 配 DMA1_CH1 + ADC1 连续转换 | `AHBENR` bit0、`DMA1_Channel1` 的 `CCR/CNDTR/CPAR/CMAR`、`ADC1->CR1/CR2/SMPR2/SQR` | 数组全 0 或只动一个数 |
| `ADC_DMA_GetAverageRaw()` | 100 点求和再除 | 只读 RAM（DMA 已在后台改它） | 平均值明显偏大/偏小 |
| `ADC_DMA_GetAverageMillivolt()` | 原始值 → 毫伏 | 不碰硬件 | 满量程不是 3300mV |

### `ADC_DMA_Init()`：DMA 部分

| 做什么 | 对应寄存器 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| 开 DMA1 时钟 | `RCC->AHBENR` bit0 | DMA 挂在 AHB，不是 APB | 用 `APB2PeriphClockCmd` 开：DMA 完全不工作 |
| `DMA_DeInit` | 复位该通道 `CCR`/`CNDTR` | 清掉上次实验的残留配置 | 不复位：`EN` 可能还是 1，新配置半生效 |
| 源地址 | `CPAR = &ADC1->DR` | ADC 结果都写在这一个寄存器 | 写成数组地址：方向反了，搬的是垃圾 |
| 目标地址 | `CMAR = g_adc_buf` | 用数组名就是首地址 | 写常数地址：写进非法内存 → HardFault |
| `DIR = PeripheralSRC` | `CCR.DIR = 0` | 外设 → 内存 | 写反：把内存内容灌进 ADC 的 DR |
| `BufferSize = 100` | `CNDTR = 100` | 搬 100 个后触发完成 | 写 0：通道使能了也不搬 |
| `PINC = Disable` | `CCR.PINC = 0` | `DR` 地址固定 | 使能：第二次就搬到别的寄存器 |
| `MINC = Enable` | `CCR.MINC = 1` | 数组要一个个往后放 | 不使能：100 个数全挤在 `buf[0]` |
| `PSIZE/MSIZE = HalfWord` | `CCR.PSIZE = 01`、`MSIZE = 01` | 12 位 ADC 值占 16 位 | 设 `Byte`：值 < 256；设 `Word`：写穿数组 |
| `CIRC = Circular` | `CCR.CIRC = 1` | 搬满自动回开头 | 用 `Normal`：100 个之后就不动了 |
| `DMA_Cmd(ENABLE)` | `CCR.EN = 1` | 通道开始监听请求 | 忘了这句：`CNDTR` 一直等于 100 |

### `ADC_DMA_Init()`：ADC 部分

| 做什么 | 对应寄存器 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| ADC 时钟 /6 | `RCC->CFGR` 的 `ADCPRE` | 72/6 = 12MHz ≤ 14MHz 上限 | 用复位值 `/2`（36MHz，超 14MHz 上限）：转换结果不可信 |
| PA0 模拟输入 | `GPIOA->CRL` bit0~3 = `0x0` | 模拟模式断开数字输入 | 配成浮空/上拉：读数带偏 |
| 连续转换 | `ADC1->CR2.CONT = 1` | 转完立刻转下一个，才能持续产生 DMA 请求 | 关闭：只转一次，`buf` 只有一个数 |
| 单通道、非扫描 | `CR1.SCAN = 0`、`SQR1.L = 0` | 只采 PA0 | 开着扫描但只配 1 个通道：行为不确定 |
| 规则通道 rank1 | `SQR3`、`SMPR2` | 定"采哪个脚、采样多久" | 采样时间太短：读数抖动大 |
| `ADC_DMACmd` | `CR2.DMA = 1` | 不加这句，ADC 转换完**不发** DMA 请求 | DMA 配得再对也没人触发 |
| `ADC_Cmd` | `CR2.ADON = 1` | ADC 上电 | 不上电：校准和转换都不做 |
| 校准两步 | `CR2.RSTCAL` → `CR2.CAL` | 去掉内部电容误差 | 跳过：读数有几十 LSB 的固定偏差 |
| 软件启动 | `CR2.SWSTART = 1` | 触发第一次转换，之后靠 CONT 自续 | 忘了：`CNDTR` 永远 100，数组全 0 |

### `ADC_DMA_GetAverageRaw()` / `ADC_DMA_GetAverageMillivolt()`

```c
sum += g_adc_buf[i];                 /* 读的是 DMA 后台正在写的数组 */
return (uint16_t)(sum / ADC_BUF_LEN);
return (uint16_t)(raw * 3300 / 4096);   /* 12 位满量程 = 4096 */
```

- **做什么**：纯软件运算，一个寄存器都不碰。
- **为什么 `sum` 用 `uint32_t`**：100 个最大 4095 累加是 409500，超过 `uint16_t` 的 65535，用 16 位会溢出。
- **为什么除 4096 而不是 4095**：参考电压对应的码值范围是 0~4095 共 4096 档，按 4096 除才让 4095 对应接近 3300mV。
- **写错会怎样**：`sum` 用 `uint16_t` → 累加超过 65535 后按模 65536 回绕，平均值乱跳。至于 `raw * 3300` 这一步：`uint16_t` 会先整型提升成 `int`（32 位），4095 × 3300 只到 1351 万，其实不会溢出、也不会变成负数——这里把 `raw` 声明成 `uint32_t` 是为了让中间结果明确是 32 位，不依赖隐含的提升规则。

### `USART1_Init()` / `Delay_ms()`

- `USART1_Init` 动 `APB2ENR` bit2/14、`GPIOA->CRH`（PA9 复用推挽、PA10 上拉输入）、`USART1->BRR`（由 PCLK2 和波特率算出）和 `CR1`（`UE`、`TE`）。波特率依赖当前主频，时钟不对就全是乱码。
- `Delay_ms` 是空循环 + `__NOP()`，不碰寄存器，只用来定 500ms 打印间隔。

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
| 最早的几个采样缺失、数据整体晚几个采样 | 先启动 ADC 后开 DMA | 调换顺序 |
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
