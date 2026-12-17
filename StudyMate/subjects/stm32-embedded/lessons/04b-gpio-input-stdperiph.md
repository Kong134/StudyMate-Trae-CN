---
node: s4b
title: GPIO 输入（标准库版）：按键、上拉下拉与消抖
type: practice
duration: 80
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：把引脚配成上拉或下拉输入；用一个按键切换 LED；解释"按一次却切了三次"是怎么回事，并用 10ms 消抖解决；说清浮空输入为什么会乱跳。
:::

先看四个现象：

- 手指按下去，程序一点反应都没有。
- 按一次，LED 闪了好几下——这是抖动。
- 手一松就触发，或者按住不放一直触发。
- 什么都没碰，读到的电平在 0 和 1 之间乱跳——引脚悬空了。

---

## 1. 引脚做输入时，电平从哪来

引脚做输入时，它自己**不产生电平**，只"读"外面的电压。问题是：什么都不接的时候，引脚是**悬空**的，电压不确定，读出来可能是 0，也可能是 1，还会随手指靠近而变。

解决办法是给它一个"默认值"：

| 模式 | 空闲时默认电平 | 怎么接按键 | 适合 |
| --- | --- | --- | --- |
| **上拉**（IPU） | 高（1） | 按键另一端接 **GND**，按下变 0 | **推荐**，省一个外部电阻 |
| **下拉**（IPD） | 低（0） | 按键另一端接 **3.3V**，按下变 1 | 外部电路已经是高电平有效时 |
| **浮空**（IN_FLOATING） | 不确定 | 必须外接电阻 | 外部已有上拉/下拉时才用 |

芯片内部上拉电阻约 **30~50kΩ**（典型 40kΩ），点灯、按键完全够用，所以本课**不接外部电阻**。

输入模式下，代码里要填对的四个地方：

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `RCC_APB2PeriphClockCmd` | `ENABLE` | 不开时钟，配置无效，引脚停在浮空 | 按了没反应，还乱跳 |
| `GPIO_Mode` | `GPIO_Mode_IPU` | 内部上拉，空闲读到 1 | 配 `IPD`：一上电就相当于一直按着 |
| `GPIO_Pin` | `GPIO_Pin_1` | 对应你实际接的脚（PB1） | 接 PB1、代码写 `Pin_0`：永远读不到按下 |
| 读函数 | `GPIO_ReadInputDataBit` | 读输入寄存器 IDR | 误用 `GPIO_ReadOutputDataBit`：读的是自己写的值，按键无效 |

---

## 2. 接线：一根线加一个按键

<svg class="diagram" viewBox="0 0 460 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="按键接线：PB1 接按键一端，另一端接 GND，引脚内部上拉">
  <rect class="box" x="8" y="8" width="444" height="234" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">按键：PB1 — 按键 — GND（内部上拉）</text>
  <text class="sub" x="20" y="52" font-size="11">松开读 1，按下读 0</text>

  <rect class="box acc" x="20" y="90" width="96" height="46" rx="6"/>
  <text class="label" x="68" y="118" font-size="13" text-anchor="middle">PB1</text>

  <line stroke="#2c3e50" x1="116" y1="113" x2="192" y2="113"/>
  <circle cx="196" cy="113" r="4" fill="none" stroke="#2c3e50"/>
  <circle cx="252" cy="113" r="4" fill="none" stroke="#2c3e50"/>
  <line stroke="#2c3e50" x1="199" y1="104" x2="249" y2="95"/>
  <line stroke="#2c3e50" x1="224" y1="95" x2="224" y2="78"/>
  <line stroke="#2c3e50" x1="256" y1="113" x2="320" y2="113"/>
  <text class="sub" x="224" y="72" font-size="11" text-anchor="middle">按键</text>
  <text class="sub" x="224" y="140" font-size="10" text-anchor="middle">按下 = 两端接通</text>

  <line stroke="#2c3e50" x1="320" y1="113" x2="320" y2="150"/>
  <line stroke="#2c3e50" x1="300" y1="150" x2="340" y2="150"/>
  <line stroke="#2c3e50" x1="308" y1="158" x2="332" y2="158"/>
  <line stroke="#2c3e50" x1="316" y1="166" x2="324" y2="166"/>
  <text class="sub" x="320" y="184" font-size="11" text-anchor="middle">GND</text>

  <text class="sub" x="20" y="204" font-size="11">按键看着四个脚，电气上只有两个连接点（同侧两脚内部相通）</text>
  <text class="sub" x="20" y="224" font-size="11">不用接外部电阻，芯片内部上拉（约 40kΩ）已经把 PB1 拉到 3.3V</text>
