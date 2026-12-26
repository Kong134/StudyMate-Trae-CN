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

::: note 这一课不需要配合视频
原理（寄存器与时序）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 串口打印间隔写着 1 秒，实际差 10% 以上——空循环延时不准。
- 换主频或开优化后，延时全乱——空循环次数是按 72MHz 估的。
- 两个灯想用不同频率闪，写出来总是互相拖慢——用了阻塞延时。
- 加了 SysTick 节拍后，`Delay_us` 变得时快时慢——两者抢同一个计数器。

---

## 1. 空循环为什么不准

s2b 里的 `Delay_us` 是"执行 7 次空循环"（`Delay_ms` 同理，7200 次）：

```c
for (i = 0; i < 7; i++) { __NOP(); }
```

不准的原因有三个：

1. **一次循环不等于一个时钟**：`for` 的判断、自增、跳转加起来是好几条指令，"7 次"是估出来的，不是数出来的。
2. **编译器会优化**：开 `-O2` 后循环会被展开、指令重排，每次迭代的实际周期数变了，延时不再等于标定值（循环体若是空的 `for(...){}`，甚至会被整段删掉）。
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

24 位的上限：`LOAD` 最大 16,777,215，一次最多数 16,777,216 个时钟（LOAD + 1），72MHz 下约 **233ms**。所以毫秒级延时不能一次数完，要循环。

### 2.1 它是内核外设，不在外设区：地址 0xE000E010

SysTick 不是 ST 加的外设，而是 **ARM Cortex-M3 内核自带的**。这个出身决定了它和 TIM2、SPI1 这些外设处处不同：

| | ST 的外设（TIM2、SPI1…） | SysTick |
| --- | --- | --- |
| 谁设计的 | ST | ARM 内核 |
| 地址范围 | `0x4000_xxxx`（APB1/APB2 外设区） | **`0xE000_E000` 起的私有外设区** |
| 时钟使能 | 必须在 `RCC->APB1ENR`/`APB2ENR` 里开 | **不用开**，内核一直在跑 |
| 中断号 | `TIM2_IRQn` 等 | `SysTick_IRQn`（异常号 15） |
| 有几个 | TIM1～TIM4 多个 | **全芯片只有 1 个** |

"不用在 RCC 里开时钟"是它最省事的地方——**只写 `CTRL` 的 ENABLE 位就开始数**，所以本课的 `Tick_Init()` 里看不到任何 `RCC_...ClockCmd`，这不是漏写。

四个寄存器地址连续，直接用结构体指针访问：

| 偏移 | 寄存器 | 地址 | 读写 | 本课怎么用 |
| --- | --- | --- | --- | --- |
| `0x00` | `CTRL` | `0xE000_E010` | 读/写 | bit0 `ENABLE`、bit1 `TICKINT`、bit2 `CLKSOURCE`、bit16 `COUNTFLAG` |
| `0x04` | `LOAD` | `0xE000_E014` | 读/写 | 重装值，只有低 24 位有效 |
| `0x08` | `VAL` | `0xE000_E018` | 读/写 | 当前计数值；**写任何值都会清零** |
| `0x0C` | `CALIB` | `0xE000_E01C` | 只读 | 出厂校准值，bit31 表示是否有参考值，低 24 位是 10ms 的周期数；本课不用 |

### 2.2 CTRL 的三位，每一位都决定成败

| 位 | 名字 | 写 1 的含义 | 写 0 / 写错的后果 |
| --- | --- | --- | --- |
| bit0 | `ENABLE` | 计数器开始递减 | 0：`VAL` 一动不动，`Delay_us` 死等 `COUNTFLAG` → **卡死** |
| bit1 | `TICKINT` | 数到 0 时产生 `SysTick` 中断 | 0：只计数不中断，`s_tick_ms` 永远不涨，灯不闪 |
| bit2 | `CLKSOURCE` | 时钟源 = **HCLK**（本板 72MHz） | 0：改用 HCLK/8（9MHz），所有节拍**慢 8 倍** |
| bit16 | `COUNTFLAG` | 只读：数到 0 时硬件置 1 | 读 `CTRL` 会自动清 0，靠它判断"这一轮数完了没有" |

本课出现的三个取值，含义一眼要能对上：

