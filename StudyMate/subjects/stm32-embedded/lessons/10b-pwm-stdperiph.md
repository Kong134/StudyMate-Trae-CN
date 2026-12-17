---
node: s10b
title: PWM（标准库版）：占空比、频率与呼吸灯
type: practice
duration: 80
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：用一个引脚输出任意占空比的方波；由目标频率反算出 PSC 和 ARR；把占空比按 0~100 连续变化，做出呼吸灯；知道 PA0 配错成普通输出时为什么波形出不来。
:::

先看三个最常见的现象，本课就是解决它们：

- 想让 LED"半亮"，结果只会全亮或全灭——因为 GPIO 只有 0 和 1。
- `CCR` 从 0 改到 100，灯一点变化都没有——引脚没配成复用，TIM 的波形根本没送到引脚。
- 灯在闪，但不是"慢慢变亮再变暗"，是硬切——占空比一次改太多，或者延时太长。

---

## 1. 先说清楚：PWM 就是"开关得足够快"

一个 GPIO 只能输出 0V 或 3.3V，没有"1.65V"这一档。但你让它**一秒开关 1000 次**，并且每次"开"的时间占 25%，人眼看到的就是 25% 的亮度——眼睛跟不上开关速度，只认平均亮度。

三个词，用一句话记住：

- **频率**：一秒开关多少次。1kHz 就是每秒 1000 个周期（周期 1ms）。
- **占空比**：一个周期里"开"的时间占多少。25% 就是每 1ms 里高电平 0.25ms。
- **有效电平**：你这块板子上"亮"对应高电平还是低电平。本课外接 LED，**高电平点亮**。

::: warn 为什么不继续用 s3b 那块 PB0 的 LED
PB0 也能出 PWM——它是 **TIM3_CH3**，只是要配另一个定时器和另一个通道。本课先用 **TIM2_CH1（PA0）**，因为教程、示波器示例和你的板子丝印都对得上，等你把"一个通道"吃透，换成 TIM3_CH3 只是改几个名字。

所以本课需要**额外接一只 LED 到 PA0**（s3b 那块 PB0 的线不用拆，两处可以同时亮）。
:::

::: warn 为什么不直接用板载 LED
板载 LED 接在 **PC13**，而 PC13 没有任何定时器通道，出不了 PWM。本课必须**外接一只 LED 到 PA0**。这一点很多人卡住：代码明明对了，板上的灯就是不呼吸。
:::

---

## 2. 定时器是怎么"造"出 PWM 的

上一课你已经知道：`CNT` 从 0 数到 `ARR`，到顶清零，循环。

PWM 只加了一条规则：**每个时刻拿 `CNT` 和 `CCR` 比一次**。

- `CNT < CCR` → 输出**高**（灯亮）
- `CNT ≥ CCR` → 输出**低**（灯灭）

所以 `CCR` 就是"一个周期里亮多久"：`ARR = 99` 时，`CCR = 25` 就是 25%。

$$\text{频率} = \frac{72\,000\,000}{(PSC+1)\times(ARR+1)} \qquad \text{占空比} = \frac{CCR}{ARR+1}$$

分母是 `ARR+1`，因为一个周期包含 0~99 共 100 个数，不是 99 个。

---

## 3. 算参数：要 1kHz，PSC 和 ARR 填多少

先定 ARR，再算 PSC，是最省事的顺序：

1. 想要 **1kHz**，也就是计数频率 1kHz × 100 个周期点 = **100kHz**。
2. 72MHz ÷ 100kHz = 720，所以 `PSC = 720 - 1 = 719`。
3. `ARR = 100 - 1 = 99`。

验算：72MHz ÷ 720 ÷ 100 = **1000Hz** ✓。

这样 `CCR` 直接就是百分比：`CCR = 25` 就是 25%，不用再换算。

| 你想要 | PSC | ARR | CCR 含义 |
| --- | --- | --- | --- |
| 1kHz 呼吸灯（本课） | 719 | 99 | CCR 0~100 = 0~100% |
| 2kHz | 719 | 49 | CCR 0~50 |
| 50Hz 舵机 | 71 | 19999 | CCR = 高电平微秒数 |