</svg>

::: note 接线 3 步
1. 按键任意一个脚 → **PB1**；
2. 按键另一个脚 → **GND**；
3. 代码里把 PB1 配成 `GPIO_Mode_IPU`（上拉输入）。
:::

::: warn 接错会看到什么
- **按键另一端接了 3.3V，代码却用上拉**：松开是 1，按下还是 1，**永远不触发**。
- **按键接 GND，代码却用下拉**：松开是 0，按下也是 0，**一上电就一直触发**。
- **配成浮空输入**：手不碰也会乱跳，按一下常常触发多次。
- **按键四个脚插错**：普通轻触键同侧两个脚是通的，插错同侧等于永远短接。插**对角线**两个脚最保险。
:::

---

## 3. 抖动：为什么按一次会触发三次

按键是金属弹片，按下和松开的瞬间会"弹跳"**5~20ms**，中间电平快速跳变好几次。程序如果在跳变期间就读，会把它当成按了好几次。

两种解决办法：

| 方法 | 做法 | 特点 |
| --- | --- | --- |
| **延时消抖**（本课） | 读到变化后等 10ms 再读一次，还一样才认 | 简单，但会阻塞 10ms |
| 状态机消抖 | 每 10ms 采样一次，连续两次相同才算变化 | 不阻塞，适合多任务 |

现在先用延时法，够用且好理解。

---

## 4. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `key.h` | `Hardware\` | 引脚宏 + 接口声明 |
| `key.c` | `Hardware\` | 初始化 + 扫描消抖 |
| `key_app.h`、`key_app.c` | `App\` | "按下切换 LED"这个业务 |
| `led.c/.h` | `Hardware\` | s3b 已写好，直接用 |
| `main.c` | `User\` | 只做初始化 + 调度 |

新增的 `key.c`、`key_app.c` 记得右键对应组 → `Add Existing Files`。

---

## 5. 完整代码

**文件：`Hardware\key.h`**

```c
#ifndef __KEY_H
#define __KEY_H

#include "stm32f10x.h"

/* 换引脚只改这三行 */
#define KEY_PORT   GPIOB
#define KEY_PIN    GPIO_Pin_1
#define KEY_RCC    RCC_APB2Periph_GPIOB

void    KEY_Init(void);
uint8_t KEY_Read(void);    /* 直接读电平：松开 1，按下 0 */
uint8_t KEY_Scan(void);    /* 带消抖：检测到"按下"这一下返回 1，其余返回 0 */

#endif
```

**文件：`Hardware\key.c`**

```c
#include "key.h"
#include "delay.h"

void KEY_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;

    RCC_APB2PeriphClockCmd(KEY_RCC, ENABLE);

    /* 上拉输入：空闲时内部把引脚拉到 3.3V，读到 1 */
    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_IPU;
    GPIO_InitStructure.GPIO_Pin   = KEY_PIN;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;  /* 输入模式下速度位无效，填它只为结构体完整 */
    GPIO_Init(KEY_PORT, &GPIO_InitStructure);
}

uint8_t KEY_Read(void)
{
    return GPIO_ReadInputDataBit(KEY_PORT, KEY_PIN);   /* 读的是 IDR，不是 ODR */
}

uint8_t KEY_Scan(void)
{
    static uint8_t key_up = 1;          /* 1 = 按键当前是松开的 */

    if (key_up && KEY_Read() == 0)      /* 上次松开，这次读到按下 */
    {
        Delay_ms(10);                   /* 等抖动过去 */
        key_up = 0;                     /* 标记：这一轮已经算过了 */
        if (KEY_Read() == 0)            /* 10ms 后还是低，确认真的按下 */
        {
            return 1;
        }
    }
    else if (KEY_Read() == 1)           /* 松开了，允许下一次检测 */
    {
        key_up = 1;
    }

    return 0;                           /* 没按下、或按住不放，都不重复触发 */
}
```

### 5.1 复用的两个文件（列全，不用翻上一课）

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

    GPIO_ResetBits(LED_PORT, LED_PIN);   /* 上电先灭 */
}

void LED_On(void)
{
    GPIO_SetBits(LED_PORT, LED_PIN);
}

void LED_Off(void)
{
    GPIO_ResetBits(LED_PORT, LED_PIN);
}

void LED_Toggle(void)
{
    uint8_t level = GPIO_ReadOutputDataBit(LED_PORT, LED_PIN);
    GPIO_WriteBit(LED_PORT, LED_PIN, (BitAction)(1 - level));
}
```