| 写法 | 二进制 | 含义 | 用在哪 |
| --- | --- | --- | --- |
| `CTRL = 7` | `0b111` | ENABLE + TICKINT + HCLK | `Tick_Init`：1ms 节拍中断 |
| `CTRL = 5` | `0b101` | ENABLE + HCLK，**不开中断** | `Delay_us`：纯轮询，数完就读标志 |
| `CTRL = 0` | `0b000` | 全关 | 让出 SysTick，或重新配置前先停 |

注意 `CTRL` 里的 `COUNTFLAG` 是"读清"的：每次 `while ((SysTick->CTRL & (1 << 16)) == 0)` 读一次 `CTRL`，就把上一次的标志清掉了，所以循环里每轮看到的都是**新的**状态，不会因为"曾经数完过一次"就立刻退出。

### 2.3 为什么 LOAD 要减 1

SysTick 是**递减**计数器，一个周期的序列是：

```
LOAD → LOAD-1 → … → 2 → 1 → 0 ┃ 重装回 LOAD
                              ┗ 这一刻置 COUNTFLAG / 触发中断
```

从 `LOAD` 数到 `0`，中间经过 `LOAD`、`LOAD−1`、…、`0`，一共 **LOAD + 1 个时钟**。所以：

| 想要的次数 | `LOAD` 该写 | 实际数了 |
| --- | --- | --- |
| 72 | `72` | 73 次 → 1.014µs，多 1.4% |
| 72 | `72 - 1 = 71` | 正好 72 次 → 1.000µs ✓ |
| 72000 | `72000 - 1 = 71999` | 正好 1ms ✓ |

"少写 `-1` 差不了多少"这个说法只对 1ms 节拍成立（差 13.9ns）；如果 `LOAD` 写得很小（比如做微秒级校准，`LOAD = 5`），漏掉 `-1` 的相对误差就是 1/6 ≈ 17%，绝不能省。

### 2.4 24 位上限：为什么一次最多只能 233ms

`LOAD` 只有低 **24 位**有效，最大 2^24 − 1 = **16,777,215**，对应：

$$T_{max} = \frac{16777215 + 1}{72\,000\,000} \approx 0.233\,\text{s}$$

于是：

- 1µs（72 次）、1ms（72000 次）都能一次数完；
- 想延时 1 秒，只能"数很多次 1ms"（本课 `Delay_ms` 的节拍方案、或路线 A 的循环），或者换 TIM 定时器（16 位预分频 + 16 位计数器，能做几十秒）；
- `LOAD` 写超过 `0xFFFFFF` 会怎样：高位被硬件**直接丢弃**。比如写 `0x1000000`，实际生效的是 `0`——按 ARMv7-M 规定 `LOAD = 0` 时计数器**不计数**，SysTick 停摆，节拍和中断都不再产生。

这个 233ms 的限制，正是"毫秒延时不能靠一次计数解决"的根源，也是为什么本课主线选"1ms 节拍 + 软件累加"而不是"一次数 1 秒"。

---

## 3. 路线 A：轮询式精准延时

