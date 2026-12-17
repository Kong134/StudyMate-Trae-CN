---
node: s6b
title: SysTick 精准延时（标准库版）：别再靠空循环
type: practice
duration: 90
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：用 SysTick 做出准确的 1µs/1ms 延时；用 1ms 节拍让两个灯以不同频率闪烁而互不影响；说清"空循环延时为什么不准""为什么延时不能和节拍共用 SysTick"。
:::

先看四个现象：

- 串口打印间隔写着 1 秒，实际差 10% 以上——空循环延时不准。
- 换主频或开优化后，延时全乱——空循环次数是按 72MHz 估的。
- 两个灯想用不同频率闪，写出来总是互相拖慢——用了阻塞延时。
- 加了 SysTick 节拍后，`Delay_us` 变得时快时慢——两者抢同一个计数器。

---

## 1. 空循环为什么不准

s2b 里的 `Delay_us` 是"执行 72 次空循环"：

```c
for (i = 0; i < 72; i++) { __NOP(); }
```

不准的原因有三个：

1. **一次循环不等于一个时钟**：循环本身有判断、跳转，实际指令数不是 1。
2. **编译器会优化**：开 `-O2` 后，空循环可能被直接删掉。
3. **中断会插队**：延时期间来个中断，时间就变长了。

**SysTick 是硬件计数器**，数的是真实时钟，不受上面三点影响。

---

## 2. SysTick 是什么

Cortex-M3 内核里自带的一个 **24 位递减计数器**，专为"定时"设计：

| 寄存器 | 作用 |
| --- | --- |
| `LOAD` | 重装值，数到 0 后自动装回 |
| `VAL` | 当前值，写任意值可清零 |
| `CTRL` | bit0 使能、bit1 中断、bit2 时钟源（1=HCLK，0=HCLK/8）、bit16 计数到 0 标志 |

72MHz 下要 1µs，就数 72 次。**寄存器填的值 = 次数 − 1**，所以 `LOAD = 72 - 1 = 71`。

24 位的上限：一次最多数 16,777,215 次，72MHz 下约 **233ms**。所以毫秒级延时不能一次数完，要循环。

---

## 3. 路线 A：轮询式精准延时

```c
void Delay_us(uint32_t us)
{
    uint32_t i;

    SysTick->LOAD = 72 - 1;        /* 72MHz 下 72 次 = 1µs */
    SysTick->VAL  = 0;
    SysTick->CTRL = 1;             /* 使能，时钟源 HCLK，不开中断 */

    for (i = 0; i < us; i++)
    {
        while ((SysTick->CTRL & (1 << 16)) == 0)   /* 等 COUNTFLAG */
        {
        }
    }

    SysTick->CTRL = 0;             /* 用完关掉，把计数器还给别人 */
}
```

`Delay_ms(ms)` 就是循环 `1000 × ms` 次，或者干脆用下面的节拍实现。

::: warn 路线 A 有个硬限制
每次延时都要重写 `LOAD` 和 `VAL`。如果你**同时**用 SysTick 做 1ms 节拍中断，延时会把节拍打乱，节拍又会把延时拉长——**两者不能共用**。

要用节拍，延时就得换个定时器（TIM2 等）；要简单，就用下面路线 B。
:::

---

## 4. 路线 B：1ms 节拍 + 非阻塞（本课主线）

思路：SysTick 每 1ms 中断一次，中断里只把计数加 1。主循环不问"过了多久"，而是问"到点了吗"：

```
中断：s_tick_ms++           （每 1ms，几微秒就返回）
主循环：if (现在 - 上次 >= 500) { 翻转; 上次 = 现在; }
```

好处：主循环**从不阻塞**，想同时跑几个节奏就写几个"上次时间"。

| 对比 | 阻塞延时 | 节拍轮询 |
| --- | --- | --- |
| 写法 | `Delay_ms(500)` | 比较时间差 |
| 同时做两件事 | 做不到 | 想加几个加几个 |
| 响应按键 | 最多等 500ms | 随时响应 |
| 精度 | 依赖计数器 | 1ms 硬节拍 |

---

## 5. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `SysTick->LOAD` | `72000 - 1` | 72MHz 数 72000 次 = 1ms | 少写 `-1`：差 14ns，可忽略；写错数量级：快慢十倍 |
| `SysTick->VAL` | `0` | 清零，从 LOAD 开始数 | 不清：第一次周期可能很短 |
| `SysTick->CTRL` | `7`（HCLK+中断+使能） | 要中断做节拍 | 写 `1`：只计数不中断，节拍不动 |
| 时钟源 bit2 | `1`（HCLK） | 72MHz 直接数 | 选 HCLK/8：1ms 变成 8ms |
| `SysTick_Handler` | 已有函数里调用 `Tick_OnSysTick` | 向量表名字固定 | 自己新建同名函数：`multiply defined` |
| `NVIC_SetPriority` | `15` | 节拍优先级最低，不抢别人 | 设太高：打断串口/EXTI |
| 节拍变量类型 | `volatile uint32_t` | 中断与主循环共享 | 不加 `volatile`：主循环读到旧值，灯不闪 |
| 时间差比较 | `(uint32_t)(now - last)` | 无符号减法，溢出后仍正确 | 用 `now > last`：计数溢出后卡死 |

