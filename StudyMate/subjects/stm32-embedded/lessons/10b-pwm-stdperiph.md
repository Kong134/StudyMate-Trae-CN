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

::: note 这一课不需要配合视频
原理（TIM2 的计数时钟为什么是 72MHz、CCMR1/CCER/CCR1 三个寄存器怎么拼出波形、CNT 与 CCR 比较的时序、占空比公式）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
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

### 2.1 TIM2 在 APB1 上，计数时钟却是 72MHz

TIM2 挂在 **APB1**。按 72MHz 主频的标准配置，APB1 预分频 = 2，所以 `PCLK1 = 36MHz`。但定时器的计数时钟不是 36MHz，而是 **72MHz**：

> 参考手册的规则：**APB 预分频系数 ≠ 1 时，该总线上定时器的时钟 = PCLK × 2**；预分频 = 1 时，定时器时钟 = PCLK。

| 定时器 | 挂在 | 总线时钟 | 计数时钟 |
| --- | --- | --- | --- |
| TIM2/3/4（TIM5~7 仅大容量型号有） | APB1（÷2） | 36MHz | **72MHz** |
| TIM1（TIM8 仅大容量型号有） | APB2（÷1） | 72MHz | 72MHz |

所以公式里写 **72 000 000** 是对的。如果误按 36MHz 算，`PSC = 720−1` 就会被算成 `PSC = 360−1`，实际计数频率变成设计的 2 倍，输出频率也跟着翻倍（1kHz 变成 2kHz）——"示波器量出来差 2 倍"多半栽在这里。

另外记一句：TIM2~TIM5（C8T6 上只有 TIM2~TIM4）都是 **16 位**定时器，`PSC`、`ARR`、`CCR` 最大都只能到 65535。

### 2.2 三个寄存器拼出波形：CCMR1、CCER、CCR1

定时器把"比较结果"送到引脚，靠的是这三处配置（TIM2 的通道 1）：

| 寄存器 | 位 | 含义 | 本课的值 | 标准库成员 |
| --- | --- | --- | --- | --- |
| `TIM2_CCMR1` | `CC1S[1:0]` = bit1~0 | 通道 1 的用途：`00` = 输出 | `00` | 库内部清 0 |
| `TIM2_CCMR1` | `OC1M[2:0]` = bit6~4 | 输出比较模式：`110` = PWM 模式 1，`111` = PWM 模式 2 | **`110`** | `TIM_OCMode_PWM1` |
| `TIM2_CCMR1` | `OC1PE` = bit3 | `CCR1` 预装载使能（1 = 下个更新事件才生效） | `0` | 需另调 `TIM_OC1PreloadConfig` |
| `TIM2_CCER` | `CC1E` = bit0 | `1` = 打开通道 1 输出 | **`1`** | `TIM_OutputState_Enable` |
| `TIM2_CCER` | `CC1P` = bit1 | `0` = 高电平是有效电平，`1` = 低电平有效 | **`0`** | `TIM_OCPolarity_High` |
| `TIM2_CCR1` | 16 位 | 与 `CNT` 比较的那个数 | `0`（运行时改） | `TIM_Pulse` / `TIM_SetCompare1` |

**`OC1M` 和 `CC1P` 是两件事，别混**（这是本课最容易搞错的地方）：

- `OC1M` 决定"**周期的哪一段算有效**"：PWM 模式 1 = `CNT < CCR` 那段算有效；PWM 模式 2 = 反过来，`CNT ≥ CCR` 才算有效。
- `CC1P` 决定"**有效到底对应高电平还是低电平**"：`CC1P = 0` 有效 = 高，`CC1P = 1` 有效 = 低。

两个一起，才有最终的波形。本课 `PWM1 + High` → `CNT < CCR` 时输出高，灯亮。

手写寄存器版（`TIM_OC1Init` 干的事）：

