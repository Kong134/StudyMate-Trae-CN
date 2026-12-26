---
node: s7b
title: 外部中断 EXTI（标准库版）：按键不用轮询
type: practice
duration: 90
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：让按键通过中断触发，而不是在主循环里不停查询；说清"GPIO → AFIO → EXTI → NVIC → 你的函数"这条链路；按一次只翻转一次；出现"按了没反应""按一次跳好几次""程序卡住"时能分别定位。
:::

::: note 这一课不需要配合视频
原理（AFIO 选线、EXTI 六个寄存器、NVIC 与向量表）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 按了完全没反应——EXTI 配了但没开 AFIO 时钟，线选错了。
- 按一次灯跳好几次——按键抖动，每次抖动都触发一次中断。
- 按下后程序像卡住——在中断里做了 `Delay_ms` 或打印。
- 中断反复重进、主循环像卡死——忘了清 `PR` 挂起位。

---

## 1. 为什么不用轮询

s4b 的写法是"主循环不停读 PB1"。问题有两个：

1. **浪费**：99.9% 的时间按键没被按，CPU 一直在做无用查询。
2. **慢**：如果主循环里有个 `Delay_ms(500)`，你按一下要等最多半秒才响应。

中断的意思是"**平时不管，出事才叫我**"：

```
按键按下 → 电平变化 → EXTI 检测到边沿 → 置挂起位 → NVIC 通知 CPU
        → CPU 停下当前工作 → 跳进 EXTI1_IRQHandler → 处理完返回
```

---

## 2. 一条线要过四道关

| 关卡 | 配置函数 | 不配的后果 |
| --- | --- | --- |
| 1. 引脚 → 哪根 EXTI 线 | `GPIO_EXTILineConfig` | 线没接上，永远不触发 |
| 2. EXTI 边沿与使能 | `EXTI_Init` | 检测不到边沿 |
| 3. NVIC 使能 | `NVIC_Init` | EXTI 有信号，CPU 收不到 |
| 4. 中断函数 | `EXTI1_IRQHandler` | 跳到默认死循环 |

::: warn 两个最容易踩的坑
- **必须开 AFIO 时钟**：`RCC_APB2Periph_AFIO`。EXTI 的"接线"由 AFIO 管，不开时钟，`GPIO_EXTILineConfig` 写了也没用。
- **EXTI 线号 = 引脚号**：PB1 用 `EXTI_Line1`，进 `EXTI1_IRQHandler`。但 **PA1、PB1、PC1 共用 EXTI1**，同一时刻只能选一个——这就是为什么不能随便换脚。
:::

### 2.1 AFIO_EXTICR：把"哪个端口的第 n 脚"接到 EXTI 线 n

EXTI 一共 19 条线（EXTI0～18）：0～15 号对应"某个端口的第 n 脚"，16～18 号给 PVD / RTC / USB 唤醒等内部信号；19 号（Ethernet wakeup）只有互联型才有，C8T6 上没有。问题在于：A、B、C 三个端口**都有**第 1 脚，而 EXTI 只有一条 EXTI1。所以中间必须有选择器，这就是 AFIO 的 `EXTICR`。

| 寄存器 | 管的线 | 每条线占几位 |
| --- | --- | --- |
| `AFIO->EXTICR[0]`（EXTICR1） | EXTI0 ～ EXTI3 | 4 位 |
| `AFIO->EXTICR[1]`（EXTICR2） | EXTI4 ～ EXTI7 | 4 位 |
| `AFIO->EXTICR[2]`（EXTICR3） | EXTI8 ～ EXTI11 | 4 位 |
| `AFIO->EXTICR[3]`（EXTICR4） | EXTI12 ～ EXTI15 | 4 位 |

每个 4 位字段填的是**端口编号**，不是引脚号：

| 字段值 | 选中的端口 |
| --- | --- |
| `0b0000` | GPIOA |
| `0b0001` | GPIOB |
| `0b0010` | GPIOC |
| `0b0011` | GPIOD |

定位公式：线号 n → 第 `n / 4` 个 EXTICR，位偏移 `(n % 4) * 4`。

