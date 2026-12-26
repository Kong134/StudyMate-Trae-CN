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

::: note 这一课不需要配合视频
原理（寄存器与时序）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 通电后屏幕全黑，一点反应都没有——没初始化，或者 SCL/SDA 接反。
- 屏幕亮了，但满屏雪花、乱码——地址错了，或者数据当命令发了。
- 程序跑完屏幕一直不亮——从机没应答（ACK），而本课代码不检查应答，所以不会报错。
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

### 1.1 为什么两根线必须开漏 + 上拉：线与

把两个引脚接到同一根线上，两种输出模式的结果完全不同：

| 引脚模式 | 主机想输出高 | 对方这时拉低 | 结果 |
| --- | --- | --- | --- |
| 推挽 | 主动把线顶到 3.3V | 对方把线拉到 GND | 两只导通的 MOS 直通电源与地，**大电流短路** |
| 开漏 | 松手（高阻） | 对方拉低，线就是低 | 各说各的不会打架，线 = 低 |

关键在：开漏输出"1"其实是**高阻**，并不是真的给 3.3V。所以：

- 想让线变高，只能靠**外部上拉电阻**（模块上那两颗 4.7kΩ）；
- 任何一个设备拉低，整根线立刻是低——逻辑上等价于**与（AND）**，所以叫"线与"。

线与正好解决 I2C 的两个需求：

1. **多设备共享一根线不短路**：谁都能拉低，谁都不会硬顶高；
2. **应答（ACK）才能实现**：主机发完 8 位后必须松手，让从机去拉低。如果是推挽，主机会一直顶高，从机永远没法表达"低"，ACK 就不存在。

另一个常被忽略的副产品是**上升沿时间**：线是高阻态，靠上拉电阻给线电容充电，$4.7k\Omega$ 配约 100pF 大约是 $0.7RC \approx 0.33\,\mu s$。这就是为什么 `Delay_us` 不能省到 0——省掉以后波形还没爬上去，从机就采到 0 了。

### 1.2 逐位时序：SCL 高时看数据，SCL 低时改数据

I2C 所有动作都归到一条规则：**SCL 为高时 SDA 不许动（动了就是起始/停止）；SCL 为低时才可以改 SDA。**

```
SCL  ‾‾‾‾‾‾‾‾\______/‾‾‾‾‾‾\______/‾‾‾‾‾‾\___
SDA  ‾‾‾‾\____________________/‾‾‾‾‾‾‾‾‾‾‾‾‾‾
         ↑               ↑
        起始            采样 D7（SCL 高电平中间）
```

| 动作 | 当时 SCL | SDA 怎么动 | 记法 |
| --- | --- | --- | --- |
| **起始 START** | 已经是高 | **高 → 低（下降沿）** | 高电平期间下降 = 开始 |
| **停止 STOP** | 已经是高 | **低 → 高（上升沿）** | 高电平期间上升 = 结束 |
| **发一位数据** | 高电平期间 | **保持不变**（从机在这一段采样） | 高电平是"拍照时刻" |
| **换下一位** | 低电平期间 | 可以变化 | 低电平是"换姿势" |
| **看应答 ACK** | 第 9 个时钟的高电平 | 从机把 SDA 拉低 = 应答 0 | 数到第 9 拍 |

所以"发一位"永远是三步，缺一不可：

```c
SDA = bit;   /* SCL 还是低：现在换数据安全 */
SCL = 1;     /* 拉高：从机在这一拍采样 */
SCL = 0;     /* 拉低：准备换下一位 */
```

第 9 拍的细节：主机必须**先把 SDA 释放（写 1）**，再去看电平。否则主机自己拉着低，读到的一定是 0——"假应答"。代码里 `SDA_H(); … ack = SDA_READ();` 就是干这件事。

---

## 2. 写一个字节到 OLED 的完整流程

```
START → 0x78(地址+写) → ACK → 0x00(后面是命令) → ACK → 命令字节 → ACK → STOP
START → 0x78(地址+写) → ACK → 0x40(后面是数据) → ACK → 数据… → ACK → STOP
```

三个数必须记牢：

| 数 | 含义 | 写错的后果 |
| --- | --- | --- |
| `0x78` | OLED 地址 `0x3C` 左移一位 + 写位 0 | 地址错：从机不应答，屏幕不亮（本课代码不检查 ACK，不会卡住） |
| `0x00` | 控制字节：**后面是命令** | 当数据发：屏幕花屏 |
| `0x40` | 控制字节：**后面是数据** | 当命令发：屏幕无变化或乱显示 |

