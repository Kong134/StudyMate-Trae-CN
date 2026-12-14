---
node: s13b
title: I2C 与 OLED（标准库版）：两根线点亮一块屏
type: practice
duration: 100
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：用两根线把 PB6/PB7 接到 OLED；理解"起始—地址—应答—数据—停止"这五步；用软件模拟 I2C 点亮屏幕、清屏、画出进度条；分清"全黑""花屏""卡住不动"分别是哪一步错了。
:::

先看四个现象：

- 通电后屏幕全黑，一点反应都没有——没初始化，或者 SCL/SDA 接反。
- 屏幕亮了，但满屏雪花、乱码——地址错了，或者数据当命令发了。
- 程序跑一下就卡死——从机没应答（ACK），代码在死等。
- 只有上半屏有内容，下半屏黑的——页地址没设对。

---

## 1. I2C 为什么只要两根线

I2C 是**同步**总线：一根 **SCL** 管节奏（时钟），一根 **SDA** 传数据。所有设备都挂在同样两根线上，靠**地址**区分谁在说话。

两条硬规矩：

1. **两根线都必须开漏 + 上拉**。开漏意味着"谁都能拉低，谁都不硬拉高"——这样多个设备同时接在一根线上不会打架（短路）。空闲时由上拉电阻把线拉到 3.3V。
2. **SDA 只能在 SCL 为低电平时变化**。SCL 高电平期间 SDA 变化，会被当成"起始"或"停止"信号。

| 情况 | SCL 高时 SDA 怎么动 | 含义 |
| --- | --- | --- |
| 起始 | 高 → 低 | 我要开始说话了 |
| 停止 | 低 → 高 | 我说完了 |
| 数据 | 保持不变 | 这一位是 0 还是 1 |

---

## 2. 写一个字节到 OLED 的完整流程

```
START → 0x78(地址+写) → ACK → 0x00(后面是命令) → ACK → 命令字节 → ACK → STOP
START → 0x78(地址+写) → ACK → 0x40(后面是数据) → ACK → 数据… → ACK → STOP
```

三个数必须记牢：

| 数 | 含义 | 写错的后果 |
| --- | --- | --- |
| `0x78` | OLED 地址 `0x3C` 左移一位 + 写位 0 | 地址错：无应答，程序卡住 |
| `0x00` | 控制字节：**后面是命令** | 当数据发：屏幕花屏 |
| `0x40` | 控制字节：**后面是数据** | 当命令发：屏幕无变化或乱显示 |

::: note 为什么地址要左移一位
7 位地址 + 1 位读写标志拼成一个字节。`0x3C << 1 = 0x78` 是写，`0x3C << 1 | 1 = 0x79` 是读。模块背面常印 "0x3C" 或 "0x78"，都是同一块屏。
:::

---

## 3. 接线：四根线

<svg class="diagram" viewBox="0 0 460 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="OLED 接线：VCC 接 3.3V，GND 接 GND，SCL 接 PB6，SDA 接 PB7">
  <rect class="box" x="8" y="8" width="444" height="234" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">OLED（I2C 四线）：3.3V / GND / PB6 / PB7</text>

  <rect class="box" x="20" y="60" width="130" height="140" rx="8"/>
  <text class="label" x="85" y="82" font-size="12" text-anchor="middle">STM32</text>
  <text class="sub" x="30" y="108" font-size="11">3.3V</text>
  <text class="sub" x="30" y="132" font-size="11">GND</text>
  <text class="sub" x="30" y="156" font-size="11">PB6</text>
  <text class="sub" x="30" y="180" font-size="11">PB7</text>

  <rect class="box" x="300" y="60" width="140" height="140" rx="8"/>
  <text class="label" x="370" y="82" font-size="12" text-anchor="middle">OLED 模块</text>
  <text class="sub" x="312" y="108" font-size="11">VCC</text>
  <text class="sub" x="312" y="132" font-size="11">GND</text>
  <text class="sub" x="312" y="156" font-size="11">SCL</text>
  <text class="sub" x="312" y="180" font-size="11">SDA</text>

  <line stroke="#2c3e50" x1="150" y1="104" x2="300" y2="104"/>
  <line stroke="#2c3e50" x1="150" y1="128" x2="300" y2="128"/>
  <line stroke="#2c3e50" x1="150" y1="152" x2="300" y2="152"/>
  <line stroke="#2c3e50" x1="150" y1="176" x2="300" y2="176"/>

  <text class="sub" x="20" y="218" font-size="11">VCC 一定接 3.3V，别接 5V；PB6 是 SCL，PB7 是 SDA，别接反</text>
