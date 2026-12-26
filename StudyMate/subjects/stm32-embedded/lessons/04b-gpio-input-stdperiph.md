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

::: note 这一课不需要配合视频
原理（IDR 寄存器与 CRL/CRH 的输入模式编码、上拉下拉靠哪一位决定、机械抖动的电气本质）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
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

芯片内部上拉电阻约 **30～50kΩ**（典型 40kΩ），点灯、按键完全够用，所以本课**不接外部电阻**。

输入模式下，代码里要填对的四个地方：

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `RCC_APB2PeriphClockCmd` | `ENABLE` | 不开时钟，配置无效，引脚停在浮空 | 按了没反应，还乱跳 |
| `GPIO_Mode` | `GPIO_Mode_IPU` | 内部上拉，空闲读到 1 | 配 `IPD`：一上电就相当于一直按着 |
| `GPIO_Pin` | `GPIO_Pin_1` | 对应你实际接的脚（PB1） | 接 PB1、代码写 `Pin_0`：永远读不到按下 |
| 读函数 | `GPIO_ReadInputDataBit` | 读输入寄存器 IDR | 误用 `GPIO_ReadOutputDataBit`：读的是自己写的值，按键无效 |

### 1.1 IDR：读的永远是引脚上的真实电平

`IDR`（Input Data Register）是 32 位只读寄存器，但只有低 16 位有效：第 n 位（n = 0～15）就是第 n 号引脚此刻的电压，高 16 位保留、读出来是 0。3.3V 供电时，手册保证高于约 **2.0V** 一定读成 1、低于约 **0.8V** 一定读成 0，中间 0.8～2.0V 是不确定区（输入脚内部带施密特触发器，有迟滞，会把缓变的电压整成干净的 0/1）。

| 你想读 | 标准库写法 | 等价寄存器写法 |
| --- | --- | --- |
| PB1 的电平 | `GPIO_ReadInputDataBit(GPIOB, GPIO_Pin_1)` | `(GPIOB->IDR >> 1) & 0x1` |
| 整个端口的 16 位 | `GPIO_ReadInputData(GPIOB)` | `GPIOB->IDR & 0xFFFF` |

两个容易混淆的点：

- **`IDR` 读的是引脚电压，不是"你写进去的值"**。你写的是 `ODR`，按键、传感器改的是引脚电压，只有 `IDR` 反映后者。
- **输入模式下 `ODR` 换了工作**：它不再表示"输出什么"，而是表示"上拉还是下拉"（见 1.3）。所以这时读 `ODR` 得到的不是引脚电平。

### 1.2 CRL/CRH 里，输入模式的 4 位编码

每个引脚在 `CRL`（脚 0～7）或 `CRH`（脚 8～15）里占 **4 位**：高 2 位 `CNF[1:0]`、低 2 位 `MODE[1:0]`。

**`MODE = 00` 就表示"这是输入脚"**，此时 `CNF` 决定是哪种输入：

| 模式 | CNF | MODE | 4 位二进制 | 4 位十六进制 | 标准库宏 |
| --- | --- | --- | --- | --- | --- |
| 模拟输入（给 ADC 用） | `00` | `00` | `0000` | `0x0` | `GPIO_Mode_AIN` |
| 浮空输入 | `01` | `00` | `0100` | **`0x4`** | `GPIO_Mode_IN_FLOATING` |
| 上拉/下拉输入 | `10` | `00` | `1000` | **`0x8`** | `GPIO_Mode_IPU` / `GPIO_Mode_IPD` |
| 推挽输出 50MHz（对照） | `00` | `11` | `0011` | `0x3` | `GPIO_Mode_Out_PP` |

注意 `0x8` 这个编码**只说了"要上下拉"，没说拉上还是拉下**——这是最容易漏的一环，下一节单独讲。

### 1.3 上拉还是下拉，由 ODR 那一位决定

这是本课最该记住的一条：

> **`CNF = 10` 只表示"启用内部上下拉电阻"；到底接 3.3V 还是接 GND，由 `ODR` 的对应位决定：`ODR = 1` → 上拉，`ODR = 0` → 下拉。**

同一份 `0x8` 编码，靠 `ODR` 一位就变成两种完全相反的模式。标准库的 `GPIO_Init` 就是先改 `ODR`、再改 `CRL/CRH`：

| 库函数入参 | 库内部先做的事 | 再写的 4 位 |
| --- | --- | --- |
| `GPIO_Mode_IPU` | `GPIOx->BSRR = 1 << n`（把 ODR 那一位写 1） | `0x8` |
| `GPIO_Mode_IPD` | `GPIOx->BRR = 1 << n`（把 ODR 那一位写 0） | `0x8` |
| `GPIO_Mode_IN_FLOATING` | 不动 `ODR` | `0x4` |

