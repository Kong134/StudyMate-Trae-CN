---
node: s9b
title: 定时器中断（标准库版）：PSC、ARR 与 1 秒心跳
type: practice
duration: 90
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：由目标时间反算 PSC 和 ARR；让 TIM3 每秒产生一次中断；在中断里翻转 LED；说出"进了中断出不来""一上电就进一次"分别是哪个配置错了。
:::

::: note 这一课不需要配合视频
原理（APB1 定时器为什么按 72MHz 计数、PSC/CNT/ARR/EGR/SR/DIER 怎么配合、NVIC 三个寄存器、中断从硬件标志到你的函数走哪条路）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 程序烧进去，LED 一动不动——中断根本没进去。
- 一上电 LED 就闪了一下，然后正常——使能前没清标志，白进了一次。
- 中断进了一次，主程序就再也不跑了——中断服务函数里没清标志，一直重复进。
- LED 闪得飞快，跟算的 1 秒差十倍——`PSC`/`ARR` 少写或多写一位（比如 720 写成 72）；只是"忘了减 1"几乎看不出差别（PSC 或 ARR 忘减 1 约 0.01%~0.014%）。

---

## 1. 定时器凭什么能"定时"

上电后 `72MHz` 的时钟一直在给定时器送脉冲，定时器只做三件事：

1. **分频**：`PSC` 把 72MHz 除慢。`PSC = 7199` 就是除以 7200，得到 **10kHz**。
2. **计数**：`CNT` 每来一个脉冲加 1，从 0 数到 `ARR`。
3. **到顶**：数到 `ARR` 时清零重来，同时产生一个**更新事件**。

$$\text{中断周期} = \frac{PSC+1}{72\,000\,000}\times(ARR+1)$$

`PSC = 7199`、`ARR = 9999` 时：$\frac{7200\times10000}{72\,000\,000} = 1$ 秒 ✓

记忆点：**填进去的数 = 想要的次数 − 1**，因为计数器是从 0 开始数的。

### 1.1 TIM3 挂在 APB1 上，为什么计数时钟是 72MHz

先看时钟树这条链（STM32F103 + 8MHz 晶振的标准配置）：

```
8MHz 晶振 ×9 = 72MHz   SYSCLK
        │
        ├─ AHB 预分频 = 1 ──→ HCLK = 72MHz
        │        │
        │        ├─ APB2 预分频 = 1 ──→ PCLK2 = 72MHz  （GPIOA/B/C、AFIO、TIM1；TIM8 仅大容量型号有）
        │        └─ APB1 预分频 = 2 ──→ PCLK1 = 36MHz  （TIM2~TIM4、USART2/3、I2C1/2；TIM5~7 仅大容量型号有）
```

参考手册 RCC 章节的规则是：

> 当 APB 预分频系数 **≠ 1** 时，该总线上的定时器时钟 = **PCLK × 2**；当预分频系数 **= 1** 时，定时器时钟 = PCLK。

于是：

| 定时器 | 挂在 | 总线时钟 PCLK | 计数时钟的来源 |
| --- | --- | --- | --- |
| TIM2/3/4（TIM5~7 仅大容量型号有） | APB1 | 36MHz | **72MHz**（PCLK1 × 2） |
| TIM1（TIM8 仅大容量型号有） | APB2 | 72MHz | 72MHz（APB2 不分频，×1） |

**为什么要 ×2**：定时器要把时间数得很细，如果跟着 36MHz 走，分辨率直接砍一半。ST 干脆给 APB1 上的定时器单独配了个倍频器，让它们在 36MHz 的总线上仍按 72MHz 计数。

**这不是猜的，工程里能验证**：按 72MHz 算出 `PSC = 7199`，示波器量翻转周期正好 1 秒；若按 36MHz 算成 `PSC = 3599`，量出来就是 0.5 秒。

::: warn 换个工程，这个 72MHz 可能不成立
`system_stm32f10x.c` 里 `RCC_CFGR` 的 `PPRE1` 决定 APB1 分频，本课工程是 `DIV2`（72MHz 主频的标准配置）。如果有人把主频改成 36MHz（HCLK 变了），**同样的 `PSC` 会得到不同的周期**——这是"代码一模一样、板子上时间不对"的隐形原因。注意：只把 APB1 从 /2 改成 /1，在 72MHz 主频下 PCLK1=72MHz、不再 ×2，定时器时钟仍是 72MHz，周期不变（但 PCLK1 超了 36MHz 上限）。用调试器看 `RCC->CFGR` 的 `PPRE1` 位，或调 `RCC_GetClocksFreq()` 确认。
:::

