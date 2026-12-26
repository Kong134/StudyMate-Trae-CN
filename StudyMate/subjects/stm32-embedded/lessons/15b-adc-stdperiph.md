---
node: s15b
title: ADC 采样（标准库版）：把电压变成数字
type: practice
duration: 100
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：用 12 位 ADC 读出电位器的电压；算出"1 个数字 = 0.806mV"；用多次平均把跳动压下去；看到读数不动、跳得厉害、永远 4095、永远 0 时，知道各查哪里。
:::

::: note 这一课不需要配合视频
原理（寄存器与时序）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 读数一直是 0，转电位器没反应——引脚配错了，或者没接地。
- 读数一直是 4095——接了 3.3V，或者引脚被上拉。
- 读数跳动几十上百——没平均，或者采样时间太短。
- 读数比万用表低一截——引脚配成了浮空输入而不是模拟输入。

---

## 1. ADC 在做什么

ADC 把**电压**变成**数字**。F103 的 ADC 是 12 位：

$$\text{数字} = \frac{V_{in}}{3.3V}\times4096$$

反过来，每一个数字代表：

$$\frac{3.3V}{4096} = 0.806\,\text{mV}$$

| 输入电压 | 数字值 |
| --- | --- |
| 0V | 0 |
| 0.825V | 1024 |
| 1.65V | 2048 |
| 3.3V | 4095（4096 会饱和到 4095） |

::: note 为什么是 4096 不是 4095
12 位能表示 0~4095 **共 4096 个**电平。换算时除的是"格数" 4096，不是最大值 4095。除错差 0.02%，教学上要分清，工程上影响很小。
:::

### 1.1 ADC1 挂在哪：APB2 + 独立预分频

ADC1 挂在 **APB2** 上，但它的时钟**不是**直接拿 APB2 的 72MHz，而是先经过 `RCC->CFGR` 里的专用预分频器 `ADCPRE[1:0]`（bit15:14）：

| `ADCPRE[1:0]` | 标准库宏 | 分频 | ADCCLK | 能不能用 |
| --- | --- | --- | --- | --- |
| `00` | `RCC_PCLK2_Div2` | /2 | 36MHz | ✗ 超过 14MHz |
| `01` | `RCC_PCLK2_Div4` | /4 | 18MHz | ✗ 超过 14MHz |
| `10` | `RCC_PCLK2_Div6` | **/6** | **12MHz** | ✓ **本课** |
| `11` | `RCC_PCLK2_Div8` | /8 | 9MHz | ✓ 更慢更稳 |

手册规定 **ADCCLK ≤ 14MHz**。所以 72MHz 的板子上只有 `/6`（12MHz）和 `/8`（9MHz）两个可用档，本课取 `/6`：转换更快，又不越界。

注意两点：

- `RCC_ADCCLKConfig(RCC_PCLK2_Div6)` 改的是 **`RCC->CFGR`**，不是 ADC 的寄存器。时钟树这一步没做对，后面寄存器配得再准，转换结果也是错的；
- ADC1 挂在 APB2 上，所以使能位是 `RCC_APB2Periph_ADC1`（`RCC_APB2ENR` **bit9**），别写成 APB1。开时钟是**必须的**：不开，`CR1`/`CR2` 写进去不生效、读回来全是 0。

### 1.2 五个寄存器管着一次转换

| 寄存器 | 管什么 | 本课用到的位 |
| --- | --- | --- |
| `ADC1->CR1` | 扫描 + 中断 + 双 ADC | `SCAN`(bit8) 多通道扫描、`EOCIE`(bit5) 转换完成中断、`DUALMOD[3:0]`(bit19:16) 双 ADC 模式 |
| `ADC1->CR2` | 开关 + 怎么开始、转几次、怎么对齐 | `ADON`(bit0) 给模拟电路上电、`CONT`(bit1) 连续转换、`CAL`(bit2)、`RSTCAL`(bit3)、`ALIGN`(bit11) 左右对齐、`EXTSEL[2:0]`(bit19:17) 触发源、`EXTTRIG`(bit20)、`SWSTART`(bit22) 软件启动 |
| `ADC1->SMPR2` | 通道 0~9 的采样时间 | 每个通道 3 位，**通道 0 在 bit2:0** |
| `ADC1->SQR1`/`SQR2`/`SQR3` | 规则组的转换序列：第 1~16 个转换各用哪个通道 | `SQR3` 的 bit4:0 是**序列第 1 个**；`SQR1` 的 bit23:20 是**序列长度 − 1** |
| `ADC1->DR` | 转换结果 | 右对齐时 bit11:0 就是 0~4095 |