所以**上拉和下拉在 CRL 里长得一模一样**，差别全在 ODR。手动改寄存器时若只写了 `0x8`、忘了配 ODR，模式就取决于复位值（`ODR` 复位为 0）——实际得到的是**下拉输入**。这正是"我明明想配上拉，结果反了"的常见原因。

### 1.4 手写寄存器版：不调库也能配出上拉输入

以 PB1 上拉输入为例，`GPIO_Init` 干的事等价于这四句：

```c
RCC->APB2ENR |= (1 << 3);        /* ① 开 GPIOB 时钟（bit3） */

GPIOB->BSRR   = (1 << 1);        /* ② ODR1 = 1 → 将来是"上拉"（要下拉就改写成 BRR） */

GPIOB->CRL &= ~(0xF << 4);       /* ③ 清 PB1 的 4 位（bit7~bit4） */
GPIOB->CRL |=  (0x8 << 4);       /* ④ CNF=10, MODE=00 → 上拉/下拉输入 */

uint8_t level = (GPIOB->IDR >> 1) & 0x1;   /* 读电平：1 松开，0 按下 */
```

三点解释：

1. **位移怎么算**：脚号 0～7 用 `CRL`、8～15 用 `CRH`，每脚 4 位，所以位移 = `(脚号 % 8) * 4`。PB1 → `(1 % 8) * 4 = 4`。
2. **为什么先 `&=` 再 `|=`**：一个寄存器装着 8 个脚的配置，直接 `=` 会把另外 7 个脚一起改掉。
3. **顺序建议"先 ODR、后 CRL"**：反过来会有一小段时间"上下拉已生效、方向还没切"，引脚状态不确定；有外部上拉时可能多耗一点电。肉眼看不出来，但手册上就是这么推荐的。

### 1.5 为什么按键一定要上拉或下拉

按键只是一片金属弹片，它**只会"接通"和"断开"，不会产生电压**。松开时它把引脚和任何东西都断开——引脚就是**悬空**的。

悬空意味着输入阻抗高达 MΩ 级，此时引脚电平由**漏电流、空气里的电磁干扰、你手指的感应电荷、电源纹波**共同决定，读数在 0/1 之间随机跳。更糟的是悬空输入会让引脚内部的输入缓冲器长期停在"半高"状态，两只管子同时微导通，白白多耗几十 µA。

给一个 30～50kΩ 的电阻把引脚"默认"接到 3.3V（上拉）或 GND（下拉），悬空就变成了确定的默认电平：

| 接法 | 空闲读到 | 按下读到 | 程序判断 |
| --- | --- | --- | --- |
| 内部上拉 + 按键接 GND | 1 | 0 | 读到 0 = 按下（本课） |
| 内部下拉 + 按键接 3.3V | 0 | 1 | 读到 1 = 按下 |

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
- **按键接 GND，代码却用下拉**：松开是 0，按下也是 0，`KEY_Scan()` 第一次调用就当成"按下"翻转一次，之后 `key_up` 锁死为 0，**再也不响应**（只翻转一次，不是一直触发）。
- **配成浮空输入**：手不碰也会乱跳，按一下常常触发多次。
- **按键四个脚插错**：普通轻触键同侧两个脚是通的，插错同侧等于永远短接。插**对角线**两个脚最保险。
:::

---

## 3. 抖动：为什么按一次会触发三次

按键是金属弹片，按下和松开的瞬间会"弹跳"**5～20ms**，中间电平快速跳变好几次。程序如果在跳变期间就读，会把它当成按了好几次。

两种解决办法：

| 方法 | 做法 | 特点 |
| --- | --- | --- |
| **延时消抖**（本课） | 读到变化后等 10ms 再读一次，还一样才认 | 简单，但会阻塞 10ms |
| 状态机消抖 | 每 10ms 采样一次，连续两次相同才算变化 | 不阻塞，适合多任务 |

现在先用延时法，够用且好理解。

### 3.1 抖动在电气上到底是什么

轻触按键内部是金属弹片压在两个触点上。按下的一瞬间，弹片不是"啪"一下贴住，而是**弹跳着接触若干次**才稳定，松开时同理。电气上表现为：

- 引脚在 **1 ↔ 0 之间快速来回跳变若干次**，整个过程持续 **0.5～20ms**；
- 每次接触的**接触电阻都不一样**（几十 Ω 到几 kΩ），所以波形上有毛刺、有台阶；
- 弹片和导线的**寄生电容**会把跳变变成带尖峰的波形。