</svg>

::: note 接线 4 步
1. 模块 **VCC** → 板子 **3.3V**；
2. 模块 **GND** → 板子 **GND**；
3. 模块 **SCL** → **PB6**；
4. 模块 **SDA** → **PB7**。

模块背面通常自带 4.7kΩ 上拉电阻（丝印能看到小电阻）。如果你的模块没有，PB6/PB7 要各外接一个 4.7kΩ 到 3.3V。
:::

::: warn 接错会看到什么
- **VCC 接 5V**：部分模块会烧，至少显示异常。
- **SCL/SDA 接反**：屏幕全黑，程序卡在等 ACK。
- **只接 SCL/SDA 不接 GND**：屏幕全黑或偶尔闪。
- **模块没有上拉电阻**：波形爬不上去，同样卡住——这类模块要外接 4.7kΩ。
:::

---

## 4. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `GPIO_Mode` | `GPIO_Mode_Out_OD` | 必须开漏，才能"只拉低、靠上拉拉高" | 配 `Out_PP`：两根线互相硬顶，波形异常、通信失败 |
| `GPIO_Speed` | `GPIO_Speed_50MHz` | 决定边沿速度，10MHz 档在 400kHz 下就够，取 50MHz 更稳 | 速度太低：高速时波形变圆 |
| `Delay_us` | `Delay_us(2)` | 每位要 3 次延时，合计约 6µs，总线约 160kHz | 太短：时序不满足；太长：刷新慢、看着像卡住 |
| 地址字节 | `0x78` | `0x3C << 1` | 写错：无应答，卡死 |
| 控制字节 | `0x00` 命令 / `0x40` 数据 | SSD1306 靠它区分命令和数据 | 混用：花屏或无反应 |
| 初始化命令序列 | 见代码 `OLED_Init` | 不开电荷泵，屏幕不亮 | 少了 `0x8D/0x14`：全黑 |

::: note 本课用"软件模拟 I2C"，不用硬件 I2C 外设
原因有三个：**时序看得见**（每一根线是你亲手拉的）、**不受外设怪问题影响**（F1 的硬件 I2C 有已知的卡死问题，新手很难查）、**和江协的讲法一致**。

等你到阶段二用 HAL，直接调 `HAL_I2C_Master_Transmit` 就行，理解成本课这套时序后，那个函数就是"帮你把下面这些位操作做完"。
:::

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `i2c_soft.h`、`i2c_soft.c` | `Hardware\` | 软件 I2C：起始/停止/发字节/等应答 |
| `oled.h`、`oled.c` | `Hardware\` | SSD1306：初始化、清屏、写数据、进度条 |
| `oled_app.h`、`oled_app.c` | `App\` | 屏上显示什么（本课是进度条动画） |
| `delay.c/.h` | `System\` | 位延时，s2b 已建 |
| `main.c` | `User\` | 初始化 + 调度 |

---

## 6. 完整代码

**文件：`Hardware\i2c_soft.h`**

```c
#ifndef __I2C_SOFT_H
#define __I2C_SOFT_H

#include "stm32f10x.h"

void    I2C_Init(void);
void    I2C_Start(void);
void    I2C_Stop(void);
uint8_t I2C_WriteByte(uint8_t byte);   /* 返回 0 表示收到应答 */

#endif
```

**文件：`Hardware\i2c_soft.c`**

```c
#include "i2c_soft.h"
#include "delay.h"

#define I2C_PORT   GPIOB
#define I2C_RCC    RCC_APB2Periph_GPIOB
#define SCL_PIN    GPIO_Pin_6
#define SDA_PIN    GPIO_Pin_7

