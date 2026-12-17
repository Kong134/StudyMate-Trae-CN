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

先看四个现象：

- 程序烧进去，LED 一动不动——中断根本没进去。
- 一上电 LED 就闪了一下，然后正常——使能前没清标志，白进了一次。
- 中断进了一次，主程序就再也不跑了——中断服务函数里没清标志，一直重复进。
- LED 闪得飞快，跟算的 1 秒差十倍——`PSC`/`ARR` 少写或多写一位（比如 720 写成 72）；只是"忘了减 1"几乎看不出差别（约 0.014%）。

---

## 1. 定时器凭什么能"定时"

上电后 `72MHz` 的时钟一直在给定时器送脉冲，定时器只做三件事：

1. **分频**：`PSC` 把 72MHz 除慢。`PSC = 7199` 就是除以 7200，得到 **10kHz**。
2. **计数**：`CNT` 每来一个脉冲加 1，从 0 数到 `ARR`。
3. **到顶**：数到 `ARR` 时清零重来，同时产生一个**更新事件**。

$$\text{中断周期} = \frac{PSC+1}{72\,000\,000}\times(ARR+1)$$

`PSC = 7199`、`ARR = 9999` 时：$\frac{7200\times10000}{72\,000\,000} = 1$ 秒 ✓

记忆点：**填进去的数 = 想要的次数 − 1**，因为计数器是从 0 开始数的。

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

::: warn 中断服务函数必须放在 `User\stm32f10x_it.c`
`TIM3_IRQHandler` 这个名字在启动文件 `startup_stm32f10x_md.s` 里已经注册好了。你自己在 `timer.c` 里再定义一个同名函数，编译会报 **multiply defined**；名字写错一个字母，就永远进不去（而且不报错）。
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

---

## 6. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 完全不进中断 | `NVIC_Init` 没配；或 `TIM_ITConfig` 没开；或 `TIM_Cmd` 没使能 | 在中断函数第一行加断点，看能不能停住 |
| 一上电多进一次 | 使能前没 `TIM_ClearFlag` | 在 `TIM_Cmd` 前补一句 |
| 进一次就再不出来，主程序卡死 | 中断里没清标志，CPU 一直重进 | 检查 `TIM_ClearITPendingBit` |
| 周期差 10 倍 | `PSC`/`ARR` 少写或多写一位，或单位算错 | 用公式重算一遍，注意 72MHz |
| 编译报 `multiply defined` | 中断函数在 `timer.c` 里也写了一份 | 只保留 `stm32f10x_it.c` 里那份 |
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
