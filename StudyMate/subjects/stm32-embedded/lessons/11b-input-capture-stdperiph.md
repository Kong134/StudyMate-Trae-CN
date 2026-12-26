---
node: s11b
title: 输入捕获（标准库版）：测出信号的频率
type: practice
duration: 100
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：用 TIM3_CH1 捕获 PA6 上的上升沿；算出"两次捕获差多少个 1µs"；把差值换算成频率；用自己输出的 1kHz PWM 飞线回来自测；看到"频率为 0""乱跳""差十倍"时知道查哪。
:::

::: note 这一课不需要配合视频
原理（CCMR1/CCER 的每个位、捕获时序、16 位溢出的无符号减法）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 频率一直是 0——捕获中断没进，或者信号没接到 PA6。
- 频率乱跳几百 Hz——没滤波，或者用主循环读的瞬间值。
- 频率差十倍——预分频算错，计数单位不是 1µs。
- 只有第一次对，后面全错——没处理计数器溢出，或者第一次捕获没丢弃。

---

## 1. 输入捕获在做什么

普通定时器是"自己数数"。输入捕获是"**别人来了一个边沿，我把当前数到几记下来**"。

```
CNT:  0 → 1 → 2 → … → 999（上升沿）→ 记为 CCR1=999
     继续数 … → 1999（又一来上升沿）→ 记为 CCR1=1999

周期 = 1999 - 999 = 1000 个计数
```

如果每个计数是 1µs，那周期就是 1000µs，频率 = 1 / 1000µs = **1kHz**。

三个前提：

1. **计数单位要定好**：72MHz 经 72 分频 = 1MHz，即 1 个计数 = 1µs。
2. **两次捕获要做减法**：单看 `CCR1` 没有意义。
3. **溢出要处理**：16 位最多数到 65535，超过 65.5ms 的周期会绕回。

### 1.1 CCMR1：捕获通道用哪个脚、怎么滤波、要不要分频

`TIM3->CCMR1` 分两半：低 8 位管 **CH1**，高 8 位管 CH2。本课只用低 8 位，里面三个字段：

| 位 | 字段 | 本课的值 | 含义 |
| --- | --- | --- | --- |
| bit1～0 | `CC1S[1:0]` | `01` | `01` = IC1 接到 **TI1**（PA6）；`10` = 接 TI2（PA7）；`00` = 输出模式 |
| bit3～2 | `IC1PSC[1:0]` | `00` | 捕获预分频：`00` 每个边沿都捕获，`01` 每 2 个，`10` 每 4 个，`11` 每 8 个 |
| bit7～4 | `IC1F[3:0]` | `1111` | 输入数字滤波，`0x0F` = 以 fDTS/32 采样、连续 8 个点一致才认这个边沿 |

对应到标准库的三个字段：

| 结构体字段 | 写进哪个位 |
| --- | --- |
| `TIM_ICSelection = DirectTI` | `CC1S = 01` |
| `TIM_ICPrescaler = TIM_ICPSC_DIV1` | `IC1PSC = 00` |
| `TIM_ICFilter = 0x0F` | `IC1F = 1111` |

两点容易误解的地方：

- **`CC1S` 不是"选通道号"**：通道 1 就是通道 1，`CC1S` 决定它**从哪个输入脚取信号**（TI1 还是 TI2）。写成 `00` 时 CH1 变成输出比较，捕获功能整个消失。
- **`IC1PSC` 是"每几个边沿捕获一次"**，不是时钟分频。设成 `DIV2` 就变成每两个上升沿才记一次数，测出来的周期是真实的 2 倍，频率显示成一半——这就是"频率差一倍"的典型原因。

滤波 `0x0F` 的代价要知道：`1111` = 用 fDTS/32 采样、连续 **8 个点**一致才认这个边沿。fDTS 默认等于 72MHz（`CR1` 的 `CKD[1:0]=00`），一个采样点 32/72MHz ≈ 0.44µs，8 个点合计约 **3.5µs**。所以：

- 宽度小于 3.5µs 的毛刺会被整段忽略，不会被当成边沿；
- 反过来，**要找的信号高电平也必须撑过 3.5µs**，否则整个脉冲被滤掉。50% 占空比下，周期短到 7µs 左右（约 140kHz）就到极限了，再快必须把 `IC1F` 调小。

::: note 干净的方波为什么也开 0x0F
滤波给上升沿和下降沿带来的是**同样的 3.5µs 延迟**，测周期（两次上升沿相减）时两边抵消，读数不受影响；它挡掉的是导线上的窄毛刺和接触抖动。只有两种情况要调小：一是被测信号频率接近 140kHz 上限，二是要测很窄的单个脉冲（延迟会占掉脉冲本身）。
:::