/* 开漏模式下：写 1 = 释放（由上拉拉高），写 0 = 主动拉低 */
#define SCL_H()    GPIO_SetBits(I2C_PORT, SCL_PIN)
#define SCL_L()    GPIO_ResetBits(I2C_PORT, SCL_PIN)
#define SDA_H()    GPIO_SetBits(I2C_PORT, SDA_PIN)
#define SDA_L()    GPIO_ResetBits(I2C_PORT, SDA_PIN)
#define SDA_READ() GPIO_ReadInputDataBit(I2C_PORT, SDA_PIN)

static void I2C_Delay(void)
{
    Delay_us(2);          /* 半周期约 2µs → 总线约 250kHz */
}

void I2C_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;

    RCC_APB2PeriphClockCmd(I2C_RCC, ENABLE);

    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_Out_OD;   /* 必须开漏 */
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_InitStructure.GPIO_Pin   = SCL_PIN | SDA_PIN;
    GPIO_Init(I2C_PORT, &GPIO_InitStructure);

    SCL_H();
    SDA_H();              /* 空闲：两根线都被上拉拉高 */
}

void I2C_Start(void)
{
    SDA_H();
    SCL_H();
    I2C_Delay();
    SDA_L();              /* SCL 高时拉低 SDA → 起始 */
    I2C_Delay();
    SCL_L();
    I2C_Delay();
}

void I2C_Stop(void)
{
    SDA_L();
    SCL_H();
    I2C_Delay();
    SDA_H();              /* SCL 高时拉高 SDA → 停止 */
    I2C_Delay();
}

/* 返回 0 = 从机应答，1 = 无应答 */
uint8_t I2C_WriteByte(uint8_t byte)
{
    uint8_t i;
    uint8_t ack;

    for (i = 0; i < 8; i++)          /* 高位先发 */
    {
        if (byte & 0x80)
            SDA_H();
        else
            SDA_L();
        byte <<= 1;

        I2C_Delay();
        SCL_H();                     /* 从机在 SCL 高时采样 */
        I2C_Delay();
        SCL_L();
        I2C_Delay();
    }

    /* 第 9 个时钟：释放 SDA，读从机的应答 */
    SDA_H();
    I2C_Delay();
    SCL_H();
    I2C_Delay();
    ack = SDA_READ();                /* 0 = 应答 */
    SCL_L();
    I2C_Delay();

    return ack;
}
```

**文件：`Hardware\oled.h`**

```c
#ifndef __OLED_H
#define __OLED_H

#include "stm32f10x.h"

void OLED_Init(void);
void OLED_Clear(void);
void OLED_SetPos(uint8_t page, uint8_t col);   /* page 0~7, col 0~127 */
void OLED_FillPage(uint8_t page, uint8_t value); /* 整页填同一个字节，0x00 清空、0xFF 全亮 */
void OLED_ProgressBar(uint8_t page, uint8_t percent);

#endif
```

**文件：`Hardware\oled.c`**

```c
#include "oled.h"
#include "i2c_soft.h"

#define OLED_ADDR   0x78      /* 0x3C << 1 */
#define OLED_CMD    0x00      /* 控制字节：后面是命令 */
#define OLED_DATA   0x40      /* 控制字节：后面是数据 */

static void OLED_WriteCmd(uint8_t cmd)
{
    I2C_Start();
    I2C_WriteByte(OLED_ADDR);
    I2C_WriteByte(OLED_CMD);
    I2C_WriteByte(cmd);
    I2C_Stop();
}

void OLED_SetPos(uint8_t page, uint8_t col)
{
    OLED_WriteCmd((uint8_t)(0xB0 | (page & 0x07)));        /* 选页 */
    OLED_WriteCmd((uint8_t)(col & 0x0F));                  /* 列低 4 位 */
    OLED_WriteCmd((uint8_t)(0x10 | ((col >> 4) & 0x0F)));  /* 列高 4 位 */
}