::: note 为什么地址要左移一位
7 位地址 + 1 位读写标志拼成一个字节。`0x3C << 1 = 0x78` 是写，`0x3C << 1 | 1 = 0x79` 是读。模块背面常印 "0x3C" 或 "0x78"，都是同一块屏。
:::

### 2.1 7 位地址为什么要左移一位：0x78 是怎么来的

I2C 的一帧里，"地址"和"数据"用的是**同一种字节格式**：

| bit7 | bit6 | bit5 | bit4 | bit3 | bit2 | bit1 | bit0 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A6 | A5 | A4 | A3 | A2 | A1 | A0 | **R/W** |

- 高 7 位是**从机地址**（SSD1306 出厂默认 `0x3C`）；
- 最低位是**方向**：`0` = 主机写，`1` = 主机读。

所以真正发到总线上的地址字节 = `地址 << 1 | 方向`：

$$\text{0x3C} \ll 1 = \text{0x78}\ (\text{写}), \qquad (\text{0x3C} \ll 1) \mid 1 = \text{0x79}\ (\text{读})$$

为什么会搞混：**模块背面的丝印常常直接印 `0x78`**（那是已经左移过的 8 位地址），而 SSD1306 手册里写的是 7 位地址 `0x3C`。两者是同一块屏——看到 `0x78` 就不要再左移，看到 `0x3C` 就必须左移。

代码里 `#define OLED_ADDR 0x78` 用的是**已经左移完的最终字节**，所以后面直接 `I2C_WriteByte(OLED_ADDR)`，不做二次移位。

顺带一句：有些模块（如 128x32 版本）用的是 `0x3D`，对应字节 `0x7A`——这就是排错表里"换一块同型号屏不亮"的原因。

### 2.2 `0x00` 和 `0x40`：SSD1306 靠控制字节区分命令和数据

`0x78` 之后紧跟的那一个字节，既不是命令也不是显存内容，而是 **SSD1306 自己的"控制字节"**：

| 控制字节 | 含义 | 后面跟什么 |
| --- | --- | --- |
| `0x00` | 接下来是**命令**（配置芯片寄存器） | 命令码，如 `0xAF` |
| `0x40` | 接下来是**显存数据**（一个字节 = 竖着 8 个像素） | 像素点阵字节 |

这一层最容易混，因为总线上有三个"看起来像命令"的东西：

```
START | 0x78（设备地址）| ACK | 0x00（控制字节）| ACK | 0xAE（真正的命令）| ACK | STOP
```

把 `0x00` 写成 `0x40`，屏幕会把 `0xAE` 当成一个像素图案写进显存 → 花屏；反过来把数据当命令发，屏幕毫无变化。排错表里"屏幕亮但满屏雪花"就是这一条。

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
- **SCL/SDA 接反**：屏幕全黑，从机不应答（代码不检查应答，不会报错）。
- **只接 SCL/SDA 不接 GND**：屏幕全黑或偶尔闪。
- **模块没有上拉电阻**：波形爬不上去，同样全黑——这类模块要外接 4.7kΩ。
:::

---

## 4. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `GPIO_Mode` | `GPIO_Mode_Out_OD` | 必须开漏，才能"只拉低、靠上拉拉高" | 配 `Out_PP`：两根线互相硬顶，波形异常、通信失败 |
| `GPIO_Speed` | `GPIO_Speed_50MHz` | 决定边沿速度，10MHz 档在 400kHz 下就够，取 50MHz 更稳 | 速度太低：高速时波形变圆 |
| `Delay_us` | `Delay_us(2)` | 每位要 3 次延时，合计约 6µs，总线约 160kHz | 太短：时序不满足；太长：刷新慢、看着像卡住 |
| 地址字节 | `0x78` | `0x3C << 1` | 写错：无应答，屏幕不亮（代码不检查 ACK，不会卡住） |
| 控制字节 | `0x00` 命令 / `0x40` 数据 | SSD1306 靠它区分命令和数据 | 混用：花屏或无反应 |
| 初始化命令序列 | 见代码 `OLED_Init` | 不开电荷泵，屏幕不亮 | 少了 `0x8D/0x14`：全黑 |

::: note 本课用"软件模拟 I2C"，不用硬件 I2C 外设
原因有三个：**时序看得见**（每一根线是你亲手拉的）、**不受外设怪问题影响**（F1 的硬件 I2C 有已知的卡死问题，新手很难查）、**和江协的讲法一致**。