### 1.2 CCER：使能捕获通道 + 选边沿

| 位 | 名字 | 本课的值 | 含义 |
| --- | --- | --- | --- |
| bit0 | `CC1E` | `1` | CH1 捕获使能。写 0 = 通道彻底关掉，`CCR1` 不再更新 |
| bit1 | `CC1P` | `0` | 捕获极性：`0` = **上升沿**捕获，`1` = 下降沿捕获 |

对应 `TIM_ICPolarity = TIM_ICPolarity_Rising` → `CC1P = 0`。

注意：`CC1E` 和 `CC1P` 跟 `CCMR1` 是两组独立的寄存器。**只配了 CCMR1 忘了 CC1E**，现象是"滤波、选脚全对，但 `CCR1` 永远是 0"。

### 1.3 捕获那一瞬间，硬件到底做了什么

```
          CNT  1234  1235  1236  ...
                       ↑ 上升沿到达
                       ① 硬件把 CNT 的值复制进 CCR1（同一时钟周期，不会读到"半个值"）
                       ② SR 的 CC1IF 位置 1
                       ③ 若 DIER 的 CC1IE = 1 → 产生中断请求送 NVIC
```

- 复制是**硬件原子动作**，所以 `CCR1` 里永远是一个完整、当时的计数值。
- 捕获**不会**停止计数，CNT 继续往下数，下一次边沿再复制一次。
- `CC1IF` 必须软件清除（`TIM_ClearITPendingBit`），否则出中断立刻又被拉回去。
- 中断函数里 `TIM_GetCapture1(TIM3)` 读的就是 `CCR1`。

### 1.4 为什么第一次捕获必须丢掉

`s_last` 初值是 0。第一次边沿到来时：

```
diff = cnt - 0 = 定时器从启动到现在数了多少个 µs
```

这个数跟信号周期**毫无关系**，取决于你上电后等了多久。不丢的话，第一行打印出来的频率是个荒谬值（可能是 15Hz，也可能是 500kHz），学生会以为代码坏了。

程序用一个 `s_first` 标志实现"第一次只记录、不算差值"。

### 1.5 16 位溢出：为什么无符号减法天然就对

CNT 和 `CCR1` 都只有 16 位，65535 之后回到 0。假设：

```
上一次捕获 s_last = 65000
这一次捕获 cnt    = 1000      （中间绕过了 65535 → 0）
```

真实间隔是 `(65535 - 65000) + 1 + 1000 = 1536` 个计数。代码里写的是

```c
diff = (uint16_t)(cnt - s_last);   /* 1000 - 65000 */
```

在 16 位无符号运算里 `1000 - 65000` 按模 65536 计算，结果正好是 **1536**——和真实值一致。这就是"无符号减法自动处理溢出"。

成立的前提只有一个：**两次捕获之间最多绕一圈**，即周期 < 65536 个计数（本课 = 65.5ms）。周期更长就必须另开更新中断统计溢出次数，用 `周期 = 溢出次数 × 65536 + diff` 算。

用 32 位 `int`/`int32_t` 存这个差值就错了：结果是 -64000 这个负数，换算频率直接崩（`int16_t` 虽会按模 65536 回绕成 1536，但那是实现定义行为，仍应直接用 `uint16_t` 差值）。

### 1.6 1MHz 是怎么来的：PSC = 71 与测频下限 15Hz

TIM3 挂在 **APB1** 上。APB1 被 2 分频跑 36MHz，但**分频系数不为 1 时定时器时钟自动 ×2**，所以 TIM3 的计数时钟是 **72MHz**。

$$\text{CNT 频率} = \frac{72\,\text{MHz}}{\text{PSC}+1} = \frac{72\,\text{MHz}}{71+1} = 1\,\text{MHz}$$

于是 **1 个计数 = 1µs**，`CCR` 的差值直接就是微秒数。这就是 `TIM_Prescaler = 72 - 1` 的全部理由（寄存器里存的是 `PSC`，实际分频是 `PSC+1`，所以永远要减 1）。

测频下限由 16 位计数长度决定：

$$f_{\min} = \frac{1\,000\,000\,\mu s/s}{65535\,\mu s} \approx 15.3\,\text{Hz}$$

要测更低频，只能让每个计数变长（加大 PSC，但那样 1 计数就不再是 1µs）或统计溢出。

上限不受 16 位限制，受**中断响应时间**限制：每次捕获要进一次中断（几微秒），信号周期短于这个量级就会漏边沿。