PB1 举例：n=1，落在 `EXTICR[0]`（EXTICR1）的 bit4～bit7：

```c
/* 等价于 GPIO_EXTILineConfig(GPIO_PortSourceGPIOB, GPIO_PinSource1) */
AFIO->EXTICR[0] &= ~(0xF << 4);      /* 先清掉这 4 位 */
AFIO->EXTICR[0] |=  (0x1 << 4);      /* 0b0001 = 选 GPIOB */
```

**为什么 PA1 / PB1 / PC1 只能选一个**：硬件上这是一个四选一的多路选择器，4 位字段只能装一个端口编号。写 PB1 就把原来选的 PA1 覆盖掉——不是"三个都能触发"，而是"最后一个写进去的生效"。想让三个键各自独立中断，只能换**线号**（PA1→EXTI1、PA2→EXTI2），换端口不解决问题。

### 2.2 EXTI 的六个寄存器

| 寄存器 | 全名 | 作用 | 本课的值 |
| --- | --- | --- | --- |
| `IMR` | 中断屏蔽 | 某位写 1 → 该线的请求会送到 NVIC（能进中断） | bit1 = 1 |
| `EMR` | 事件屏蔽 | 某位写 1 → 只产生事件脉冲，不进中断 | 全 0 |
| `RTSR` | 上升沿触发选择 | 某位写 1 → 该线检测 0→1 | 全 0 |
| `FTSR` | 下降沿触发选择 | 某位写 1 → 该线检测 1→0 | bit1 = 1 |
| `SWIER` | 软件中断事件 | 某位写 1 → 软件直接触发该线（置 PR），调试用 | 全 0 |
| `PR` | 挂起寄存器 | 边沿出现后硬件自动置 1；**写 1 清除** | 软件写 1 清 |

三条要点：

1. **边沿必须显式选**：RTSR 和 FTSR 都不写 1，这条线永远不会置 PR，配了也白配。两个都写 1 就是双边沿，按一次跳两次。
2. **PR 是"写 1 清除"（rc_w1）**：写 0 没有任何效果。所以千万不要写 `EXTI->PR &= ~EXTI_Line1`——那一位根本清不掉，中断会一直重进（现象：进一次后就卡在里面出不来）。
3. **硬件只在"PR 置 1 且 IMR 对应位为 1"时才把请求送 NVIC**。`EXTI_GetITStatus()` 内部判断的就是 `IMR & PR`，所以"边沿来了但没开 IMR"表现为：PR 有值、函数不进。

```c
/* EXTI_Init(&结构体) 真正做的三件事，等价于下面三句 */
EXTI->IMR  |=  (1 << 1);      /* 允许 EXTI1 进中断 */
EXTI->FTSR |=  (1 << 1);      /* 下降沿触发 */
EXTI->RTSR &= ~(1 << 1);      /* 不要上升沿 */
```

### 2.3 NVIC：外设侧配好了，还得内核点头

EXTI 属于"外设侧"。它把请求交给 NVIC（嵌套向量中断控制器，属于 Cortex-M3 内核），NVIC 才决定"现在要不要打断 CPU"。整条链每一层的负责人：

| 层次 | 谁管 | 对应代码 |
| --- | --- | --- |
| 引脚 → 哪根线 | AFIO | `GPIO_EXTILineConfig` |
| 线的边沿与屏蔽 | EXTI | `EXTI_Init` |
| 通道使能 | NVIC | `NVIC_IRQChannelCmd = ENABLE` |
| 优先级 | NVIC | `PreemptionPriority` / `SubPriority` |
| 跳到哪个函数 | 向量表 | 函数名 `EXTI1_IRQHandler` |

`EXTI1_IRQn` 是 NVIC 的**通道编号**（`stm32f10x.h` 里的枚举值，EXTI1 是 7）；`NVIC_Init` 拿它去置 `NVIC->ISER[0]` 的第 7 位。通道没使能，EXTI 的请求就一直挂在那儿，CPU 当没看见。