void OLED_FillPage(uint8_t page, uint8_t value)
{
    uint8_t i;

    OLED_SetPos(page, 0);
    I2C_Start();
    I2C_WriteByte(OLED_ADDR);
    I2C_WriteByte(OLED_DATA);
    for (i = 0; i < 128; i++)
    {
        I2C_WriteByte(value);
    }
    I2C_Stop();
}

void OLED_Clear(void)
{
    uint8_t page;

    for (page = 0; page < 8; page++)
    {
        OLED_FillPage(page, 0x00);
    }
}

void OLED_Init(void)
{
    I2C_Init();

    /* SSD1306 上电初始化序列：一条都不能少，特别是电荷泵 0x8D/0x14 */
    OLED_WriteCmd(0xAE);   /* 关显示 */
    OLED_WriteCmd(0xD5); OLED_WriteCmd(0x80);   /* 时钟分频 */
    OLED_WriteCmd(0xA8); OLED_WriteCmd(0x3F);   /* 复用率 1/64 */
    OLED_WriteCmd(0xD3); OLED_WriteCmd(0x00);   /* 显示偏移 0 */
    OLED_WriteCmd(0x40);                        /* 起始行 0 */
    OLED_WriteCmd(0x8D); OLED_WriteCmd(0x14);   /* 开电荷泵，不开屏幕不亮 */
    OLED_WriteCmd(0x20); OLED_WriteCmd(0x02);   /* 页寻址模式 */
    OLED_WriteCmd(0xA1);                        /* 左右方向 */
    OLED_WriteCmd(0xC8);                        /* 上下方向 */
    OLED_WriteCmd(0xDA); OLED_WriteCmd(0x12);   /* COM 引脚配置 */
    OLED_WriteCmd(0x81); OLED_WriteCmd(0xCF);   /* 对比度 */
    OLED_WriteCmd(0xD9); OLED_WriteCmd(0xF1);   /* 预充电周期 */
    OLED_WriteCmd(0xDB); OLED_WriteCmd(0x40);   /* VCOMH */
    OLED_WriteCmd(0xA4);                        /* 显示跟随 RAM */
    OLED_WriteCmd(0xA6);                        /* 正常显示（不反色） */
    OLED_WriteCmd(0xAF);                        /* 开显示 */

    OLED_Clear();
}

void OLED_ProgressBar(uint8_t page, uint8_t percent)
{
    uint8_t cols;
    uint8_t i;

    if (percent > 100) percent = 100;
    cols = (uint8_t)(percent * 128 / 100);   /* 0~128 列 */

    OLED_SetPos(page, 0);
    I2C_Start();
    I2C_WriteByte(OLED_ADDR);
    I2C_WriteByte(OLED_DATA);
    for (i = 0; i < 128; i++)
    {
        /* 已走到的列全亮（0xFF），后面的列留黑（0x00） */
        I2C_WriteByte((i < cols) ? 0xFF : 0x00);
    }
    I2C_Stop();
}
```

**文件：`App\oled_app.h`**

```c
#ifndef __OLED_APP_H
#define __OLED_APP_H

void OLED_App_Task(void);   /* 主循环里反复调用 */

#endif
```

**文件：`App\oled_app.c`**

```c
#include "oled_app.h"
#include "oled.h"
#include "delay.h"

void OLED_App_Task(void)
{
    static uint8_t percent = 0;

    OLED_ProgressBar(4, percent);    /* 第 4 页画进度条 */

    percent += 5;
    if (percent > 100)
    {
        percent = 0;
        Delay_ms(300);               /* 走完一遍停一下，方便看清 */
    }

    Delay_ms(100);
}
```

**文件：`User\main.c`**

```c
#include "stm32f10x.h"
#include "oled.h"
#include "oled_app.h"