### 1.7 逐行讲 Capture_Init 与中断读数

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM3, ENABLE);
```
GPIOA 在 APB2（`RCC->APB2ENR` bit2），TIM3 在 APB1（`RCC->APB1ENR` bit1）。两个总线不要搞混，写错总线时钟就不开。

```c
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;   /* CNF=10, MODE=00 → GPIOA->CRL bit24~27 = 0x8 */
GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_6;
GPIO_Init(GPIOA, &GPIO_InitStructure);
```
PA6 用上拉输入：空闲电平确定为高，边沿才干净；这里**不能**配 `AF_PP`，那是输出模式。

```c
TIM_TimeBaseStructure.TIM_Prescaler = 72 - 1;   /* → PSC = 71 */
TIM_TimeBaseStructure.TIM_Period    = 65535;    /* → ARR = 65535，最晚溢出 */
TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;
TIM_TimeBaseInit(TIM3, &TIM_TimeBaseStructure);
```
`TIM_TimeBaseInit` 写 `TIM3->PSC`、`ARR`、`CR1`（计数方向）；它还会顺手产生一次更新事件把 PSC 立刻装入影子寄存器。

```c
TIM_ICInitStructure.TIM_Channel     = TIM_Channel_1;
TIM_ICInitStructure.TIM_ICPolarity  = TIM_ICPolarity_Rising;      /* CCER.CC1P = 0 */
TIM_ICInitStructure.TIM_ICSelection = TIM_ICSelection_DirectTI;   /* CCMR1.CC1S = 01 */
TIM_ICInitStructure.TIM_ICPrescaler = TIM_ICPSC_DIV1;             /* CCMR1.IC1PSC = 00 */
TIM_ICInitStructure.TIM_ICFilter    = 0x0F;                       /* CCMR1.IC1F = 1111 */
TIM_ICInit(TIM3, &TIM_ICInitStructure);                           /* 同时置 CCER.CC1E = 1 */
```
这一个函数同时写了 `CCMR1`（选脚、分频、滤波）和 `CCER`（使能、极性）两个寄存器。

```c
TIM_ITConfig(TIM3, TIM_IT_CC1, ENABLE);   /* → DIER bit1 CC1IE = 1 */
```
允许捕获事件产生中断。不写这句，`CCR1` 仍然会被硬件更新，但没人去读。

```c
NVIC_InitStructure.NVIC_IRQChannel = TIM3_IRQn;   /* TIM3 的通道号是 29 */
...
NVIC_Init(&NVIC_InitStructure);
```

```c
TIM_Cmd(TIM3, ENABLE);   /* → CR1 bit0 CEN = 1，计数器开始跑 */
```

中断里：

```c
if (TIM_GetITStatus(TIM3, TIM_IT_CC1) != RESET)   /* 读 SR 的 CC1IF */
{
    TIM_ClearITPendingBit(TIM3, TIM_IT_CC1);      /* 写 SR 的 CC1IF = 0 */
    Capture_OnEdge(TIM_GetCapture1(TIM3));        /* 读 CCR1 */
}
```
`CC1IF` 是**写 0 清除**（与 EXTI 的 `PR` 相反），标准库已经在 `TIM_ClearITPendingBit` 里处理好，自己手写千万不要用 `|=`。

---

## 2. 频率怎么算

$$\text{频率} = \frac{1\,000\,000}{\text{两次捕获之差}}$$

| 捕获差（µs） | 频率 |
| --- | --- |
| 1000 | 1kHz |
| 500 | 2kHz |
| 20000 | 50Hz（舵机信号） |
| 20 | 50kHz |

能测的最低频率受 16 位限制：65535µs ≈ **15Hz**。更低的频率要开溢出计数或用更大预分频。

---

## 3. 接线：自己的 PWM 飞线回自己

本课不需要外部信号源，用 s10b 的 PWM 自测，形成闭环：

<svg class="diagram" viewBox="0 0 460 240" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="输入捕获自测接线：PA0 输出 PWM，飞线到 PA6 捕获">
  <rect class="box" x="8" y="8" width="444" height="224" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">自测：PA0 输出 1kHz PWM，一根飞线接到 PA6</text>

  <rect class="box" x="20" y="56" width="150" height="120" rx="8"/>
  <text class="label" x="95" y="78" font-size="12" text-anchor="middle">STM32</text>
  <text class="sub" x="30" y="106" font-size="11">PA0（TIM2_CH1 输出）</text>
  <text class="sub" x="30" y="140" font-size="11">PA6（TIM3_CH1 捕获）</text>

  <path d="M170 102 C 240 102, 240 136, 170 136" fill="none" stroke="#2c3e50"/>
  <text class="sub" x="255" y="112" font-size="11">一根杜邦线</text>
  <text class="sub" x="255" y="130" font-size="11">PA0 → PA6</text>

  <text class="sub" x="20" y="200" font-size="11">串口应打印约 1000Hz；改 PWM 频率，读数跟着变</text>
</svg>

::: note 接线 2 步
1. **PA0**（PWM 输出）用杜邦线接到 **PA6**（捕获输入）；
2. 串口 TX/RX 按 s12b 接好，用来打印结果。
:::

::: warn 接错会看到什么
- **PA6 悬空**：频率显示 0，或者偶尔一个巨大值（噪声触发的假边沿）。
- **接到 5V 信号**：PA6 不是 5V 容忍脚，可能损坏。
- **接了但读到 500Hz 或 2kHz**：500Hz 说明测到的是**两倍周期**（漏了一个边沿，如 `DIV2` 预分频）；2kHz 说明测的是**半个周期**（在中断里翻转了 `CC1P`，或另一路通道同时也在捕获）。
:::

---

## 4. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| PA6 模式 | `GPIO_Mode_IPU` | 输入，空闲为高 | 配 `AF_PP`：引脚被输出占用，捕获不到 |
| `TIM_Prescaler` | `72 - 1` | 72MHz → 1MHz，1 计数 = 1µs | 忘记减 1：差 1.4%；写成 7200：频率差 100 倍 |
| `TIM_Period` | `65535` | 16 位满量程，尽量晚溢出 | 设太小：频繁溢出，周期算错 |
| `TIM_Channel` | `Channel_1` | PA6 对应 CH1 | 选 CH2：捕获的是 PA7 的边沿（重映射后才是 PB5） |
| `TIM_ICPolarity` | `Rising` | 测上升沿到上升沿的完整周期 | 选 `Falling`：也是完整周期，但相位不同；两只脚混用会错 |
| `TIM_ICSelection` | `DirectTI` | CH1 直接映射到 TI1 | 选 `IndirectTI`：捕获的是另一路 |
| `TIM_ICFilter` | `0x0F` | 数字滤波，滤掉毛刺 | 设 0：噪声导致频率乱跳 |
| `TIM_ITConfig` | `CC1` | 捕获事件要进中断 | 不配：`CCR1` 更新了但没人读 |
| 时间差计算 | `(uint16_t)(now - last)` | 无符号差，天然处理溢出 | 用 `now - last` 存 int：溢出后变负数 |
| 第一次捕获 | 丢弃 | 第一次的差值是"从 0 到当前"，无意义 | 不丢：第一次结果离谱 |

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `capture.h`、`capture.c` | `Hardware\` | TIM3_CH1 捕获配置 |
| `capture_app.h`、`capture_app.c` | `App\` | 算周期、算频率 |
| `pwm.h`、`pwm.c` | `Hardware\` | 自测用的 1kHz PWM（s10b 那套） |
| `usart.h`、`usart.c` | `Hardware\` | 打印频率（s12b 那套） |
| `stm32f10x_it.c` | `User\` | `TIM3_IRQHandler` |
| `main.c` | `User\` | 输出 PWM + 每 500ms 打印 |

::: warn 本课新用到的库文件：`stm32f10x_tim.c`、`stm32f10x_usart.c`
本课的 `TIM_ICInit`、`TIM_OC1Init` 在 `stm32f10x_tim.c` 里，`USART_Init` 等在 `stm32f10x_usart.c` 里。右键 `Library` 组 → `Add Existing Files` 把这两个挂进去（09b/10b/12b 已挂过的不用重复加），否则编译能过、链接报 `Undefined symbol`。
:::

::: warn 动手前先处理三个冲突
1. **MicroLIB**：本课用了 `printf`，魔术棒 → `Target` → 勾 **Use MicroLIB**，不勾程序会像卡住。
2. **`TIM3_IRQHandler` 只能有一份**：如果你还留着 09b 的定时器心跳，两课都写 `TIM3_IRQHandler` 会 `multiply defined`。做本课时先把 09b 的那段注掉。
3. **`delay.c` 用哪一版**：本课给的是空循环版 `Delay_ms`；若你已经做过 06b（SysTick 版 `tick.c`），工程里只能留一份 `Delay_ms`，右键 `System` 组移除 `delay.c`，改 `#include "tick.h"`。
:::

