---
node: s4
title: GPIO 输入：上下拉、浮空与按键消抖
type: practice
duration: 70
---

::: note 这一课的文件放哪（动手前先看一眼）
- `Core/Inc/main.h`（引脚标号宏，不手写）
- `Core/Inc/gpio.h`（GPIO 初始化声明）
- `Core/Src/gpio.c`（PA0 上拉、PC13 推挽）
- `Core/Src/main.c`（初始化与模式轮询）
- `Hardware/Inc/key.h`（按键事件接口）
- `Hardware/Src/key.c`（消抖与三事件识别）
- `App/Inc/app_key.h`（三种模式接口）
- `App/Src/app_key.c`（模式切换与慢闪）

**在 CubeIDE 里**：文件放进对应文件夹后按 `F5` 刷新即可参与编译；**新建的文件夹**还要在 `Properties → C/C++ Build → Settings → Tool Settings → MCU GCC Compiler → Include paths` 里加一次，否则报 `fatal error: xxx.h: No such file or directory`。

**在 Keil 里（阶段二才用；阶段一只看 s2b）**：本课是 HAL 工程，用 CubeMX 生成 `MDK-ARM` 工程直接打开，`Core/Src`、`Core/Inc` 这些路径**不变**；只有你在 `Hardware/`、`App/` 下新建的 `.c` 才需要右键 Group → `Add Existing Files`，并把这两个目录加进 `Include Paths`（细节见 s2b）。**文件放对文件夹，不等于会被编译。**

