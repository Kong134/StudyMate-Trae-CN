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
| PA0 模式 | `GPIO_Mode_AIN` | 模拟输入，断开数字电路 | 配 `IPU`：读数偏高、转动不线性 |
| `RCC_ADCCLKConfig` | `Div6`（12MHz） | ADC 时钟上限 14MHz | `Div2`=36MHz：读数不准、跳 |
| `ADC_Mode` | `Independent` | 单 ADC 独立工作 | 多 ADC 模式：杂乱无章 |
| `ADC_ScanConvMode` | `DISABLE` | 只采一个通道 | 使能：轮到别的通道，读数不对应 PA0 |
| `ADC_ContinuousConvMode` | `DISABLE` | 单次转换，读一次转一次 | 使能：一直转换，读数刷新快但功耗高 |
| `ADC_ExternalTrigConv` | `None` | 软件触发 | 选外部触发：不触发就永远不转换 |
| `ADC_DataAlign` | `Right` | 右对齐，读出来就是 0~4095 | `Left`：数值大 16 倍 |
| `ADC_SampleTime` | `55Cycles5` | 高阻信号要充够 | `1Cycles5`：读数偏低且不稳 |
| 校准 | 复位 + 启动校准 | 减小内部误差 | 不校准：误差可达几十个数字 |

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `adc.h`、`adc.c` | `Hardware\` | ADC1 初始化、单次转换 |
| `adc_app.h`、`adc_app.c` | `App\` | 多次平均、换算成毫伏 |
| `usart.h`、`usart.c` | `Hardware\` | 打印结果（s12b 的那套，本课给全） |
| `main.c` | `User\` | 每 500ms 打印一次电压 |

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
        for (i = 0; i < 72; i++)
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
        raw = ADC_App_ReadRaw();
        mv  = ADC_App_ReadMillivolt();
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