```c
TIM2->CCMR1 &= ~(0x7 << 4);     /* 清 OC1M */
TIM2->CCMR1 |=  (0x6 << 4);     /* OC1M = 110：PWM 模式 1 */
TIM2->CCMR1 &= ~0x3;            /* CC1S = 00：通道 1 作输出 */
TIM2->CCER  |=  (1 << 0);       /* CC1E = 1：使能通道 1 输出 */
TIM2->CCER  &= ~(1 << 1);       /* CC1P = 0：高电平有效 */
TIM2->CCR1   = 25;              /* 比较值：25% 占空比 */
```

注意 `CC1E`：它不开，计数器照跑、`CCR1` 照比较，但**波形一个都送不到引脚**，现象和"引脚没配成复用"一模一样。

### 2.3 为什么 CNT < CCR 时输出高：看锯齿和水平线

`CNT` 是锯齿波（上计数），`CCR` 是一条水平线，两者的交点就是电平翻转的时刻：

```
CNT 的值（上计数，ARR = 99）

 99 ┤      ╱│      ╱│      ╱│
    │     ╱ │     ╱ │     ╱ │
 25 ┤────╱──┼────╱──┼────╱──┼────  ← CCR = 25（一条水平线）
    │   ╱   │   ╱   │   ╱   │
  0 ┼──╱────┴──╱────┴──╱────┴───→ 时间
       ↑       ↑       ↑
       CNT 回 0，产生一次更新事件
```

`CNT` 在水平线**下方**的时间段，就是"亮"的时间段。把它翻译成引脚波形：

```
PA0（PWM 模式 1 + 高电平有效）

      ┌──┐      ┌──┐      ┌──┐
      │  │      │  │      │  │
──────┘  └──────┘  └──────┘  └──────
      │25│  75   │
      └亮┘└──灭──┘
```

逐个计数点看一遍最清楚（`ARR = 99`、`CCR = 25`）：

| `CNT` 走到 | 与 `CCR` 比较 | PWM1 模式输出 | 本课（高电平点亮） |
| --- | --- | --- | --- |
| 0 → 24 | `CNT < CCR` | **有效电平** | 高 → 灯亮 |
| 25 → 99 | `CNT ≥ CCR` | 无效电平 | 低 → 灯灭 |
| 数到 99 后再来一个脉冲 | `CNT` 回 0 | 重新开始 | 灯又亮 |

所以一个周期里"亮"占 25 个计数、"灭"占 75 个计数——改变 `CCR` 就是上下移动那条水平线：线越低，亮的时间越短；线升到 `ARR` 以上，就一直亮。

### 2.4 占空比为什么除以 ARR+1

`CNT` 的一个完整周期取到的值是 **0, 1, 2, …, ARR**，一共 `ARR+1` 个计数点，每个点停留一个计数脉冲的时间 `T_cnt`。

- 周期 = `(ARR+1) × T_cnt`
- 高电平时间 = `CCR × T_cnt`（`CNT` 取 0 ~ CCR−1 这 CCR 个点）
- 占空比 = `CCR × T_cnt / ((ARR+1) × T_cnt)` = **`CCR / (ARR+1)`**

三个边界值验证一下：

| `CCR` | 占空比 | 引脚 | 灯 |
| --- | --- | --- | --- |
| `0` | 0% | 恒低 | 全灭 |
| `25` | 25/100 = 25% | 25% 高 | 微亮 |
| `100`（= ARR+1） | 100% | 恒高（`CNT` 最大只有 99，永远 < 100） | 最亮 |
| `120`（> ARR+1） | 逻辑上 > 100%，实际仍是恒高 | 恒高 | 最亮，不会更亮 |

**除以 `ARR+1` 而不是 `ARR`**，就是因为"0 也算一个点"。如果 `ARR = 99` 却按 `/99` 算，`CCR = 99` 会算出 100%，但实际只有 99/100 = 99%——差一点点，示波器一扫就露。