`main.c` 只放"调哪几个初始化 + 主循环"，细节下沉到 `Hardware\` 和 `App\`。
:::

## 这一课要解决的问题

::: goal
读完你能：说清浮空输入为什么会乱跳；根据外部电路正确选择上拉或下拉；写出一个 20ms 消抖的按键程序；区分"按住"和"按了一下"。
:::

::: note 这一课不需要配合视频
原理（寄存器、CubeMX 配置项、时序）、接线、每个 HAL 函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

上一课是把电平送出去，这一课是读电平进来。听起来更简单，但坑更多——因为**输入端的电平不是你能控制的**。

---

## 1. 浮空输入为什么会乱跳

把 PA0 配成输入、不接任何东西，然后在调试器里盯 `GPIOA->IDR` 的第 0 位，你会看到它以几 kHz 的频率随机翻转。

不是芯片坏了。原因很物理：

- 输入脚内部是一个 MOS 栅极，**输入阻抗极高**（几百 MΩ 到 GΩ）。
- 悬空的引脚相当于一根**天线**，把周围的电磁干扰（50Hz 工频、开关电源、你手靠近时的静电）都耦合进来。
- 因为阻抗太高，一点点电荷就能让电压跨过逻辑阈值，于是 0 和 1 乱跳。

::: key
**浮空输入 = 电平不确定**。它不是在读"0"或"1"，而是在读"当前环境噪声是多少"。

所以：**输入脚必须有明确的默认电平**。要么靠外部电路给，要么靠芯片内部的上下拉电阻给。
:::

::: note 内部上下拉是什么
STM32 每个 IO 内部都有两个可选接通的电阻：

- **上拉**（Pull-up）：把引脚通过约 40kΩ 接到 3.3V。没东西驱动时读到 **1**。
- **下拉**（Pull-down）：把引脚通过约 40kΩ 接到 GND。没东西驱动时读到 **0**。

40kΩ 这个值决定了它的"力气"很小：你用一个 1kΩ 的开关接地，分压后引脚是 $3.3 \times \frac{1}{41} \approx 0.08\text{V}$，稳稳是低电平。但如果外部有强干扰，40kΩ 拉不住，还是会抖。

所以内部上下拉适合**短距离、干净环境**；长线、工业环境要用外部 4.7k～10kΩ。
:::

### 底层原理：IDR、四种输入编码、上拉下拉由 ODR 决定

**① 一个电平要走完的四级电路**

引脚 → **ESD 保护二极管**（钳住超范围电压）→ **上下拉电阻**（可选接通）→ **施密特触发器**（整形）→ 锁进 `IDR`。

施密特触发器是输入部分最关键的器件：它有两个阈值。F103 的普通 IO 是 TTL 电平，3.3V 供电时高于约 **2.0V** 保证认 1、低于约 **0.8V** 保证认 0（5V 容忍的 FT 脚约 1.83V/1.16V），中间是不确定区，两个阈值之间的差值叫**迟滞**。有了迟滞，缓慢爬升或带小毛刺的波形在输出端也只会变成干净的 0/1 跳变——不会在阈值附近来回抖出一串脉冲。

**② 输入模式的 4 位编码**

输入模式下，`MODE` 两位必须是 `00`，具体种类由 `CNF` 决定：

| 配置 | CNF | MODE | 4 位值 | 现象 / 说明 |
| --- | --- | --- | --- | --- |
| 模拟输入 | `00` | `00` | `0x0` | 数字通路断开，读 IDR 恒为 0 |
| 浮空输入 | `01` | `00` | `0x4` | 悬空时读数乱跳 |
| 上拉/下拉输入 | `10` | `00` | `0x8` | 读数由内部电阻决定 |
| 保留 | `11` | `00` | `0xC` | 不要用 |

**③ "上拉还是下拉"由 ODR 决定**

这是 F1 最容易被忽略的一点：F103 **没有**独立的上下拉寄存器（F4 才有 `PUPDR`）。输入模式下，`ODR` 那一位不再是"输出电平"，而是**上下拉选择开关**：

| `CRL/CRH` 里的 CNF | `ODR` 对应位 | 实际接通 |
| --- | --- | --- |
| `10`（上拉/下拉） | `1` | 约 40kΩ 上拉到 VDD，悬空读到 **1** |
| `10`（上拉/下拉） | `0` | 约 40kΩ 下拉到 GND，悬空读到 **0** |

所以 `HAL_GPIO_Init()` 在输入模式下会**写两个地方**：`CRL/CRH` 定模式，`ODR` 那一位定上/下拉。反过来也成立：如果你的代码在后面无意中改了 `GPIOA->ODR` 的第 0 位，上拉会**悄悄变成下拉**，按键逻辑整体反转，而整个程序编译零警告。

**④ 抖动的电气本质**

按键是两片金属弹片。按下瞬间它们会**多次碰撞**，每次碰撞都让接触电阻在"几欧"和"开路"之间跳几次；引线电容（几十 pF）加上 40kΩ 上拉构成 RC 回路，每次通断都要充放电，于是引脚上出现一串上升/下降沿。

施密特触发器把这串边沿整理成**干净的数字方波**——但边沿的**个数一个不少**。CPU 在 5～20ms 内就会读到几十次"变了"。所以消抖不是"修电平"，而是**在时间上过滤过密的边沿**：等 20ms 让机械部分安静下来，再看此刻的电平。

**⑤ `HAL_GPIO_ReadPin()` 读的是 IDR**

```c
GPIO_PinState HAL_GPIO_ReadPin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin)
{
  if ((GPIOx->IDR & GPIO_Pin) != 0U)
    return GPIO_PIN_SET;      /* 引脚上是高 */
  else
    return GPIO_PIN_RESET;    /* 引脚上是低 */
}
```

**它只做一件事**：把 `IDR` 的某一位搬出来。所以"松开读到 1"不是这个函数的功劳，是内部 40kΩ 上拉在撑着；如果上拉没使能，同一个函数会返回随机值。

| 寄存器 | 在本课的输入脚上管什么 |
| --- | --- |
| `GPIOA->CRL` bit0～3 = `0x8` | PA0 是"上拉/下拉输入" |
| `GPIOA->ODR` bit0 = `1` | 选**上拉**（= 0 则选下拉） |
| `GPIOA->IDR` bit0 | 读到引脚实际电平，`ReadPin` 读的就是它 |

---

## 2. 按键电路：为什么几乎总是"上拉 + 接地"

最常见的按键接法只有两种。先看图，再按图下面的接线表一根一根接。

<svg class="diagram" viewBox="0 0 460 340" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="接法 A：上拉电阻加按键接地">
  <rect class="box" x="8" y="8" width="444" height="324" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">接法 A：上拉电阻 + 按键接地</text>
  <text class="sub" x="20" y="52" font-size="11">松开高、按下低，最常用</text>

  <line x1="30" y1="75" x2="430" y2="75" stroke="#c0392b" stroke-width="2.5"/>
  <text class="sub" x="30" y="65" font-size="11">3.3V（蓝板 3.3V 引脚）</text>

  <line x1="130" y1="75" x2="130" y2="95" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box" x="108" y="95" width="44" height="60" rx="5"/>
  <text class="label" x="160" y="125" font-size="13">10kΩ</text>
  <text class="sub" x="160" y="142" font-size="10">上拉电阻</text>
  <line x1="130" y1="155" x2="130" y2="190" stroke="#2c3e50" stroke-width="2"/>

  <circle cx="130" cy="190" r="5.5" fill="#2c3e50"/>
  <text class="label" x="142" y="185" font-size="13">节点 A</text>

  <line x1="130" y1="190" x2="225" y2="190" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box acc" x="225" y="170" width="125" height="40" rx="6"/>
  <text class="label" x="245" y="195" font-size="12">PA0</text>

  <line x1="130" y1="190" x2="130" y2="220" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box acc" x="90" y="220" width="80" height="40" rx="6"/>
  <text class="label" x="112" y="245" font-size="12">按键</text>
  <line x1="130" y1="260" x2="130" y2="290" stroke="#27ae60" stroke-width="2.5"/>
  <line x1="80" y1="290" x2="220" y2="290" stroke="#27ae60" stroke-width="2.5"/>
  <text class="sub" x="80" y="310" font-size="11">GND（蓝板 GND 引脚）</text>

  <text class="sub" x="230" y="240" font-size="11">松开：PA0 = 1</text>
  <text class="sub" x="230" y="260" font-size="11">按下：PA0 = 0</text>
</svg>

::: note 接法 A 接线 5 步
1. **3.3V** → 10kΩ 一端；
2. 10kΩ 另一端 → **节点 A**；
3. **节点 A** → **PA0**；
4. **节点 A** → **按键一端**；
5. **按键另一端** → **GND**。

| 从 | 到 |
| --- | --- |
| 3.3V | 10kΩ 一端 |
| 10kΩ 另一端 | 节点 A |
| 节点 A | PA0 |
| 节点 A | 按键一端 |
| 按键另一端 | GND |

**节点 A 是 10kΩ、PA0、按键一端三个东西连在一起的点。** 按键不分正负，另外两端随便哪端接节点 A、哪端接 GND 都可以。
:::

<svg class="diagram" viewBox="0 0 460 340" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="接法 B：按键接 3.3V 加下拉电阻">
  <rect class="box" x="8" y="8" width="444" height="324" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">接法 B：按键接 3.3V + 下拉</text>
  <text class="sub" x="20" y="52" font-size="11">松开低、按下高</text>

  <line x1="30" y1="75" x2="430" y2="75" stroke="#c0392b" stroke-width="2.5"/>
  <text class="sub" x="30" y="65" font-size="11">3.3V（蓝板 3.3V 引脚）</text>

  <line x1="130" y1="75" x2="130" y2="95" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box acc" x="90" y="95" width="80" height="40" rx="6"/>
  <text class="label" x="112" y="120" font-size="12">按键</text>
  <line x1="130" y1="135" x2="130" y2="180" stroke="#2c3e50" stroke-width="2"/>

  <circle cx="130" cy="180" r="5.5" fill="#2c3e50"/>
  <text class="label" x="142" y="175" font-size="13">节点 B</text>

  <line x1="130" y1="180" x2="225" y2="180" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box acc" x="225" y="160" width="125" height="40" rx="6"/>
  <text class="label" x="245" y="185" font-size="12">PA0</text>

  <line x1="130" y1="180" x2="130" y2="210" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box" x="108" y="210" width="44" height="60" rx="5"/>
  <text class="label" x="160" y="240" font-size="13">10kΩ</text>
  <text class="sub" x="160" y="257" font-size="10">下拉电阻</text>
  <line x1="130" y1="270" x2="130" y2="300" stroke="#27ae60" stroke-width="2.5"/>
  <line x1="80" y1="300" x2="220" y2="300" stroke="#27ae60" stroke-width="2.5"/>
  <text class="sub" x="80" y="320" font-size="11">GND（蓝板 GND 引脚）</text>

  <text class="sub" x="230" y="230" font-size="11">松开：PA0 = 0</text>
  <text class="sub" x="230" y="250" font-size="11">按下：PA0 = 1</text>
</svg>

::: note 接法 B 接线 5 步
1. **3.3V** → **按键一端**；
2. **按键另一端** → **节点 B**；
3. **节点 B** → **PA0**；
4. **节点 B** → 10kΩ 一端；
5. 10kΩ 另一端 → **GND**。

| 从 | 到 |
| --- | --- |
| 3.3V | 按键一端 |
| 按键另一端 | 节点 B |
| 节点 B | PA0 |
| 节点 B | 10kΩ 一端 |
| 10kΩ 另一端 | GND |
:::

::: warn 接错会看到什么
- **接法 A 忘了上拉**：PA0 悬空，松开时读数乱跳；按下才稳定为 0。
- **接法 A 把按键另一端接到 3.3V**（而不是 GND）：松开、按下都读到 1，按键失效。
- **接法 B 忘了下拉**：松开时读数乱跳；按下才稳定为 1。
- **接法 B 把按键另一端接到 GND**（而不是 3.3V）：松开、按下都读到 0，按键失效。
:::

为什么接法 A 更常见？三个理由：

1. **失效安全**：低有效信号平时被上拉电阻拉高，按键松脱、导线断开时读到高电平，被当成"没按"（无效状态），不会误触发。
2. **驱动能力**：很多芯片的输出是开漏（只能灌电流拉低），天然适合"拉低=有效"，这个习惯从 OC 门/TTL 时代延续下来（注意：TTL 输入悬空时其实等效为高电平，不是低电平）。
3. **和芯片复位脚一致**：NRST 就是低电平复位，全行业都是"低有效"。

::: warn 别同时开内部上拉和外部上拉
有人既在 CubeMX 里选了 `Pull-up`，又在外部焊了 10kΩ 上拉到 3.3V。这不会烧，但两个电阻并联后等效约 8kΩ，按下按键时电流从 3.3V 经 8kΩ 到 GND 是 0.4mA——白耗电。低功耗设备上这一条很致命。

**规则：外部有上拉，CubeMX 就选 `No pull`**。
:::

---

## 3. 按键抖动：机械开关不会"干净地"闭合

按键内部是两片金属弹片。按下时它们会**弹跳**几毫秒，才稳定接触。示波器上看是这样：

<svg class="diagram" viewBox="0 0 820 220" xmlns="http://www.w3.org/2000/svg">
  <line class="loop" x1="60" y1="170" x2="780" y2="170"/>
  <line class="loop" x1="60" y1="60" x2="780" y2="60"/>
  <text class="sub" x="16" y="64" font-size="10.5">高</text>
  <text class="sub" x="16" y="174" font-size="10.5">低</text>

  <path d="M 60 60 L 240 60 L 240 170 L 258 170 L 258 60 L 272 60 L 272 170 L 292 170 L 292 60 L 306 60 L 306 170 L 322 170 L 322 60 L 338 60 L 338 170 L 360 170 L 360 60 L 376 60 L 376 170 L 400 170 L 400 60 L 418 60 L 418 170 L 440 170 L 440 60 L 462 60 L 462 170 L 490 170 L 490 60 L 512 60 L 512 170"
        stroke="#c0392b" stroke-width="2" fill="none" stroke-linejoin="round"/>
  <path d="M 512 170 L 780 170" stroke="#c0392b" stroke-width="2" fill="none"/>

  <line class="arrow" x1="240" y1="200" x2="512" y2="200"/>
  <polygon class="arrowhead" points="512,196 522,200 512,204"/>
  <text class="sub" x="330" y="216" font-size="10.5">抖动区：5～20ms，CPU 会读到几十次跳变</text>

  <text class="sub" x="80" y="200" font-size="10.5">松开稳定</text>
  <text class="sub" x="560" y="200" font-size="10.5">按下稳定</text>
</svg>

如果主循环里写 `if (ReadPin() == 0) 计数++`，按一下可能加七八次。这就是为什么按键必须**消抖**。

两种消抖思路：

| 方法 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| **延时消抖** | 检测到变化 → 等 20ms → 再读一次确认 | 简单，够用 | 阻塞 20ms |
| **状态机 + 周期采样** | 每 10ms 采样一次，连续两次相同才认 | 非阻塞，能识别长按/双击 | 代码稍复杂 |

本课先用第二种（更工程化），它和第 6 课的非阻塞定时正好接上。

---

## 4. HAL 怎么写输入

### 4.1 CubeMX 配置

PA0 接按键（一端接 PA0，一端接 GND），配置成：

| 配置项 | 值 | 理由 |
| --- | --- | --- |
| GPIO mode | **Input mode** | 只读电平 |
| GPIO Pull-up/Pull-down | **Pull-up** | 按键另一端接地，必须上拉才能有确定的高电平 |
| User Label | `KEY` | 生成 `KEY_Pin` 宏，代码可读性更好 |

::: note 为什么不选 `GPIO_ANALOG`
模拟模式会**关闭数字输入通路**（施密特触发器断开），是 ADC 用的低功耗模式。选了它，`HAL_GPIO_ReadPin` 永远读到 0，你会怀疑人生。

F1 系列里，输入模式下选 `Analog` 还有额外好处：引脚漏电最小，做低功耗时未使用的引脚都建议配成模拟输入。
:::

### 4.2 读电平

先看最小的一步：读一个脚。它出现在 `Core/Src/main.c` 主循环的 `USER CODE BEGIN 3` 段（完整工程见 4.3）：

**文件：`Core/Src/main.c`**（`while(1)` 里的读脚演示）

```c
/* Core/Src/main.c —— main() 的 while (1) 内部 */
while (1)
{
  /* USER CODE BEGIN 3 */
  GPIO_PinState s = HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0);  // 松开=1，按下=0
  if (s == GPIO_PIN_RESET)
  {
    /* 读到低电平 → 按键被按下（下一节换成带消抖的版本） */
  }
  /* USER CODE END 3 */
}
```

`GPIO_PIN_RESET` 就是 0，`GPIO_PIN_SET` 就是 1。别急着把 `s` 当 `0/1` 用：它是枚举 `GPIO_PinState`，编译器能帮你挡住"传了个 2 进去"这类错。用 `uint8_t` 也能跑，只是丢了这层保护。

为什么不直接读 `GPIOA->IDR & GPIO_PIN_0`：一句就能拿到位，还更快。但 `IDR` 是 32 位寄存器、只有低 16 位对应整个端口的 16 个脚，你得自己 `&`、自己判断、自己记住"第 0 位对应 PA0"；掩码一旦写错（写成 `GPIO_PIN_1`），读到的就是隔壁脚，现象是"按下去没反应，手一靠近反而触发"。HAL 包了这一层，代价是一次函数调用。

哪些没写：上拉配置不在这一段，它在 `MX_GPIO_Init()` 里（`GPIO_InitStruct.Pull = GPIO_PULLUP`），由 4.1 的 CubeMX 表生成。也就是说"松开读到 1"不是 `ReadPin` 的功劳，是内部 40kΩ 上拉在撑着——`ReadPin` 只负责把引脚当前电平搬进变量。

### 4.3 非阻塞消抖

按键扫描属于外设驱动，按工程规范放 `Hardware/`；`main.c` 只负责"拿到事件就办事"。下面三个文件都是完整内容，可以直接照抄。

**文件：`Hardware/Inc/key.h`**（自己写的驱动头文件）

```c
/* Hardware/Inc/key.h —— 按键驱动：10ms 周期采样 + 连续 2 次确认 */
#ifndef __KEY_H
#define __KEY_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"                /* KEY_Pin、KEY_GPIO_Port 来自 main.h */