```c
void Delay_us(uint32_t us)
{
    uint32_t i;

    SysTick->LOAD = 72 - 1;        /* 72MHz 下 72 次 = 1µs */
    SysTick->VAL  = 0;
    SysTick->CTRL = 5;             /* bit0 使能 + bit2 选 HCLK，不开中断 */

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

### 4.1 为什么中断里绝对不能延时

`SysTick_Handler` 里只有一句 `s_tick_ms++`。假如改成"延时 1ms 再返回"，会立刻出三个问题：

1. **自锁死**：`Delay_ms` 的实现是"等 `s_tick_ms` 变化"，而给它加数的正是这个中断自己——中断里等中断，**永远等不到**，整个系统停在这里。
2. **主循环全面停摆**：中断执行期间主循环一行都跑不了。哪怕换成别的延时方式，1ms 的中断里干 1ms 的活，CPU 利用率就是 100%，主循环等于不存在。
3. **误差滚雪球**：中断晚返回 → 下一次节拍被推迟 → 依赖节拍的延时更长 → 越滚越歪。SysTick 一旦错过一次重装，硬件不会补。

所以规矩是一条硬线：**中断里只做"记账"级别的动作**——加一、置标志、搬一个字节进缓冲区（`TXE`/`RXNE` 那类），一切等待都放到主循环。这也是本课把"到点没到点"的判断放在 `while(1)` 里、而不是在中断里翻转 LED 的原因：中断只负责报时，翻灯由主循环决定。

反过来看路线 A：`Delay_us` 里的 `while` 是**主循环**在等，所以它可以阻塞；但只要它和节拍共用 SysTick，就会在等待期间改掉 `LOAD`/`CTRL`，把节拍搞乱。**"能不能等"取决于在不在中断里，"能不能共用 SysTick"取决于有没有别人也在用它。**

### 4.2 无符号减法为什么能扛溢出

`s_tick_ms` 是 32 位无符号数，每毫秒加 1，约 **49.7 天**（2^32 ms）回绕一次。回绕那一瞬间它从 `0xFFFFFFFF` 变成 `0x00000000`。

错误写法：

```c
if (now > last)              /* 错 */
```

回绕后 `now` 变成 0，`now > last` 立刻为假；要等 `now` 重新涨回 `last` 以上——也就是再走将近 **49.7 天**（2^32 ms）——才会再次为真，这期间灯一直不闪。这就是"设备连续跑了 49 天左右，灯突然不闪了"的经典原因。

正确写法用无符号减法的**模 2^32 特性**：

```c
if ((uint32_t)(now - last) >= ms)    /* 对 */
```

举例，目标 `ms = 500`，`last = 0xFFFFFF00`：

| `now` | `now - last`（按模 2^32 运算） | 判断 |
| --- | --- | --- |
| `0xFFFFFF00` | 0 | < 500，没到 |
| `0xFFFFFFF0` | 240 | < 500，没到 |
| `0x00000000`（刚回绕） | 256 | < 500，没到 |
| `0x00000100` | 512 | ≥ 500，到点 ✓ |

减法在硬件里是"借位绕回"的：`0 - 0xFFFFFF00` 得到 256，正好就是真实经过的毫秒数。**走过的距离和起点在哪无关**，所以溢出完全不影响结果。

两个前提，缺一不可：

- **两次比较之间经过的时间必须小于 2^32 ms**（49.7 天）。对 MCU 永远成立；
- **`now`、`last` 必须是同宽度的无符号类型**。写成 `int`（有符号），减法溢出在 C 里是**未定义行为**，优化器可以做出任何事（包括把判断整个优化掉）——这类 bug 只在开优化后才出现，极难查。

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

### 5.1 接线：两个灯，一个外接一个板载

| 灯 | 引脚 | 怎么接 | 点亮电平 |
| --- | --- | --- | --- |
| 外接 LED | **PB0** | PB0 → 470Ω → LED 长脚；LED 短脚 → GND | **高电平**点亮 |
| 板载 LED | **PC13** | 板子上自带，不用接线 | **低电平**点亮 |

::: warn 接错会看到什么
- **PB0 的 LED 接反（长短脚倒过来）**：怎么翻转都不亮。
- **LED 不接电阻直接接 PB0**：电流过大，可能烧 LED 或引脚（单个 IO 上限 25mA）。
- **把板载灯和外接灯当成同一种极性**：代码里一个亮一个灭，看起来"只有一个在工作"——本课 `LED_Toggle` 和 `LED_Board_Toggle` 各自处理极性，不要混用。
- **PC13 接大电流负载**：PC13 只允许 3mA / 2MHz，只能带板载那颗小灯。
:::

## 6. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `tick.h`、`tick.c` | `System\` | SysTick 节拍、`Tick_Get`、`Tick_Elapsed`、精准 `Delay_ms` |
| `stm32f10x_it.c` | `User\` | `SysTick_Handler` 里调用 `Tick_OnSysTick()` |
| `led.c/.h` | `Hardware\` | PB0 外接 LED + PC13 板载 LED |
| `main.c` | `User\` | 两个灯、两个节奏、互不阻塞 |

---

::: warn 本课会替换掉 s2b 的 delay.c
本课的 `tick.c` 里定义了 `Delay_ms`/`Delay_us`，而 `System\delay.c` 里也有同名函数——**两个都留在工程里会报 `multiply defined`**。

做法：右键 `System` 组 → 把 `delay.c` 从工程里移除（磁盘文件可以留着），只保留 `tick.c`。后面 07b/09b 等课都统一用 `tick.c` 的版本。
:::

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

/* 微秒级：临时借用 SysTick，用完立刻恢复；这期间会丢 0~1ms 节拍 */
void Delay_us(uint32_t us)
{
    uint32_t i;

    SysTick->CTRL = 0;             /* 先停，避免打断节拍 */
    SysTick->LOAD = 72 - 1;        /* 1µs */
    SysTick->VAL  = 0;
    SysTick->CTRL = 5;             /* bit0 使能 + bit2 选 HCLK；不中断 */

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

## 代码逐行讲：每个函数改了哪个寄存器

先看总表。注意一件事：**本课真正写硬件寄存器的只有 `Tick_Init` 和 `Delay_us`**，其余函数都是纯软件运算（读写一个变量）。

| 函数 | 一句话做什么 | 真正碰到的寄存器 |
| --- | --- | --- |
| `Tick_Init` | 配 1ms 重装值、清计数、开中断、设优先级 | `SysTick->LOAD`、`SysTick->VAL`、`SysTick->CTRL`、`SCB->SHP[11]` |
| `SysTick_Handler` | 中断入口，调用 `Tick_OnSysTick` | 无（由硬件向量表跳进来） |
| `Tick_OnSysTick` | `s_tick_ms++` | 无 |
| `Tick_Get` | 读 `s_tick_ms` | 无 |
| `Tick_Elapsed` | 无符号减法比较，到点则更新 `last` | 无 |
| `Delay_ms` | 循环等 `Tick_Get` 的差值够大 | 无 |
| `Delay_us` | 临时把 SysTick 改成 1µs 轮询，用完恢复 | `SysTick->CTRL`、`LOAD`、`VAL` |

这句"其余都是软件"很重要：很多人以为 `Delay_ms` 里会去读某个计时寄存器——**不会**。硬件只负责每毫秒打断一次，把变量加一；`Delay_ms` 只是不断读那个变量。

### 第 1 句：`Tick_Init` 的三行，顺序不能换

```c
SysTick->LOAD = 72000 - 1;              /* 72000 个 HCLK = 1ms */
SysTick->VAL  = 0;                      /* 清当前计数 */
SysTick->CTRL = 7;                      /* 使能 + 中断 + HCLK */
```

| 行 | 写到哪 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| `LOAD = 71999` | `0xE000E014` 低 24 位 | 72000 个 13.89ns = 1.000ms（减 1 的道理见 2.3） | 漏 `-1`：差 13.9ns 可忽略；写成 7200：节拍变 0.1ms，两个灯都快 10 倍 |
| `VAL = 0` | `0xE000E018` | 写任意值都清零，保证第一轮是完整的 72000 拍 | 不清：如果 `ENABLE` 之前 `VAL` 有残留（复位值是 0，一般不会），第一轮会偏短 |
| `CTRL = 7` | `0xE000E010` | bit0 使能、bit1 允许中断、bit2 选 HCLK | 写 5：不中断，`s_tick_ms` 不涨，灯不闪；写 3：用 HCLK/8，所有节拍慢 8 倍 |

为什么用 `=` 而不是 `|=` 写 `CTRL`：这个寄存器只有 ENABLE/TICKINT/CLKSOURCE 三位有意义（`COUNTFLAG` 是只读），我们要一次性确定"开、中断开、HCLK"三个状态。用 `=` 是**明确的初始化**，不留任何历史状态——这也是为什么 `Delay_us` 结束时也用 `CTRL = 7` 而不是 `|= 1`。

### 第 2 句：`NVIC_SetPriority(SysTick_IRQn, 15)`

```c
NVIC_SetPriority(SysTick_IRQn, 15);     /* 落到 SCB->SHP[11] 的高 4 位 */
```

- SysTick 是内核异常，`SysTick_IRQn` 等于 **−1**。CMSIS 的 `NVIC_SetPriority` 遇到负数时不算 `NVIC->IP[]`，而是去写 **`SCB->SHP[11]`**（异常号 15 对应的那一个字节）。这是它和普通外设中断唯一的不同。
- 为什么给 15：Cortex-M3 的优先级有 16 级（0 最高，15 最低）。节拍只是"记账"，晚 1ms 完全没关系；串口、按键、外部中断这些等不起。**把节拍设成最低，等于给自己买保险。**
- 写错会怎样：设成 0（最高），串口接收时一个字节的数据都可能被节拍打断——高波特率下就开始丢字节。这个坑在小工程里几乎看不出来，一上 115200 + 连续接收就暴露。

### 第 3 句：`SysTick_Handler` 和 `Tick_OnSysTick`

```c
void SysTick_Handler(void)      /* 名字由启动文件的向量表固定，不能改 */
{
    Tick_OnSysTick();           /* 内容只有一句 s_tick_ms++ */
}
```

- **函数名不能改**：启动文件 `startup_stm32f10x_md.s` 里已经写好了向量表，名字对不上，中断就跳到默认的 `B .` 死循环（现象：程序运行到第一次节拍就"卡住"）。
- **不能自己另建同名函数**：`stm32f10x_it.c` 里已经有一个空的 `SysTick_Handler`，再写一个就是 `multiply defined`。正确做法是在**已有的那个**里加一行调用。
- 为什么中间还要隔一层 `Tick_OnSysTick`：让中断文件不直接碰业务变量。以后换定时器做节拍，只改 `tick.c`，`stm32f10x_it.c` 一个字都不用动。

### 第 4 句：`Tick_OnSysTick` 里的 `s_tick_ms++`

```c
static volatile uint32_t s_tick_ms = 0;
void Tick_OnSysTick(void) { s_tick_ms++; }
```

- `volatile` 是**必须的**：这个变量被中断改、被主循环读，编译器如果看不出"它会在别处变"，就会把 `while (Tick_Get() - start < ms)` 里的读优化成"只读一次"，于是 `Delay_ms` 死等。加 `volatile` 是告诉编译器"每次都真的从内存读"。
- `static` 让变量只在本文件可见，外部只能通过 `Tick_Get()` 读——避免别处直接改它。
- `uint32_t` 而不是 `uint16_t`：16 位只能记 65.5 秒，溢出频繁；32 位能记 49.7 天（见 4.2）。
- 中断里只有自增，没有读-改-写之外的操作，所以不需要临界区保护；如果有人要在主循环里**写**这个变量，就必须加关中断。

### 第 5 句：`Tick_Get` 为什么是个函数而不是宏

```c
uint32_t Tick_Get(void) { return s_tick_ms; }
```

一次 32 位读在 Cortex-M3 上是**单条 `LDR`**，硬件保证原子，不会读到"高 16 位是旧值、低 16 位是新值"的半截数。所以它可以放心在中断里被改、在主循环里被读。

包成函数而不是写 `#define Tick_Get() (s_tick_ms)` 的原因只是**可替换**：以后如果改成 64 位计数或换定时器，调用处不用改。