### 1.2 PSC / CNT / ARR 三个寄存器怎么配合

| 寄存器 | 位宽 | 管什么 | 库函数写它 |
| --- | --- | --- | --- |
| `TIM3_PSC` | 16 | 把输入时钟除 `(PSC+1)` | `TIM_Prescaler` |
| `TIM3_CNT` | 16 | 每来一个计数脉冲加 1 | 一般不直接写 |
| `TIM3_ARR` | 16 | 数到这里触发更新事件并回 0 | `TIM_Period` |
| `TIM3_CR1` | — | bit0 `CEN`：1 = 开始计数 | `TIM_Cmd` |
| `TIM3_EGR` | — | bit0 `UG`：软件强制产生一次更新事件 | `TIM_TimeBaseInit` 末尾 |
| `TIM3_SR` | — | bit0 `UIF`：更新事件标志（硬件置 1、软件写 0 清） | `TIM_GetFlagStatus` / `TIM_ClearFlag` |
| `TIM3_DIER` | — | bit0 `UIE`：允许更新事件申请中断 | `TIM_ITConfig` |

一次"到顶"的完整动作（上计数模式）：

1. `CNT` 每个计数脉冲加 1，一直加到等于 `ARR`；
2. 再来一个脉冲，`CNT` **回 0**（重新装载）；
3. 硬件把 `SR` 的 `UIF` 置 **1**——这是"我有事了"的旗子；
4. 若 `DIER` 的 `UIE = 1`，定时器把请求送到 NVIC；
5. **你（或库）必须手动把 `UIF` 写 0**，否则旗子一直举着，出了中断立刻又进。

两个容易踩的点：

- **`UIF` 不会自动清**。所以中断服务函数里必须 `TIM_ClearITPendingBit()`——"进一次就出不来"的全部原因就在这一句。
- **`PSC` 有影子寄存器**：写进去的值要等**下一个更新事件**才真正生效。`TIM_TimeBaseInit()` 末尾会写 `EGR = UG`，让参数立即装载、`CNT` 清零——副作用是 `UG` **也会把 `UIF` 置 1**。于是"一上电就白进一次中断"有了来源：要在 `TIM_ITConfig` 打开之前先 `TIM_ClearFlag()` 把它清掉。

### 1.3 为什么填进去的数是"次数 − 1"

`PSC` 本身是个从 0 数到 `PSC` 的分频计数器：`PSC = 0` 是 1 分频（不除），`PSC = 7199` 才是 7200 分频。`ARR` 同理：`CNT` 从 0 数到 `ARR`，一共 `ARR+1` 个数。

代入 `PSC = 7199`、`ARR = 9999`：

$$f_{中断} = \frac{72\,000\,000}{(7199+1)\times(9999+1)} = \frac{72\,000\,000}{7200\times 10000} = 1\,\text{Hz}$$

一个实用技巧：**先定计数频率，再定周期**。想让 `ARR` 直接等于"毫秒数"，就把计数频率定成 1kHz（`PSC = 72000−1`）；想让 `ARR` 等于"微秒数"，就定成 1MHz（`PSC = 72−1`，但 16 位 `ARR` 最大 65535，只够 65ms——这就是后面练习 2 那条路走不通的原因）。

---

## 2. 从中断产生到你的函数被调用

```
CNT 数到 ARR
   ↓
状态寄存器 SR 的 UIF 位置 1        （定时器说：我有事了）
   ↓
NVIC 检查这个中断是否被使能        （配置错了，这里就断了）
   ↓
CPU 跳到中断向量表里的 TIM3_IRQHandler
   ↓
你在函数里：判断标志 → 清标志 → 干活
```

三个必须都打开，少一个就"不进中断"：`TIM_ITConfig`（外设级）、`NVIC_Init`（内核级）、`TIM_Cmd`（启动计数）。

### 2.1 NVIC：几个寄存器决定"谁能打断我"

NVIC 是 Cortex-M3 内核里的中断控制器，地址固定在私有外设区 `0xE000E000` 附近：

| 寄存器 | 名字 | 怎么用 |
| --- | --- | --- |
| `NVIC_ISER` | Set-Enable | 写 1 使能对应中断。TIM3_IRQn = **29** → `NVIC->ISER[0] = 1 << 29` |
| `NVIC_ICER` | Clear-Enable | 写 1 关闭 |
| `NVIC_ISPR` / `NVIC_ICPR` | 挂起 / 解挂 | 软件强制触发一次中断（调试用） |
| `NVIC_IPR` | 优先级 | 每个中断占 1 字节，只有高 4 位有效 |