#define KEY_SCAN_MS      10U     /* 采样周期 10ms；连续 2 次不同（相隔 10ms）才确认 */
#define KEY_CONFIRM_CNT  2U      /* 连续读到几次"不同"才认可 */

typedef enum
{
  KEY_NONE = 0,                  /* 本周期没有事件 */
  KEY_DOWN                       /* 刚被按下（下降沿），已消抖 */
} KeyEvent;

KeyEvent Key_Scan(void);         /* 每 10ms 推进一次；没到点直接返回 KEY_NONE */

#ifdef __cplusplus
}
#endif

#endif /* __KEY_H */
```

**文件：`Hardware/Src/key.c`**（非阻塞消抖的实现）

```c
/* Hardware/Src/key.c —— 状态机：每 10ms 采样，连续 2 次不同才认 */
#include "key.h"

static uint32_t last_scan  = 0;   /* 上次采样的时刻（HAL_GetTick 的毫秒值） */
static uint8_t  stable_cnt = 0;   /* "读到与当前状态不同"连续出现的次数 */
static uint8_t  key_state  = 1;   /* 消抖后的稳定状态：1=松开，0=按下 */

KeyEvent Key_Scan(void)
{
  uint8_t raw;

  if (HAL_GetTick() - last_scan < KEY_SCAN_MS)
  {
    return KEY_NONE;              /* 还没到 10ms，什么都不做 */
  }
  last_scan = HAL_GetTick();

  /* KEY_Pin / KEY_GPIO_Port 是 CubeMX 按 User Label 生成在 main.h 里的宏 */
  raw = (HAL_GPIO_ReadPin(KEY_GPIO_Port, KEY_Pin) == GPIO_PIN_SET) ? 1 : 0;

  if (raw != key_state)
  {
    if (++stable_cnt >= KEY_CONFIRM_CNT)   /* 连续两次（相隔 10ms）都不同，才认 */
    {
      key_state = raw;
      stable_cnt = 0;

      if (key_state == 0)                  /* 1→0 的下降沿 = 按下事件 */
      {
        return KEY_DOWN;
      }
    }
  }
  else
  {
    stable_cnt = 0;                        /* 中途回到原状态，计数清零 */
  }

  return KEY_NONE;
}
```

**文件：`Core/Src/main.c`**（只轮询，不含消抖细节）

```c
/* Core/Src/main.c —— 入口：初始化 + 轮询按键 */
#include "main.h"
#include "gpio.h"
#include "key.h"          /* Hardware/Inc 要加进头文件搜索路径（方法见课 2 的 note） */

