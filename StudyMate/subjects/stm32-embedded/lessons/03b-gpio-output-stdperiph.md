---
node: s3b
title: GPIO 输出（标准库版）：从板载 LED 到外接 LED
type: practice
duration: 80
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：用标准库让一个引脚输出高/低电平；算出 LED 该串多大电阻；分清推挽和开漏；知道"代码没错但灯不亮"时先查哪三处。
:::

先看三个现象：

- 程序烧进去了，灯一点反应都没有——引脚搞错了，或者 GPIO 时钟没开。
- 灯亮了但很暗——电阻太大，或者用了开漏却没加上拉。
- 编译报 `undefined symbol LED_Init`——文件写好了，但没加进工程。

---

## 1. 一个引脚能干什么

引脚内部有上下两只 MOS 开关管，串联在 3.3V 和 GND 之间，两种"用法"决定它的性格：

| 模式 | 能做什么 | 典型用途 |
| --- | --- | --- |
| **推挽**（Push-Pull） | 能主动输出高，也能主动拉低 | 点灯、驱动数字器件 |
| **开漏**（Open-Drain） | **只能主动拉低**，输出高要靠外部上拉电阻 | I2C、5V 器件、多个设备共用一根线 |

本课点灯用**推挽**。开漏的坑记住一句就够：**配成开漏又不接上拉，灯要么不亮，要么很暗。**

输出模式下，代码里一共就四个地方要填对：

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `RCC_APB2PeriphClockCmd` | `ENABLE` | 不开时钟，后面写的配置全无效 | 灯完全不亮，怎么改引脚都没用 |
| `GPIO_Mode` | `GPIO_Mode_Out_PP` | 推挽能主动输出高和低 | 配成 `Out_OD` 又不接上拉：灯不亮或很暗 |
| `GPIO_Pin` | `GPIO_Pin_0` | 对应你实际插的脚（PB0） | 插 PB0、代码写 `Pin_1`：灯不亮 |
| `GPIO_Speed` | `GPIO_Speed_50MHz` | 决定翻转速度上限 | 点灯看不出来；高频翻转时上升沿变缓 |

---

## 2. 为什么必须串电阻

LED 不是电阻，它导通后两端电压几乎不变（红色约 2V），剩下的电压全落在电阻上。不串电阻，电流会大到烧 LED 或烧引脚。

$$\text{电阻} = \frac{3.3\text{V} - 2.0\text{V}}{3\text{mA}} \approx 430\,\Omega \;\rightarrow\; \text{取常用的 } 470\,\Omega$$

- 470Ω 时电流约 **2.8mA**，灯够亮，引脚很安全（单个 IO 上限 25mA）。
- 用 1kΩ 也能亮，只是暗一些。

---

## 3. 第一步：先点板载 LED（一根线都不用接）

板子上自带一只 LED，接在 **PC13**，**低电平点亮**（写 0 亮，写 1 灭）。先用它验证"工具链是通的"，不引入接线问题。

::: warn PC13 只适合验证，不适合做实验
PC13 属于备份域，官方限制**最大 3mA、速度 2MHz**，驱动能力很弱。所以第一课用它点一下就行，真正做实验请用外接 LED（下面第二步）。
:::

---

## 4. 第二步：外接 LED 到 PB0

<svg class="diagram" viewBox="0 0 460 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="外接 LED 接线：PB0 经 470 欧电阻接 LED 到 GND">
  <rect class="box" x="8" y="8" width="444" height="234" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">外接 LED：PB0 → 470Ω → LED → GND</text>
  <text class="sub" x="20" y="52" font-size="11">高电平点亮：写 1 亮，写 0 灭</text>

  <rect class="box acc" x="20" y="90" width="96" height="46" rx="6"/>
  <text class="label" x="68" y="118" font-size="13" text-anchor="middle">PB0</text>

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

  <text class="sub" x="20" y="204" font-size="11">LED 长脚是正极，接电阻一侧；短脚是负极，接 GND</text>
  <text class="sub" x="20" y="224" font-size="11">面包板上从 PB0 引一根线，中间串电阻，再进 LED 长脚</text>
</svg>