一句口诀把它们串起来：**`CR2` 决定"怎么开始、转几次"，`SMPR2` 决定"每次等多久"，`SQR` 决定"转哪个通道、排第几"，结果落在 `DR`。**

本课是"单通道、单次、软件触发、右对齐"，所以：

- `SCAN = 0`（只转序列里的一个通道）；
- `CONT = 0`（启动一次转一次）；
- `EXTSEL = 111`（触发源 = 软件，配合 `SWSTART`）；
- `ALIGN = 0`（右对齐，读出来直接是 0~4095）。

### 1.3 12 位量化：4096 格、0.806mV，以及为什么除 4096

12 位就是 12 个二进制位，能表示 2^12 = **4096** 个码值（0~4095）。ADC 把这 4096 个码值**平均分配**给 0~3.3V 这段区间，于是：

- 一格（1 LSB）= 3.3V ÷ 4096 = 0.0008057V ≈ **0.806mV**；
- 读数 1 ≈ 0.8mV，读数 2048 ≈ 1.65V，读数 4095 ≈ 3.299V。

把 0~3.3V 想成一把尺子分成 4096 **格**：4095 是"最后一格的刻度线"，4096 是"格数"。格子的宽度是 3.3/4096，不是 3.3/4095——**所以换算除 4096**。

另一个必须分清的概念：**读数永远到不了 4096**。码值只有 0~4095；输入电压等于或超过参考电压 3.3V 时，输出**饱和**在 4095。这也是"读数永远 4095"通常代表"引脚被接到 3.3V 或被上拉了"的原因。

---

## 2. 采样时间：为什么要"等一会"

ADC 内部有一个采样电容，要充电到被测电压才能测准。**采样时间越短，电容充不满，读数偏低**。

转换总时间 = （采样周期 + 12.5 个周期）/ ADCCLK

| 采样时间设置 | 采样周期 | 总周期 | 12MHz 下耗时 |
| --- | --- | --- | --- |
| `1Cycles5` | 1.5 | 14 | 1.17µs |
| `55Cycles5`（本课） | 55.5 | 68 | 5.67µs |
| `239Cycles5` | 239.5 | 252 | 21µs |

**ADCCLK 上限 14MHz**：72MHz 必须分频，本课用 `/6 = 12MHz`。

电位器这种高阻信号源，用 `55Cycles5` 最稳；采样时间太短会明显偏低。

### 2.1 采样电容在充电：为什么信号源阻抗决定采样时间

ADC 的输入不是一个理想电压表，内部等效于**一只采样开关 + 一只采样电容**（F103 约 8pF）：

```
信号源 ──[ Rs 信号源内阻 ]──┬──[ 采样开关 ]──┬── 采样电容 Cs（芯片内）
                            │                │
                       （芯片外，引脚处）   （约 8pF）
```

采样阶段开关合上，电容通过 Rs 充电。要充到"与真实值差不到 0.5 LSB"，需要约 **9 个时间常数**（τ = Rs × Cs，误差按 e^(−t/τ) 衰减，2^−13 ≈ 0.5 LSB）：

| 信号源阻抗 Rs | τ = Rs × 8pF | 需要约 9τ | `1Cycles5`（12MHz 下 0.125µs）够吗 |
| --- | --- | --- | --- |
| 100Ω（运放输出） | 0.8ns | 7ns | 够 |
| 10kΩ（电位器抽头） | 80ns | **0.72µs** | **不够**：0.125µs 只有所需 0.72µs 的约 1/6，电容只充到约 79%（差约 21%） |
| 100kΩ（大阻值分压） | 800ns | 7.2µs | 差得很远 |

所以规则很简单：**源阻抗越大，采样时间必须越长**。

- 10kΩ 电位器做分压，抽头处的等效源阻抗可达几 kΩ，所以要 `55Cycles5`（12MHz 下 4.6µs 的采样窗口，是 0.72µs 的 6 倍，很宽裕）；
- 只有经过运放跟随的低阻信号，才敢用最短的 `1Cycles5`；
- 采样时间不够的典型现象不是"完全不准"，而是**读数偏低、而且随电压升高误差变大**（充电时间固定，电压越高差得越多），转旋钮时看着"不线性"。

还有一条容易忽略的：采样期间引脚如果还被数字电路（上拉/下拉/输入缓冲）"拉扯"，充电电流会被分走一部分。这就是 `GPIO_Mode_AIN` 必须的物理原因——`AIN` 把引脚的数字输入缓冲断开，只留模拟通路。