::: note 串口驱动是本课自带的
下面贴了完整的 `usart.c/.h`，不依赖 12b。但注意：**PA6 在 14b 里是 SPI1 的 MISO**，同一块板子做 SPI 实验时别同时接捕获，否则信号互相干扰。
:::

---

## 6. 完整代码

**文件：`Hardware\capture.h`**

```c
#ifndef __CAPTURE_H
#define __CAPTURE_H

#include "stm32f10x.h"

void Capture_Init(void);              /* PA6 / TIM3_CH1 上升沿捕获 */

#endif
```

**文件：`Hardware\capture.c`**

```c
#include "capture.h"

void Capture_Init(void)
{
    GPIO_InitTypeDef      GPIO_InitStructure;
    TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
    TIM_ICInitTypeDef     TIM_ICInitStructure;
    NVIC_InitTypeDef      NVIC_InitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM3, ENABLE);

    /* PA6：捕获输入脚，上拉，空闲为高 */
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_6;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    /* 72MHz / 72 = 1MHz：一个计数 = 1µs */
    TIM_TimeBaseStructure.TIM_Prescaler     = 72 - 1;
    TIM_TimeBaseStructure.TIM_Period        = 65535;
    TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
    TIM_TimeBaseStructure.TIM_CounterMode   = TIM_CounterMode_Up;
    TIM_TimeBaseStructure.TIM_RepetitionCounter = 0;
    TIM_TimeBaseInit(TIM3, &TIM_TimeBaseStructure);

    /* CH1：上升沿、直连、不分频、滤波 0x0F */
    TIM_ICInitStructure.TIM_Channel     = TIM_Channel_1;
    TIM_ICInitStructure.TIM_ICPolarity  = TIM_ICPolarity_Rising;
    TIM_ICInitStructure.TIM_ICSelection = TIM_ICSelection_DirectTI;
    TIM_ICInitStructure.TIM_ICPrescaler = TIM_ICPSC_DIV1;
    TIM_ICInitStructure.TIM_ICFilter    = 0x0F;
    TIM_ICInit(TIM3, &TIM_ICInitStructure);

    TIM_ITConfig(TIM3, TIM_IT_CC1, ENABLE);

    NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);
    NVIC_InitStructure.NVIC_IRQChannel                   = TIM3_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority        = 1;
    NVIC_InitStructure.NVIC_IRQChannelCmd                = ENABLE;
    NVIC_Init(&NVIC_InitStructure);

    TIM_Cmd(TIM3, ENABLE);
}
```