`NVIC_Init()` 在这两个寄存器上做的事（TIM3、抢占 1、子优先级 1、分组 2），等价于：

```c
NVIC->IP[29]  = 0x50;          /* 优先级字节：(抢占=01, 子=01) → 0b0101 << 4 */
NVIC->ISER[0] = (1 << 29);     /* 使能 TIM3 中断（ISER[0] 管 IRQ 0~31） */
```

**"分组 2"是什么意思**：Cortex-M3 的优先级字段只有 4 位，这 4 位怎么切成"抢占"和"子优先级"，由 `SCB->AIRCR` 的 `PRIGROUP` 决定。`NVIC_PriorityGroup_2` = **2 位抢占 + 2 位子优先级**：

| 分组 | 抢占位数 | 子优先级位数 | 抢占档数 | 子优先级档数 |
| --- | --- | --- | --- | --- |
| Group 0 | 0 | 4 | 1（不能嵌套） | 16 |
| Group 1 | 1 | 3 | 2 | 8 |
| **Group 2（本课）** | **2** | **2** | **4（0~3）** | **4（0~3）** |
| Group 3 | 3 | 1 | 8 | 2 |
| Group 4 | 4 | 0 | 16 | 1 |

两种优先级的区别，一句话记住：

- **抢占优先级**：数值小的可以**打断**正在执行的低抢占中断（真正的嵌套）。
- **子优先级**：只在**同时挂起**时决定谁先跑，**不能打断**。
- 抢占和子都一样时，**中断号小的先执行**（TIM3 = 29，比 USART1 = 37 靠前）。

本课只有一个中断，分组和优先级其实随便填都能跑；但以后加了串口、外部中断，**分组必须在整个工程里统一**（一般在 `main` 里只调一次），两个模块各调一次会互相覆盖。

### 2.2 从硬件到你的函数：完整的一条路

```
① CNT 数到 ARR 后回 0        →  TIM3->SR 的 UIF 置 1
② DIER.UIE == 1 吗            →  是：定时器把请求送到 NVIC 的 TIM3 通道（IRQ 29）
③ NVIC_ISER 的 bit29 == 1 吗  →  是：该中断被标记为挂起
④ 当前优先级允许吗            →  是：抢占 CPU
⑤ CPU 查中断向量表            →  0x08000000 + (16 + 29)×4 = 0x080000B4
                                这个地址里存的，就是 TIM3_IRQHandler 的入口地址
⑥ 压栈 R0~R3/R12/LR/PC/xPSR，跳到该地址
⑦ 你的函数里：判断标志 → 清标志 → 干活
⑧ 函数返回（BX LR，LR 里是特殊值 EXC_RETURN）→ 自动出栈，回到被打断的地方
```

第 ⑤ 步是很多人想不通的地方，展开说：

- 中断向量表就是**一张函数地址表**，放在 Flash 最开头 `0x0800_0000`（启动时 `SCB->VTOR` 指向它）。
- 表的前 16 项是内核异常（栈顶、Reset、NMI…SysTick），外设中断从第 16 项开始排，每项 4 字节，所以 `TIM3_IRQn = 29` 落在 `0x0800_0000 + (16 + 29)×4 = 0x0800_00B4`。
- 这张表是谁填的？**启动文件 `startup_stm32f10x_md.s`**。里面有一行 `DCD TIM3_IRQHandler`，把符号名写死在表里。
- 启动文件还给 `TIM3_IRQHandler` 提供了一个**弱定义（`[WEAK]`）**，内容是一个"原地跳转"的死循环。你不写，链接器就用它；你写了同名函数，你的版本**覆盖**它。
- 所以：
  - 名字必须**一字不差**：写成 `TIM3_IRQhandler` 编译能过，但链接的是启动文件里的死循环 → **不进中断、程序像卡死**，而且一个报错都没有；
  - 名字不能定义两次：`timer.c` 和 `stm32f10x_it.c` 各写一份 → **multiply defined**。

---