int main(void)
{
    OLED_Init();          /* I2C 初始化 + 屏幕初始化 + 清屏 */

    while (1)
    {
        OLED_App_Task();
    }
}
```

::: note 为什么本课不显示文字
显示文字需要一张字模数组（6x8 或 8x16 点阵，几十到几百字节），**那是数据，不是逻辑**。本课先把你"能不能把字节送进屏幕"这件事学透：清屏、整页填充、进度条，全靠同一条 I2C 通路。

等你确认进度条能正常走，再加字模只需要多一个"查表 + 逐列写数据"的函数，通信部分一行都不用改。
:::

::: note 为什么这样写（四个你可能想问的地方）
- **为什么用 `Delay_us(2)` 而不是 `Delay_ms`？** I2C 是微秒级时序，毫秒延时会把总线拉到几赫兹，屏幕刷新慢得像卡住。
- **为什么 `SDA_H()` 在开漏下等于"释放"？** 开漏只能主动拉低，写 1 时引脚是高阻，靠外部上拉变高。所以"写 1"和"让别人说话"是同一个动作。
- **为什么写命令每条都 Start/Stop，写数据却连续发？** 命令简单、数量少，一条一个事务最直观；数据要连续写 128 字节，中间不能停（页地址会自动递增）。
- **为什么地址 `0x78` 不再左移？** `0x78` 已经是"7 位地址左移一位"后的结果，代码里直接用最终字节，避免二次移位。
:::

---

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 全黑，无任何反应 | 没调 `OLED_Init`；VCC/GND 没接；SCL/SDA 接反 | 量模块 VCC 是否 3.3V |
| 卡在 `I2C_WriteByte` 出不来 | 地址错 / 从机不应答 / 没上拉 | 在 `ack = SDA_READ()` 处看返回值 |
| 屏幕亮但满屏雪花 | 把数据当命令发（`0x00`/`0x40` 用反） | 检查 `OLED_WriteCmd` 与 `OLED_FillPage` |
| 只有半屏有内容 | 页地址越界，或只刷新了部分页 | 检查 `page` 是否 0~7 |
| 显示很淡几乎看不见 | 对比度命令 `0x81 0xCF` 没发；或电荷泵没开 | 确认 `0x8D 0x14` 在序列里 |
| 屏幕一闪一闪 | `Delay_us` 太长，刷新太慢 | 把 `Delay_us(2)` 降到 1 试 |
| 换一块同型号屏不亮 | 地址不同（有的 0x3D） | 试 `0x7A`（0x3D<<1） |

---

## 8. 练习

::: exercise 练习 1：全屏点亮
让 8 页全部填 `0xFF`（全亮），怎么看屏幕有没有坏点？
:::
::: answer
```c
uint8_t p;
for (p = 0; p < 8; p++)
{
    OLED_FillPage(p, 0xFF);
}
```
全亮时能看出坏点（个别不亮的像素）、也能确认页地址和列地址都对。再用 `OLED_Clear()` 清回黑色。
:::

::: exercise 练习 2：改刷新速度
进度条走得太慢，改哪里？会不会出错？
:::
::: answer
两个地方：`OLED_App_Task` 里的 `Delay_ms(100)`（步进间隔），和 `i2c_soft.c` 里的 `Delay_us(2)`（总线速度）。

`Delay_us` 不能无限降：SSD1306 支持 400kHz，即每位最短 2.5µs。当前每位约 6µs（3 次 `Delay_us(2)`）已经很保守，降到 `Delay_us(1)` 仍安全；再快就要用示波器确认波形了。
:::

::: exercise 练习 3：为什么必须开漏
把 `GPIO_Mode_Out_OD` 改成 `GPIO_Mode_Out_PP`，会出现什么？
:::
::: answer
推挽会**主动输出高**。当从机正在拉低 SDA 表示应答时，主机的推挽高电平会和它硬顶——轻则通信失败、读到错误的应答，重则长期大电流损坏引脚。

I2C 的多设备共用结构要求"只能拉低、不能硬拉高"，所以必须开漏加上拉。
:::

::: selfcheck 自检
- [ ] 我能说出 START 和 STOP 分别是什么电平变化
- [ ] 我知道 SDA 只能在 SCL 低电平时改变
- [ ] 我知道 `0x78`、`0x00`、`0x40` 三个数各是什么
- [ ] 我能解释为什么必须开漏 + 上拉
- [ ] 我知道屏幕全黑先查哪三处（供电、SCL/SDA、地址）
- [ ] 我能不看代码，说出写一个字节的"8 位 + 第 9 位应答"过程
:::