顺带把"平均电压"也算清楚：`V_avg = 3.3V × 占空比`。这就是万用表量 PA0 时 `CCR = 50` 读到约 1.65V 的原因（万用表测的是平均值，不是峰值）。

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

::: warn 本课新用到的库文件：`stm32f10x_tim.c`
本课的 `TIM_TimeBaseInit`、`TIM_OC1Init`、`TIM_SetCompare1` 都在 `stm32f10x_tim.c` 里。若 09b 已经挂过就不用重复加；没有的话右键 `Library` 组 → `Add Existing Files` 把它挂进去，否则链接报 `Undefined symbol TIM_OC1Init`。
:::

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

## 代码逐行讲：每个函数改了哪个寄存器

先看总表，再逐句拆：

| 标准库调用 | 实际动作 | 对应寄存器 |
| --- | --- | --- |
| `RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE)` | `APB1ENR` 的 bit0 置 1 | `RCC->APB1ENR` |
| `RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE)` | `APB2ENR` 的 bit2 置 1 | `RCC->APB2ENR` |
| `GPIO_Init(GPIOA, &结构体)` 配 `AF_PP` | PA0 那 4 位写 `0xB`（`CNF=10, MODE=11`） | `GPIOA->CRL` |
| `TIM_InternalClockConfig(TIM2)` | `SMCR` 的 `SMS = 000` | `TIM2->SMCR` |
| `TIM_TimeBaseInit(TIM2, &结构体)` | 写 `PSC`、`ARR`、`CR1`，末尾 `EGR = UG` | `TIM2->PSC / ARR / CR1 / EGR` |
| `TIM_OCStructInit(&结构体)` | **只填内存，不碰任何寄存器** | 无 |
| `TIM_OC1Init(TIM2, &结构体)` | 写 `CCMR1`（`OC1M`、`CC1S`）、`CCER`（`CC1E`、`CC1P`）、`CCR1` | `TIM2->CCMR1 / CCER / CCR1` |
| `TIM_Cmd(TIM2, ENABLE)` | `CR1` 的 `CEN` 置 1 | `TIM2->CR1` |
| `TIM_SetCompare1(TIM2, duty)` | 直接写 `CCR1` | `TIM2->CCR1` |

### 第 1~2 句：两个时钟，一个都不能少

```c
RCC->APB1ENR |= (1 << 0);    /* bit0 = TIM2EN */
RCC->APB2ENR |= (1 << 2);    /* bit2 = GPIOAEN */
```

- **TIM2 在 APB1、GPIOA 在 APB2**，分属两条总线，必须开两次。只开 TIM2 不开 GPIOA：定时器跑得好好的，但引脚停在浮空输入，波形出不来（连万用表都量不到）。
- 只开 GPIOA 不开 TIM2：可写 `CR1`/`ARR` 无效，`CNT` 一动不动，`CCR` 怎么改引脚都没反应。
- 两处都用 `|=`：同一寄存器里还开着别的外设。

### 第 3 句：`GPIO_Init` 配成复用推挽

```c
GPIOA->CRL &= ~(0xF << 0);   /* 清 PA0 的 4 位（bit3~bit0） */
GPIOA->CRL |=  (0xB << 0);   /* CNF=10, MODE=11 → 复用推挽，50MHz */
```

| 模式 | 4 位值 | PA0 由谁控制 |
| --- | --- | --- |
| `GPIO_Mode_AF_PP`（本课） | `0xB` | **由 TIM2 的通道 1 控制** |
| `GPIO_Mode_Out_PP` | `0x3` | 由 `GPIOA->ODR` 控制 |
| `GPIO_Mode_IN_FLOATING`（复位值） | `0x4` | 谁也不控，悬空 |

- "复用"（Alternate Function）的含义就是：**把这个引脚从 GPIO 外设手里交给片上外设**（这里是 TIM2）。所以必须 `AF_PP`，写 `Out_PP` 时定时器再努力也送不到引脚——这就是本课第一大坑。
- 为什么用**推挽**而不是开漏：PWM 要主动输出高电平去点亮 LED，开漏只能拉低。