**文件：`App\capture_app.h`**

```c
#ifndef __CAPTURE_APP_H
#define __CAPTURE_APP_H

#include "stm32f10x.h"

void     Capture_OnEdge(uint16_t cnt);   /* 中断里调用 */
uint32_t Capture_GetFreqHz(void);        /* 主循环调用，返回最近一次频率 */

#endif
```

**文件：`App\capture_app.c`**

```c
#include "capture_app.h"

static volatile uint16_t s_last   = 0;
static volatile uint32_t s_period = 0;      /* 单位：µs */
static volatile uint8_t  s_ready  = 0;
static          uint8_t  s_first  = 1;      /* 第一次的差值不可信，丢掉 */

void Capture_OnEdge(uint16_t cnt)
{
    uint16_t diff;

    if (s_first)
    {
        s_first = 0;
        s_last  = cnt;
        return;
    }

    diff = (uint16_t)(cnt - s_last);   /* 无符号差，自动处理 65535 回绕 */
    s_last = cnt;

    if (diff != 0)
    {
        s_period = diff;
        s_ready  = 1;
    }
}

uint32_t Capture_GetFreqHz(void)
{
    uint32_t period;

    if (s_ready == 0)
    {
        return 0;
    }
    s_ready = 0;

    period = s_period;
    if (period == 0)
    {
        return 0;
    }
    return 1000000UL / period;    /* 1MHz 计数 → 1/µs */
}
```

**文件：`User\stm32f10x_it.c`**（在原有文件末尾追加）

```c
#include "stm32f10x_it.h"
#include "capture_app.h"

void TIM3_IRQHandler(void)
{
    if (TIM_GetITStatus(TIM3, TIM_IT_CC1) != RESET)
    {
        TIM_ClearITPendingBit(TIM3, TIM_IT_CC1);
        Capture_OnEdge(TIM_GetCapture1(TIM3));   /* 读出本次捕获值 */
    }
}
```

**文件：`Hardware\pwm.h`**

```c
#ifndef __PWM_H
#define __PWM_H

#include "stm32f10x.h"

void PWM_Init(void);                    /* PA0 / TIM2_CH1 */
void PWM_SetDuty(uint8_t percent);      /* 0~100 */

#endif
```

**文件：`Hardware\pwm.c`**