优先级分两级（本课 `NVIC_PriorityGroup_2` = 2 位抢占 + 2 位子优先级）：

- **抢占优先级**：数值小的高。高的能**打断**正在执行的低优先级中断，回头再继续。
- **子优先级**：只有两条中断**同时**挂起时才比先后，谁也不能打断谁。

本课只开了一个 EXTI1，抢占 1 / 子 1 随便填都能跑；等你同时开定时器和串口中断，这个数字才开始决定"会不会丢数据"。

### 2.4 中断函数名是"契约"，不是随便取的名字

启动文件 `startup_stm32f10x_md.s` 里有一张**向量表**：每 4 字节一个入口地址，第 n 项就是第 n 号异常的入口。表里的符号是这么写的：

```asm
DCD     EXTI1_IRQHandler        ; EXTI Line1
EXPORT  EXTI1_IRQHandler [WEAK] ; 弱定义：没人实现就用下面的 B .
EXTI1_IRQHandler
        B       .               ; 原地死循环
```

- `[WEAK]` 是"弱符号"：只要你在 `stm32f10x_it.c` 里定义了同名函数，链接器就用**你的**覆盖它。
- 名字差一个字母（`EXTI_1_IRQHandler`、`EXTI1_Handler`）就等于没定义，中断会跳进启动文件里那条 `B .` 死循环——现象是"按一下程序就死了"。
- 函数必须写成 `void EXTI1_IRQHandler(void)`：它是被硬件"调用"的，没人给它传参，也不能有返回值。

几条线**共用**一个函数的关系，以后加按键会撞上：

| 线 | 中断函数 | 说明 |
| --- | --- | --- |
| EXTI0 / 1 / 2 / 3 / 4 | `EXTI0_IRQHandler` … `EXTI4_IRQHandler` | 每根线独占一个 |
| EXTI5 ～ EXTI9 | `EXTI9_5_IRQHandler` | **5 条线共用一个**，里面要逐条判断 |
| EXTI10 ～ EXTI15 | `EXTI15_10_IRQHandler` | **6 条线共用一个** |

### 2.5 为什么中断里只置标志，处理放主循环

中断服务函数运行期间：主循环完全停住，同级和更低优先级的中断也进不来。它必须短——微秒级。

而按键消抖的本质是**等 20ms 再看电平**：

| 做法 | 代价 |
| --- | --- |
| 中断里 `Delay_ms(20)` 再读电平 | 20ms 内 CPU 只服务按键，串口可能丢字节、定时器节拍错乱 |
| 中断里只置标志，主循环等 20ms 再确认 | 中断进出只有几百纳秒，主循环该干的活照干 |

所以本课的分工是：

```
中断（快）：检测到边沿 → s_key_pressed = 1 → 立刻返回
主循环（慢）：看到标志 → 等 20ms → 再读电平 → 确认后翻转 LED → 清标志
```

`s_key_pressed` 必须加 `volatile`：它在中断里被改、在主循环里被轮询。不加的话，编译器可以把 `if (s_key_pressed == 0)` 读一次就缓存进寄存器，主循环永远看不到变化。

还有一个细节：**`s_key_pressed` 要放在处理之后清**。放在前面的话，20ms 抖动窗口里新来的边沿会再置一次 1，回到主循环又处理一次——按一下翻两次，肉眼看就是"没反应"。