/* USER CODE BEGIN Includes */
/* USER CODE END Includes */

/* USER CODE BEGIN PV */
/* USER CODE END PV */

void SystemClock_Config(void);

int main(void)
{
  /* USER CODE BEGIN 1 */
  /* USER CODE END 1 */

  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();        /* PA0 = 输入上拉（KEY），PC13 = 推挽输出 */

  /* USER CODE BEGIN 2 */
  /* USER CODE END 2 */

  while (1)
  {
    /* USER CODE BEGIN 3 */
    if (Key_Scan() == KEY_DOWN)
    {
      HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);   /* 按一次翻转一次 */
    }
    /* USER CODE END 3 */
  }
}

void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState       = RCC_HSE_ON;
  RCC_OscInitStruct.HSEPredivValue = RCC_HSE_PREDIV_DIV1;
  RCC_OscInitStruct.PLL.PLLState   = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource  = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLMUL     = RCC_PLL_MUL9;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  RCC_ClkInitStruct.ClockType      = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK
                                   | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource   = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider  = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;
  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2) != HAL_OK)
  {
    Error_Handler();
  }
}

void Error_Handler(void)
{
  __disable_irq();
  while (1)
  {
  }
}
```

逐行说关键处：

- `HAL_GetTick() - last_scan >= KEY_SCAN_MS`：**不要写成 `HAL_GetTick() > last_scan + 10`**。前者是无符号减法，溢出（约 49 天）时结果依然正确；后者在溢出那一刻会突然失效，现象是"板子连跑 49 天后按键失灵"。这是嵌入式里必知的写法。
- `KEY_CONFIRM_CNT`（=2）配合 `KEY_SCAN_MS`（=10ms）= **相隔 10ms 的两次采样一致才确认**，从边沿到确认的延迟是 10～20ms；要盖住持续 20ms 的抖动，需要连续 3 次或加大采样周期。
- 只有 `key_state` 从 1 变 0 才算一次"按下事件"。如果按键一直按着，`raw` 一直是 0，`raw != key_state` 不成立，就不会重复触发。这就是"按住不连发"。
- `KEY_SCAN_MS 10` 里的 10 不是随便取的：典型抖动约 10～20ms，采两次（稳定 10ms）能滤掉大多数短抖动；若抖动持续 20ms，需要连续 3 次或加大采样周期。采样太快（1ms）容易把抖动当真实变化，太慢（100ms）快速点按可能一次都采不到。
- `key_state` 用 `uint8_t` 而不是 `bool`：F1 的 HAL 不依赖 `stdbool.h`，省得为一个变量多引头文件；值只有 0/1，语义一样。
- 三个 `static` 变量放在 `key.c` 里、函数外：它们是按键的私有状态，跨调用要保留值，又不能让别的文件改。放 `main.c` 里也能跑，但那样"按键"这个模块就没封装起来。

为什么不把消抖逻辑留在 `main.c`：主循环会变成"读脚 + 计时 + 计数 + 判断 + 业务"五件事混在一起；抽到 `Hardware/key.c` 后，主循环只剩一行 `Key_Scan()`，以后加双击、加第二个按键都只改驱动文件。

为什么不直接用 `HAL_Delay(20)` 延时消抖：见下面 note，一句话——阻塞 20ms，别的任务全停。

为什么不用外部中断（EXTI）来消抖：中断响应快，但机械抖动会触发一串中断，你还是得在中断里消抖，而中断里又不能调 `HAL_Delay`。EXTI 适合"低功耗待机、按键唤醒"，普通主循环轮询用这套状态机更省心。第 8 课会把两者放一起对比。

::: note 为什么不用 HAL_Delay(20) 消抖
`if (读到低) { HAL_Delay(20); if (还低) 触发; }`

这段代码能工作，但在这 20ms 里 CPU 什么都不能干。如果同时还要刷新显示、收串口数据，就会卡顿、丢数据。

更糟的情况：如果这个按键处理被放进了中断（第 8 课会讲），`HAL_Delay` 依赖 SysTick 中断，而中断里不能嵌套等中断——直接死机。

**记住：阻塞延时只适合"这块板只干这一件事"的场景。**
:::

---

## 5. 区分短按、长按

真实产品里，一个按键往往要干两件事：短按切模式，长按进入设置。这一节把消抖和短按/长按合成一个函数 `Key_Scan()`，主循环只负责"拿到事件就办事"。下面三份文件都是完整内容，直接替换 4.3 那三份即可。

**文件：`Hardware/Inc/key.h`**（事件从 2 种扩到 3 种）

```c
/* Hardware/Inc/key.h —— 按键驱动：消抖 + 短按/长按识别 */
#ifndef __KEY_H
#define __KEY_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"