---

### 3.1 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `TIM_Prescaler` | `720 - 1` | 72MHz 先降到 100kHz | 频率差 10 倍（闪得更快/更慢） |
| `TIM_Period` | `100 - 1` | 100kHz 再分 100 份 = 1kHz | 同上，且占空比不再等于 CCR% |
| `TIM_OCMode` | `PWM1` | CNT < CCR 时输出有效电平 | 写 `PWM2`：亮的时间段反过来 |
| `TIM_OCPolarity` | `High` | 高电平点亮（外接 LED 到 GND） | 写 `Low`：占空比越大反而越暗 |
| `TIM_Pulse` | `0` | 上电先不亮 | 写成 `100`：一上电就最亮 |
| `GPIO_Mode` | `GPIO_Mode_AF_PP` | 引脚交给 TIM2 | 写 `Out_PP`：CCR 怎么改引脚都不动 |

---

## 4. 接线：三根线，接错灯不亮

<svg class="diagram" viewBox="0 0 460 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="PWM 呼吸灯接线：PA0 经 470 欧电阻接 LED 到 GND">
  <rect class="box" x="8" y="8" width="444" height="234" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">PWM 呼吸灯：PA0 → 470Ω → LED → GND</text>
  <text class="sub" x="20" y="52" font-size="11">高电平点亮，占空比越大越亮</text>

  <rect class="box acc" x="20" y="90" width="96" height="46" rx="6"/>
  <text class="label" x="68" y="118" font-size="13" text-anchor="middle">PA0</text>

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

  <text class="sub" x="20" y="204" font-size="11">PA0 是 TIM2_CH1 的默认脚（PA1/PA2/PA3 分别是 CH2/CH3/CH4）</text>
  <text class="sub" x="20" y="224" font-size="11">板载 LED 在 PC13，没有定时器通道，必须外接 LED 到 PA0</text>
</svg>

::: note 接线 5 步（照着接，不用猜）
1. **PA0** → 470Ω 一端；
2. 470Ω 另一端 → **LED 正极**（长脚）；
3. **LED 负极**（短脚）→ **GND**；
4. ST-Link 四根线照旧（3V3 / SWDIO / SWCLK / GND）；
5. 上电，先烧一个空程序，确认灯不亮（说明没接错电源）。
:::

::: warn 接错会看到什么
- **LED 正负极接反**：完全不亮（LED 单向导通）。调换两个脚。
- **忘了串电阻**：电流可能超过 IO 的 25mA 上限，亮度异常刺眼，甚至烧 LED。
- **接到 PC13（板载）**：改 CCR 完全没反应，因为 PC13 没有 TIM 通道。
- **LED 另一端接 3.3V 而不是 GND**：变成低电平点亮，占空比越大反而越暗。
:::

---

## 5. 在 Keil 里建文件：这一课放在哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `pwm.h` | `Hardware\` | PWM 驱动接口 |
| `pwm.c` | `Hardware\` | 初始化 + 设占空比 |
| `breath.h` | `App\` | 呼吸灯业务接口 |
| `breath.c` | `App\` | 呼吸节奏（每 10ms 走一步） |
| `main.c` | `User\` | 只做初始化和调度 |
| `delay.c/.h` | `System\` | s2b 已经建好，直接用 |

::: note `App\` 在哪里
`App\` 在 s2b 的目录规范里就有，s3b/s4b 也已经在用。如果您是从 s2b 一路建下来的，直接在里面新建 `breath.c/.h`；如果工程里还没有这个文件夹，先建 `App\`，再在魔术棒 `Include Paths` 里加上 `.\App`。

规矩不变：**驱动放 `Hardware\`，业务放 `App\`**，`main.c` 始终只有十几行。
:::

---

## 6. 完整代码

**文件：`Hardware\pwm.h`**

```c
#ifndef __PWM_H
#define __PWM_H

#include "stm32f10x.h"

void PWM_Init(void);              /* PA0 = TIM2_CH1，1kHz */
void PWM_SetDuty(uint8_t duty);   /* 0~100，单位 % */

#endif
```

**文件：`Hardware\pwm.c`**

```c
#include "pwm.h"

