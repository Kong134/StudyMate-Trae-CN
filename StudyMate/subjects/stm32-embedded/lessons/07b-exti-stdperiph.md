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

先看四个现象：

- 按了完全没反应——EXTI 配了但没开 AFIO 时钟，线选错了。
- 按一次灯跳好几次——按键抖动，每次抖动都触发一次中断。
- 按下后程序像卡住——在中断里做了 `Delay_ms` 或打印。
- 能进中断一次，之后再也不进——忘了清 `PR` 挂起位。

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

---

## 3. 接线：沿用 s4b 的按键

| 序号 | 怎么接 | 说明 |
| --- | --- | --- |
| 1 | 按键一脚 → **PB1** | 用哪一脚都行，轻触键同侧两脚是通的，插**对角**两脚 |
| 2 | 按键另一脚 → **GND** | 按下时把 PB1 拉到 0 |
| 3 | 不用接电阻 | PB1 用芯片内部上拉（30~50kΩ） |

LED 沿用 s3b 的 PB0 外接 LED（PB0 → 470Ω → LED → GND），本课不新增接线。

触发方式选 **下降沿**（1 → 0），也就是"按下"那一刻。

::: warn 接错会看到什么
- **按键另一脚接 3.3V**：按下反而是高电平，下降沿永远不来，按了没反应。
- **接了按键但没调 `Key_Init()`**：PB1 停在浮空输入，中断会乱触发（读数乱跳）。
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

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 按了完全没反应 | 没开 AFIO 时钟；线号与引脚不符 | 在 `EXTI1_IRQHandler` 打断点 |
| 按一次跳好几次 | 没消抖，或用 `EXTI_Trigger_Both` | 改 `Falling` + 20ms 消抖 |
| 一上电就进一次 | 上电瞬间电平变化被当成边沿 | 初始化后 `EXTI_ClearITPendingBit` 一次 |
| 进一次后再也不进 | 忘了清挂起位 | 检查 `ClearITPendingBit` 是否被调用 |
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
- [ ] 看到"进一次不再进"，我知道先查清挂起位
:::