#define KEY_SCAN_MS      10U     /* 采样周期 10ms */
#define KEY_CONFIRM_CNT  2U      /* 连续 2 次（相隔 10ms）确认 */
#define KEY_LONG_MS      1000U   /* 按住 ≥1000ms 算长按（产品手感参数，可调） */

typedef enum
{
  KEY_NONE = 0,                  /* 本周期没有事件 */
  KEY_SHORT,                     /* 短按：按下后在 1 秒内松开 */
  KEY_LONG                       /* 长按：按住满 1 秒，只报一次 */
} KeyEvent;

KeyEvent Key_Scan(void);         /* 每 10ms 推进一次 */

#ifdef __cplusplus
}
#endif

#endif /* __KEY_H */
```

**文件：`Hardware/Src/key.c`**（完整实现）

```c
/* Hardware/Src/key.c —— 消抖 + 短按/长按 */
#include "key.h"

static uint32_t last_scan   = 0;   /* 上次采样时刻 */
static uint8_t  stable_cnt  = 0;   /* 连续"与当前状态不同"的次数 */
static uint8_t  key_state   = 1;   /* 稳定状态：1=松开，0=按下 */
static uint32_t press_start = 0;   /* 本次按下的开始时刻 */
static uint8_t  long_fired  = 0;   /* 长按已上报，防止重复触发 */

KeyEvent Key_Scan(void)
{
  uint8_t raw;

  if (HAL_GetTick() - last_scan < KEY_SCAN_MS)
  {
    return KEY_NONE;
  }
  last_scan = HAL_GetTick();

  raw = (HAL_GPIO_ReadPin(KEY_GPIO_Port, KEY_Pin) == GPIO_PIN_SET) ? 1 : 0;

  if (raw != key_state)
  {
    if (++stable_cnt >= KEY_CONFIRM_CNT)      /* 连续 2 次确认（相隔 10ms） */
    {
      key_state = raw;
      stable_cnt = 0;

      if (key_state == 0)                     /* 1→0：刚按下 */
      {
        press_start = HAL_GetTick();
        long_fired  = 0;                      /* 新一轮按下，长按标志复位 */
      }
      else if (!long_fired)                   /* 0→1：松开且没报过长按 → 短按 */
      {
        return KEY_SHORT;
      }
    }
  }
  else
  {
    stable_cnt = 0;
  }

  /* 还按着、没报过长按、且按够 1 秒 → 报长按 */
  if (key_state == 0 && !long_fired &&
      HAL_GetTick() - press_start >= KEY_LONG_MS)
  {
    long_fired = 1;
    return KEY_LONG;
  }

  return KEY_NONE;
}
```

**文件：`Core/Src/main.c`**（调用点只多了两个 `case`）

```c
/* Core/Src/main.c —— 入口：初始化 + 处理按键事件 */
#include "main.h"
#include "gpio.h"
#include "key.h"

/* USER CODE BEGIN Includes */
/* USER CODE END Includes */

/* USER CODE BEGIN PV */
/* USER CODE END PV */

void SystemClock_Config(void);

int main(void)
{
  /* USER CODE BEGIN 1 */
  /* USER CODE END 1 */

  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();        /* PA0 = 输入上拉（KEY），PC13 = 推挽输出 */

  /* USER CODE BEGIN 2 */
  /* USER CODE END 2 */

  while (1)
  {
    /* USER CODE BEGIN 3 */
    switch (Key_Scan())
    {
      case KEY_SHORT:                                  /* 短按：翻转一次 */
        HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
        break;

      case KEY_LONG:                                   /* 长按：这里先做"点亮"示例 */
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
        break;

      default:
        break;
    }
    /* USER CODE END 3 */
  }
}

void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState       = RCC_HSE_ON;
  RCC_OscInitStruct.HSEPredivValue = RCC_HSE_PREDIV_DIV1;
  RCC_OscInitStruct.PLL.PLLState   = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource  = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLMUL     = RCC_PLL_MUL9;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  RCC_ClkInitStruct.ClockType      = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK
                                   | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource   = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider  = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;
  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2) != HAL_OK)
  {
    Error_Handler();
  }
}