等你到阶段二用 HAL，直接调 `HAL_I2C_Master_Transmit` 就行，理解成本课这套时序后，那个函数就是"帮你把下面这些位操作做完"。
:::

### 4.1 每个 `Delay_us` 落在哪一拍，总线到底多快

软件 I2C 的时钟完全由 `I2C_Delay()` 撑出来。数一下 `I2C_WriteByte` 里发一位用了几次：

```c
SDA = bit;      /* ① 改数据：此时 SCL 还是低，改是安全的 */
I2C_Delay();    /*    数据建立时间：等 SDA 稳定 */
SCL_H();        /*    从机开始采样 */
I2C_Delay();    /* ② SCL 高电平持续时间：从机在这一段里采样 */
SCL_L();
I2C_Delay();    /* ③ SCL 低电平持续时间：留给从机准备下一位 */
```

每一位 = 3 × `Delay_us(2)` ≈ **6µs**，于是：

- 时钟频率约 $1 / 6\,\mu s \approx 160\,kHz$（SSD1306 支持快速模式 400kHz，160kHz 在范围内）；
- 一个字节 = 8 位 + 1 拍应答 = 9 位 ≈ 54µs；
- 一次 `OLED_WriteCmd`（地址 + 控制字节 + 命令 = 3 字节 + START/STOP）≈ 200µs；
- 全屏清屏 = 8 页 ×（128 数据 + 2 字节头 + 9 字节定位命令）≈ 8 × 139 × 54µs ≈ **60ms**。

三个延时各有各的活，不能合并省掉：

- **①** 太短：SDA 还没稳定，从机会把这次变化误认成起始/停止，或者采到旧电平；
- **②** 太短：从机来不及在 SCL 高电平窗口里采样（SSD1306 要求 SCL 高电平至少约 0.6µs）；
- **③** 太短：从机还没准备好下一位，等于把总线拉速到超出器件规格。

`Delay_us` 本身是空循环估算的（见 s2b 的 `delay.c`），不精确，所以本课取 2µs 留够余量。想再快，就先用示波器量 `SCL` 的实际周期，再决定能降到多少，别凭感觉调。

---

## 5. SSD1306 初始化序列：每一条在改什么

初始化就是往屏幕里写二十多个**命令**（`0x00` 控制字节之后的字节）。顺序有讲究：**先关显示，全部配完再开**，否则上电瞬间会看到一阵花屏。

| 命令 | 参数 | 名字 | 干了什么 | 少了会怎样 |
| --- | --- | --- | --- | --- |
| `0xAE` | — | Display OFF | **关显示**（后面配参数时屏幕不闪） | 配置过程中屏幕闪花 |
| `0xD5` | `0x80` | 时钟分频 / 振荡频率 | 高 4 位振荡频率 = 8，低 4 位分频 = 0（不分频） | 刷新率异常、闪烁 |
| `0xA8` | `0x3F` | Multiplex Ratio | 复用率 1/64，128x64 的屏正好 64 行 | 只有半屏、行错位 |
| `0xD3` | `0x00` | Display Offset | 显示整体不偏移 | 画面上下错开几行 |
| `0x40` | — | Start Line | 从第 0 行开始扫描 | 画面上下滚动 |
| `0x8D` | `0x14` | **Charge Pump** | `0x14` = 打开电荷泵（内部升压到约 7.5V） | **屏幕全黑**——OLED 像素需要高压驱动 |
| `0x20` | `0x02` | Memory Addressing Mode | 页寻址：写完一列自动下一列 | 数据写乱、花屏 |
| `0xA1` | — | Segment Remap | 列 127 映射到 SEG0（左右镜像） | 画面左右反 |
| `0xC8` | — | COM Scan Direction | COM 从 63 扫到 0（上下翻转） | 画面上下倒 |
| `0xDA` | `0x12` | COM Pins | 交替 COM 引脚配置，适配 128x64 | 隔行显示异常 |
| `0x81` | `0xCF` | Contrast | 对比度 `0xCF`（`0x00` 最暗、`0xFF` 最亮） | 显示很淡 |
| `0xD9` | `0xF1` | Pre-charge Period | 预充电周期，影响亮度与残影 | 亮度不均 |
| `0xDB` | `0x40` | VCOMH Deselect | VCOM 电压档位 | 偏暗或有残影 |
| `0xA4` | — | Entire Display | 显示**跟随显存内容**（`0xA5` 才是无视内容全亮） | 全屏亮或全黑 |
| `0xA6` | — | Normal / Inverse | 正常显示（`0xA7` 是反色） | 黑白颠倒 |
| `0xAF` | — | Display ON | **开显示** | 全黑 |