### 第 6 句：`Tick_Elapsed` 的四行

```c
uint8_t Tick_Elapsed(uint32_t *last, uint32_t ms)
{
    if ((uint32_t)(s_tick_ms - *last) >= ms)   /* 无符号差值，溢出也正确 */
    {
        *last = s_tick_ms;                     /* 到点：把基准挪到现在 */
        return 1;
    }
    return 0;
}
```

- **为什么传指针**：函数要顺手更新"上次时间"。如果传值，调用方得自己写 `t_last = Tick_Get()`，一旦忘了写，条件就永远成立，动作会被连续触发（灯"闪成一片"）。
- **为什么用 `>=` 而不是 `==`**：主循环可能因为别的事情晚了几毫秒才来检查，`== ms` 会**错过**那一次，于是等下一个周期，表现为"偶尔跳一下"。用 `>=` 只会迟到，不会漏掉。
- **为什么差值要强转 `uint32_t`**：两个 `uint32_t` 相减本来就是无符号运算，强转只是把意图写明，防止以后有人把变量改成 `int` 时悄悄变味。
- 写错会怎样：把 `>=` 写成 `>`，判断就从"够 ms 就动"变成"超过 ms 才动"——差值正好等于 `ms` 的那一毫秒被判为不满足，要等到 `ms+1` 才执行，动作整体晚 1ms（循环本身跑得慢的话还不止）；真正致命的是把 `(now - last)` 换成 `now > last`（见 4.2，跑两天后灯永久停）。