void Error_Handler(void)
{
  __disable_irq();
  while (1)
  {
  }
}
```

`long_fired` 这个标志位很关键：没有它，长按期间每个 10ms 都满足"按够 1 秒"，一秒能触发 100 次。**"事件只在状态跳变时产生一次"，这是状态机设计的核心思想。**

为什么把逻辑收进 `Key_Scan()` 而不摊在主循环里：主循环只剩一个 `switch`，以后加"双击"只改函数、不动调用点。那几个 `static` 是按键的私有状态，外界碰不到，这也让它将来能被挪进定时器中断（第 6 课）。

为什么用枚举返回值、不用全局 `flag`：全局标志要"置位—检查—清零"三步，漏了清零就重复触发；返回值只在本次调用有效，想漏都漏不掉。代价只是一次函数调用、几十个周期，对 10ms 的节奏毫无影响。

哪些没写：`KEY_LONG_MS 1000`、`KEY_SCAN_MS 10` 是"产品手感"参数，不是芯片要求，改小更灵敏、改大更迟钝；PA0 上拉和 PC13 推挽输出仍由 `MX_GPIO_Init()` 生成，这里不重复写。

---

## 代码逐行讲：每个函数改了哪个寄存器

本课所有代码碰硬件的调用就这些，先看总表：

| 代码里的调用 | 一句话动作 | 碰到的寄存器 |
| --- | --- | --- |
| `__HAL_RCC_GPIOA_CLK_ENABLE()` / `__HAL_RCC_GPIOC_CLK_ENABLE()` | APB2ENR 的 bit2 / bit4 置 1 | `RCC->APB2ENR` |
| `HAL_GPIO_Init(GPIOC, &s)`（PC13 推挽） | CRH 的 bit20～23 写 `0b0010` | `GPIOC->CRH` |
| `HAL_GPIO_Init(GPIOA, &s)`（PA0 输入上拉） | CRL 的 bit0～3 写 `0b1000`，并把 `ODR` bit0 置 1 | `GPIOA->CRL`、`GPIOA->ODR` |
| `HAL_GPIO_ReadPin(KEY_GPIO_Port, KEY_Pin)` | 读 `IDR` 的 bit0 | `GPIOA->IDR` |
| `HAL_GetTick()` | 读全局变量 `uwTick`（SysTick 中断里每 1ms +1） | SysTick（`0xE000_E010`） |
| `HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13)` | 读 ODR → 一次写 BSRR 翻转 bit13 | `GPIOC->ODR`、`GPIOC->BSRR` |
| `HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, ...)` | BSRR 置高 / BRR 拉低 | `GPIOC->BSRR`、`GPIOC->BRR` |
| `Key_Scan()` 里那三个 `static` | 纯软件状态，存在 SRAM，**不碰寄存器** | 无 |

### 第 1 句：两次开时钟

```c
RCC->APB2ENR |= (1U << 2);   /* GPIOA */
RCC->APB2ENR |= (1U << 4);   /* GPIOC */
```

- **做什么**：本课要同时用 PA0（读按键）和 PC13（点灯），两个端口的时钟都得开。
- **对应寄存器**：`RCC->APB2ENR` 的 bit2、bit4。
- **为什么这么写**：一次 `|=` 只开一位，互不影响；也可以写成一句 `RCC->APB2ENR |= (1U << 2) | (1U << 4);`。
- **写错会怎样**：只开 GPIOA 忘了 GPIOC，现象是"按键有反应、灯不亮"——读引脚正常、写引脚无效，很容易误判成 PC13 烧了。

### 第 2 句：`HAL_GPIO_Init(GPIOC, ...)` 配输出

```c
GPIOC->CRH = (GPIOC->CRH & ~(0xFU << 20)) | (0x2U << 20);   /* PC13 = 推挽 2MHz */
```

- **做什么**：PC13 是第 13 号脚，落在 `CRH`，位移 `(13-8)*4 = 20`。
- **对应寄存器**：`GPIOC->CRH` 的 bit20～23。
- **为什么这么写**：先清 4 位再写，别动 PC8～PC12、PC14、PC15 的配置——PC14/PC15 是 LSE 晶振脚，被改掉会连带影响 RTC。
- **写错会怎样**：写成 `0x8`（上拉输入），`HAL_GPIO_WritePin` 写 BSRR 只改 ODR 位、不改引脚，灯永远不亮。

### 第 3 句：`HAL_GPIO_Init(GPIOA, ...)` 配输入上拉——**这句写两个寄存器**

```c
GPIOA->CRL = (GPIOA->CRL & ~0xFU) | 0x8U;   /* PA0 = 上拉/下拉输入 */
GPIOA->BSRR = (1U << 0);                    /* ODR bit0 = 1 → 选上拉（写 BRR 就是下拉） */
```

- **做什么**：第一行决定"是输入、带上/下拉"，第二行决定"到底是上拉还是下拉"。
- **对应寄存器**：`GPIOA->CRL` 的 bit0～3（`0x8`），以及 `GPIOA->ODR` 的 bit0。HAL 内部做的就是把这一位置 1。
- **为什么这么写**：F103 没有独立的上下拉寄存器，只能借 ODR 那一位当开关（见本课"底层原理"第 ③ 点）。
- **写错会怎样**：只写了 CRL 没设 ODR，引脚处于**下拉**状态（ODR 复位值是 0），按键松开读到 0、按下也读到 0，现象是"按键一直处于按下状态"——这是最像"代码没错但按键失灵"的一种。

### 第 4 句：`HAL_GPIO_ReadPin()`

```c
uint8_t raw = (HAL_GPIO_ReadPin(KEY_GPIO_Port, KEY_Pin) == GPIO_PIN_SET) ? 1 : 0;
```

- **做什么**：读 `IDR` 的 bit0，把"电平"翻成"1/0"存进 `raw`。
- **对应寄存器**：`GPIOA->IDR` 的 bit0（只读）。
- **为什么这么写**：直接读 `IDR` 也行，但掩码一旦写错（写成 `GPIO_PIN_1`）就读到隔壁脚，现象是"按下去没反应、手靠近反而触发"；`KEY_Pin` 是 CubeMX 按 User Label 生成的宏，不会错。
- **写错会怎样**：把 `== GPIO_PIN_SET` 的判断反了，整个按键逻辑反过来：一按就"松开"、一松就"按下"，表现为上电就触发一次。

### 第 5 句：`HAL_GetTick()` 与那三个 `static`

```c
if (HAL_GetTick() - last_scan < KEY_SCAN_MS) return KEY_NONE;
last_scan = HAL_GetTick();
```

- **做什么**：用"时间戳差值"判断"距上次采样够不够 10ms"。
- **对应寄存器**：只读内存里的 `uwTick`（SysTick 中断每 1ms 加 1），不碰外设。
- **为什么这么写**：无符号减法在 49 天溢出时结果依然正确；写成 `HAL_GetTick() > last_scan + 10` 会在溢出那一刻突然失效。
- **写错会怎样**：`last_scan` 忘了更新，`Key_Scan()` 每次进来都判定"到点了"，10ms 周期消失，等于退化成主循环速度采样，抖动照样能进来。

### 第 6、7 句：`HAL_GPIO_TogglePin()` 与 `HAL_GPIO_WritePin()`

```c
uint32_t odr = GPIOx->ODR;                                                   /* 只读一次，避免中途被中断改掉 */
GPIOx->BSRR = ((odr & GPIO_Pin) << 16U) | (~odr & GPIO_Pin);                /* Toggle 的核心 */
```

- **做什么**：读一次 ODR，把"当前为 1 的位"搬到 BSRR 高半区（复位）、"当前为 0 的位"留在低半区（置位），一次写完成翻转。
- **对应寄存器**：`GPIOC->ODR` + `GPIOC->BSRR`；`WritePin` 只用 `BSRR`/`BRR`，不读 ODR。
- **为什么这么写**：BSRR 单次写是原子操作，不怕中断插进来改同一个端口的别的脚。
- **写错会怎样**：用 `ODR ^=` 手工翻转，点灯看不出问题；一旦中断里也在改 PC13 之外的同端口引脚，就会偶发"某脚莫名翻转"。

::: note 调试时的"三看"
1. **看 IDR**：`GPIOA->IDR` 的 bit0 是否是 1。松开应为 1，按下为 0。不是这个值 → 先查接线和上拉，别查代码。
2. **看 ODR**：`GPIOA->ODR` 的 bit0 应为 1（这就是"上拉"那个开关）。是 0 说明上下拉被配成了下拉。
3. **看 CRL**：低 4 位应为 `0x8`。是 `0x4` 说明配成了浮空，读数会乱跳。
:::

---

## 6. 动手项目

::: project
**单键控制 LED：短按切换，长按慢闪**

用 PA0 上的按键控制 PC13 的 LED：

- **短按**（<1 秒）：切换 LED 常亮 / 常灭
- **长按**（≥1 秒）：LED 进入 200ms 慢闪模式
- 慢闪模式下再短按一次：退出慢闪，回到常亮

**验收标准**：
1. 快速连按 10 次，LED 状态翻转 10 次，不多不少（消抖有效）。
2. 按住 1.5 秒松开，只进入慢闪一次，不会重复触发。
3. 用调试器看 `key_state`，按住期间稳定为 0，抖动时不会反复跳变。

**提示**：加一个 `enum { MODE_OFF, MODE_ON, MODE_BLINK }` 状态变量，比一堆 `if` 清楚得多。

**文件放置表**：

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `main.h` | `Core/Inc/` | CubeMX 生成，含 `KEY_Pin` / `KEY_GPIO_Port` 宏 |
| `gpio.h` / `gpio.c` | `Core/Inc/` / `Core/Src/` | PA0 输入上拉、PC13 推挽输出（CubeMX 生成） |
| `key.h` / `key.c` | `Hardware/Inc/` / `Hardware/Src/` | 按键驱动：消抖 + 短按/长按事件 |
| `app_key.h` / `app_key.c` | `App/Inc/` / `App/Src/` | 业务：三种模式切换 + 非阻塞慢闪 |
| `main.c` | `Core/Src/` | 只做初始化 + 调用 `App_Key_Task()` |

一、头文件

**文件：`Core/Inc/main.h`**

```c
/* Core/Inc/main.h —— CubeMX 生成；KEY 是给 PA0 起的 User Label */
#ifndef __MAIN_H
#define __MAIN_H