### 2.6 逐行讲 EXTI_Key_Init 与中断服务函数

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB | RCC_APB2Periph_AFIO, ENABLE);
```
一条语句置 `RCC->APB2ENR` 的 bit3（GPIOB）和 bit0（AFIO）。AFIO 漏掉，下一句写 `EXTICR` 全部无效——这是"配了但一次都不触发"的头号原因。

```c
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_1;
GPIO_Init(GPIOB, &GPIO_InitStructure);
```
把 `GPIOB->CRL` 的 bit4～bit7 写成 `CNF=10, MODE=00`（即 `0x8`）：上拉输入。上拉让空闲电平确定为高，按键接地时才产生干净的 1→0。

```c
GPIO_EXTILineConfig(GPIO_PortSourceGPIOB, GPIO_PinSource1);
```
写 `AFIO->EXTICR[0]` 的 bit4～bit7 = `0b0001`（GPIOB），把 EXTI1 接到 PB1。

```c
EXTI_InitStructure.EXTI_Line    = EXTI_Line1;
EXTI_InitStructure.EXTI_Mode    = EXTI_Mode_Interrupt;   /* 走 IMR */
EXTI_InitStructure.EXTI_Trigger = EXTI_Trigger_Falling;  /* FTSR 置 1、RTSR 清 0 */
EXTI_InitStructure.EXTI_LineCmd = ENABLE;                /* 上面的屏蔽位真的写 1 */
EXTI_Init(&EXTI_InitStructure);
```
选 `EXTI_Mode_Event` 就走 EMR：只产生事件脉冲（可给 ADC、定时器当触发源），不进中断。

```c
EXTI_ClearITPendingBit(EXTI_Line1);
```
往 `EXTI->PR` 的 bit1 **写 1**。清掉配置过程中残留的挂起位，否则可能一上电就白进一次中断。

```c
NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);
NVIC_InitStructure.NVIC_IRQChannel                   = EXTI1_IRQn;
NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
NVIC_InitStructure.NVIC_IRQChannelSubPriority        = 1;
NVIC_InitStructure.NVIC_IRQChannelCmd                = ENABLE;
NVIC_Init(&NVIC_InitStructure);
```
置 `NVIC->ISER[0]` 第 7 位（`EXTI1_IRQn` 的通道号），把优先级写进 `NVIC->IP[7]` 的高 4 位。到这一步，EXTI1 的请求才真的能打断 CPU。

ISR 就三句：

```c
if (EXTI_GetITStatus(EXTI_Line1) != RESET)     /* 读 IMR & PR，确认是这条线 */
{
    EXTI_ClearITPendingBit(EXTI_Line1);        /* 往 PR 写 1，先清 */
    Key_OnExti();                              /* 只置一个 volatile 标志 */
}
```

第一句的判断不能省：以后写进 `EXTI9_5_IRQHandler` 这种共享函数，5 条线进的是同一个函数，全靠它区分是谁触发的。

---

## 3. 接线：沿用 s4b 的按键

| 序号 | 怎么接 | 说明 |
| --- | --- | --- |
| 1 | 按键一脚 → **PB1** | 用哪一脚都行，轻触键同侧两脚是通的，插**对角**两脚 |
| 2 | 按键另一脚 → **GND** | 按下时把 PB1 拉到 0 |
| 3 | 不用接电阻 | PB1 用芯片内部上拉（30～50kΩ） |

LED 沿用 s3b 的 PB0 外接 LED（PB0 → 470Ω → LED → GND），本课不新增接线。

触发方式选 **下降沿**（1 → 0），也就是"按下"那一刻。

::: warn 接错会看到什么
- **按键另一脚接 3.3V**：按下反而是高电平，下降沿永远不来，按了没反应。
- **接了按键但没调 `EXTI_Key_Init()`**（或两个初始化都没调）：PB1 停在复位默认的浮空输入，中断会乱触发（读数乱跳）；只漏 `Key_Init()` 不会，因为 `EXTI_Key_Init()` 自己已经把 PB1 配成上拉输入了。
- **按键插同侧两脚**：等于把两端短在一起，一直处于"按下"状态。
- **把线接到 PA1 却仍用 `EXTI_Line1`**：PA1/PB1 共用 EXTI1，端口选错就永远不触发。
:::

---

## 4. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `RCC_APB2Periph_AFIO` | `ENABLE` | EXTI 线选择靠 AFIO | 完全不触发 |
| `GPIO_EXTILineConfig` | `GPIOB` + `PinSource1` | 把 PB1 接到 EXTI1 | 选错端口：按了没反应，或别的脚乱触发 |
| `EXTI_Line` | `EXTI_Line1` | 与引脚号一致 | 写成 Line0：永远不触发 |
| `EXTI_Trigger` | `Falling` | 上拉 + 按下变低 | 选 `Rising`：松手才触发；选 `Both`：按一次跳两次 |
| `EXTI_Mode` | `Interrupt` | 要进中断 | 选 `Event`：只置事件位，不进函数 |
| `NVIC_IRQChannel` | `EXTI1_IRQn` | 与线号对应 | 选 `EXTI0_IRQn`：进错函数 |
| 中断函数名 | `EXTI1_IRQHandler` | 向量表里写死的名字 | 拼错：进默认死循环，像卡住 |
| 清挂起位 | `EXTI_ClearITPendingBit` | 不清会一直重进 | 进一次后卡在同一函数 |

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `exti.h`、`exti.c` | `Hardware\` | EXTI1 配置 + NVIC |
| `key.h`、`key.c` | `Hardware\` | PB1 上拉输入 + `KEY_Read()`（与 s4b 同一份） |
| `key_app.h`、`key_app.c` | `App\` | 置标志、主循环消抖、翻转 LED |
| `stm32f10x_it.c` | `User\` | `EXTI1_IRQHandler` |
| `led.c/.h`、`delay.c/.h` | `Hardware\` / `System\` | s3b/s2b 已有，本课下方给全 |
| `main.c` | `User\` | 初始化 + 一直调用 `Key_App_Task` |

::: warn 本课新用到的库文件：`stm32f10x_exti.c`
s2b 的 `Library` 组只有 `gpio.c`、`rcc.c`、`misc.c`。本课用到的 `EXTI_Init` 在 `stm32f10x_exti.c` 里，右键 `Library` 组 → `Add Existing Files` 把它挂进去；不挂的话编译能过、链接报 `Undefined symbol EXTI_Init`。
:::

---

## 6. 完整代码

**文件：`Hardware\exti.h`**

```c
#ifndef __EXTI_H
#define __EXTI_H