### 第 4~6 句：时基（决定频率）

```c
TIM2->ARR = 100 - 1;    /* 99：一个周期 100 个计数点 */
TIM2->PSC = 720 - 1;    /* 719：72MHz / 720 = 100kHz */
TIM2->CR1 里的 DIR = 0; /* 向上计数 */
TIM2->EGR  = UG;        /* 立即装载 PSC，CNT 清 0（顺带置 UIF） */
```

- 频率 = `72MHz / 720 / 100 = 1kHz`，周期 1ms。1kHz 远高于人眼能分辨的闪烁频率（约 60Hz），所以看到的是"连续亮度"而不是"闪"。
- **先定 `ARR` 再算 `PSC`** 是本课的取巧：`ARR = 99` 让 `CCR` 直接等于百分比，省掉一层换算。
- `TIM_ClockDivision`（`CKD`）是给输入滤波/死区用的，**不影响计数频率**，别拿它当分频。
- `EGR = UG` 会让 `UIF` 置 1——本课不用定时器中断，所以没影响；但如果哪天给 TIM2 开了更新中断，记得在使能前清一次标志。

### 第 7 句：`TIM_OCStructInit(&TIM_OCInitStructure)`

```c
/* 这一句一行寄存器都不写，只把结构体填成安全默认值 */
```

- 局部结构体不初始化时，成员是**栈上的随机值**。如果随机值让 `TIM_OutputState` 恰好是"关"，通道就不开，波形为零；让它恰好是 `PWM2`，亮灭就反过来。
- 默认值里 `TIM_Pulse = 0`、`TIM_OutputState = Disable`、`TIM_OCMode = Timing`，都是"先别动"的意思，然后你再逐项覆盖。
- 这也是"代码一模一样、换台电脑现象就变"的经典原因——未初始化的栈内容不同。

### 第 8 句：`TIM_OC1Init(TIM2, &TIM_OCInitStructure)`

```c
TIM2->CCMR1 &= ~(0x7 << 4);  TIM2->CCMR1 |= (0x6 << 4);  /* OC1M = 110：PWM1 */
TIM2->CCMR1 &= ~0x3;                                     /* CC1S = 00：输出 */
TIM2->CCER  |=  (1 << 0);                                /* CC1E = 1：开通道 */
TIM2->CCER  &= ~(1 << 1);                                /* CC1P = 0：高有效 */
TIM2->CCR1   = 0;                                        /* TIM_Pulse */
```

四个参数各管一件事：

| 结构体成员 | 写进哪 | 写错的现象 |
| --- | --- | --- |
| `TIM_OCMode = PWM1` | `CCMR1.OC1M = 110` | 改成 `PWM2`：亮的时间段整个反过来（占空比 25% 变成 75% 亮） |
| `TIM_OCPolarity = High` | `CCER.CC1P = 0` | 改成 `Low`：占空比越大反而越暗 |
| `TIM_OutputState = Enable` | `CCER.CC1E = 1` | 改成 `Disable`：完全没有波形，和"引脚没配成复用"一个现象 |
| `TIM_Pulse = 0` | `CCR1 = 0` | 写成 100：一上电就最亮，没有"从暗开始"的过程 |

::: note 一个可以更严谨的地方（不改本课代码也能跑）
本课没有调用 `TIM_OC1PreloadConfig(TIM2, TIM_OCPreload_Enable)`，所以 `OC1PE = 0`：`TIM_SetCompare1()` 写进 `CCR1` 的值**立刻生效**。如果正好在 `CNT` 已经越过旧 `CCR` 的那个周期里改值，这一个周期的高电平宽度会异常（出现一次"毛刺周期"）。呼吸灯每 10ms 才改一步，肉眼完全看不出来；要做精密 PWM（比如驱动电机）时，打开预装载让新值在下一个更新事件统一生效。
:::