#ifdef __cplusplus
extern "C" {
#endif

#include "stm32f1xx_hal.h"

void Error_Handler(void);

/* 下面两行由 CubeMX 按 User Label "KEY" 自动生成，改标签名这里会跟着变 */
#define KEY_Pin GPIO_PIN_0
#define KEY_GPIO_Port GPIOA

#ifdef __cplusplus
}
#endif

#endif /* __MAIN_H */
```

**文件：`Core/Inc/gpio.h`**

```c
/* Core/Inc/gpio.h —— CubeMX 生成 */
#ifndef __GPIO_H
#define __GPIO_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"

void MX_GPIO_Init(void);

#ifdef __cplusplus
}
#endif

#endif /* __GPIO_H */
```

**文件：`Hardware/Inc/key.h`**

```c
/* Hardware/Inc/key.h —— 按键驱动 */
#ifndef __KEY_H
#define __KEY_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"

#define KEY_SCAN_MS      10U     /* 采样周期 10ms */
#define KEY_CONFIRM_CNT  2U      /* 连续 2 次（相隔 10ms）确认 */
#define KEY_LONG_MS      1000U   /* 按住 ≥1000ms 算长按 */

typedef enum
{
  KEY_NONE = 0,
  KEY_SHORT,
  KEY_LONG
} KeyEvent;

KeyEvent Key_Scan(void);

#ifdef __cplusplus
}
#endif

#endif /* __KEY_H */
```

**文件：`App/Inc/app_key.h`**

```c
/* App/Inc/app_key.h —— 单键控制 LED 的业务接口 */
#ifndef __APP_KEY_H
#define __APP_KEY_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"

#define APP_BLINK_MS  200U   /* 慢闪半周期：亮 200ms、灭 200ms（需求指定 200ms） */

void App_Key_Init(void);   /* 初始模式 = 常灭，并确保灯灭 */
void App_Key_Task(void);   /* 主循环反复调用：处理事件 + 推进慢闪 */

#ifdef __cplusplus
}
#endif

#endif /* __APP_KEY_H */
```

二、驱动 / 业务 .c

**文件：`Core/Src/gpio.c`**（CubeMX 生成；PA0 上拉、PC13 推挽）

```c
/* Core/Src/gpio.c */
#include "gpio.h"

void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};

  __HAL_RCC_GPIOA_CLK_ENABLE();
  __HAL_RCC_GPIOC_CLK_ENABLE();

  /* PC13：推挽输出，先置高（共阳极 = 灭） */
  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
  GPIO_InitStruct.Pin   = GPIO_PIN_13;
  GPIO_InitStruct.Mode  = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull  = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);

  /* PA0：输入 + 内部上拉（按键另一端接 GND，松开读到 1） */
  GPIO_InitStruct.Pin  = KEY_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
  GPIO_InitStruct.Pull = GPIO_PULLUP;
  HAL_GPIO_Init(KEY_GPIO_Port, &GPIO_InitStruct);
}
```

**文件：`Hardware/Src/key.c`**（与第 5 节相同，完整一份）

```c
/* Hardware/Src/key.c —— 消抖 + 短按/长按 */
#include "key.h"

static uint32_t last_scan   = 0;
static uint8_t  stable_cnt  = 0;
static uint8_t  key_state   = 1;   /* 1=松开，0=按下 */
static uint32_t press_start = 0;
static uint8_t  long_fired  = 0;

KeyEvent Key_Scan(void)
{
  uint8_t raw;

  if (HAL_GetTick() - last_scan < KEY_SCAN_MS)
  {
    return KEY_NONE;
  }
  last_scan = HAL_GetTick();

  raw = (HAL_GPIO_ReadPin(KEY_GPIO_Port, KEY_Pin) == GPIO_PIN_SET) ? 1 : 0;

  if (raw != key_state)
  {
    if (++stable_cnt >= KEY_CONFIRM_CNT)
    {
      key_state = raw;
      stable_cnt = 0;

      if (key_state == 0)
      {
        press_start = HAL_GetTick();
        long_fired  = 0;
      }
      else if (!long_fired)
      {
        return KEY_SHORT;
      }
    }
  }
  else
  {
    stable_cnt = 0;
  }

  if (key_state == 0 && !long_fired &&
      HAL_GetTick() - press_start >= KEY_LONG_MS)
  {
    long_fired = 1;
    return KEY_LONG;
  }

  return KEY_NONE;
}
```

**文件：`App/Src/app_key.c`**（三种模式 + 非阻塞慢闪）

```c
/* App/Src/app_key.c —— 短按切换 ON/OFF，长按进慢闪，慢闪中短按回常亮 */
#include "app_key.h"
#include "key.h"

typedef enum
{
  MODE_OFF = 0,   /* 常灭 */
  MODE_ON,        /* 常亮 */
  MODE_BLINK      /* 200ms 慢闪 */
} LedMode;

static LedMode  s_mode       = MODE_OFF;
static uint32_t s_blink_last = 0;   /* 上次翻转时刻，用于非阻塞慢闪 */

/* 蓝板 LED 低电平点亮 */
static void Led_On(void)
{
  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
}

static void Led_Off(void)
{
  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
}

void App_Key_Init(void)
{
  s_mode = MODE_OFF;
  Led_Off();
}

void App_Key_Task(void)
{
  KeyEvent ev = Key_Scan();

  if (ev == KEY_SHORT)
  {
    if (s_mode == MODE_BLINK)        /* 慢闪中短按 → 退出慢闪，回到常亮 */
    {
      s_mode = MODE_ON;
      Led_On();
    }
    else if (s_mode == MODE_OFF)     /* 常灭 → 常亮 */
    {
      s_mode = MODE_ON;
      Led_On();
    }
    else                             /* 常亮 → 常灭 */
    {
      s_mode = MODE_OFF;
      Led_Off();
    }
  }
  else if (ev == KEY_LONG)           /* 长按：进入慢闪 */
  {
    s_mode = MODE_BLINK;
    s_blink_last = HAL_GetTick();
  }

  /* 慢闪用"时间戳差值"，不阻塞：到点才翻转一次 */
  if (s_mode == MODE_BLINK &&
      HAL_GetTick() - s_blink_last >= APP_BLINK_MS)
  {
    s_blink_last = HAL_GetTick();
    HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
  }
}
```

三、`main.c`

**文件：`Core/Src/main.c`**

```c
/* Core/Src/main.c —— 入口：初始化 + 调度 */
#include "main.h"
#include "gpio.h"
#include "app_key.h"