#include "stm32f10x.h"

void EXTI_Key_Init(void);   /* PB1 下降沿中断 */

#endif
```

**文件：`Hardware\exti.c`**

```c
#include "exti.h"

void EXTI_Key_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;
    EXTI_InitTypeDef EXTI_InitStructure;
    NVIC_InitTypeDef NVIC_InitStructure;

    /* 注意：AFIO 时钟必须一起开，否则线选择无效 */
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB | RCC_APB2Periph_AFIO, ENABLE);

    /* PB1：上拉输入，空闲高、按下低 */
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_1;
    GPIO_Init(GPIOB, &GPIO_InitStructure);

    /* PB1 → EXTI1 */
    GPIO_EXTILineConfig(GPIO_PortSourceGPIOB, GPIO_PinSource1);

    EXTI_InitStructure.EXTI_Line    = EXTI_Line1;
    EXTI_InitStructure.EXTI_Mode    = EXTI_Mode_Interrupt;
    EXTI_InitStructure.EXTI_Trigger = EXTI_Trigger_Falling;   /* 按下那一刻 */
    EXTI_InitStructure.EXTI_LineCmd = ENABLE;
    EXTI_Init(&EXTI_InitStructure);

    EXTI_ClearITPendingBit(EXTI_Line1);   /* 清掉初始化过程中可能留下的挂起位 */

    /* 内核级：允许 EXTI1 打断 CPU */
    NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);
    NVIC_InitStructure.NVIC_IRQChannel                   = EXTI1_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority        = 1;
    NVIC_InitStructure.NVIC_IRQChannelCmd                = ENABLE;
    NVIC_Init(&NVIC_InitStructure);
}
```

**文件：`App\key_app.h`**

```c
#ifndef __KEY_APP_H
#define __KEY_APP_H

#include "stm32f10x.h"

void Key_OnExti(void);    /* 中断里调用：只置标志 */
void Key_App_Task(void);  /* 主循环调用：消抖 + 处理 */

#endif
```

**文件：`App\key_app.c`**

```c
#include "key_app.h"
#include "key.h"
#include "led.h"
#include "delay.h"

static volatile uint8_t s_key_pressed = 0;   /* 中断与主循环都要访问，加 volatile */