### 第 7 句：`Delay_ms` 为什么不会卡死

```c
void Delay_ms(uint32_t ms)
{
    uint32_t start = Tick_Get();
    while ((uint32_t)(Tick_Get() - start) < ms)
    {
    }
}
```

- **它等的是变量，不是寄存器**。中断每 1ms 把变量加一，所以循环在 `ms` 毫秒后退出。
- **为什么不会因为溢出卡死**：差值用无符号减法，2^32 回绕时照样正确（4.2 的表）。
- **为什么必须在 `Tick_Init()` 之后调用**：变量永远不涨，`while` 就是死循环。这是新手最常撞的"程序跑起来就停住"。
- 它是**阻塞**的：循环期间除了中断，什么都干不了。所以 `main.c` 里只在"真的需要等"的地方用，节奏控制一律用 `Tick_Elapsed`。

### 第 8 句：`Delay_us` 的每一行都有原因

```c
SysTick->CTRL = 0;             /* 1. 先停：不停止就改 LOAD，节拍会被打乱 */
SysTick->LOAD = 72 - 1;        /* 2. 1µs = 72 个 HCLK */
SysTick->VAL  = 0;             /* 3. 清当前计数，保证第一轮完整 */
SysTick->CTRL = 5;             /* 4. 使能 + HCLK，但不开中断 */
for (i = 0; i < us; i++)
    while ((SysTick->CTRL & (1 << 16)) == 0) { }   /* 5. 等 COUNTFLAG */
SysTick->CTRL = 0;             /* 6. 先停，再恢复节拍 */
SysTick->LOAD = 72000 - 1;
SysTick->VAL  = 0;
SysTick->CTRL = 7;
```