void PWM_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;
    TIM_TimeBaseInitTypeDef TIM_TimeBaseInitStructure;
    TIM_OCInitTypeDef TIM_OCInitStructure;

    /* 1. 开时钟：TIM2 挂 APB1，GPIOA 挂 APB2，两个都要开 */
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);

    /* 2. 把 PA0 交给 TIM2：必须复用推挽，不是普通输出 */
    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_AF_PP;
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_0;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    /* 3. 时基：72MHz / 720 / 100 = 1kHz */
    TIM_InternalClockConfig(TIM2);

    TIM_TimeBaseInitStructure.TIM_ClockDivision     = TIM_CKD_DIV1;
    TIM_TimeBaseInitStructure.TIM_CounterMode       = TIM_CounterMode_Up;
    TIM_TimeBaseInitStructure.TIM_Period            = 100 - 1;   /* ARR */
    TIM_TimeBaseInitStructure.TIM_Prescaler         = 720 - 1;   /* PSC */
    TIM_TimeBaseInitStructure.TIM_RepetitionCounter = 0;
    TIM_TimeBaseInit(TIM2, &TIM_TimeBaseInitStructure);

    /* 4. 通道 1：PWM1 + 高电平有效 */
    TIM_OCStructInit(&TIM_OCInitStructure);                      /* 先填默认值，别留着随机值 */
    TIM_OCInitStructure.TIM_OCMode      = TIM_OCMode_PWM1;
    TIM_OCInitStructure.TIM_OCPolarity  = TIM_OCPolarity_High;
    TIM_OCInitStructure.TIM_OutputState = TIM_OutputState_Enable;
    TIM_OCInitStructure.TIM_Pulse       = 0;                     /* CCR1，上电先不亮 */
    TIM_OC1Init(TIM2, &TIM_OCInitStructure);

    /* 5. 启动计数器，波形才开始输出 */
    TIM_Cmd(TIM2, ENABLE);
}