```c
#include "pwm.h"

void PWM_Init(void)
{
    GPIO_InitTypeDef        GPIO_InitStructure;
    TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
    TIM_OCInitTypeDef       TIM_OCInitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);

    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_AF_PP;
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_0;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    /* 72MHz / 720 / 100 = 1kHz */
    TIM_TimeBaseStructure.TIM_Prescaler     = 720 - 1;
    TIM_TimeBaseStructure.TIM_Period        = 100 - 1;
    TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
    TIM_TimeBaseStructure.TIM_CounterMode   = TIM_CounterMode_Up;
    TIM_TimeBaseStructure.TIM_RepetitionCounter = 0;
    TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);

    TIM_OCStructInit(&TIM_OCInitStructure);
    TIM_OCInitStructure.TIM_OCMode      = TIM_OCMode_PWM1;
    TIM_OCInitStructure.TIM_OutputState = TIM_OutputState_Enable;
    TIM_OCInitStructure.TIM_OCPolarity  = TIM_OCPolarity_High;
    TIM_OCInitStructure.TIM_Pulse       = 50;
    TIM_OC1Init(TIM2, &TIM_OCInitStructure);

    TIM_Cmd(TIM2, ENABLE);
}

void PWM_SetDuty(uint8_t percent)
{
    if (percent > 100) percent = 100;
    TIM_SetCompare1(TIM2, percent);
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

**文件：`System\delay.c`**（粗略，够打印间隔用）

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
#include "capture.h"
#include "capture_app.h"
#include "pwm.h"
#include "usart.h"
#include "delay.h"

int main(void)
{
    uint32_t freq;

    USART1_Init(115200);
    PWM_Init();          /* PA0 输出 1kHz */
    Capture_Init();      /* PA6 捕获 */

    printf("输入捕获自测：PA0 飞线到 PA6\r\n");

    while (1)
    {
        freq = Capture_GetFreqHz();
        if (freq != 0)
        {
            printf("频率 = %lu Hz\r\n", freq);
        }
        Delay_ms(500);
    }
}
```

::: note 为什么这样写（四个你可能想问的地方）
- **为什么要丢掉第一次捕获？** 上电时 `s_last` 是 0，第一次的差值等于当前计数值，跟信号周期毫无关系，不丢就会出现一个离谱的初始值。
- **为什么用 `(uint16_t)(cnt - s_last)`？** 16 位无符号减法在计数器回绕时结果仍然正确，等价于"处理了溢出"。用有符号就会出负数。
- **为什么在中断里只存数、主循环算频率？** 除法比较慢，放中断里会拖长中断时间；而且频率显示晚 500ms 无所谓。
- **为什么捕获脚要上拉？** 输入空闲时要有确定电平，否则噪声会造出假边沿。信号源是推挽输出时上拉也不会冲突。
:::

---

## 代码逐行讲：每个函数改了哪个寄存器

本课 6 个函数，分成"产信号"和"测信号"两条线。先看总表：

| 函数 | 一句话职责 | 真正动到的硬件 | 写错最先出现的现象 |
| --- | --- | --- | --- |
| `USART1_Init()` | 115200 打印 | `APB2ENR` bit2/14、`GPIOA->CRH`、`USART1->BRR/CR1` | 全是乱码或不打印 |
| `PWM_Init()` | PA0 输出 1kHz | `APB1ENR` bit0、`TIM2->PSC/ARR/CCMR1/CCER`、`CR1.CEN` | PA6 测不到边沿 |
| `Capture_Init()` | PA6 上升沿捕获 | `APB2ENR` bit2、`APB1ENR` bit1、`TIM3->PSC/ARR/CCMR1/CCER/DIER`、`NVIC->ISER` | 频率恒为 0 |
| `TIM3_IRQHandler()` | 读 `CCR1` 交给应用层 | `TIM3->SR` 的 `CC1IF`、`TIM3->CCR1` | 进一次后卡死 |
| `Capture_OnEdge()` | 算两次捕获之差 | 只读写 RAM | 第一次结果离谱 / 溢出错 |
| `Capture_GetFreqHz()` | 差值 → Hz | 不碰硬件 | 打印 0 或恒为同值 |

### `Capture_Init()`