关键在于速度差：STM32 主频 72MHz，`KEY_Read()` 一条指令几十纳秒就能读完一次电平，主循环空转时**一秒内能把这段抖动采样上万次**，于是"按一次"被读成"按了很多次"。注意引脚内部的施密特触发器只能把"缓变的电压"整成干净的 0/1，它**不会**帮你消除"快速地反复跨过阈值"这件事。

为什么软件延时 10～20ms 有效：

1. 抖动总时长通常 **≤ 10ms**，等 10ms 后弹片已经稳定贴住（或完全分开）；
2. 第二次读到的就是**稳定的、可信的电平**；
3. 这 10ms 里程序什么都不做，所以中途读到的所有毛刺都被"跳过去"了。

反过来看两个极端：延时太短（1ms）抖动还没结束；延时太长（100ms）虽然一定准，但按键反应明显迟钝、快按会丢键。

另一种思路是硬件消抖：**RC 低通 + 施密特触发器**，把毛刺在进引脚之前就滤掉。本课不用，但要知道它存在——工业产品上两者常一起用。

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
- **为什么用内部上拉，不接外部电阻？** 内部上拉 30～50kΩ 已经够按键用，少一个元件、少一处焊点；只有需要更强上拉或长线时才外接。
- **为什么用延时消抖，不用状态机？** 你现在只有一个按键、主循环没有别的事，阻塞 10ms 无所谓；等有了定时器节拍（s9）再换成 10ms 采样一次的非阻塞写法。
- **为什么 `key_up` 要写 `static`？** 函数返回后局部变量就没了，`static` 让它在两次调用之间记住"上次是松开还是已经处理过"，这样才能做到按住不连发。
- **为什么 `KEY_Read` 单独封一层？** 以后换引脚、换成读寄存器位，只改这一处，调用它的地方不动。
:::

## 代码逐行讲：每个函数改了哪个寄存器

先看总表，再逐句拆：

| 标准库调用 | 实际动作 | 对应寄存器 |
| --- | --- | --- |
| `RCC_APB2PeriphClockCmd(KEY_RCC, ENABLE)` | `APB2ENR` 的 bit3 置 1 | `RCC->APB2ENR` |
| `GPIO_Init(KEY_PORT, &结构体)` 配 `IPU` | 先把 `ODR1` 置 1，再把 PB1 那 4 位写成 `0x8` | `GPIOB->BSRR` + `GPIOB->CRL` |
| `GPIO_ReadInputDataBit(KEY_PORT, KEY_PIN)` | 取 `IDR` 的第 1 位 | `GPIOB->IDR` |
| `Delay_ms(10)` | 空循环（以后换成 SysTick），完全不碰 GPIO | 无 |
| `GPIO_SetBits` / `GPIO_ResetBits`（LED） | 往 `BSRR` 低 16 位 / `BRR` 写 1 | `GPIOB->BSRR` / `GPIOB->BRR` |
| `GPIO_ReadOutputDataBit`（`LED_Toggle` 里用） | 取 `ODR` 的第 0 位 | `GPIOB->ODR` |

### 第 1 句：`RCC_APB2PeriphClockCmd(KEY_RCC, ENABLE)`

```c
RCC->APB2ENR |= (1 << 3);   /* KEY_RCC 是 GPIOB 时，实际就是这一句 */
```

- 为什么用 `|=`：`APB2ENR` 里还开着 GPIOA、AFIO 等别的位，直接赋值会把它们一起关掉。
- 不写会怎样：后面写的 `CRL` **被丢弃**，引脚停在复位值（浮空输入）——于是按键既能"偶尔按到"，又会自己乱跳。
- PB0（LED）和 PB1（按键）**是同一个端口，只需要开一次 GPIOB 时钟**。`LED_Init()` 里已经开过一次，再开一次没有副作用（只是重复置 1）。

### 第 2 句：填结构体（结构体不碰硬件）

```c
GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_IPU;      /* 上拉输入 */
GPIO_InitStructure.GPIO_Pin   = KEY_PIN;            /* PB1 */
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;   /* 输入模式下无效 */
```

- `GPIO_Mode_IPU` → 库内部写 `CNF=10, MODE=00`，即 4 位 `0x8`；
- `GPIO_Mode_IPD` → 同样写 `0x8`，**区别只在 ODR**（`IPD` 先把 `ODR` 那一位清 0）；
- `GPIO_Mode_IN_FLOATING` → 写 `0x4`，且不动 `ODR`；
- `GPIO_Speed` 只在输出模式下有意义（`MODE != 00` 时才用得上），输入模式填什么都不影响引脚，留着只为让结构体成员都有值。

### 第 3 句：`GPIO_Init(KEY_PORT, &GPIO_InitStructure)`

等价的手写版（1.4 节已给全，这里再贴一次）：