## 3. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `TIM_Prescaler` | `7200 - 1` | 72MHz → 10kHz，方便算 | 差 10 倍/100 倍，闪得飞快或几乎不动 |
| `TIM_Period` | `10000 - 1` | 10kHz 数 10000 次 = 1 秒 | 同上，周期不对 |
| `TIM_CounterMode` | `Up` | 0 数到 ARR 就清零，最直观 | 用中央对齐是上下都数，周期约变两倍 |
| `TIM_ITConfig` | `TIM_IT_Update` | 允许"更新"事件产生中断 | 不写：永远不进中断 |
| `NVIC_IRQChannel` | `TIM3_IRQn` | TIM3 的编号写错就跳到别的函数 | 不写：不进中断；写错：进错函数 |
| 使能前 `TIM_ClearFlag` | 清一次 | 防止一启动就带着旧标志进去 | 一上电多进一次中断 |
| `TIM_Cmd` | `ENABLE` | 不启动，计数器不动 | 完全不进中断 |

::: note 本课不用接线
实验直接用 s3b 接好的外接 LED（PB0）。看不到灯就回 s3b 检查接线，本课不再重复。
:::

---

## 4. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `timer.h` | `Hardware\` | 定时器驱动接口 |
| `timer.c` | `Hardware\` | 时基 + 中断使能 + NVIC + 启动 |
| `timer_app.h`、`timer_app.c` | `App\` | "每秒翻灯"这个业务 |
| `stm32f10x_it.c` | `User\` | 中断服务函数（**中断入口固定放这里**） |
| `led.c/.h` | `Hardware\` | s3b 的驱动，本课要用 |
| `main.c` | `User\` | 只做初始化，主循环空转 |

::: warn 本课新用到的库文件：`stm32f10x_tim.c`
s2b 的 `Library` 组只有 `gpio.c`、`rcc.c`、`misc.c`。本课用到的 `TIM_TimeBaseInit`、`TIM_ITConfig`、`TIM_Cmd` 都在 `stm32f10x_tim.c` 里，右键 `Library` 组 → `Add Existing Files` 把它挂进去；不挂的话编译能过、链接报 `Undefined symbol TIM_TimeBaseInit`。
:::

::: warn 中断服务函数建议统一放在 `User\stm32f10x_it.c`
`TIM3_IRQHandler` 这个名字在启动文件 `startup_stm32f10x_md.s` 里是弱定义。只在一个 `.c` 里定义它（放 `stm32f10x_it.c` 或 `timer.c` 都行）都能覆盖弱定义；如果两个文件各写一份，链接才会报 **multiply defined**。统一放 `stm32f10x_it.c` 是工程惯例，方便查找。名字写错一个字母，就永远进不去（而且不报错）。
:::

---

## 5. 完整代码

**文件：`Hardware\timer.h`**

```c
#ifndef __TIMER_H
#define __TIMER_H

#include "stm32f10x.h"

void Timer3_Init_1s(void);   /* TIM3：每 1 秒一次更新中断 */

#endif
```

**文件：`Hardware\timer.c`**

```c
#include "timer.h"

void Timer3_Init_1s(void)
{
    TIM_TimeBaseInitTypeDef TIM_TimeBaseInitStructure;
    NVIC_InitTypeDef        NVIC_InitStructure;

    /* 1. TIM3 挂在 APB1 上 */
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM3, ENABLE);

    /* 2. 时基：72MHz / 7200 = 10kHz，再数 10000 次 = 1 秒 */
    TIM_InternalClockConfig(TIM3);

    TIM_TimeBaseInitStructure.TIM_ClockDivision     = TIM_CKD_DIV1;
    TIM_TimeBaseInitStructure.TIM_CounterMode       = TIM_CounterMode_Up;
    TIM_TimeBaseInitStructure.TIM_Period            = 10000 - 1;  /* ARR */
    TIM_TimeBaseInitStructure.TIM_Prescaler         = 7200 - 1;   /* PSC */
    TIM_TimeBaseInitStructure.TIM_RepetitionCounter = 0;
    TIM_TimeBaseInit(TIM3, &TIM_TimeBaseInitStructure);

    /* 3. 先清一次标志，再开中断：否则一启动就白进一次 */
    TIM_ClearFlag(TIM3, TIM_FLAG_Update);
    TIM_ITConfig(TIM3, TIM_IT_Update, ENABLE);

    /* 4. NVIC：把 TIM3 中断交给 CPU */
    NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);
    NVIC_InitStructure.NVIC_IRQChannel                   = TIM3_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority        = 1;
    NVIC_InitStructure.NVIC_IRQChannelCmd                = ENABLE;
    NVIC_Init(&NVIC_InitStructure);

    /* 5. 启动计数器 */
    TIM_Cmd(TIM3, ENABLE);
}
```

**文件：`App\timer_app.h`**

```c
#ifndef __TIMER_APP_H
#define __TIMER_APP_H