---

## 6. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `tick.h`、`tick.c` | `System\` | SysTick 节拍、`Tick_Get`、`Tick_Elapsed`、精准 `Delay_ms` |
| `stm32f10x_it.c` | `User\` | `SysTick_Handler` 里调用 `Tick_OnSysTick()` |
| `led.c/.h` | `Hardware\` | PB0 外接 LED + PC13 板载 LED |
| `main.c` | `User\` | 两个灯、两个节奏、互不阻塞 |

---

## 7. 完整代码

**文件：`System\tick.h`**

```c
#ifndef __TICK_H
#define __TICK_H

#include "stm32f10x.h"

void     Tick_Init(void);                          /* 启动 1ms 节拍 */
void     Tick_OnSysTick(void);                     /* 中断里调用，计数 +1 */
uint32_t Tick_Get(void);                           /* 当前毫秒数 */
uint8_t  Tick_Elapsed(uint32_t *last, uint32_t ms);/* 到点返回 1，并更新 last */
void     Delay_ms(uint32_t ms);                    /* 基于节拍的延时 */
void     Delay_us(uint32_t us);                    /* 独立的微秒级轮询延时 */

#endif
```

**文件：`System\tick.c`**

```c
#include "tick.h"

static volatile uint32_t s_tick_ms = 0;

void Tick_Init(void)
{
    SysTick->LOAD = 72000 - 1;   /* 72MHz / 72000 = 1kHz → 1ms */
    SysTick->VAL  = 0;
    SysTick->CTRL = 7;           /* bit0 使能 + bit1 中断 + bit2 用 HCLK */

    NVIC_SetPriority(SysTick_IRQn, 15);   /* 最低优先级，别抢串口/按键 */
}

void Tick_OnSysTick(void)
{
    s_tick_ms++;
}

uint32_t Tick_Get(void)
{
    return s_tick_ms;
}

/* 无符号减法：即使 s_tick_ms 溢出回绕，差值仍然正确 */
uint8_t Tick_Elapsed(uint32_t *last, uint32_t ms)
{
    if ((uint32_t)(s_tick_ms - *last) >= ms)
    {
        *last = s_tick_ms;
        return 1;
    }
    return 0;
}

void Delay_ms(uint32_t ms)
{
    uint32_t start = Tick_Get();
    while ((uint32_t)(Tick_Get() - start) < ms)
    {
    }
}

/* 微秒级：临时借用 SysTick，用完立刻关掉，不影响 1ms 节拍 */
void Delay_us(uint32_t us)
{
    uint32_t i;

    SysTick->CTRL = 0;             /* 先停，避免打断节拍 */
    SysTick->LOAD = 72 - 1;        /* 1µs */
    SysTick->VAL  = 0;
    SysTick->CTRL = 1;             /* 只计数，不开中断 */

    for (i = 0; i < us; i++)
    {
        while ((SysTick->CTRL & (1 << 16)) == 0)
        {
        }
    }

    SysTick->CTRL = 0;
    SysTick->LOAD = 72000 - 1;     /* 恢复节拍设置 */
    SysTick->VAL  = 0;
    SysTick->CTRL = 7;
}
```

**文件：`User\stm32f10x_it.c`**（找到原有的空函数，改函数体）

```c
#include "stm32f10x_it.h"
#include "tick.h"

void SysTick_Handler(void)
{
    Tick_OnSysTick();      /* 只加一，几微秒返回 */
}
```

**文件：`Hardware\led.h`**

```c
#ifndef __LED_H
#define __LED_H

#include "stm32f10x.h"

void LED_Init(void);       /* PB0 外接 LED */
void LED_Toggle(void);
void LED_Board_Init(void); /* PC13 板载 LED */
void LED_Board_Toggle(void);

#endif
```

**文件：`Hardware\led.c`**

```c
#include "led.h"

void LED_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);

    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_Out_PP;
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_0;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOB, &GPIO_InitStructure);

    GPIO_ResetBits(GPIOB, GPIO_Pin_0);
}

void LED_Toggle(void)
{
    uint8_t level;
    level = GPIO_ReadOutputDataBit(GPIOB, GPIO_Pin_0);
    GPIO_WriteBit(GPIOB, GPIO_Pin_0, (BitAction)(1 - level));
}