void PWM_SetDuty(uint8_t duty)
{
    if (duty > 100) duty = 100;      /* 防止写超，超过 ARR+1 就是恒亮 */
    TIM_SetCompare1(TIM2, duty);     /* CCR1 = duty → 占空比 = duty% */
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

void Delay_ms(uint32_t ms)
{
    uint32_t i;
    while (ms--)
    {
        for (i = 0; i < 7200; i++)
        {
            __NOP();          /* 空操作，防止空的 for 被优化掉 */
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

**文件：`App\breath.h`**

```c
#ifndef __BREATH_H
#define __BREATH_H

void Breath_Task(void);   /* 主循环里反复调用 */

#endif
```

**文件：`App\breath.c`**

```c
#include "breath.h"
#include "pwm.h"
#include "delay.h"

void Breath_Task(void)
{
    static uint8_t duty = 0;      /* 当前占空比 0~100 */
    static int8_t  step = 1;      /* 1 = 变亮，-1 = 变暗 */

    PWM_SetDuty(duty);
    Delay_ms(10);                 /* 每 10ms 走一步：100 步 ≈ 1 秒一轮 */

    if (duty >= 100) step = -1;
    if (duty == 0)   step = 1;
    duty = (uint8_t)(duty + step);
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "pwm.h"
#include "breath.h"

int main(void)
{
    PWM_Init();               /* 引脚、时基、通道、启动，全在驱动里 */

    while (1)
    {
        Breath_Task();        /* 业务逻辑，一行调用 */
    }
}
```

---

::: note 为什么这样写（四个你可能想问的地方）
- **为什么 `ARR` 取 99 而不是 100？** 填的是"计数次数 − 1"，一个周期是 0~99 共 100 个数，占空比才能直接等于 `CCR`。
- **为什么先 `TIM_OCStructInit()`？** 结构体不初始化时里面是随机值，`TIM_OutputState` 可能是乱的，通道不开就直接没波形。
- **为什么 `TIM_Pulse` 先给 0？** 上电不该有光，先暗着，由 `Breath_Task()` 从 0 开始往上走。
- **为什么占空比用 `uint8_t` 并在驱动里限幅？** 上层只管传 0~100，越界在驱动里挡掉，不会因为一次手误就写成恒亮。
:::

## 7. 配错会看到什么（照着表查）

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 灯完全不亮 | `CCR = 0`；或 LED 正负极反了；或没接外接 LED | 先把 `CCR` 设成 50，再量 PA0 电压（应约 1.65V） |
| 改 `CCR` 灯毫无变化 | PA0 配成了 `GPIO_Mode_Out_PP`（普通输出），TIM 波形没送到引脚 | 改成 `GPIO_Mode_AF_PP`，这是本课第一大坑 |
| 占空比越大反而越暗 | 极性配反（本课应是 `TIM_OCPolarity_High`） | 改回 High |
| 波形有，但"亮"的时间段反了 | `TIM_OCMode_PWM1` 写成了 `PWM2` | PWM2 是"CNT 大于 CCR 才有效"，改回 PWM1 |
| 一直最亮，不呼吸 | `TIM_Cmd(TIM2, ENABLE)` 漏了；或 `Breath_Task()` 没被调用 | 先写死 `PWM_SetDuty(50)` 验证链路 |
| 灯在闪，不是渐变 | `Delay_ms(10)` 写成了 200 之类 | 一步 10ms，100 步刚好 1 秒 |
| 频率不对（示波器量出来差 10 倍） | PSC 或 ARR 少减了 1 | 记住：填进去的值 = 想要的次数 − 1 |

---

## 8. 同一个 PWM，换成舵机

舵机要 **50Hz、高电平 0.5~2.5ms**：

- 计数频率：50Hz × 20000 = 1MHz → `PSC = 72 - 1 = 71`
- 周期 20ms = 20000 个 1µs → `ARR = 20000 - 1 = 19999`
- 这样 **CCR 直接就是高电平的微秒数**：`CCR = 500` → 0°，`1500` → 90°，`2500` → 180°

`PWM_Init()` 里把 `TIM_Period` 改成 `19999`、`TIM_Prescaler` 改成 `71`，`PWM_SetDuty()` 换成 `TIM_SetCompare1(TIM2, us)` 就行。

::: warn 舵机别用板子的 5V 直接带
舵机堵转电流能到几百 mA，会把你板子的 5V 拉垮（现象：一转身单片机就复位）。电源单独给，**GND 必须和板子共地**。
:::

---

## 9. 练习

::: exercise 练习 1：改频率
现在 1kHz，要改成 **2kHz**，PSC 和 ARR 怎么填？占空比公式变了吗？
:::
::: answer
`PSC = 719`、`ARR = 49`（72MHz ÷ 720 = 100kHz，100kHz ÷ 50 = 2kHz）。

占空比公式不变，还是 `CCR / (ARR+1)`，只是分母从 100 变成 50：`CCR = 25` 就是 50%。
:::

::: exercise 练习 2：满占空比
`CCR = 100` 时 PA0 是什么状态？`CCR = 101` 呢？
:::
::: answer
`CCR = 100 = ARR+1`，整个周期 CNT 都小于 CCR，输出**恒为高**，灯常亮。

`CCR = 101` 超过一个周期，效果和 100 一样，还是恒亮——所以驱动里要限幅，别让上层随便传。
:::

::: exercise 练习 3：为什么不亮
同学把 PA0 配成了 `GPIO_Mode_Out_PP`，其余全对。现象是什么？为什么？
:::
::: answer
**完全不亮或一直亮，改 CCR 没反应。**

因为 `Out_PP` 把引脚交给 GPIO 的 `ODR` 控制，TIM2 的比较结果根本送不到引脚。必须用 `GPIO_Mode_AF_PP`（复用推挽），引脚才由定时器接管。
:::

::: selfcheck 自检
- [ ] 我能用一句话解释"为什么快速开关能做出半亮"
- [ ] 我能由目标频率反算 PSC 和 ARR，并验算
- [ ] 我知道占空比分母是 `ARR+1`，不是 `ARR`
- [ ] 我能说出 PA0 配成 `Out_PP` 时会发生什么
- [ ] 我能不看代码，说出 `PWM_Init()` 里的五个步骤
- [ ] 我能把 1kHz 呼吸灯改成 50Hz 舵机（改哪两个数）
:::