---

## 3. 接线：电位器三只脚

<svg class="diagram" viewBox="0 0 460 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="电位器接线：两边接 3.3V 和 GND，中间抽头接 PA0">
  <rect class="box" x="8" y="8" width="444" height="234" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">电位器：两端接 3.3V / GND，中间抽头接 PA0</text>

  <rect class="box" x="20" y="58" width="120" height="130" rx="8"/>
  <text class="label" x="80" y="80" font-size="12" text-anchor="middle">STM32</text>
  <text class="sub" x="30" y="106" font-size="11">3.3V</text>
  <text class="sub" x="30" y="134" font-size="11">PA0</text>
  <text class="sub" x="30" y="162" font-size="11">GND</text>

  <rect class="box" x="270" y="58" width="170" height="130" rx="8"/>
  <text class="label" x="355" y="80" font-size="12" text-anchor="middle">电位器（10kΩ）</text>
  <text class="sub" x="282" y="106" font-size="11">脚 1（一端）</text>
  <text class="sub" x="282" y="134" font-size="11">脚 2（中间抽头）</text>
  <text class="sub" x="282" y="162" font-size="11">脚 3（另一端）</text>

  <line stroke="#2c3e50" x1="140" y1="102" x2="270" y2="102"/>
  <line stroke="#2c3e50" x1="140" y1="130" x2="270" y2="130"/>
  <line stroke="#2c3e50" x1="140" y1="158" x2="270" y2="158"/>

  <text class="sub" x="20" y="212" font-size="11">转动旋钮 → 抽头电压在 0~3.3V 之间变化 → 读数跟着变</text>
</svg>

::: note 接线 3 步
1. 电位器**两端**：一脚接 **3.3V**，另一脚接 **GND**（接反只是方向反过来，不会坏）；
2. **中间抽头**接 **PA0**；
3. 没有电位器时，可以用两个 10kΩ 电阻串联分压，中间点接 PA0 代替。
:::

::: warn 接错会看到什么
- **抽头接到 3.3V 或 GND**：读数固定在 4095 或 0，转旋钮没反应。
- **两端都接 GND**：读数永远是 0。
- **不接 GND**：读数乱跳，手一碰就变。
- **用 5V 供电**：PA0 超过 3.3V，可能损坏引脚（ADC 引脚不耐 5V）。
:::

---

## 4. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| PA0 模式 | `GPIO_Mode_AIN` | 模拟输入，断开数字电路 | 配 `IPU`：上拉会分走采样电流，读数被带偏、转动不线性 |
| `RCC_ADCCLKConfig` | `Div6`（12MHz） | ADC 时钟上限 14MHz | `Div2`=36MHz：读数不准、跳 |
| `ADC_Mode` | `Independent` | 单 ADC 独立工作 | 多 ADC 模式：杂乱无章 |
| `ADC_ScanConvMode` | `DISABLE` | 只采一个通道 | 使能：轮到别的通道，读数不对应 PA0 |
| `ADC_ContinuousConvMode` | `DISABLE` | 单次转换，读一次转一次 | 使能：一直转换，读数刷新快但功耗高 |
| `ADC_ExternalTrigConv` | `None` | 软件触发 | 选外部触发：不触发就永远不转换 |
| `ADC_DataAlign` | `Right` | 右对齐，读出来就是 0~4095 | `Left`：数值大 16 倍 |
| `ADC_SampleTime` | `55Cycles5` | 高阻信号要充够 | `1Cycles5`：读数偏低且不稳 |
| 校准 | 复位 + 启动校准 | 减小内部误差 | 不校准：误差可达几十个数字 |

### 4.1 校准：RSTCAL 和 CAL 两步各做什么

ADC 内部的电容阵列有失配、比较器有失调，出厂时并不知道自己"偏了多少"，必须上电后**自校准**一次，把修正系数存进内部寄存器。流程固定两步，只用到 `CR2` 的两个位：

| 步骤 | 标准库调用 | 置的是哪一位 | 等什么 | 为什么必须等 |
| --- | --- | --- | --- | --- |
| 1. 复位校准寄存器 | `ADC_ResetCalibration(ADC1)` | `CR2` 的 `RSTCAL`(bit3) | `while (ADC_GetResetCalibrationStatus(...) == SET)`，等 `RSTCAL` 被硬件清回 0 | 硬件清零内部校准寄存器需要几个 ADCCLK，没清干净就开始校准，结果不可信 |
| 2. 启动校准 | `ADC_StartCalibration(ADC1)` | `CR2` 的 `CAL`(bit2) | `while (ADC_GetCalibrationStatus(...) == SET)`，等 `CAL` 被硬件清回 0 | 校准过程共 **83 个 ADCCLK**（12MHz 下约 6.9µs），`CAL` 归 0 才算完成 |