::: note 接线 4 步
1. **PB0** → 470Ω 一端；
2. 470Ω 另一端 → **LED 长脚**（正极）；
3. **LED 短脚**（负极）→ **GND**；
4. ST-Link 四根线照旧（3V3 / SWDIO / SWCLK / GND），烧录。
:::

::: warn 接错会看到什么
- **LED 装反**（长脚接 GND）：完全不亮，调换两个脚即可。
- **不串电阻**：电流过大，LED 发烫、寿命骤减，甚至烧掉引脚。
- **接 3.3V 而不是 GND**：变成低电平点亮，程序里写 1 反而灭。
- **接了 PA0 却按 PB0 写程序**：不亮，先核对丝印和代码里的引脚。
:::

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `led.h` | `Hardware\` | 引脚宏 + 接口声明 |
| `led.c` | `Hardware\` | 初始化与开关灯 |
| `blink.h`、`blink.c` | `App\` | 闪灯节奏（业务） |
| `main.c` | `User\` | 只做初始化 + 调度 |
| `delay.c/.h` | `System\` | 延时，s2b 已建好 |

建完 `led.c`、`blink.c` 后：右键 `Hardware` / `App` 组 → `Add Existing Files`；魔术棒 → `C/C++` → `Include Paths` 加上 `.\Hardware`、`.\App`。

---

## 6. 完整代码

**文件：`Hardware\led.h`**

```c
#ifndef __LED_H
#define __LED_H

#include "stm32f10x.h"

/* 换引脚只改这三行：板载 LED 用 GPIOC / Pin_13（低电平点亮） */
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

    /* 1. 先开 GPIO 时钟：忘了这一句，后面全白配 */
    RCC_APB2PeriphClockCmd(LED_RCC, ENABLE);

    /* 2. 配成推挽输出，速度 50MHz（点灯用 2MHz 也够，习惯写 50MHz） */
    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_Out_PP;
    GPIO_InitStructure.GPIO_Pin   = LED_PIN;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(LED_PORT, &GPIO_InitStructure);

    /* 3. 上电先灭，避免"一通电就亮"的误会 */
    GPIO_ResetBits(LED_PORT, LED_PIN);
}

void LED_On(void)
{
    GPIO_SetBits(LED_PORT, LED_PIN);      /* 输出高 */
}

void LED_Off(void)
{
    GPIO_ResetBits(LED_PORT, LED_PIN);    /* 输出低 */
}