void Key_OnExti(void)
{
    s_key_pressed = 1;        /* 中断里只做这一件事，几微秒就返回 */
}

void Key_App_Task(void)
{
    if (s_key_pressed == 0)
    {
        return;
    }

    Delay_ms(20);                    /* 等抖动过去 */

    if (KEY_Read() == 0)             /* 20ms 后还是低，才算真的按下 */
    {
        LED_Toggle();
    }

    s_key_pressed = 0;               /* 处理完再清：20ms 内的抖动全部丢弃 */
}
```

::: note 为什么把清标志放到最后
如果进入函数就清标志，20ms 消抖窗口里按键又在抖，`EXTI1_IRQHandler` 会再次置 1；等你返回主循环，又处理一次——**按一下翻两次**，灯看起来"没反应"。

把清零放在处理之后，窗口内的所有重复触发都在这 20ms 内被丢弃，一次按下只翻转一次。
:::

**文件：`Hardware\key.h`**（与 s4b 同一份）

```c
#ifndef __KEY_H
#define __KEY_H

#include "stm32f10x.h"

void    Key_Init(void);     /* PB1 上拉输入 */
uint8_t KEY_Read(void);     /* 0 = 按下，1 = 松开 */

#endif
```

**文件：`Hardware\key.c`**

```c
#include "key.h"

void Key_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);

    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_1;
    GPIO_Init(GPIOB, &GPIO_InitStructure);
}

uint8_t KEY_Read(void)
{
    return GPIO_ReadInputDataBit(GPIOB, GPIO_Pin_1);
}
```

**文件：`User\stm32f10x_it.c`**（在原有文件末尾追加）

```c
#include "stm32f10x_it.h"
#include "key_app.h"

void EXTI1_IRQHandler(void)
{
    if (EXTI_GetITStatus(EXTI_Line1) != RESET)
    {
        EXTI_ClearITPendingBit(EXTI_Line1);   /* 先清挂起位，再处理 */
        Key_OnExti();
    }
}
```

**文件：`Hardware\led.h`**

```c
#ifndef __LED_H
#define __LED_H

#include "stm32f10x.h"

void LED_Init(void);
void LED_On(void);
void LED_Off(void);
void LED_Toggle(void);

#endif
```

**文件：`Hardware\led.c`**（PB0 外接 LED，高电平点亮）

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

void LED_On(void)  { GPIO_SetBits(GPIOB, GPIO_Pin_0); }
void LED_Off(void) { GPIO_ResetBits(GPIOB, GPIO_Pin_0); }

void LED_Toggle(void)
{
    uint8_t level;
    level = GPIO_ReadOutputDataBit(GPIOB, GPIO_Pin_0);
    GPIO_WriteBit(GPIOB, GPIO_Pin_0, (BitAction)(1 - level));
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
        for (i = 0; i < 7; i++)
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
#include "exti.h"
#include "key_app.h"
#include "led.h"

int main(void)
{
    LED_Init();
    Key_Init();          /* PB1 上拉输入 */
    EXTI_Key_Init();     /* 复用同一个 PB1，挂上下降沿中断 */

    while (1)
    {
        Key_App_Task();      /* 大部分时间什么也不做 */
    }
}
```

::: note 为什么这样写（四个你可能想问的地方）
- **为什么中断里不直接翻转 LED？** 因为按键抖动会触发好几次。中断里只"记账"，主循环等 20ms 再确认，这是最稳的分工。
- **为什么中断里不能 `Delay_ms(20)`？** 中断执行期间，主循环停、同级中断也进不来。20ms 的阻塞会让串口丢数据、定时器错拍。
- **为什么 `s_key_pressed` 要加 `volatile`？** 这个变量在中断里被改、在主循环里被读。不加 `volatile`，编译器可能把它优化成只读一次，主循环永远看不到变化。
- **为什么先清挂起位再处理？** 处理过程中又来了新边沿，清太晚会把新事件一起清掉。先清再干活，不会丢下一次按键。
:::

---

## 代码逐行讲：每个函数改了哪个寄存器