/* USER CODE BEGIN Includes */
/* USER CODE END Includes */

/* USER CODE BEGIN PV */
/* USER CODE END PV */

void SystemClock_Config(void);

int main(void)
{
  /* USER CODE BEGIN 1 */
  /* USER CODE END 1 */

  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();

  /* USER CODE BEGIN 2 */
  App_Key_Init();        /* 业务层自己的初始状态自己负责 */
  /* USER CODE END 2 */

  while (1)
  {
    /* USER CODE BEGIN 3 */
    App_Key_Task();      /* 读键、切换模式、慢闪全在 App/ 里 */
    /* USER CODE END 3 */
  }
}

void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState       = RCC_HSE_ON;
  RCC_OscInitStruct.HSEPredivValue = RCC_HSE_PREDIV_DIV1;
  RCC_OscInitStruct.PLL.PLLState   = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource  = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLMUL     = RCC_PLL_MUL9;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  RCC_ClkInitStruct.ClockType      = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK
                                   | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource   = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider  = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;
  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2) != HAL_OK)
  {
    Error_Handler();
  }
}

void Error_Handler(void)
{
  __disable_irq();
  while (1)
  {
  }
}
```

**为什么把模式变量放 `App/` 而不是 `key.c`**：`key.c` 只回答"按键发生了什么"（按下/松开/长按），不关心"灯要怎么表现"。把模式放业务层，以后换成一个 OLED 菜单，`key.c` 一行都不用改。

**为什么慢闪不用 `HAL_Delay(200)`**：一旦阻塞 200ms，按键响应会变慢、后续任务全被拖住。这里沿用第 4 节的"时间戳差值"，主循环转得飞快，只有到点才翻转一次。

**为什么 `KEY_SHORT` 在慢闪中要单独判断**：需求要求"慢闪中短按回到常亮"，而不是"关灯"。如果直接走 `MODE_BLINK → MODE_OFF`，行为就不对了——这就是状态机里每个分支都要写清楚的原因。

**哪些没写**：`KEY_Pin`/`KEY_GPIO_Port` 宏、PA0 的上拉配置、PC13 的推挽配置都由 CubeMX 生成（见 4.1 表）；`SysTick_Handler()` 在 `Core/Src/stm32f1xx_it.c`，内容只有 `HAL_IncTick()`。

**验收对照**：第 2 条"按住 1.5 秒只进一次慢闪"，靠 `long_fired` 保证——长按只报一次，松开时因为 `long_fired == 1` 也不会再报短按。
:::

::: exercise 练习 1：为什么读不到按下
有人把按键一端接 PA1、另一端接 **3.3V**，CubeMX 里配了 `Pull-up`。他写 `if (读 == 0) 按下`，结果永远读不到按下。为什么？怎么改？
::: answer
两个错误叠在一起：

1. **上拉 + 接 3.3V = 永远高电平**。松开时上拉到 3.3V（1），按下时直接接 3.3V（还是 1）。引脚电压从头到尾没变化，当然读不到。
2. **判断逻辑也反了**。接 3.3V 的按键按下时读到的是 **1**，不是 0。

改法（二选一）：
- 保持按键接 3.3V → CubeMX 改 `Pull-down`，判断 `读 == 1` 为按下。
- 保持 `Pull-up` → 把按键另一端改接 **GND**，判断 `读 == 0` 为按下。（推荐）

**通用规则**：上拉配"另一端接地"，下拉配"另一端接电源"。配对错了，电平永远不变。
:::
:::

::: exercise 练习 2：抖动到底多久
某按键数据手册写"bounce time ≤ 5ms"。如果用 10ms 采样、连续 2 次确认（相隔 10ms）消抖，最小能可靠识别多长的按键？如果人快速点按，最短间隔 50ms 会不会漏掉？
::: answer
**能识别的最短按下时间**：需要相隔 10ms 的 2 次采样都读到低。第一次采样可能在按下后 0～10ms 内，第二次在 10ms 后，所以按下持续约 **10ms** 就能被确认（从按下到确认的延迟是 10～20ms）。要保证盖住 20ms 的抖动，需要连续 3 次（稳定 20ms）或加大采样周期。

**50ms 快速点按**：50ms 内会有 5 次采样，足够凑满 2 次连续低电平，**不会漏**。

但注意松开也要 2 次采样确认（10～20ms）。如果松开后不到约 20ms 就又按下，可能出现"松开还没确认就又被按下"，逻辑上会当成**一直按着**，漏掉第二次按下；松开间隔 30ms 以上一般没问题。

极端快速连点（松开间隔 < 20ms）本来也不是人手的正常操作，工程上可以不管。要更灵敏就把采样周期降到 5ms。
:::
:::

---

## 附：PPT 原图对照

![PPT · 浮空/上拉/下拉输入](/assets/stm32/022.png)

*PPT 第 22 页：三种输入模式。看图中的两个开关和上下拉电阻，对照正文第 1 节"浮空为什么会乱跳"会更直观。*

![PPT · 按键简介](/assets/stm32/029.png)

*PPT 第 29 页：按键与抖动。正文第 3 节的抖动波形就是这页内容的展开。*

## 7. 本课小结

- 浮空输入 = 电平不确定，必须靠上拉/下拉给出默认值。
- **上拉配接地按键，下拉配接电源按键**，这是最基础的配对规则。
- 外部已有上拉时，CubeMX 选 `No pull`，避免并联耗电。
- 机械按键抖动 5～20ms，必须消抖；20ms 是通用值。
- 消抖用"周期采样 + 连续确认"，不要用 `HAL_Delay` 阻塞。
- 时间比较写 `HAL_GetTick() - last >= N`，能自动处理溢出。
- "事件只在状态跳变时产生一次"——状态机的核心。

::: selfcheck 自检
- [ ] 我能解释浮空输入为什么会读随机值
- [ ] 我能根据按键接法说出该配上拉还是下拉，以及按下时读到什么
- [ ] 我知道 20ms 这个数字是怎么来的
- [ ] 我能写出一个不阻塞的消抖状态机
- [ ] 我知道为什么时间比较要用无符号减法
- [ ] 我能说出短按/长按为什么要一个 `long_fired` 标志
:::

---

**下一课预告**：`s5 时钟系统：8MHz 怎么变成 72MHz`。前面两课你一直在用 72MHz，但从没问过它怎么来的。下一课把时钟树拆开：四个振荡源、PLL 倍频、三条总线分频，以及一个面试必答点——为什么 APB1 只有 36MHz，定时器却还能按 72MHz 算。