void LED_Toggle(void)
{
    /* 标准库没有 Toggle 函数：先读当前输出，再取反写回 */
    uint8_t level = GPIO_ReadOutputDataBit(LED_PORT, LED_PIN);
    GPIO_WriteBit(LED_PORT, LED_PIN, (BitAction)(1 - level));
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

/*
 * 粗略延时：靠空循环消耗时间，不精确。
 * 72MHz 主频下约 7200 次循环 ≈ 1ms，换主频要重新标定。
 */
void Delay_ms(uint32_t ms)
{
    uint32_t i;
    while (ms--)
    {
        for (i = 0; i < 7200; i++)
        {
            __NOP();          /* 空操作，防止编译器把空循环优化掉 */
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

**文件：`App\blink.h`**

```c
#ifndef __BLINK_H
#define __BLINK_H

void Blink_Task(void);   /* 主循环里反复调用 */

#endif
```

**文件：`App\blink.c`**

```c
#include "blink.h"
#include "led.h"
#include "delay.h"

void Blink_Task(void)
{
    LED_Toggle();
    Delay_ms(500);        /* 亮 500ms、灭 500ms → 1 秒一个来回 */
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "led.h"
#include "blink.h"

int main(void)
{
    LED_Init();           /* 引脚怎么配，全在驱动里 */

    while (1)
    {
        Blink_Task();     /* 业务逻辑，一行调用 */
    }
}
```

::: note 如果先用板载 LED 验证
把 `led.h` 里三行改成：

```c
#define LED_PORT   GPIOC
#define LED_PIN    GPIO_Pin_13
#define LED_RCC    RCC_APB2Periph_GPIOC
```

再把 `LED_On()` 里的 `GPIO_SetBits` 和 `LED_Off()` 里的 `GPIO_ResetBits` **互换**——因为 PC13 是**低电平点亮**。**还有 `LED_Init()` 最后那一行也要改**：`GPIO_ResetBits` 换成 `GPIO_SetBits`，否则上电瞬间灯就是亮的（低电平=亮）。
:::

---

::: note 为什么这样写（四个你可能想问的地方）
- **为什么用 `LED_PORT`/`LED_PIN` 宏，不直接写 `GPIOB, GPIO_Pin_0`？** 换引脚只改头文件一行，`led.c` 一个字都不用动。
- **为什么自己写 `LED_Toggle`？** 标准库没有提供现成的翻转函数，只能读输出寄存器再取反写回。
- **为什么 `LED_Init()` 最后先 `ResetBits`？** 上电时寄存器是复位值（低），显式写一次是为了让"初始状态"写在代码里，不靠运气。
- **为什么不用 `GPIO_Mode_Out_OD`？** 开漏只能拉低，输出高要靠外部上拉；点灯用推挽最直接。
:::

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 灯完全不亮 | 没调 `LED_Init()`；或 `RCC_APB2PeriphClockCmd` 漏了 | 先量 PB0 电压，写 1 时应约 3.3V |
| 编译报 `undefined symbol LED_Init` | `led.c` 没加进 `Hardware` 组 | 右键组 → `Add Existing Files` |
| 报 `cannot open source input file "led.h"` | `Include Paths` 没加 `.\Hardware` | 魔术棒 → C/C++ → Include Paths |
| 灯常亮不闪 | `while(1)` 里没调 `Blink_Task()`；或 `Delay_ms` 里没真正延时 | 单步看是否卡在延时函数 |
| 灯很暗 | 电阻过大；或误配成 `GPIO_Mode_Out_OD` 且没上拉 | 换 470Ω；模式改回 `Out_PP` |
| 板载灯写 1 反而灭 | PC13 是低电平点亮 | 互换 On/Off 里的 `SetBits`/`ResetBits` |
| 点灯正常，但高频翻转时波形变差 | `GPIO_Speed` 配成了 2MHz | 点灯看不出来，示波器看上升沿；改 `GPIO_Speed_50MHz` |

---

## 8. 开漏到底什么时候用（先记住场景）

- **能主动输出低，输出高要靠外部上拉**，所以接 5V 器件时不会被 3.3V 灌电流。
- **多个设备共用一根线**：I2C 的 SDA/SCL 就是开漏 + 上拉，谁都能拉低，谁都不硬拉高，才不会短路。

本课先不用，等学到 I2C 再回来看这一节。

---

## 9. 练习

::: exercise 练习 1：算电阻
想让 LED 电流约 5mA，红色 LED 压降 2V，3.3V 供电，串多大电阻？
:::
::: answer
(3.3 − 2.0) ÷ 0.005 = 260Ω，取标准值 **270Ω**。电流越大越亮，但别超过引脚 25mA 的上限。
:::

::: exercise 练习 2：改节奏
要点亮 100ms、熄灭 900ms（"心跳"效果），`Blink_Task()` 怎么改？
:::
::: answer
```c
void Blink_Task(void)
{
    LED_On();
    Delay_ms(100);
    LED_Off();
    Delay_ms(900);
}
```
`LED_Toggle()` 只能做等亮等灭；要不对等，就直接用 On/Off + 两个不同延时。
:::

::: exercise 练习 3：为什么不亮
同学把 `GPIO_Mode_Out_PP` 写成了 `GPIO_Mode_Out_OD`，其余全对，也没有外接上拉。现象是什么？
:::
::: answer
**灯不亮**（或极暗）。

开漏只能主动拉低，输出"高"时引脚其实是悬空的，没有上拉就没有 3.3V，LED 得不到电压。点灯一律用 `Out_PP`。
:::

::: selfcheck 自检
- [ ] 我能说出推挽和开漏的区别，以及开漏必须配上拉
- [ ] 我能算出点灯该串多大电阻，并说出为什么
- [ ] 我知道 GPIO 时钟不开，配置全部无效
- [ ] 我知道 `GPIO_SetBits` / `GPIO_ResetBits` / `GPIO_WriteBit` 各干什么
- [ ] 报 `undefined symbol` 和 `cannot open source input file` 时，我知道分别查哪里
- [ ] 我能不看代码，说出 `LED_Init()` 的三个步骤
:::