本课一共 7 个函数，先看总表（按实际调用顺序），再逐个拆。

| 函数 | 一句话职责 | 真正动到的硬件 | 写错最先出现的现象 |
| --- | --- | --- | --- |
| `LED_Init()` | PB0 推挽输出 | `RCC->APB2ENR` bit3、`GPIOB->CRL` bit0～3 | 灯不亮 |
| `Key_Init()` | PB1 上拉输入 | `GPIOB->CRL` bit4～7 | 空闲读数乱跳 |
| `EXTI_Key_Init()` | PB1 挂到 EXTI1，并开 NVIC | `APB2ENR` bit0/3、`AFIO->EXTICR[0]`、`EXTI->IMR/FTSR/RTSR/PR`、`NVIC->ISER[0]`/`NVIC->IP[7]` | 完全不触发 |
| `LED_Toggle()` | 翻转 PB0 | 读 `GPIOB->ODR`，写 `GPIOB->BSRR` | 灯不翻 |
| `Key_OnExti()` | 中断里置标志 | 只读写 RAM，**不碰寄存器** | 主循环收不到事件 |
| `Key_App_Task()` | 消抖 + 确认 + 翻转 | 经 `KEY_Read()` 读 `GPIOB->IDR` | 按一下翻多次 |
| `EXTI1_IRQHandler()` | 清挂起位、调 `Key_OnExti` | `EXTI->PR` bit1（读 `IMR&PR`） | 反复重进中断，主循环卡住 |

### `EXTI_Key_Init()`

| 做什么 | 对应寄存器 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| 开 GPIOB + AFIO 时钟 | `RCC->APB2ENR` bit3 / bit0 | 外设默认没有时钟 | 只开 GPIOB：`EXTICR` 写不进去，永不触发 |
| PB1 配 IPU | `GPIOB->CRL` bit4～7 = `0x8` | 空闲为高，按下才产生 1→0 | 配浮空：悬空乱触发；配输出：按键直接短地 |
| 选线 | `AFIO->EXTICR[0]` bit4～7 = `0x1` | 决定 EXTI1 听 PA1 还是 PB1 | 填 `0`（GPIOA）：按 PB1 永远没反应 |
| 选边沿 + 屏蔽 | `EXTI->IMR` bit1、`FTSR` bit1、`RTSR` bit1=0 | 下降沿进中断 | 忘了 IMR：PR 有值但函数不进 |
| 清挂起 | `EXTI->PR` bit1 写 1 | 去掉初始化期间残留事件 | 上电就误进一次 |
| 开 NVIC 通道 | `NVIC->ISER[0]` bit7、`NVIC->IP[7]` | 内核侧放行 | 外设侧全对，CPU 也不响应 |

每个寄存器字段的位偏移推导见 2.1、2.2、2.3，这里不再重复。

### `EXTI1_IRQHandler()`

| 做什么 | 对应寄存器 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| `EXTI_GetITStatus(EXTI_Line1)` | 读 `EXTI->IMR & EXTI->PR` | 确认是 EXTI1 触发 | 不判断：共享函数里会误处理别的线 |
| `EXTI_ClearITPendingBit(EXTI_Line1)` | 往 `EXTI->PR` bit1 **写 1** | PR 只能写 1 清 | 不清或写 0：出中断又被拉回去，卡死 |
| `Key_OnExti()` | 不碰寄存器 | 中断里必须短 | 在这里加延时/打印：丢数据、节拍乱 |

### `Key_OnExti()`

```c
static volatile uint8_t s_key_pressed = 0;
void Key_OnExti(void) { s_key_pressed = 1; }
```

- **做什么**：只往一个 RAM 变量写 1。
- **对应寄存器**：没有。它不动任何外设寄存器——这正是它能在中断里安全调用的原因。
- **为什么**：中断服务函数里唯一该做的是"记账"。
- **写错会怎样**：若在这里 `LED_Toggle()`，等于在中断里读 `ODR` 再写 `BSRR`，抖动一来就翻好几次；若漏了 `volatile`，主循环优化后永远读不到这次写。