### 第 9 句：`TIM_Cmd(TIM2, ENABLE)`

```c
TIM2->CR1 |= 0x01;    /* CEN = 1 */
```

- 前面所有配置都只是"摆姿势"，`CEN = 1` 之后 `CNT` 才开始跑，引脚才开始有波形。
- 漏了它：`CNT` 永远停在 0，`CCR` 改成什么都只有同一个电平（`CCR = 0` 为低，`CCR > 0` 为高）——和"忘了配复用"很像，但 `CC1E` 是开着的，用示波器看是**一条直线而不是浮空**。

### 第 10 句：`PWM_SetDuty()` 为什么先限幅

```c
if (duty > 100) duty = 100;      /* duty 是 uint8_t，最大 255 */
TIM2->CCR1 = duty;               /* 等价于 TIM_SetCompare1(TIM2, duty) */
```

- `TIM_SetCompare1()` 只做一件事：`TIM2->CCR1 = compare`，它**不会检查范围**。
- `CCR1 > ARR+1` 时占空比已经是 100%，再大也没用（灯不会更亮），但会让"占空比"这个概念失真；如果以后把 `ARR` 改小（比如 `ARR = 49`），`CCR = 80` 就已经恒亮了。
- 限幅放在**驱动层**而不是业务层：`Breath_Task()` 只管"下一步该多少"，越界责任由 `PWM_SetDuty()` 兜住。

### `Breath_Task()` 的节奏是怎么来的

```c
PWM_SetDuty(duty);      /* 写 CCR1 */
Delay_ms(10);           /* 停 10ms 再走下一步 */
if (duty >= 100) step = -1;
if (duty == 0)   step = 1;
duty += step;           /* 0→1→…→100→99→…→0 */
```

- 0 到 100 共 101 步，每步 10ms，一上一下约 **2 秒**一个呼吸周期；想快就把 `Delay_ms(10)` 改小。
- `step` 用 `int8_t` 而不是 `uint8_t`：要能表示 −1，`uint8_t` 存不下负数。
- `duty + step` 在 C 里会提升成 `int` 再算，最后强转回 `uint8_t`，所以不会在 0 处"回绕成 255"——前提是 `step` 在边界已经被翻过来了（上面两行 `if` 就是干这个的）。
- `static` 是必须的：函数返回后局部变量消失，`duty`/`step` 要跨调用记住，才能一步步往上走。

## 7. 配错会看到什么（照着表查）

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 灯完全不亮 | `CCR = 0`；或 LED 正负极反了；或没接外接 LED | 先把 `CCR` 设成 50，再量 PA0 电压（应约 1.65V） |
| 改 `CCR` 灯毫无变化 | PA0 配成了 `GPIO_Mode_Out_PP`（普通输出），TIM 波形没送到引脚 | 改成 `GPIO_Mode_AF_PP`，这是本课第一大坑 |
| 占空比越大反而越暗 | 极性配反（本课应是 `TIM_OCPolarity_High`） | 改回 High |
| 波形有，但"亮"的时间段反了 | `TIM_OCMode_PWM1` 写成了 `PWM2` | PWM2 是 `CNT ≥ CCR` 时有效，改回 PWM1 |
| 一直最亮，不呼吸 | `TIM_Cmd(TIM2, ENABLE)` 漏了；或 `Breath_Task()` 没被调用 | 先写死 `PWM_SetDuty(50)` 验证链路 |
| 灯在闪，不是渐变 | `Delay_ms(10)` 写成了 200 之类 | 一步 10ms：走完 0→100 约 1 秒，一上一下约 2 秒 |
| 频率不对（示波器量出来差 10 倍） | PSC 或 ARR **少写/多写了一位**（比如 `719` 写成 `71`），或误按 36MHz 算 | 记住：填进去的值 = 想要的次数 − 1。**只忘减 PSC 约差 0.14%，忘减 ARR 约差 1%，都量不出来**，差 10 倍一定是位数或时钟源错了 |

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