逐行对照：

| 行 | 寄存器 | 为什么这么做 | 不做会怎样 |
| --- | --- | --- | --- |
| 1 | `CTRL` | 先 `ENABLE=0`，再改 `LOAD` | 计数途中改 `LOAD`，本周期的行为取决于改的瞬间，误差随机 |
| 2 | `LOAD` | 72 − 1 = 71（见 2.3） | 写 72：每"微秒"多 1 拍，`us` 越大偏差越大 |
| 3 | `VAL` | 写任意值清零 | 不清零：第一轮从旧值往下数，可能只有几拍就"数完"，第一个微秒偏短 |
| 4 | `CTRL = 5` | `101`：使能 + HCLK，**TICKINT = 0** | 用 7：每 1µs 触发一次中断，`s_tick_ms` 疯涨，整个节拍系统报废 |
| 5 | `CTRL` bit16 | 每读一次 `CTRL` 就清一次 `COUNTFLAG` | 用 `while (!COUNTFLAG)` 的宏写法也一样，但别在循环里缓存旧值 |
| 6 | `CTRL = 0` + 恢复四行 | 把 SysTick 还原成 1ms 节拍 | 不恢复：`CTRL=0` 后节拍中断停止，`s_tick_ms` 不再增长，`Delay_ms` 永久卡死、灯不闪；只漏恢复 `LOAD`（`CTRL=7`、`LOAD=71`）才会 1µs 一次中断、时间轴快 1000 倍 |

最后必须说清它的**代价**：`Delay_us(500)` 期间 `TICKINT = 0`，SysTick 不会产生中断，那 500µs 里本该发生的 0～1 次节拍就**丢了**，`s_tick_ms` 会少 0～1ms。要彻底解决，把微秒延时换到 TIM2 之类的独立定时器上，SysTick 只当节拍器。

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
| `Delay_ms` 直接卡死不返回 | 在 `Tick_Init()` 之前调用了 `Delay_ms` | 先 `Tick_Init()`，再延时 |
| 两个灯都快一倍或慢一倍 | `LOAD` 写错（写成 36000 → 节拍 0.5ms；写成 144000 → 节拍 2ms） | 核对 `LOAD = 72000 - 1` |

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
16,777,216 / 72,000,000 ≈ **0.233 秒**，一次最多 233ms。

要延 1 秒：要么循环 1000 次 1ms（本课 `Delay_ms` 就是这么做的），要么用定时器（TIM）代替。
:::

::: exercise 练习 3：节拍和微秒延时冲突
如果 `Delay_us(500)` 正好撞上 SysTick 中断，会怎样？
:::
::: answer
`Delay_us` 里先 `CTRL = 0` 停掉了计数器和中断，所以 500µs 内节拍**不会走**，这段时间的毫秒计数会少 0～1ms。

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