void Timer3_1s_Task(void);   /* 由中断服务函数每秒调用一次 */

#endif
```

**文件：`App\timer_app.c`**

```c
#include "timer_app.h"
#include "led.h"

void Timer3_1s_Task(void)
{
    static uint32_t sec = 0;

    sec++;
    if (sec % 2 == 0)
        LED_On();      /* 偶数秒亮 */
    else
        LED_Off();     /* 奇数秒灭 */
}
```

**文件：`User\stm32f10x_it.c`**（在原有文件末尾追加，别新建同名文件）

```c
#include "stm32f10x_it.h"
#include "timer_app.h"

/* 中断入口名必须和启动文件完全一致：TIM3_IRQHandler */
void TIM3_IRQHandler(void)
{
    if (TIM_GetITStatus(TIM3, TIM_IT_Update) == SET)   /* 确认是"更新"事件 */
    {
        TIM_ClearITPendingBit(TIM3, TIM_IT_Update);   /* 先清标志，否则会一直重进 */
        Timer3_1s_Task();                              /* 干活：一秒翻一次灯 */
    }
}
```

**文件：`Hardware\led.h`**

```c
#ifndef __LED_H
#define __LED_H

#include "stm32f10x.h"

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

    RCC_APB2PeriphClockCmd(LED_RCC, ENABLE);

    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_Out_PP;
    GPIO_InitStructure.GPIO_Pin   = LED_PIN;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(LED_PORT, &GPIO_InitStructure);

    GPIO_ResetBits(LED_PORT, LED_PIN);
}

void LED_On(void)  { GPIO_SetBits(LED_PORT, LED_PIN); }
void LED_Off(void) { GPIO_ResetBits(LED_PORT, LED_PIN); }