### `Key_App_Task()`

| 步骤 | 动到的东西 | 为什么 | 写错会怎样 |
| --- | --- | --- | --- |
| 查 `s_key_pressed` | RAM | 没事件就直接返回，省时间 | 无脑 `Delay_ms(20)`：主循环节奏被拖死 |
| `Delay_ms(20)` | 空循环，不碰寄存器 | 等机械抖动平息（5～20ms） | 延时太短：一次按下算两次 |
| `KEY_Read()` | 读 `GPIOB->IDR` bit1 | 20ms 后仍为 0 才算真按下 | 不看电平：长按抖动也算一次 |
| `LED_Toggle()` | 读 `ODR`、写 `BSRR` | 业务动作放主循环 | —— |
| 清 `s_key_pressed = 0` | RAM | 丢弃窗口内的重复触发 | 清得太早：一次按下翻两次 |

### `LED_Toggle()`

```c
uint8_t level = GPIO_ReadOutputDataBit(GPIOB, GPIO_Pin_0);   /* 读 ODR */
GPIO_WriteBit(GPIOB, GPIO_Pin_0, (BitAction)(1 - level));    /* 写 BSRR 或 BRR */
```

读的是**输出寄存器 ODR**，不是输入寄存器 IDR。读 IDR 的话，引脚被外部拉低时读到的值会误导翻转逻辑。标准库没有现成的翻转函数，所以只能"读—取反—写回"。

---

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 按了完全没反应 | 没开 AFIO 时钟；线号与引脚不符 | 在 `EXTI1_IRQHandler` 打断点 |
| 按一次跳好几次 | 没消抖，或用 `EXTI_Trigger_Both` | 改 `Falling` + 20ms 消抖 |
| 一上电就进一次 | 上电瞬间电平变化被当成边沿 | 初始化后 `EXTI_ClearITPendingBit` 一次 |
| 中断反复重进、主循环几乎不跑 | 忘了清挂起位 | 检查 `ClearITPendingBit` 是否被调用 |
| 程序像卡死 | 中断函数名拼错，跳到默认死循环 | 核对 `EXTI1_IRQHandler` 拼写 |
| 编译报 `EXTI_Init` 未定义 | 工程没加 `stm32f10x_exti.c` | 确认 Library 组里有该文件 |
| 换到 PA1 后失效 | PA1 与 PB1 共用 EXTI1，只能选一个 | 换线号或换引脚 |
| 主循环里灯不亮 | `volatile` 漏了，编译器优化掉读取 | 加上 `volatile` 再试 |

---

## 8. 练习

::: exercise 练习 1：改成上升沿
想让"松手"触发，改哪里？
:::
::: answer
`EXTI_InitStructure.EXTI_Trigger = EXTI_Trigger_Rising;`

其余不变：PB1 仍是上拉输入，松开时 0 → 1 产生上升沿。
:::

::: exercise 练习 2：同时按两个键
再加一个 PA1 的按键，能都用 EXTI1 吗？
:::
::: answer
不能。**PA1 和 PB1 共用 EXTI1**，同一时刻只能选一个端口。

要两个键各自独立中断，第二个键必须换到别的线，比如 PA2 → EXTI2 → `EXTI2_IRQHandler`。
:::

::: exercise 练习 3：为什么消抖放在主循环
放在中断里做行不行？
:::
::: answer
技术上可行（延时 20ms 再读电平），但代价是**中断被占用 20ms**：这期间串口可能丢字节、定时器节拍错乱、其他中断排队。

正确分工：中断里只记录"发生了"，主循环做"确认 + 动作"。
:::

::: selfcheck 自检
- [ ] 我能说出 EXTI 的四道关：线选择、边沿、NVIC、中断函数
- [ ] 我知道 AFIO 时钟必须开
- [ ] 我知道同号引脚共用一根 EXTI 线
- [ ] 我知道中断里不能做毫秒级延时
- [ ] 我知道 `volatile` 在中断与主循环共享变量时为什么必须加
- [ ] 看到"中断反复重进"，我知道先查挂起位有没有清
:::