为什么 `0x8D 0x14` 是最关键的一条：OLED 的每个像素都是发光二极管，需要 7V 以上的驱动电压，而模块只给 3.3V。SSD1306 内部有电荷泵负责升压，**上电默认是关的**——初始化里漏了这一条，现象就是"通了电、全黑、什么都没有"，与坏点、花屏完全不同。

注意一个纯属巧合的数值冲突：这里的 `0x40` 是**命令**（Set Start Line），而 2.2 里说的 `0x40` 是**控制字节**（后面跟数据）。同一个数在不同位置上意思完全不同，看代码时要看它出现在 `OLED_WriteCmd()` 里还是 `I2C_WriteByte()` 的连续数据流里。

为什么用**页寻址**（`0x20 0x02`）：128x64 的显存在 SSD1306 内部被切成 **8 页 × 128 列**，每页 8 行像素，一个字节的 8 个 bit **竖着**对应这 8 行。页寻址模式下，你只要"设好页和列，然后连续写 128 个字节"就画满一整页——这正是 `OLED_FillPage` 和 `OLED_ProgressBar` 的工作方式。

---

## 6. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `i2c_soft.h`、`i2c_soft.c` | `Hardware\` | 软件 I2C：起始/停止/发字节/等应答 |
| `oled.h`、`oled.c` | `Hardware\` | SSD1306：初始化、清屏、写数据、进度条 |
| `oled_app.h`、`oled_app.c` | `App\` | 屏上显示什么（本课是进度条动画） |
| `delay.c/.h` | `System\` | 位延时，s2b 已建 |
| `main.c` | `User\` | 初始化 + 调度 |

---

## 7. 完整代码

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
    Delay_us(2);          /* 每位要 3 次延时 ≈ 6µs → 总线约 160kHz */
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

## 代码逐行讲：每个函数改了哪个寄存器、拉了几次线

软件 I2C 不经过任何外设，能碰的"寄存器"只有 GPIO 那几个；真正的主角是**线序**。先看总表：

| 函数 | 寄存器动作 | 总线上的结果 |
| --- | --- | --- |
| `I2C_Init` | `RCC->APB2ENR` bit3 置 1；`GPIOB->CRL` 的 PB6/PB7 两组 4 位写 `0x7`（开漏 50MHz） | 总线空闲：SCL=1、SDA=1 |
| `SCL_H()` / `SCL_L()` | `GPIOB->BSRR = 1<<6` / `GPIOB->BRR = 1<<6` | 释放 / 拉低 SCL |
| `SDA_H()` / `SDA_L()` | `GPIOB->BSRR = 1<<7` / `GPIOB->BRR = 1<<7` | 释放 / 拉低 SDA |
| `SDA_READ()` | 读 `GPIOB->IDR` 的 bit7 | 看对方（或自己）把线放成什么电平 |
| `I2C_Start` | SDA=1 → SCL=1 → 延时 → SDA=0 → 延时 → SCL=0 | START 条件 |
| `I2C_Stop` | SDA=0 → SCL=1 → 延时 → SDA=1 | STOP 条件 |
| `I2C_WriteByte` | 循环 8 次：SDA=位 → 延时 → SCL=1 → 延时 → SCL=0；第 9 拍 SDA=1 后读 IDR | 8 位数据 + 1 拍应答 |
| `OLED_WriteCmd` | 自己不动寄存器，只调上面三个函数 | 一次完整的"命令事务" |
| `OLED_SetPos` | 同上，发 3 条命令 | 把写指针移到指定页/列 |

### `I2C_Init`：只做两件事，但两件都不能省

```c
RCC->APB2ENR |= (1 << 3);   /* GPIOB 时钟，不开就写不进 CRL */
```

```c
uint32_t tmp = GPIOB->CRL;
tmp &= ~(0xFFu << 24);      /* 清掉 PB6（bit27~24）和 PB7（bit31~28）共 8 位 */
tmp |=  (0x77u << 24);      /* 两组都写 0x7 = CNF=01 开漏、MODE=11 50MHz */
GPIOB->CRL = tmp;
```

- 开漏的 4 位编码是 `0b0111` = `0x7`（`CNF=01` 开漏、`MODE=11` 高速），和点灯用的 `0x3`（推挽）只差 `CNF` 那一位；
- PB6、PB7 都在 `CRL` 里（低 8 个脚），PB6 占 bit24~27、PB7 占 bit28~31——**一个 `CRL` 装了 8 个脚，所以必须先读再改**；
- 最后 `SCL_H(); SDA_H();` 在开漏下等于"松手"，两根线被模块上的 4.7kΩ 拉到 3.3V，总线进入空闲态。

### `SCL_H()` / `SCL_L()`：为什么是 BSRR/BRR，不是 `ODR |=`

```c
GPIOB->BSRR = GPIO_Pin_6;    /* 写 1 = 释放，靠上拉拉高 */
GPIOB->BRR  = GPIO_Pin_6;    /* 写 1 = 主动拉低 */
```

用 `BSRR/BRR` 是**一条写指令**完成，不会出现"读—改—写"被别人插进来的情况；而且它只动指定的那个脚，PB7 不受影响。如果你手动写 `GPIOB->ODR |= (1<<6)`，除了多两条指令外，效果其实一样（开漏下写 1 就是释放），但没有必要。

### `I2C_Start`：五行做完的事

```c
SDA_H();   /* 先把 SDA 释放成高：万一上次异常退出，SDA 还被人拉着低 */
SCL_H();   /* SCL 也先释放成高 */
I2C_Delay();  /* 等两根线真正爬高（上拉是 RC 充电，不是瞬间） */
SDA_L();   /* ★ SCL 高电平期间 SDA 由高变低 = 起始条件 */
I2C_Delay();
SCL_L();   /* 拉低 SCL，准备发第一位（低电平期间才允许改 SDA） */
I2C_Delay();
```

- 前两句是**容错**：如果总线处于异常状态，先把两根线都放成高，模拟一次"总线恢复"；
- ★ 那一行是全函数的核心：**只有 SCL 为高时 SDA 下降**才叫起始；如果 SCL 是低，SDA 怎么动都只是"改数据"；
- 最后 `SCL_L()` 不能省：数据位必须在 SCL 低电平期间准备好。

### `I2C_Stop`：四行做完的事

```c
SDA_L();   /* 先确保 SDA 是低 */
SCL_H();   /* 再抬 SCL（此时 SDA 低，不会误判成起始） */
I2C_Delay();
SDA_H();   /* ★ SCL 高电平期间 SDA 由低变高 = 停止条件 */
I2C_Delay();
```

顺序反过来（先抬 SDA 再抬 SCL）就会得到一次"起始"，屏幕会一直等后续字节，现象是"卡住不动"。

补充一句：标准模式要求 STOP 之后总线空闲时间 $t_{BUF} \ge 4.7\,\mu s$ 才能发下一次 START。本课 `I2C_Stop()` 末尾延时 2µs，紧接着的 `I2C_Start()` 开头还会把两根线释放并再延时 2µs，实际间隔约 4~6µs，SSD1306 能接受。想更稳，可以在 `I2C_Stop()` 最后再加一次 `I2C_Delay()`。

### `I2C_WriteByte`：8 位 + 第 9 拍

```c
for (i = 0; i < 8; i++)
{
    if (byte & 0x80) SDA_H(); else SDA_L();   /* 取最高位，放到线上 */
    byte <<= 1;                               /* 左移，让下一位升到最高位 */
    I2C_Delay();                              /* 数据建立时间 */
    SCL_H();                                  /* 从机在这一拍采样 */
    I2C_Delay();                              /* 保持高电平 */
    SCL_L();                                  /* 采样结束，允许改下一位 */
    I2C_Delay();
}
```

- **高位先发**：I2C 和串口相反，串口是低位先发（LSB first），I2C 是**最高位先发**（MSB first）。用 `0x80` 掩码 + 左移就是这个意思；
- 三次 `I2C_Delay()` 对应 4.1 里的 ① ② ③；
- 第 9 拍：

```c
SDA_H();          /* 主机必须松手，否则读到的是自己的低电平 */
I2C_Delay();
SCL_H();
I2C_Delay();
ack = SDA_READ(); /* 0 = 从机把线拉低 = 应答；1 = 没人应答 */
SCL_L();
I2C_Delay();
```

返回值 `0` 表示应答成功。**本课 `OLED_WriteCmd` 没有检查这个返回值**——所以地址写错、屏幕没插好时程序不会报错，只是屏幕不亮。想定位问题，就在 `ack = SDA_READ();` 处下断点看返回值（排错表里也是这么写的）。

### `OLED_WriteCmd`：一次事务为什么是三个字节

```c
I2C_Start();                 /* 起始 */
I2C_WriteByte(OLED_ADDR);    /* 0x78：我叫谁 */
I2C_WriteByte(OLED_CMD);     /* 0x00：接下来是命令 */
I2C_WriteByte(cmd);          /* 真正的命令，如 0xAF */
I2C_Stop();                  /* 停止 */
```

三个字节各管一件事：**设备地址 → 数据类型 → 内容**。少了中间那个，屏幕就分不清 `0xAF` 是命令还是一个像素图案（见 2.2）。

命令每条都单独 Start/Stop：命令数量少、逻辑最直观，出错时也容易定位是哪一条。

### `OLED_SetPos`：三条命令算出页和列

```c
OLED_WriteCmd(0xB0 | (page & 0x07));        /* 页地址：0xB0~0xB7 对应第 0~7 页 */
OLED_WriteCmd(col & 0x0F);                  /* 列地址低 4 位（0x00~0x0F） */
OLED_WriteCmd(0x10 | ((col >> 4) & 0x0F));  /* 列地址高 4 位（0x10~0x17） */
```

- 列地址在 SSD1306 里是 **8 位（0~127）**，但命令被拆成"低 4 位"和"高 4 位"两条（`0x00~0x0F` 与 `0x10~0x17`，高 4 位里只用低 3 位），这是芯片的历史设计；
- 128 列的屏只用得到高 4 位里的低 3 位（0~7），所以 `col` 超过 127 是无效的；
- `page & 0x07` 保证 `page` 落在 0~7，防止越界写到不存在的页——"只有半屏有内容"往往就是页号算错。

### `OLED_FillPage` / `OLED_ProgressBar`：一次 START 连写 128 字节

```c
OLED_SetPos(page, 0);
I2C_Start();
I2C_WriteByte(OLED_ADDR);
I2C_WriteByte(OLED_DATA);   /* 0x40：后面都是显存数据 */
for (i = 0; i < 128; i++) { I2C_WriteByte(value); }
I2C_Stop();
```

- 页寻址模式下，**列地址由芯片自动加 1**，所以一个事务里连写 128 个字节就填满一整页；
- 如果每写一个字节都 Start/Stop，一页要多出 128 倍的额外开销（START/STOP + 2 个字节头），清屏会慢到肉眼可见的程度——这就是"数据连续发、命令各自发"的原因；
- 每个字节都会返回应答，代码同样没有检查（见上）。

### `OLED_ProgressBar` 的换算

```c
cols = (uint8_t)(percent * 128 / 100);   /* 0% → 0 列，100% → 128 列 */
```

`percent` 先被提升成 `int` 参与运算，`100 × 128 = 12800` 不会溢出，最后才截成 `uint8_t`（128 装得下）。已走到的列填 `0xFF`（这一列的 8 个像素全亮），后面的列填 `0x00`（全灭），所以进度条高度正好是 8 个像素。

### `OLED_Init` 的两段

`I2C_Init()` 配的是**引脚**（GPIO 寄存器），后面那二十多条 `OLED_WriteCmd` 发的是**屏幕内部配置**（见第 5 节的表），最后 `OLED_Clear()` 把显存全写 0，避免上电残留的随机图案。整个过程 ≈ 25 条命令 × 200µs + 清屏 57ms ≈ 60ms，肉眼几乎看不出延迟。

---

## 8. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| 全黑，无任何反应 | 没调 `OLED_Init`；VCC/GND 没接；SCL/SDA 接反 | 量模块 VCC 是否 3.3V |
| 屏幕全黑，程序照常跑完不报错 | 地址错 / 从机不应答 / 没上拉 | 在 `ack = SDA_READ()` 处看返回值 |
| 屏幕亮但满屏雪花 | 把数据当命令发（`0x00`/`0x40` 用反） | 检查 `OLED_WriteCmd` 与 `OLED_FillPage` |
| 只有半屏有内容 | 页地址越界，或只刷新了部分页 | 检查 `page` 是否 0~7 |
| 显示很淡几乎看不见 | 对比度命令 `0x81 0xCF` 没发；或电荷泵没开 | 确认 `0x8D 0x14` 在序列里 |
| 屏幕一闪一闪 | `Delay_us` 太长，刷新太慢 | 把 `Delay_us(2)` 降到 1 试 |
| 换一块同型号屏不亮 | 地址不同（有的 0x3D） | 试 `0x7A`（0x3D<<1） |

---

## 9. 练习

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