三条注意：

- **校准必须在 `ADC_Cmd(ADC1, ENABLE)` 之后**：`ADON = 1` 才给模拟部分上电，否则 `RSTCAL`/`CAL` 写不进去（现象：`while` 立刻通过，看起来"校准成功了"，其实什么都没做）；
- **两个 `while` 都不能省**。省掉第二个 `while` 程序也能跑，但转换可能在"修正系数还没算完"时开始，误差照旧——而且现象是"这块板好、那块板差"，最难查；
- **校准上电后做一次就够**，不必每次转换都做。本课把它放在 `ADC1_Init()` 末尾，位置正确。

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `adc.h`、`adc.c` | `Hardware\` | ADC1 初始化、单次转换 |
| `adc_app.h`、`adc_app.c` | `App\` | 多次平均、换算成毫伏 |
| `usart.h`、`usart.c` | `Hardware\` | 打印结果（s12b 的那套，本课给全） |
| `main.c` | `User\` | 每 500ms 打印一次电压 |

::: warn 本课新用到的库文件：`stm32f10x_adc.c`、`stm32f10x_usart.c`
本课的 `ADC_Init`、`ADC_RegularChannelConfig`、`ADC_Cmd` 在 `stm32f10x_adc.c` 里，`USART_Init` 等在 `stm32f10x_usart.c` 里。右键 `Library` 组 → `Add Existing Files` 把这两个挂进去，否则编译能过、链接报 `Undefined symbol ADC_Init`。
:::

---

## 6. 完整代码

**文件：`Hardware\adc.h`**

```c
#ifndef __ADC_H
#define __ADC_H

#include "stm32f10x.h"

void     ADC1_Init(void);
uint16_t ADC1_ReadChannel(uint8_t channel);   /* 返回 0~4095 */

#endif
```

**文件：`Hardware\adc.c`**

```c
#include "adc.h"

void ADC1_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;
    ADC_InitTypeDef  ADC_InitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA | RCC_APB2Periph_ADC1, ENABLE);

    /* ADC 时钟不能超过 14MHz：72MHz / 6 = 12MHz */
    RCC_ADCCLKConfig(RCC_PCLK2_Div6);

    /* PA0 必须配成模拟输入，不能配上拉/下拉 */
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_0;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    ADC_InitStructure.ADC_Mode               = ADC_Mode_Independent;
    ADC_InitStructure.ADC_ScanConvMode       = DISABLE;   /* 单通道 */
    ADC_InitStructure.ADC_ContinuousConvMode = DISABLE;   /* 单次 */
    ADC_InitStructure.ADC_ExternalTrigConv   = ADC_ExternalTrigConv_None; /* 软件触发 */
    ADC_InitStructure.ADC_DataAlign          = ADC_DataAlign_Right;
    ADC_InitStructure.ADC_NbrOfChannel       = 1;
    ADC_Init(ADC1, &ADC_InitStructure);

    ADC_Cmd(ADC1, ENABLE);

    /* 校准：必须等每一步完成，否则误差偏大 */
    ADC_ResetCalibration(ADC1);
    while (ADC_GetResetCalibrationStatus(ADC1) == SET)
    {
    }
    ADC_StartCalibration(ADC1);
    while (ADC_GetCalibrationStatus(ADC1) == SET)
    {
    }
}

uint16_t ADC1_ReadChannel(uint8_t channel)
{
    /* 规则通道 1 = 本通道，采样时间 55.5 个周期 */
    ADC_RegularChannelConfig(ADC1, channel, 1, ADC_SampleTime_55Cycles5);

    ADC_SoftwareStartConvCmd(ADC1, ENABLE);

    /* 等转换结束（EOC=1） */
    while (ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC) == RESET)
    {
    }

    /* 读 DR 会自动清 EOC，不要再手动清 */
    return ADC_GetConversionValue(ADC1);
}
```

**文件：`App\adc_app.h`**

```c
#ifndef __ADC_APP_H
#define __ADC_APP_H

#include "stm32f10x.h"

uint16_t ADC_App_ReadRaw(void);        /* 8 次平均后的 0~4095 */
uint16_t ADC_App_ReadMillivolt(void);  /* 换算成毫伏 */

#endif
```

**文件：`App\adc_app.c`**

```c
#include "adc_app.h"
#include "adc.h"