| 做什么 | 对应寄存器 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| 开 GPIOA 时钟 | `RCC->APB2ENR` bit2 | 不开时钟，CRL 写了无效 | PA6 读到恒 0 |
| 开 TIM3 时钟 | `RCC->APB1ENR` bit1 | 同上 | 定时器完全不跑，`CEN` 写了无效 |
| PA6 上拉输入 | `GPIOA->CRL` bit24～27 = `0x8` | 空闲为高，边沿干净 | 浮空：噪声造出假边沿，频率乱跳 |
| 预分频 71 | `TIM3->PSC = 71` | 72MHz / 72 = 1MHz，1 计数 = 1µs | 写 7200：频率差 100 倍；忘减 1：差 1.4% |
| 自动重装 65535 | `TIM3->ARR = 65535` | 16 位满量程，尽量晚溢出 | 设小了：频繁溢出，差值全是错的 |
| 选输入脚 | `TIM3->CCMR1.CC1S = 01` | 把 IC1 接到 TI1（PA6） | 写 `00`：变成输出比较，捕获功能消失 |
| 捕获预分频 | `CCMR1.IC1PSC = 00` | 每个上升沿都捕获 | 写 `01`：每 2 个边沿捕获一次，频率显示一半 |
| 数字滤波 | `CCMR1.IC1F = 1111` | 滤掉 3.5µs 以内的毛刺 | 写 0：毛刺也算边沿，读数乱跳 |
| 上升沿 | `CCER.CC1P = 0` | 上升沿到上升沿 = 一个完整周期 | 混用两种极性：测出半个或两个周期 |
| 通道使能 | `CCER.CC1E = 1` | 不使能，`CCR1` 永不更新 | 其他全对，频率恒为 0 |
| 中断使能 | `TIM3->DIER.CC1IE = 1` | 捕获事件要通知 CPU | `CCR1` 在变，但没人读 |
| NVIC 通道 | `NVIC->ISER[0]` bit29 | TIM3 的通道号是 29 | 外设侧全对，函数不进 |
| 启动计数 | `TIM3->CR1.CEN = 1` | 不置位，CNT 停在 0 | 频率恒为 0 |

`TIM_ICInit` 一次就写完了 `CCMR1` 和 `CCER` 两个寄存器，所以上面四行（选脚、捕获预分频、滤波、极性/使能）都出自那一个函数调用。

### `TIM3_IRQHandler()` → `Capture_OnEdge()`

| 步骤 | 对应寄存器 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| `TIM_GetITStatus(TIM3, TIM_IT_CC1)` | 读 `TIM3->SR` 的 `CC1IF` | 确认是捕获事件，不是更新事件 | 不判断：更新中断也会走进来 |
| `TIM_ClearITPendingBit(...)` | `SR.CC1IF` **写 0** | CC1IF 是写 0 清除 | 手写成 `\|=`：清不掉，出中断立刻又进 |
| `TIM_GetCapture1(TIM3)` | 读 `TIM3->CCR1` | 硬件已经把当时的 CNT 存这儿了 | 在中断外读：读到的是新值，可能已过期 |
| `(uint16_t)(cnt - s_last)` | 纯 RAM 运算 | 16 位无符号减法自带溢出处理 | 用有符号：绕回后变负数 |
| `s_period = diff; s_ready = 1;` | 纯 RAM | 中断里只存不算 | 在中断里做除法/打印：拖长中断 |

### `Capture_GetFreqHz()`

```c
if (s_ready == 0) return 0;
s_ready = 0;
return 1000000UL / period;      /* 1MHz 计数 → 每个计数 1µs */
```

- **做什么**：把"周期是多少个 µs"换成"每秒多少个周期"。
- **对应寄存器**：没有，全在 RAM 里算。
- **为什么放主循环**：32 位除法要几十个时钟周期，放中断里会拖长中断；而显示晚 500ms 完全无所谓。
- **写错会怎样**：把 `s_ready` 清了却不读新值，会打印重复的旧频率。`1000000UL` 的 `UL` 去掉，在 32 位 `int` 的 ARM 上其实也不会溢出（1,000,000 和结果都在范围内）；保留 `UL` 是为了明确按无符号 32 位运算，避免移植到 16 位 `int` 平台时出问题。

### `PWM_Init()`

| 做什么 | 对应寄存器 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| 开 GPIOA / TIM2 时钟 | `APB2ENR` bit2、`APB1ENR` bit0 | 同上 | PA0 没有波形 |
| PA0 复用推挽 | `GPIOA->CRL` bit0～3 = `0xB` | 引脚交给片上外设驱动 | 配普通推挽：引脚不听定时器，恒定电平 |
| 720 分频 + ARR=99 | `TIM2->PSC = 719`、`ARR = 99` | 72MHz/720/100 = 1kHz | 算错一处频率就整倍数偏 |
| PWM1 模式 | `TIM2->CCMR1.OC1M = 110` | 计数值 < CCR 时输出高 | 模式错：占空比反相 |
| `TIM_Pulse = 50` | `TIM2->CCR1 = 50` | 50/100 = 50% 占空比 | 设成 100（=ARR+1）：输出恒高，没有边沿 |
| `TIM_Cmd(TIM2, ENABLE)` | `TIM2->CR1.CEN = 1` | 计数器开始跑 | PA0 一直是低电平 |