void LED_Toggle(void)
{
    uint8_t level = GPIO_ReadOutputDataBit(LED_PORT, LED_PIN);
    GPIO_WriteBit(LED_PORT, LED_PIN, (BitAction)(1 - level));
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "led.h"
#include "timer.h"

int main(void)
{
    LED_Init();
    Timer3_Init_1s();     /* 打开后，中断自己每秒来一次 */

    while (1)
    {
        /* 主循环空着：灯的事全交给中断了 */
    }
}
```

::: note 为什么这样写（四个你可能想问的地方）
- **为什么 `main` 里 `while(1)` 是空的？** 定时靠硬件计数，不靠主程序循环；主循环空着正好说明"活是中断干的"。
- **为什么中断里只翻灯，不写 `Delay_ms`？** 中断执行期间主程序被冻结，延时 500ms 就等于主程序卡 500ms。中断里只做"记账 + 一个动作"，耗时越短越好。
- **为什么 `TIM_GetITStatus` 和 `TIM_ClearITPendingBit` 两个都要？** 判断是为了确认"是更新事件"（同一个中断号可能对应多种事件）；清除是为了告诉硬件"这次我处理过了"。
- **为什么中断函数不写在 `timer.c` 里？** 名字是启动文件定的，多个文件都定义就会重定义报错；放在 `stm32f10x_it.c` 是工程惯例，一眼能找到全部中断入口。
:::

## 代码逐行讲：每个函数改了哪个寄存器

先看总表，再逐句拆：

| 标准库调用 | 实际动作 | 对应寄存器 |
| --- | --- | --- |
| `RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM3, ENABLE)` | `APB1ENR` 的 bit1 置 1 | `RCC->APB1ENR` |
| `TIM_InternalClockConfig(TIM3)` | `SMCR` 的 `SMS = 000`，选内部时钟 | `TIM3->SMCR` |
| `TIM_TimeBaseInit(TIM3, &结构体)` | 写 `PSC`、`ARR`、`CR1`（方向/分频），末尾写 `EGR = UG` | `TIM3->PSC / ARR / CR1 / EGR` |
| `TIM_ClearFlag(TIM3, TIM_FLAG_Update)` | 把 `SR` 的 `UIF` 写 0 | `TIM3->SR` |
| `TIM_ITConfig(TIM3, TIM_IT_Update, ENABLE)` | 把 `DIER` 的 `UIE` 置 1 | `TIM3->DIER` |
| `NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2)` | `SCB->AIRCR` 的 `PRIGROUP` 写 5（`NVIC_PriorityGroup_2` 的值是 `0x500`） | `SCB->AIRCR`（`0xE000ED0C`） |
| `NVIC_Init(&结构体)` | 写 `NVIC->IP[29]`、`NVIC->ISER[0]` | `0xE000E400` / `0xE000E100` |
| `TIM_Cmd(TIM3, ENABLE)` | 把 `CR1` 的 `CEN` 置 1 | `TIM3->CR1` |
| `TIM_GetITStatus(TIM3, TIM_IT_Update)` | 读 `SR` 的 `UIF`，并核对 `DIER` 的 `UIE` | `TIM3->SR` / `TIM3->DIER` |
| `TIM_ClearITPendingBit(TIM3, TIM_IT_Update)` | 把 `SR` 的 `UIF` 写 0 | `TIM3->SR` |

### 第 1 句：`RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM3, ENABLE)`

```c
RCC->APB1ENR |= (1 << 1);   /* bit1 = TIM3EN */
```

- TIM2~TIM7 全挂在 **APB1**，所以用 `APB1ENR`（不是 `APB2ENR`，那是 GPIO 用的）。
- 用 `|=` 而不是 `=`：`APB1ENR` 里还开着 USART2、I2C 等别的位。
- 不开会怎样：后面写 `PSC`/`ARR`/`CR1` 全部无效，定时器永远不动，中断一次都不来。

### 第 2 句：`TIM_InternalClockConfig(TIM3)`

```c
TIM3->SMCR &= ~0x7;    /* SMS = 000：内部时钟模式（CK_INT） */
```

- 它把从模式控制寄存器 `SMCR` 的低 3 位清零，等于"用内部时钟，别听外部触发"。
- 上电后这本来就是默认值，所以这一句是**保险**：如果你以后配过编码器模式、外部时钟模式，它会帮你复位回来。删掉这行，本课功能不变。

### 第 3~5 句：填时基结构体 + `TIM_TimeBaseInit`

```c
TIM_TimeBaseInitStructure.TIM_ClockDivision     = TIM_CKD_DIV1;      /* CR1.CKD = 00 */
TIM_TimeBaseInitStructure.TIM_CounterMode       = TIM_CounterMode_Up;/* CR1.DIR = 0 */
TIM_TimeBaseInitStructure.TIM_Period            = 10000 - 1;         /* ARR = 9999 */
TIM_TimeBaseInitStructure.TIM_Prescaler         = 7200 - 1;          /* PSC = 7199 */
TIM_TimeBaseInitStructure.TIM_RepetitionCounter = 0;                 /* TIM3 没有这个寄存器 */
TIM_TimeBaseInit(TIM3, &TIM_TimeBaseInitStructure);
```

`TIM_TimeBaseInit` 内部真正动的寄存器只有四个：

| 语句作用 | 寄存器动作 |
| --- | --- |
| 装周期 | `TIM3->ARR = 9999` |
| 装分频 | `TIM3->PSC = 7199` |
| 装方向、时钟分频 | `TIM3->CR1`（`DIR`、`CMS`、`CKD` 位） |
| 立即生效 | `TIM3->EGR = UG`（`UG = 1`） |

几个"为什么"：

- **`TIM_RepetitionCounter` 填 0 是无害的**：重复计数器 `RCR` 只有高级定时器（TIM1，以及大容量型号的 TIM8）有，TIM3 根本没有这个寄存器，写了也不会生效。
- **`TIM_ClockDivision = DIV1` 是给输入滤波和死区用的**，跟计数频率**没关系**。很多人以为填 `DIV2` 会让时间减半，其实是把 `PSC` 和它搞混了。
- **`EGR = UG` 这一句带来了三个副作用**：① 让刚写的 `PSC` 立即装入影子寄存器（否则要等第一个更新事件才生效）；② 把 `CNT` 清 0；③ **顺带把 `SR` 的 `UIF` 置 1**。第 ③ 条就是下一句 `TIM_ClearFlag` 存在的理由。

### 第 6 句：`TIM_ClearFlag(TIM3, TIM_FLAG_Update)`

```c
TIM3->SR = ~TIM_FLAG_Update;   /* 给 UIF 写 0（其余位写 1，是"不改变"的意思） */
```

- 等价效果就是"把 `EGR = UG` 留下的那面旗子先降下来"。
- **顺序很关键**：必须在 `TIM_ITConfig` **之前**清。如果反过来，先开 `UIE` 再清，中间那一瞬间硬件可能已经进了一次中断——现象就是"一上电 LED 多闪一下"。
- `SR` 是"rc_w0"型寄存器：**写 0 才清，写 1 没影响**。所以标准库用的是 `=` 加取反，而不是 `&=` 清位。

### 第 7 句：`TIM_ITConfig(TIM3, TIM_IT_Update, ENABLE)`

```c
TIM3->DIER |= TIM_IT_Update;   /* UIE = bit0 = 1 */
```

- 这是"外设级开关"：只有 `UIE = 1`，`UIF` 才会变成送给 NVIC 的中断请求；`UIE = 0` 时 `UIF` 照样会置 1（可以轮询查询），但**不会产生中断**。
- 不写这一句：`TIM_Cmd` 之后计数器照跑、`UIF` 照置位，但 CPU 永远不知道 → "完全不进中断"的一种。
- 注意它只管"更新事件"，TIM3 还有触发、捕获等事件，各有自己的使能位（`TIE`、`CC1IE` 等）。

### 第 8 句：`NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2)`

```c
SCB->AIRCR = 0x05FA0000 | (5 << 8);   /* PRIGROUP=5（NVIC_PriorityGroup_2 = 0x500）；高 16 位 0x05FA 是"写钥匙" */
```

- 它改的是**内核**的 `SCB->AIRCR`（`PRIGROUP` 位，bit10~8），不是 NVIC 也不是定时器。整个芯片只有一个优先级分组，所以**全工程只该调一次**。
- 分组 2 = 2 位抢占 + 2 位子优先级，含义见 2.1 节。
- 调两次会怎样：后调的覆盖先调的。A 模块按 4 位抢占算、B 模块以为只有 2 位，优先级数值就对不上，会出现"该被打断的没被打断"。

### 第 9~11 句：填 NVIC 结构体 + `NVIC_Init`

```c
NVIC_InitStructure.NVIC_IRQChannel                   = TIM3_IRQn;   /* 29 */
NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;           /* 抢占 = 1 */
NVIC_InitStructure.NVIC_IRQChannelSubPriority        = 1;           /* 子优先级 = 1 */
NVIC_InitStructure.NVIC_IRQChannelCmd                = ENABLE;
NVIC_Init(&NVIC_InitStructure);
```

`NVIC_Init` 内部：

```c
NVIC->IP[29]  = 0x50;          /* (抢占1 << 2 | 子1) << 4 */
NVIC->ISER[0] = (1 << 29);     /* Cmd = ENABLE 时才写；DISABLE 时写 ICER */
```

- `TIM3_IRQn` 是 `stm32f10x.h` 里的枚举，值 **29**，必须用这个名字，别手写数字。
- 写 `ENABLE` 就是把 `ISER` 对应位置 1——这是"内核级开关"，和 `DIER` 的外设级开关是**串联**的，任一为 0 都不进中断。
- 优先级填 `1/1` 在本课没有任何实际影响（只有它一个中断），但养成"不要全填 0"的习惯：以后加中断时，0 通常留给最紧急的那个。

### 第 12 句：`TIM_Cmd(TIM3, ENABLE)`

```c
TIM3->CR1 |= 0x01;    /* CEN = 1 */
```

- `CEN` 是总闸。前面所有配置都只是"摆好姿势"，这一句之后 `CNT` 才开始跑。
- 它通常放在**最后**：如果先启动再去配 NVIC，计数器可能已经数到 `ARR`、`UIF` 已置位，等你打开 NVIC 就立刻补进一次中断（又是"一上电多闪一下"）。

### 中断服务函数 `TIM3_IRQHandler` 逐行

```c
void TIM3_IRQHandler(void)
{
    if (TIM_GetITStatus(TIM3, TIM_IT_Update) == SET)
    {
        TIM_ClearITPendingBit(TIM3, TIM_IT_Update);
        Timer3_1s_Task();
    }
}
```

| 行 | 干了什么 | 对应寄存器 | 写错会怎样 |
| --- | --- | --- | --- |
| 函数名 `TIM3_IRQHandler` | 让链接器把向量表里 TIM3 那一条指向你（`TIM3_IRQn = 29`，排在第 16 + 29 = 45 项） | 无（该项在 Flash `0x0800_00B4`） | 拼错一个字母 → 用启动文件的死循环 → 不进中断、像卡死 |
| `TIM_GetITStatus(...) == SET` | 读 `SR.UIF`，并确认 `DIER.UIE` 是开着的 | `TIM3->SR`、`TIM3->DIER` | 不判断直接干活：将来这个中断号有多个事件源时会误处理 |
| `TIM_ClearITPendingBit(...)` | 给 `SR.UIF` 写 0，把旗子降下来 | `TIM3->SR` | **不写 → 出了中断马上又进，主程序完全卡死** |
| `Timer3_1s_Task()` | 真正的业务：翻灯 | 间接改 `GPIOB->BSRR/BRR` | 在这里写 `Delay_ms()` → 主程序每秒被冻结那么久 |

注意清除和干活的**先后**：本课是"先清后干"。也可以"先干后清"，只要本次中断里没有别的东西会再次置位 `UIF`，两种都行；但如果中断里有耗时操作，先清能让"下一次中断"不至于在干活期间又挂上一次。

### `Timer3_1s_Task()` 为什么用 `static`

```c
static uint32_t sec = 0;
sec++;
if (sec % 2 == 0) LED_On(); else LED_Off();
```

- 这个函数**每次中断被调用一次**，函数返回后局部变量会消失，所以必须用 `static` 把 `sec` 存到静态区，才能跨调用累加。
- `sec` 是 32 位，每秒加 1，约 136 年才溢出，不用管。
- 它只做两件事：改一个整数、写一次 GPIO（`BSRR`/`BRR`），总耗时微秒级——这才符合"中断里只做短动作"的原则。

## 6. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 完全不进中断 | `NVIC_Init` 没配；或 `TIM_ITConfig` 没开；或 `TIM_Cmd` 没使能 | 在中断函数第一行加断点，看能不能停住 |
| 一上电多进一次 | 使能前没 `TIM_ClearFlag` | 在 `TIM_ITConfig` / `NVIC_Init` 之前、紧跟 `TIM_TimeBaseInit` 补 `TIM_ClearFlag` |
| 进一次就再不出来，主程序卡死 | 中断里没清标志，CPU 一直重进 | 检查 `TIM_ClearITPendingBit` |
| 周期差 10 倍 | `PSC`/`ARR` 少写或多写一位，或单位算错 | 用公式重算一遍，注意 72MHz |
| 编译报 `multiply defined` | 中断函数在 `stm32f10x_it.c` 和 `timer.c` 里各写了一份（只写一份不会报） | 只保留 `stm32f10x_it.c` 里那份 |
| 编译通过但进不去中断 | 函数名拼错（比如 `TIM3_IRQhandler`） | 对照启动文件里的名字逐字母核 |
| 主程序明显变卡 | 中断里做了耗时操作（延时、打印） | 把耗时逻辑挪回主循环，用标志位通知 |

---

## 7. 练习

::: exercise 练习 1：改成 500ms
PSC、ARR 怎么填？
:::
::: answer
`PSC = 7200 - 1`（仍 10kHz），`ARR = 5000 - 1`。10kHz 数 5000 次 = 0.5 秒。
:::

::: exercise 练习 2：改成 2 秒
要求保持"每 1µs 一个计数脉冲"的习惯，怎么改？
:::
::: answer
`PSC = 72 - 1`（72MHz → 1MHz，即 1µs 一个脉冲），`ARR = 2000000 - 1`（数 200 万次 = 2 秒）。

注意 `ARR` 是 16 位的，最大 65535，**2000000 装不下**——所以这条路走不通，必须把 PSC 调大。改用 `PSC = 7200 - 1`（10kHz），`ARR = 20000 - 1`。这也解释了为什么大延时必须靠 PSC 分频。
:::

::: exercise 练习 3：为什么不能在中断里延时
同学在 `TIM3_IRQHandler` 里写了 `Delay_ms(500)`。会出现什么？
:::
::: answer
主程序每 1 秒被冻结 500ms，按键反应明显迟钝、串口丢数据；如果还有更高优先级中断，系统会乱。

中断里只做"置标志 + 翻转 GPIO"这类微秒级动作，耗时的事留给主循环。
:::

::: selfcheck 自检
- [ ] 我能由目标时间反算出 PSC 和 ARR，并知道都要减 1
- [ ] 我知道进中断要同时满足：`TIM_ITConfig`、`NVIC_Init`、`TIM_Cmd`
- [ ] 我知道中断里必须先清标志，否则会反复重进
- [ ] 我知道中断服务函数名必须和启动文件一致，且只能定义一次
- [ ] 我能说出为什么 `main` 的 `while(1)` 可以是空的
- [ ] 我知道 16 位 ARR 最大 65535，大延时要靠 PSC
:::