#define ADC_AVG_COUNT   8

uint16_t ADC_App_ReadRaw(void)
{
    uint32_t sum = 0;
    uint8_t  i;

    for (i = 0; i < ADC_AVG_COUNT; i++)
    {
        sum += ADC1_ReadChannel(ADC_Channel_0);
    }
    return (uint16_t)(sum / ADC_AVG_COUNT);
}

uint16_t ADC_App_ReadMillivolt(void)
{
    uint32_t raw;

    raw = ADC_App_ReadRaw();
    return (uint16_t)(raw * 3300 / 4096);   /* 4096 是格数，不是 4095 */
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

void Delay_us(uint32_t us);
void Delay_ms(uint32_t ms);

#endif
```

**文件：`System\delay.c`**

```c
#include "delay.h"

void Delay_us(uint32_t us)
{
    uint32_t i;
    while (us-- > 0)
    {
        for (i = 0; i < 7; i++)     /* 7 次空循环 ≈ 1µs（与 s2b 的 delay.c 一致） */
        {
            __NOP();
        }
    }
}

void Delay_ms(uint32_t ms)
{
    while (ms-- > 0)
    {
        Delay_us(1000);
    }
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "adc.h"
#include "adc_app.h"
#include "usart.h"
#include "delay.h"

int main(void)
{
    uint16_t raw;
    uint16_t mv;

    USART1_Init(115200);
    ADC1_Init();

    printf("ADC 采样开始，转到电位器看看\r\n");

    while (1)
    {
        raw = ADC_App_ReadRaw();                       /* 只采这一组，raw 和 mv 对应同一次采样 */
        mv  = (uint16_t)(raw * 3300 / 4096);
        printf("raw=%4d  %4dmV\r\n", raw, mv);
        Delay_ms(500);
    }
}
```

::: note 为什么这样写（四个你可能想问的地方）
- **为什么要 8 次平均？** 单次转换本身有 ±2~3 个数字的噪声。8 次平均后抖动降到约 1/3，屏上/串口看到的数字就不会乱跳。想更稳可以加"去掉最大最小再平均"。
- **为什么用轮询不用中断？** 500ms 采一次，轮询最简单。要连续高速采样（比如音频、振动）才用 DMA，那时 CPU 完全不参与。
- **为什么引脚必须是 `AIN`？** 模拟输入会断开引脚的数字输入缓冲。配成浮空/上拉，数字电路会给引脚加泄漏电流，读出来偏低、非线性。
- **为什么除 4096 不除 4095？** 4096 是电平格数。用 4095 是"把最大值当分母"，会引入 0.02% 误差，工程上无所谓，但概念上要清楚。
:::

---

## 代码逐行讲：每个函数改了哪个寄存器

先看总表。ADC 这一课"改寄存器"的动作比 GPIO 多，但全部集中在 `RCC` 和 `ADC1` 两块：

| 标准库调用 | 实际动作 | 对应寄存器 |
| --- | --- | --- |
| `RCC_APB2PeriphClockCmd(GPIOA \| ADC1, ENABLE)` | 置 bit2 和 bit9 | `RCC->APB2ENR` |
| `RCC_ADCCLKConfig(RCC_PCLK2_Div6)` | `ADCPRE[1:0] = 10` | `RCC->CFGR` bit15:14 |
| `GPIO_Init(GPIOA, AIN)` | PA0 那 4 位写成 `0x0` | `GPIOA->CRL` bit3:0 |
| `ADC_Init(ADC1, &结构体)` | 写 `SCAN` 到 CR1、写对齐/触发/连续到 CR2、写序列长度到 SQR1 | `ADC1->CR1`、`CR2`、`SQR1` |
| `ADC_Cmd(ADC1, ENABLE)` | `ADON = 1` | `ADC1->CR2` bit0 |
| `ADC_ResetCalibration` | `RSTCAL = 1` | `ADC1->CR2` bit3 |
| `ADC_StartCalibration` | `CAL = 1` | `ADC1->CR2` bit2 |
| `ADC_RegularChannelConfig(...)` | 写通道号 + 采样时间 | `ADC1->SQR3` bit4:0、`ADC1->SMPR2` bit2:0 |
| `ADC_SoftwareStartConvCmd(ENABLE)` | `SWSTART = 1` | `ADC1->CR2` bit22 |
| `ADC_GetFlagStatus(EOC)` | 读 `EOC` | `ADC1->SR` bit1 |
| `ADC_GetConversionValue` | 读结果（**读 DR 顺手清 EOC**） | `ADC1->DR` bit11:0 |
| 求平均、乘 3300 除 4096 | 纯软件运算 | 不碰任何寄存器 |

### 第 1 句：`ADC1_Init` 前两句，先把时钟理顺

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA | RCC_APB2Periph_ADC1, ENABLE);
RCC_ADCCLKConfig(RCC_PCLK2_Div6);
```

- 第一句等价于 `RCC->APB2ENR |= (1 << 2) | (1 << 9);`。用 `|=` 是因为 `APB2ENR` 里还有 AFIO、SPI1、USART1 等位，直接赋值会把它们关掉。
- 第二句改的是 **`RCC->CFGR`**，把 `ADCPRE[1:0]` 写成 `10`（÷6）。它和 ADC 模块自己的寄存器**没有任何关系**，所以配置顺序上必须在 `ADC_Cmd` **之前**做——ADCCLK 是 ADC 的"心跳"，心跳先定好再让模块开工。
- 顺序写反会怎样：`ADCPRE` 的复位值是 `00`（÷2，即 36MHz，已超手册上限）。如果先 `ADC_Cmd(ADC1, ENABLE)` 再改分频，ADC 就有一小段时间跑在超频状态，转换结果不可信，而且不会报错——所以官方例程的顺序永远是"开时钟 → 定分频 → 配引脚 → 配 ADC"。

### 第 2 句：`GPIO_Init` 把 PA0 配成 `AIN`

```c
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_0;
GPIO_Init(GPIOA, &GPIO_InitStructure);
/* 等价于：GPIOA->CRL &= ~(0xF << 0);  —— 4 位写成 0x0 */
```

- `GPIO_Mode_AIN` 对应 `CNF = 00`、`MODE = 00`，4 位值是 **`0x0`**。所以 `GPIO_Init` 在这里做的事其实就是"把那 4 位清零"。
- **模拟输入会断开引脚的数字输入施密特触发器**，引脚上只留模拟通路。这是本课唯一"必须这样配"的引脚设置：配成 `IPU`/`IN_Floating`，数字输入缓冲的漏电流会给采样电容额外充放电，读数偏低且非线性。注意结构体里**没有**给 `GPIO_Speed` 赋值——输入模式下速度位无意义。
- 顺手一提：PA0 同时是 ADC1 的通道 0、也是 TIM2_CH1、USART2_CTS 等复用功能，但本课只用了模拟功能，不需要 AFIO 重映射。

### 第 3 句：`ADC_Init` 把结构体翻译成 CR1 / CR2 / SQR1

| 结构体字段 | 本课的值 | 落到哪里 | 含义 |
| --- | --- | --- | --- |
| `ADC_Mode` | `ADC_Mode_Independent` | `CR1` 的 `DUALMOD[3:0]`(bit19:16) = `0000` | ADC1 单独工作，不与 ADC2 组双 ADC |
| `ADC_ScanConvMode` | `DISABLE` | `CR1` 的 `SCAN`(bit8) = 0 | 不扫描，一个序列只转一个通道 |
| `ADC_ContinuousConvMode` | `DISABLE` | `CR2` 的 `CONT`(bit1) = 0 | 单次：启动一次转一次就停 |
| `ADC_ExternalTrigConv` | `ADC_ExternalTrigConv_None` | `CR2` 的 `EXTSEL[2:0]`(bit19:17) = `111` | 触发源选"软件"，只有 `SWSTART` 能让它转 |
| `ADC_DataAlign` | `ADC_DataAlign_Right` | `CR2` 的 `ALIGN`(bit11) = 0 | 右对齐，`DR` 里就是 0~4095 |
| `ADC_NbrOfChannel` | `1` | `SQR1` 的 `L[3:0]`(bit23:20) = 0 | 序列长度 = L + 1 = 1 个转换 |

- 结构体本身**不碰硬件**，它只是一张清单，真正写寄存器的是 `ADC_Init`。
- `DISABLE` 就是 0，所以 `ScanConvMode`/`ContinuousConvMode` 这两行其实是"保证对应位是 0"，不是"打开什么"。
- `ADC_NbrOfChannel = 1` 写成 0 会怎样：`L` 字段表示"序列长度 − 1"，库会把 0 减 1 再写进去（下溢成 15），序列长度变成 16 个转换；序列里没配的位默认是通道 0，看起来读数正常，但每次转换其实多转了好几遍。

### 第 4~6 句：`ADC_Cmd` 和两步校准

```c
ADC_Cmd(ADC1, ENABLE);                    /* CR2.bit0  ADON = 1  */

ADC_ResetCalibration(ADC1);               /* CR2.bit3  RSTCAL = 1 */
while (ADC_GetResetCalibrationStatus(ADC1) == SET) { }

ADC_StartCalibration(ADC1);               /* CR2.bit2  CAL = 1    */
while (ADC_GetCalibrationStatus(ADC1) == SET) { }
```

- `ADC_Cmd` 只做一件事：把 `ADON` 置 1，给模拟部分上电。**这之后才能写 `RSTCAL`/`CAL`**。
- 两个 `while` 等的是"硬件把这一位清回 0"，不是"等它变 1"。`ADC_GetResetCalibrationStatus` 读的也是 `CR2.bit3`，所以判断条件是 `== SET` 时**继续等**——逻辑上有点反直觉，但含义清楚：**位还是 1，说明活儿没干完**。
- 省掉第二个 `while` 的后果见 4.1：误差不一定出现，出现了也不知道去哪查。

### 第 7 句：`ADC1_ReadChannel` 的三步

```c
ADC_RegularChannelConfig(ADC1, channel, 1, ADC_SampleTime_55Cycles5);
ADC_SoftwareStartConvCmd(ADC1, ENABLE);
while (ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC) == RESET) { }
return ADC_GetConversionValue(ADC1);
```

| 调用 | 实际动作 | 寄存器 |
| --- | --- | --- |
| `ADC_RegularChannelConfig(ADC1, ch, 1, 55Cycles5)` | 把 `ch` 写进序列第 1 位；把采样档写进该通道的 3 位字段 | `ADC1->SQR3` 的 bit4:0；`ADC1->SMPR2` 的 `ch×3` 位起 |
| `ADC_SoftwareStartConvCmd(ADC1, ENABLE)` | `SWSTART = 1`，硬件立刻开始"采样 + 转换" | `ADC1->CR2` bit22 |
| `ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC)` | 读 `EOC`，1 = 转换完成 | `ADC1->SR` bit1 |
| `ADC_GetConversionValue(ADC1)` | 读 `DR`，取低 12 位 | `ADC1->DR` bit11:0 |

四个为什么：

- **为什么每次都要重新 `ADC_RegularChannelConfig`**：`SQR3` 和 `SMPR2` 是"持久配置"，配一次就一直在。之所以放在读函数里，是为了让"读任意通道"这个接口自洽——换通道只改参数，不用另外调配置函数。代价是每次多几条指令，可以忽略。
- **为什么用软件启动**：本课节奏是"想读的时候读一次"，`SWSTART` 最直接。硬件触发（定时器/外部中断）适合"等间隔自动采样"，那时 `EXTSEL` 要选具体的触发源。
- **为什么 `SWSTART` 写完不用清**：硬件自动清 0，是"一次性扳机"。
- **为什么读 `DR` 后不用手动清 `EOC`**：`EOC` 由"读 `DR`"自动清（也可以写 0 清）。手动再清一次不会错，但容易让人误以为"必须手动"。

写错会怎样：
- 把 `ADC_FLAG_EOC` 写成 `ADC_FLAG_STRT`：`STRT` 在转换开始时就置 1，`while` 立刻通过，你读到的是**上一次**的结果（第一次读还是 0）。
- 忘了 `ADC_SoftwareStartConvCmd`：`while` 永远等不到 `EOC`，程序卡死在这里——这是本节最常见的"死机"。

### 第 8 句：`ADC_App_ReadRaw` 的 8 次平均

```c
uint32_t sum = 0;                       /* 用 32 位装累加值，别用 uint16_t */
for (i = 0; i < ADC_AVG_COUNT; i++)     /* 8 次 */
    sum += ADC1_ReadChannel(ADC_Channel_0);
return (uint16_t)(sum / ADC_AVG_COUNT);
```

- **为什么 `sum` 必须是 `uint32_t`**：8 次最大累加 8 × 4095 = 32760，`uint16_t`（上限 65535）刚好装得下；但把 `ADC_AVG_COUNT` 改成 32，累加最大就是 131040，`uint16_t` 会回绕，读数莫名其妙变小。用 32 位是留余量：改平均次数不用再动这里。
- **为什么平均能压噪声**：单次转换的随机噪声约 ±2~3 LSB，N 次平均后标准差降为 1/√N。8 次 ≈ 1/2.8，32 次 ≈ 1/5.7。代价是总耗时 = N × 单次转换时间（12MHz、`55Cycles5` 时单次 5.67µs，8 次约 45µs），依然远快于 500ms 的打印周期。
- **为什么用"求和再除"而不是"滑动平均"**：简单、无状态、不占内存。缺点是响应慢（8 次里前 7 次是旧值），转旋钮时会感觉"读数慢半拍"——这在本课的应用里完全可接受。
- 写错会怎样：把 `/ ADC_AVG_COUNT` 漏掉，`return` 时强转 `uint16_t` 会截断，得到 `sum & 0xFFFF` 这种毫无意义的数（例如 8×2048 = 16384，看起来像"读数 16384"）。

### 第 9 句：`ADC_App_ReadMillivolt` 的换算

```c
raw = ADC_App_ReadRaw();
return (uint16_t)(raw * 3300 / 4096);    /* 4096 是格数 */
```

- **为什么先乘 3300 再除 4096，而不是先除**：整数除法会截断。先除的话 `2048/4096 = 0`，再乘 3300 还是 0。先乘后除只引入一次截断误差（≤1mV），可接受。
- **为什么用 3300 而不是 3.3**：全程整数运算，避免浮点（Cortex-M3 没有 FPU，浮点要调库，慢且占空间）。
- **乘法会不会溢出**：`raw` 最大 4095，4095 × 3300 = 13,513,500。C 里 `uint16_t` 参与运算前会先**整型提升**成 `int`（32 位，上限约 21 亿），所以即使 `raw` 写成 `uint16_t` 这一步也不会溢出。本课仍声明成 `uint32_t`，是为了让"先乘后除"的中间值明确落在 32 位上——读代码的人一眼看到 32 位容器，不必再去回忆提升规则。
- 换算精度说明：`3300/4096 = 0.8057mV`，与 1.1 节一致。想更省事也可以 `raw * 806 / 1000`，但可读性差，本课不用。

---

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 读数固定在 0 | 抽头接 GND / 引脚配错 / 没转换 | 用万用表量 PA0 电压 |
| 读数固定在 4095 | 抽头接 3.3V / 引脚被上拉 | 同上，量实际电压 |
| 读数乱跳 ±50 以上 | 没做平均；或采样时间太短 | 改 `55Cycles5`，加 8 次平均 |
| 读数比万用表低 50~100 | 引脚配成 `IPU`/`IN_Floating` | 改成 `GPIO_Mode_AIN` |
| 转了电位器，读数只在高/低端变化 | 电位器两端接反 / 阻值不对 | 交换两端试 |
| 读数偶尔跳 0 | `ADC_ContinuousConvMode` 与软件触发混用 | 只保留一种启动方式 |
| 读数约是真实值的 16 倍（4095 变 65520） | `ADC_DataAlign_Left` | 改成 `ADC_DataAlign_Right` |
| 串口打不出字 | 没勾 Use MicroLIB | 魔术棒 → Target → 勾 MicroLIB |

---

## 8. 练习

::: exercise 练习 1：算电压
raw = 2048 时，实际电压是多少？
:::
::: answer
2048 / 4096 × 3.3V = **1.65V**，正好是一半。

串口打印的 `mv` 也应该是 1650 左右（`2048 × 3300 / 4096 = 1650`）。
:::

::: exercise 练习 2：提高稳定性
读数还在 ±5 跳，怎么再压下去？
:::
::: answer
两个办法：
1. 平均次数加大到 32（成本是采样变慢：32 × 5.67µs ≈ 180µs，仍然很快）；
2. 用"中位值平均滤波"：采 10 次，去掉最大和最小，剩下 8 个平均——对偶发尖峰特别有效。

代码上只改 `adc_app.c`，`adc.c` 不用动。
:::

::: exercise 练习 3：换通道
想用 PA1（通道 1）采样，要改哪几处？
:::
::: answer
三处：
1. `RCC_APB2PeriphClockCmd` 不用改（还是 GPIOA）；
2. `GPIO_InitStructure.GPIO_Pin = GPIO_Pin_1;`
3. 调用处 `ADC1_ReadChannel(ADC_Channel_1);`

硬件上抽头也要挪到 PA1。别只改一处，否则读的还是 PA0。
:::

::: selfcheck 自检
- [ ] 我知道 12 位 ADC、3.3V 参考下 1 个数字 = 0.806mV
- [ ] 我知道换算除 4096，不是 4095
- [ ] 我知道 ADC 时钟必须 ≤14MHz，72MHz 要 /6
- [ ] 我知道 PA0 必须配 `GPIO_Mode_AIN`
- [ ] 我知道采样时间越长越稳，为什么
- [ ] 我看到"固定 0 / 固定 4095 / 乱跳 / 偏低"能分别定位原因
:::