### `USART1_Init()` / `Delay_ms()`

- `USART1_Init` 动的是 `APB2ENR` bit2/bit14、`GPIOA->CRH`（PA9 复用推挽、PA10 上拉输入）、`USART1->BRR`（由 `PCLK2` 和波特率算出）和 `CR1`（`UE`、`TE`）。**波特率是用当前主频算的**，所以时钟必须先配好。
- `Delay_ms` 只做空循环 + `__NOP()`，不碰任何寄存器，精度靠经验值，只用来定打印间隔。

---

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 频率一直 0 | PA0 没飞到 PA6 / `TIM_Cmd` 没调用 | 在 `TIM3_IRQHandler` 打断点 |
| 频率约为实际一半 | `TIM_ICPrescaler` 设成了 `DIV2`（每两个边沿才捕获一次） | 改回 `TIM_ICPSC_DIV1` |
| 频率约为实际两倍 | 信号有毛刺，`ICFilter` 为 0 | 设 `0x0F` |
| 频率差 100 倍 | `Prescaler` 少除或多除 | 确认是 `72 - 1` |
| 数字乱跳 | 主循环直接读 `CCR1`，读到一半 | 只用中断里算好的结果 |
| 低于 15Hz 测不到 | 16 位溢出（65.5ms） | 增大预分频或开溢出计数 |
| 第一次结果离谱 | 没丢弃第一次捕获 | 加 `s_first` 标志 |
| 编译报 `TIM_ICInit` 未定义 | 没加 `stm32f10x_tim.c` | 检查 Library 组 |
| 编译报 `PWM_Init` 重复定义 | 工程里同时放了 s10b 的 `pwm.c` 和本课的 `pwm.c` | 只保留一份 |

::: note 编码器模式：为什么本课不写
编码器（EC11）用的是同一个 TIM3 的两个通道：`TIM_EncoderInterfaceConfig(TIM3, TIM_EncoderMode_TI12, ...)`，然后直接读 `TIM_GetCounter(TIM3)`——**正转加、反转减**。

它和输入捕获是"同一个定时器的两种用法"，写在一起会让代码和接线都变复杂。你先把手动捕获吃透，编码器在 s11（HAL 版）里会再讲一次，配置只差三行。
:::

---

## 8. 练习

::: exercise 练习 1：改测 2kHz
把自测信号改成 2kHz，要改哪两处？
:::
::: answer
1. `pwm.c` 里把 `TIM_Period` 改成 `50 - 1`（72MHz/720/50 = 2kHz）；
2. **同时把 `TIM_Pulse` 从 50 改成 25**。

第 2 步不能省：`CCR = 50 = ARR + 1` 时 PWM1 模式输出**恒为高**，没有下降沿也没有下一个上升沿，捕获端会一直读到 0。占空比 50% 对应 `CCR = 25`。

打印值应该从 1000 变成 2000 左右。
:::

::: exercise 练习 2：测 50Hz 舵机信号
舵机信号周期 20ms，用本课参数能测吗？
:::
::: answer
20ms = 20000µs，而 16 位最大 65535µs，**能测**（上限约 65.5ms，即最低 15Hz）。

但如果信号低于 15Hz，就必须：把 `TIM_Period` 保持 65535，另开更新中断统计溢出次数，周期 = 溢出次数 × 65536 + 差值。
:::

::: exercise 练习 3：为什么不能直接用 CCR1
主循环里直接 `freq = 1000000 / TIM_GetCapture1(TIM3);` 有什么问题？
:::
::: answer
两个问题：

1. `CCR1` 是**绝对值**不是周期，这样算出来的是"从启动到现在的时间"的倒数，不是信号频率；
2. 主循环可能在捕获更新的一瞬间读到"半个值"，得到一个完全错误的数。

正确做法：中断里算差值存起来，主循环只取结果。
:::

::: selfcheck 自检
- [ ] 我知道输入捕获记的是"边沿到来时的计数值"
- [ ] 我知道周期 = 两次捕获之差，单位由预分频决定
- [ ] 我知道 16 位捕获能测的最低频率约 15Hz
- [ ] 我知道第一次捕获必须丢弃
- [ ] 我知道无符号减法能天然处理计数溢出
- [ ] 我知道为什么频率计算不放在中断里
:::