```c
GPIOB->BSRR = (1 << 1);        /* ODR1 = 1：选上拉 */
GPIOB->CRL &= ~(0xF << 4);     /* 清 PB1 的 4 位 */
GPIOB->CRL |=  (0x8 << 4);     /* CNF=10, MODE=00 */
```

- **`GPIO_Init` 会同时改两个寄存器**（`ODR` 和 `CRL`）。很多人以为它只改 `CRL`，自己手写时"抄了一半"，结果上拉变成了下拉。
- 配错会怎样：写成 `IPD`（`ODR1 = 0`）→ 松开读到 0、按下也读到 0 → 上电第一次扫描就当成"按下"，灯翻转一次后 `key_up` 锁死，之后怎么按都没反应。

### 第 4 句：`GPIO_ReadInputDataBit(KEY_PORT, KEY_PIN)`

```c
return (uint8_t)((GPIOB->IDR >> 1) & 0x01);
```

- 读的是 `IDR`（输入数据寄存器），**不是 `ODR`**。读 `ODR` 拿到的是"我要输出什么"；输入模式下它表示上下拉选择，跟按键一点关系都没有。
- 返回类型是 `uint8_t`，只有 0 或 1。
- 写错会怎样：误用 `GPIO_ReadOutputDataBit()` → 上拉时 `ODR1` 恒为 1 → **永远读不到按下**，现象和"接错线"一模一样。

### 第 5 句：`KEY_Scan()` 里的五个动作

```c
static uint8_t key_up = 1;          /* ① 记住"上一次是不是松开" */
if (key_up && KEY_Read() == 0)      /* ② 只在"松开→按下"这一下进入 */
{
    Delay_ms(10);                   /* ③ 等抖动结束 */
    key_up = 0;                     /* ④ 锁存：本轮已处理，按住不再触发 */
    if (KEY_Read() == 0) return 1;  /* ⑤ 二次确认 */
}
```

| 动作 | 目的 | 少了它会怎样 |
| --- | --- | --- |
| ① `static key_up` | 在两次调用之间记住状态 | 按住不放时每轮都返回 1，灯狂闪 |
| ② `key_up && 读到 0` | 只在**边沿**触发 | 变成"电平触发"，按住就连发 |
| ③ `Delay_ms(10)` | 跳过 5～20ms 的弹跳 | 一次按键被读成好几次 |
| ④ `key_up = 0` | 锁存"已处理" | 同一次按下里会重复进入 |
| ⑤ 第二次读 | 确认 10ms 后仍是低 | 一个毛刺就误触发 |

`Delay_ms(10)` 期间 CPU 在空转、什么都不能干（阻塞）。所以 10ms 是"消抖可靠"和"主循环响应"的折中，不是随便取的数。

### 第 6 句：`LED_Toggle()` 为什么"读 ODR 再写回"

```c
uint8_t level = GPIO_ReadOutputDataBit(LED_PORT, LED_PIN);   /* 读 ODR 第 0 位 */
GPIO_WriteBit(LED_PORT, LED_PIN, (BitAction)(1 - level));    /* 写 BSRR 或 BRR */
```

- 这里读 `ODR` 是**对的**——翻灯要的是"我原来输出什么"，不是引脚电平；
- 对比记忆：**按键读 `IDR`，翻灯读 `ODR`**。两个函数名很像、用途完全不同，这是本课最容易混的一处；
- 写错会怎样：把 `GPIO_ReadOutputDataBit` 换成 `GPIO_ReadInputDataBit`，推挽输出时引脚电平等于输出电平，灯还能翻；一旦 LED 接法让两者不一致（开漏 + 外部上拉、引脚被外部拉低），翻转就会乱。

### 第 7 句：`main()` 里为什么先 LED 后按键

```c
LED_Init();     /* 先让灯有个确定状态（灭） */
KEY_Init();     /* 再配按键 */
while (1) Key_App_Task();
```

- 两者互不依赖，顺序不影响功能；但**先初始化输出、后初始化输入**是好习惯：上电瞬间灯就有确定状态，不会出现"按键先配好、灯还没配，手一碰就亮"的错觉。
- `while (1)` 里只有一句，说明"驱动"和"业务"已经分开：`KEY_Scan()` 管电平与消抖，`Key_App_Task()` 管"按下要干什么"。

## 6. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 按了没反应 | 用了上拉但按键接的是 3.3V；或 `KEY_Init()` 没调 | 万用表量 PB1：按下应变 0V |
| 上电只翻转一次，之后按键没反应 | 用了下拉但按键接 GND（一直读 0，第一次扫描就当成按下） | 模式改成 `IPU` |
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

10～20ms 是常用区间，能覆盖绝大多数轻触键 5～10ms 的抖动；手感特别差的按键可以加长到 30ms。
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