/* PC13 板载 LED：低电平点亮，所以初始化为高（灭） */
void LED_Board_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOC, ENABLE);

    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_Out_PP;
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_13;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_2MHz;   /* PC13 限制 2MHz */
    GPIO_Init(GPIOC, &GPIO_InitStructure);

    GPIO_SetBits(GPIOC, GPIO_Pin_13);                  /* 高 = 灭 */
}

void LED_Board_Toggle(void)
{
    uint8_t level;
    level = GPIO_ReadOutputDataBit(GPIOC, GPIO_Pin_13);
    GPIO_WriteBit(GPIOC, GPIO_Pin_13, (BitAction)(1 - level));
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "tick.h"
#include "led.h"

int main(void)
{
    uint32_t t_fast = 0;
    uint32_t t_slow = 0;

    LED_Init();
    LED_Board_Init();
    Tick_Init();

    while (1)
    {
        /* PB0：每 200ms 翻转 → 2.5Hz */
        if (Tick_Elapsed(&t_fast, 200))
        {
            LED_Toggle();
        }

        /* PC13：每 700ms 翻转 → 约 0.7Hz，互不影响 */
        if (Tick_Elapsed(&t_slow, 700))
        {
            LED_Board_Toggle();
        }

        /* 这里可以再塞别的事情，不会被延时卡住 */
    }
}
```

::: note 为什么这样写（四个你可能想问的地方）
- **为什么用无符号减法算时间差？** `s_tick_ms` 是 32 位，约 49 天溢出一次。`(uint32_t)(now - last)` 在溢出回绕时仍然正确，而 `now > last` 会在回绕那一刻卡住。
- **为什么 `Delay_us` 要停掉再恢复节拍？** 它要临时改 `LOAD`/`VAL`。不保存恢复，1ms 节拍就被改成 1µs，整个系统的时间全乱。
- **为什么节拍优先级设 15（最低）？** 节拍只是"记账"，晚 1ms 没影响；串口、按键这些等不起。
- **为什么中断里只加一？** 中断里做任何耗时的事都会拖慢整个系统。加一只要几个时钟周期。
:::

---

## 8. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 两个灯频率都不对，慢 8 倍 | 时钟源选了 HCLK/8 | 查 `CTRL` bit2 是否为 1 |
| 灯完全不闪 | `volatile` 漏了 / 中断没使能 | 在 `SysTick_Handler` 打断点 |
| 编译报 `SysTick_Handler` 重复定义 | 自己新建了同名函数 | 只改 `stm32f10x_it.c` 里已有的那个 |
| `Delay_ms` 卡死 | 用了 `now > last` 判断 | 改成无符号差值 |
| 串口偶发丢字节 | 节拍优先级设太高 | `NVIC_SetPriority(SysTick_IRQn, 15)` |
| `Delay_us` 后节拍变乱 | 没有恢复 `LOAD`/`CTRL` | 检查恢复的四行 |
| 延时比预期长很多 | 循环里还有别的工作 | 看主循环是不是有阻塞调用 |
| 上电约 0.5 秒后才开始闪 | 初始化里 `Delay_ms` 早于 `Tick_Init` | 先 `Tick_Init()` 再延时 |

---

## 9. 练习

::: exercise 练习 1：改成 3 个节奏
再加一个"每 1.5 秒"的动作，要改哪里？
:::
::: answer
加一个变量 `uint32_t t_third = 0;`，再在 `while(1)` 里加：

```c
if (Tick_Elapsed(&t_third, 1500))
{
    /* 你的动作 */
}
```

不需要改 `tick.c`。这就是非阻塞的好处：加任务不用改底层。
:::

::: exercise 练习 2：为什么不能一次延 1 秒
SysTick 是 24 位，72MHz 下最多数多久？想延 1 秒怎么办？
:::
::: answer
16,777,215 / 72,000,000 ≈ **0.233 秒**，一次最多 233ms。

要延 1 秒：要么循环 1000 次 1ms（本课 `Delay_ms` 就是这么做的），要么用定时器（TIM）代替。
:::

::: exercise 练习 3：节拍和微秒延时冲突
如果 `Delay_us(500)` 正好撞上 SysTick 中断，会怎样？
:::
::: answer
`Delay_us` 里先 `CTRL = 0` 停掉了计数器和中断，所以 500µs 内节拍**不会走**，这段时间的毫秒计数会少 0~1ms。

这就是"同一硬件不能既当秒表又当节拍器"的代价。要求严格时，微秒延时应该改用 TIM 定时器，把 SysTick 完全留给节拍。
:::

::: selfcheck 自检
- [ ] 我知道 SysTick 是 24 位递减计数器，寄存器值 = 次数 − 1
- [ ] 我知道 72MHz 下一次最多约 233ms
- [ ] 我能说出阻塞延时和非阻塞节拍的区别
- [ ] 我知道时间差要用无符号减法
- [ ] 我知道 `volatile` 在这里为什么必须加
- [ ] 我知道 `Delay_us` 和 1ms 节拍共用 SysTick 时会互相影响
:::