**文件：`System\delay.h`**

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
            __NOP();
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

**文件：`App\key_app.h`**

```c
#ifndef __KEY_APP_H
#define __KEY_APP_H

void Key_App_Task(void);   /* 主循环里反复调用 */

#endif
```

**文件：`App\key_app.c`**

```c
#include "key_app.h"
#include "key.h"
#include "led.h"

void Key_App_Task(void)
{
    if (KEY_Scan())        /* 只在"按下的那一下"为真 */
    {
        LED_Toggle();      /* 按一下，灯翻转一次 */
    }
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "led.h"
#include "key.h"
#include "key_app.h"

int main(void)
{
    LED_Init();
    KEY_Init();

    while (1)
    {
        Key_App_Task();    /* 扫描按键，按下就翻灯 */
    }
}
```

---

::: note 为什么这样写（四个你可能想问的地方）
- **为什么用内部上拉，不接外部电阻？** 内部上拉 30~50kΩ 已经够按键用，少一个元件、少一处焊点；只有需要更强上拉或长线时才外接。
- **为什么用延时消抖，不用状态机？** 你现在只有一个按键、主循环没有别的事，阻塞 10ms 无所谓；等有了定时器节拍（s9）再换成 10ms 采样一次的非阻塞写法。
- **为什么 `key_up` 要写 `static`？** 函数返回后局部变量就没了，`static` 让它在两次调用之间记住"上次是松开还是已经处理过"，这样才能做到按住不连发。
- **为什么 `KEY_Read` 单独封一层？** 以后换引脚、换成读寄存器位，只改这一处，调用它的地方不动。
:::

## 6. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 按了没反应 | 用了上拉但按键接的是 3.3V；或 `KEY_Init()` 没调 | 万用表量 PB1：按下应变 0V |
| 一上电就疯狂切换 | 用了下拉但按键接 GND（一直读 0） | 模式改成 `IPU` |
| 按一次切好几次 | 没消抖，或消抖延时太短 | 用 `KEY_Scan()`，延时 10ms |
| 按住不放一直切换 | 扫描函数里没锁存"已处理"标志 | 参照 `key_up` 的写法 |
| 手不碰也乱跳 | 配成了 `GPIO_Mode_IN_FLOATING` | 改 `IPU` 或 `IPD` |
| 按了没反应，手不碰也乱跳 | `RCC_APB2PeriphClockCmd` 没开 GPIOB 时钟，配置全部无效（引脚停在复位状态：浮空输入） | 检查 `KEY_Init()` 第一句 |
| 只有偶尔能按到 | 按键插在同侧两个脚（一直短接） | 改插对角两个脚 |

---

## 7. 练习

::: exercise 练习 1：按住亮、松开灭
不要"翻转"，改成按住时亮、松开时灭。代码怎么写？
:::
::: answer
不需要消抖，直接读电平即可：

```c
void Key_App_Task(void)
{
    if (KEY_Read() == 0)   /* 按下（低电平） */
        LED_On();
    else
        LED_Off();
}
```
:::

::: exercise 练习 2：消抖时间
把 `Delay_ms(10)` 改成 `Delay_ms(1)` 会怎样？改成 `Delay_ms(100)` 呢？
:::
::: answer
- **1ms**：抖动还没结束，仍可能一次按键触发多次。
- **100ms**：抖动没了，但按键反应明显变迟钝，快速连按会丢键。

10~20ms 是常用区间，能覆盖绝大多数轻触键 5~10ms 的抖动；手感特别差的按键可以加长到 30ms。
:::

::: exercise 练习 3：为什么浮空会乱跳
把模式改成 `GPIO_Mode_IN_FLOATING`，按键仍接 GND，会出现什么？为什么？
:::
::: answer
**松开时电平不确定**：引脚悬空，输入阻抗极高，周围的电场、手靠近、电源纹波都能让它跳到 1，于是程序以为一直在按。

按键接 GND 时按下能读到 0，松开就没人为它定电平了，所以必须上拉（内部或外部）。
:::

::: selfcheck 自检
- [ ] 我能说出上拉/下拉/浮空三种输入的区别和各自接法
- [ ] 我知道内部上拉约 40kΩ，所以本课不用外部电阻
- [ ] 我能解释抖动为什么会导致"按一次切三次"
- [ ] 我知道 `KEY_Scan()` 里的 `key_up` 是干什么的（防止按住连发）
- [ ] 我知道 `GPIO_ReadInputDataBit` 读的是输入寄存器，不是输出寄存器
- [ ] 给我一个"按了没反应"的板子，我知道先量哪里的电压
:::
