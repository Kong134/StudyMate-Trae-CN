---
node: s5
title: 时钟系统：8MHz 怎么变成 72MHz
type: concept
duration: 80
---

::: note 这一课的文件放哪（动手前先看一眼）
- `Core/Src/main.c`（系统时钟配置与验证）

**在 CubeIDE 里**：文件放进对应文件夹后按 `F5` 刷新即可参与编译；**新建的文件夹**还要在 `Properties → C/C++ Build → Settings → Tool Settings → MCU GCC Compiler → Include paths` 里加一次，否则报 `fatal error: xxx.h: No such file or directory`。

**在 Keil 里（阶段二才用；阶段一只看 s2b）**：本课是 HAL 工程，用 CubeMX 生成 `MDK-ARM` 工程直接打开，`Core/Src`、`Core/Inc` 这些路径**不变**；只有你在 `Hardware/`、`App/` 下新建的 `.c` 才需要右键 Group → `Add Existing Files`，并把这两个目录加进 `Include Paths`（细节见 s2b）。**文件放对文件夹，不等于会被编译。**

`main.c` 只放"调哪几个初始化 + 主循环"，细节下沉到 `Hardware\` 和 `App\`。
:::

## 这一课要解决的问题

::: goal
读完你能：说出四个振荡源各自的用途；画出 HSE→PLL→SYSCLK 的完整路径；算出 AHB/APB1/APB2 的频率；解释为什么 APB1 只有 36MHz 而定时器仍按 72MHz 计算；知道 HSE 起振失败时会发生什么。
:::

::: note 这一课不需要配合视频
原理（寄存器、CubeMX 配置项、时序）、接线、每个 HAL 函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

前四课你一直在说"72MHz"，但没问过它从哪来。这一课回答这个问题。

为什么值得花 80 分钟单独讲？因为**时钟是所有外设的基准**：定时长短、波特率、PWM 频率、ADC 采样率，全都从这个 72MHz 分频出来。时钟理解错了，后面每个外设都会跟着错，而且是那种"看起来能跑、数值差一点"的错，最难查。

---

## 1. 四个振荡源

STM32F103 内部有四个时钟源，分两组：

| 名称 | 全称 | 频率 | 位置 | 用途 |
| --- | --- | --- | --- | --- |
| **HSI** | High Speed Internal | 8 MHz | 芯片内部 RC | 开机默认时钟，HSE 坏了的备份 |
| **HSE** | High Speed External | 4～16MHz（板上是 8MHz） | 外部晶振 | **系统主时钟的首选来源** |
| **LSI** | Low Speed Internal | 约 40 kHz | 内部 RC | 独立看门狗、RTC 备选 |
| **LSE** | Low Speed External | 32.768 kHz | 外部晶振 | RTC 实时时钟 |

两组的分工很简单：

- **高速组（HSI/HSE）**：给 CPU 和外设提供动力，最终变成 72MHz。
- **低速组（LSI/LSE）**：只服务"时间"相关的东西——看门狗计时、RTC 走秒，因为它们要在低功耗下继续工作。

::: note 为什么内部有 HSI 还要用外部 HSE
精度。

- **HSI（RC 振荡器）**：靠电阻电容充放电产生频率，成本低、启动快（微秒级），但精度只有 **±1%**，而且随温度和电压漂移。
- **HSE（石英晶振）**：靠石英的机械谐振，精度可达 **±20ppm**（即 0.002%），温漂极小。代价是要外部元件，启动慢（毫秒级）。

±1% 是什么概念？串口每收一个字节都靠起始位下降沿重新对齐，误差**不会跨字节累积**；10 位帧在 16 倍过采样下大约能容忍 ±4% 的时钟偏差，所以常温下 ±1% 往往还能通信。但 HSI 在全温范围的漂移可达约 −2%～+2.5%，已经接近甚至超过帧容限，长期精度也差。做可靠通信、宽温产品必须用 HSE。

另一个实际影响：HSI 在 −40～85℃ 范围内漂移可能超过 2%，用它做 RTC 一天能差几分钟。
:::

::: warn 蓝板上的两个晶振别搞混
- 8MHz 那个（靠近芯片、体积稍大）是 **HSE**，给系统时钟用。
- 32.768kHz 那个（圆柱形或小方块）是 **LSE**，给 RTC 用。

只做普通功能时 LSE 可以不焊、不配。这也是为什么有些精简板子只焊一个晶振。
:::

---

## 2. 时钟树：从 8MHz 到 72MHz 的三步

这是本课最核心的图。把它看懂，RCC 章节就没难点了。

<svg class="diagram" viewBox="0 0 900 420" xmlns="http://www.w3.org/2000/svg">
  <rect class="box" x="14" y="14" width="290" height="392" rx="12"/>
  <text class="sub" x="32" y="38" font-size="11">① 时钟产生：选源 + 倍频</text>

  <rect class="box" x="34" y="54" width="120" height="44" rx="6"/>
  <text class="label" x="48" y="74" font-size="11.5">HSI 8MHz</text>
  <text class="sub" x="48" y="90" font-size="9.5">内部 RC，±1%</text>

  <rect class="box acc" x="34" y="112" width="120" height="44" rx="6"/>
  <text class="label" x="48" y="132" font-size="11.5">HSE 8MHz</text>
  <text class="sub" x="48" y="148" font-size="9.5">外部晶振，±20ppm</text>

  <line class="arrow" x1="154" y1="134" x2="188" y2="134"/>
  <polygon class="arrowhead" points="188,130 198,134 188,138"/>

  <rect class="box" x="200" y="86" width="84" height="96" rx="6"/>
  <text class="label" x="212" y="112" font-size="11.5">PLL</text>
  <text class="sub" x="212" y="132" font-size="9.5">锁相环</text>
  <text class="sub" x="212" y="150" font-size="9.5">×9</text>
  <text class="sub" x="212" y="168" font-size="9.5">→ 72MHz</text>

  <line class="arrow" x1="284" y1="134" x2="318" y2="134"/>
  <polygon class="arrowhead" points="318,130 328,134 318,138"/>

  <rect class="box acc" x="30" y="212" width="254" height="46" rx="6"/>
  <text class="label" x="46" y="232" font-size="12">SYSCLK 系统时钟</text>
  <text class="sub" x="46" y="248" font-size="10">= 72MHz（从 PLL 或 HSI 选一个）</text>

  <text class="sub" x="30" y="292" font-size="10.5">HSI 也可以直接当 SYSCLK，</text>
  <text class="sub" x="30" y="310" font-size="10.5">但只有 8MHz，性能差 9 倍</text>
  <text class="sub" x="30" y="340" font-size="10.5">CSS：HSE 失效时自动切回 HSI</text>
  <text class="sub" x="30" y="358" font-size="10.5">（防止系统直接停摆）</text>

  <line class="arrow" x1="304" y1="235" x2="352" y2="235"/>
  <polygon class="arrowhead" points="352,231 362,235 352,239"/>

  <rect class="box acc" x="368" y="30" width="150" height="52" rx="6"/>
  <text class="label" x="382" y="52" font-size="12">AHB 预分频</text>
  <text class="sub" x="382" y="70" font-size="10">/1 → HCLK 72MHz</text>

  <line class="arrow" x1="443" y1="82" x2="443" y2="112"/>
  <polygon class="arrowhead" points="439,112 443,122 447,112"/>

  <rect class="box" x="368" y="124" width="150" height="58" rx="6"/>
  <text class="label" x="382" y="146" font-size="12">APB1 预分频</text>
  <text class="sub" x="382" y="164" font-size="10">/2 → PCLK1 36MHz</text>

  <line class="arrow" x1="518" y1="56" x2="566" y2="56"/>
  <polygon class="arrowhead" points="566,52 576,56 566,60"/>

  <rect class="box" x="580" y="30" width="150" height="52" rx="6"/>
  <text class="label" x="594" y="52" font-size="12">APB2 预分频</text>
  <text class="sub" x="594" y="70" font-size="10">/1 → PCLK2 72MHz</text>

  <rect class="box" x="580" y="112" width="306" height="96" rx="8"/>
  <text class="label" x="596" y="134" font-size="11.5">APB1 上的外设（低速）</text>
  <text class="sub" x="596" y="154" font-size="10">TIM2/3/4 · USART2/3 · I2C1/2 · SPI2</text>
  <text class="sub" x="596" y="174" font-size="10">PCLK1 = 36MHz（上限 36MHz）</text>
  <text class="sub" x="596" y="194" font-size="10">⚠ 定时器另有一条 ×2 通路</text>

  <rect class="box" x="580" y="228" width="306" height="96" rx="8"/>
  <text class="label" x="596" y="250" font-size="11.5">APB2 上的外设（高速）</text>
  <text class="sub" x="596" y="270" font-size="10">GPIOA～E · USART1 · SPI1 · ADC1/2</text>
  <text class="sub" x="596" y="290" font-size="10">PCLK2 = 72MHz（上限 72MHz）</text>
  <text class="sub" x="596" y="310" font-size="10">TIM1 挂这里</text>

  <rect class="box acc" x="368" y="228" width="150" height="58" rx="6"/>
  <text class="label" x="382" y="250" font-size="11.5">定时器时钟</text>
  <text class="sub" x="382" y="268" font-size="10">APB1 ×2 → 72MHz</text>

  <text class="sub" x="368" y="310" font-size="10">若 APB1 分频 = /1，则不变；</text>
  <text class="sub" x="368" y="326" font-size="10">否则 ×2 补偿</text>

  <text class="sub" x="20" y="392" font-size="10">② SYSCLK 进入 AHB ③ 分给 APB1/APB2，每个外设再单独开时钟门</text>
</svg>

三步走：

**第一步：选源。** HSI 或 HSE 进 PLL。我们选 HSE（8MHz）。

**第二步：倍频。** PLL 把 8MHz 乘 9，得到 72MHz。这是 STM32F103 的最高主频。

**第三步：分频。** SYSCLK 先过 AHB 预分频得到 HCLK（72MHz），再分两路：

- APB2 预分频 /1 → 72MHz，供高速外设（GPIO、USART1、SPI1、ADC、TIM1）
- APB1 预分频 /2 → 36MHz，供低速外设（TIM2/3/4、USART2/3、I2C、SPI2）

::: key
**为什么有"高速"和"低速"两条总线？**
APB1 上的外设（I²C、USART2/3、SPI2）本身跑不了那么快，总线做窄做慢可以省功耗、省面积。而 APB2 要伺候 GPIO 和 ADC，必须全速。

这是芯片设计的取舍，不是"配错了"。你要做的只是**记住哪个外设在哪个总线上**——因为开时钟时要往对应的寄存器写位（`RCC->APB1ENR` 还是 `RCC->APB2ENR`）。
:::

### 底层原理：RCC_CR、RCC_CFGR 与那次"等 SWS"

上面那张图是"人话版"，这一节是"寄存器版"。所有时钟配置最终只落到 **两个寄存器 + 一个 Flash 寄存器** 上。

**① `RCC_CR`：谁在起振（开关位 + 就绪位）**

| 位 | 名字 | 谁置 1 | 含义 |
| --- | --- | --- | --- |
| 0 | HSION | 软件 | 开内部 8MHz RC |
| 1 | HSIRDY | **硬件** | 内部 RC 稳定了，你现在可以把它当时钟源 |
| 16 | HSEON | 软件 | 开外部晶振 |
| 17 | HSERDY | **硬件** | 晶振起振完成（这是 HAL 等的那个标志） |
| 18 | HSEBYP | 软件 | 旁路模式：不接晶振，直接灌外部时钟信号 |
| 19 | CSSON | 软件 | 时钟安全系统：HSE 挂了自动切回 HSI 并触发中断 |
| 24 | PLLON | 软件 | 开 PLL |
| 25 | PLLRDY | **硬件** | PLL 锁定完成 |

规律很整齐：**每个 `xxON` 后面紧跟的那一位就是 `xxRDY`**。你写 `xxON` 请求开机，硬件把 `xxRDY` 置 1 表示"我准备好了"。所有"等"都在等 `RDY`。

**② `RCC_CFGR`：倍频多少、怎么分频、用谁**

| 位段 | 名字 | 本课的值 | 含义 |
| --- | --- | --- | --- |
| `1:0` | SW[1:0] | `10` | 请求把 SYSCLK 切到 PLL |
| `3:2` | SWS[1:0] | 读回 `10` | 实际现在用的是 PLL（`00`=HSI，`01`=HSE，`10`=PLL） |
| `7:4` | HPRE[3:0] | `0000` = /1 | AHB 分频，得 HCLK |
| `10:8` | PPRE1[2:0] | `100` = /2 | APB1 分频，得 PCLK1 |
| `13:11` | PPRE2[2:0] | `000` = /1 | APB2 分频，得 PCLK2 |
| `16` | PLLSRC | `1` | PLL 输入取 HSE（0 则取 HSI/2） |
| `17` | PLLXTPRE | `0` | HSE 进 PLL 前不再二分频 |
| `21:18` | PLLMUL[3:0] | `0111` = ×9 | 倍频系数（`0111` 就是 ×9，不是"第 7 档"） |

**③ 一次配置的计算式**

$$\text{HSE } 8\text{MHz} \xrightarrow{\ \div 1\ } 8\text{MHz} \xrightarrow{\ \times 9\ } 72\text{MHz} = \text{SYSCLK}$$
$$\text{SYSCLK} \xrightarrow{\ \text{AHB} \div 1\ } \text{HCLK}=72\text{MHz} \xrightarrow{\ \text{APB2} \div 1\ } \text{PCLK2}=72\text{MHz},\quad \xrightarrow{\ \text{APB1} \div 2\ } \text{PCLK1}=36\text{MHz}$$

外设的时钟门是另外三个寄存器，和频率无关，只管"通不通电"：`RCC->AHBENR`（偏移 `0x14`）、`RCC->APB2ENR`（`0x18`）、`RCC->APB1ENR`（`0x1C`）。

**④ `HAL_RCC_OscConfig()` 内部干了什么**

按顺序做四件事，每件都带超时（超时靠 `HAL_GetTick()`）：

1. 若 PLL 正在被当作时钟源，先把 SYSCLK 切回 HSI（否则没法改 PLL 参数）；
2. 写 `RCC->CR` 的 HSEON=1，然后循环等 `HSERDY`（约 100ms 超时）；
3. 写 `RCC->CFGR` 的 PLLSRC / PLLXTPRE / PLLMUL；
4. 写 `RCC->CR` 的 PLLON=1，然后等 `PLLRDY`。

任一步超时就返回 `HAL_TIMEOUT`（非 `HAL_OK`，`HAL_ERROR` 留给配置冲突类错误）——**这是"晶振坏了"唯一能变成一句人话的地方**。

**⑤ `HAL_RCC_ClockConfig()` 内部干了什么**

顺序比 OscConfig 更讲究，因为它要动"正在给 CPU 供血的管子"：

1. 如果要提频，先把 `FLASH->ACR` 的 LATENCY 写成新值（72MHz 要 2 个等待周期）；预取位已在 `HAL_Init()` 里打开，这里不动它；
2. 按需写 `RCC->CFGR` 的 HPRE / PPRE1 / PPRE2 分频；
3. 写 `RCC->CFGR` 的 SW=`10`，请求切到 PLL；
4. **循环等 `SWS` 也变成 `10`**；
5. 如果是降频，这时再把 LATENCY 改小；
6. 按 `RCC->CFGR` 里的实际分频重新算出 `SystemCoreClock`；
7. 调一次 `HAL_InitTick()` 按新主频重算 SysTick。

**⑥ 为什么第 6 步必须等 `SWS`**

`SW` 只是"我想要"，切换要等 PLL 输出稳定、总线时钟无缝交接，需要几个周期到几十微秒。`SWS` 才是"现在实际用什么"。

如果不等就往下走，会出现两种典型故障：

- 立刻去改 PLL 参数或关 HSE → 切换中途时钟源被抽掉，CPU 取不到指令，直接 HardFault；
- 立刻用 72MHz 去算延时 → 但实际还在 8MHz，算出来的时间全错。

所以"写 SW 之后死等 SWS"是时钟切换的固定动作，不是 HAL 啰嗦。

---

## 3. 三个最容易记错的数字

| 名字 | 值 | 由谁分频 | 谁在用 |
| --- | --- | --- | --- |
| **SYSCLK / HCLK** | 72 MHz | AHB /1 | 内核、SRAM、DMA、SysTick |
| **PCLK1** | 36 MHz | APB1 /2 | TIM2/3/4、USART2/3、I2C、SPI2 |
| **PCLK2** | 72 MHz | APB2 /1 | GPIO、USART1、SPI1、ADC、TIM1 |

HCLK 和 SYSCLK 在这里数值相同，因为 AHB 不分频。如果哪天你把 AHB 改成 /2，HCLK 就变成 36MHz，内核和内存都跟着降速。

---

## 4. 那个反直觉的点：定时器为什么还是 72MHz

这是面试高频题，也是本课最值得花时间的地方。

按上表，TIM2 挂在 APB1 上，PCLK1 = 36MHz，那 TIM2 的计数时钟是不是 36MHz？

**不是，是 72MHz。**

原因：F103 在 APB1 到定时器之间有一条补偿通路，规则写死在参考手册里：

> 如果 APB1 预分频系数为 1，定时器时钟 = PCLK1；
> 如果 APB1 预分频系数 ≠ 1，定时器时钟 = **PCLK1 × 2**。

我们配的是 /2，所以 36 × 2 = **72MHz**。APB2 上的 TIM1 同理（但 APB2 是 /1，所以不变，仍是 72）。

::: note 为什么要设计这个补偿
因为定时器需要**高分辨率**。PWM 频率、输入捕获精度都直接取决于定时器时钟。如果 TIM2 只有 36MHz，测一个 1μs 的脉宽就只有 36 个计数，误差太大。

芯片设计者用这条 ×2 通路，让**所有定时器（不分挂在哪条总线）都拿到 72MHz**，程序员就不用记"这个定时器是 36 还是 72"。

这对你意味着：**算定时周期时，一律按 72MHz 算**。除非你把 AHB 改成 /2、APB1 保持 /1（HCLK=36MHz），定时器才会是 36MHz；单独把 APB1 改成 /1 只会让 PCLK1 超规格到 72MHz，定时器仍是 72MHz。
:::

::: warn 前提是"别乱改 CubeMX 的默认分频"
这条规则的前提是 APB1 用 /2。如果你为了省电把 APB1 改成 /4（18MHz），定时器就是 36MHz，所有按 72MHz 算的定时都会慢一倍。

改时钟树之后，**所有基于时间的计算都要重算**。这也是为什么课程里把时钟放在定时器之前讲。
:::

---

## 5. 代码：`SystemClock_Config()` 逐段读

CubeMX 生成的内容在 `Core/Src/main.c`，由 `main()` 的第二行调用。整份文件如下（注释补成了中文；`SystemClock_Config()` 就是这一课的全部干货）：

**文件：`Core/Src/main.c`**（完整文件）

```c
/* Core/Src/main.c —— 工程入口 */
#include "main.h"
#include "gpio.h"

/* USER CODE BEGIN Includes */
/* USER CODE END Includes */

/* USER CODE BEGIN PV */
/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);   /* 实现在下方，main() 第 2 句调用 */

int main(void)
{
  /* USER CODE BEGIN 1 */
  /* USER CODE END 1 */

  HAL_Init();            /* 先按复位默认的 HSI 8MHz 把 SysTick 配成 1ms */
  SystemClock_Config();  /* 再把主频切到 72MHz，HAL 会同步重算 SysTick */
  MX_GPIO_Init();        /* PC13 推挽输出（本课不影响时钟，可留可删） */

  /* USER CODE BEGIN 2 */
  /* USER CODE END 2 */

  while (1)
  {
    /* USER CODE BEGIN 3 */
    /* USER CODE END 3 */
  }
}

void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};   /* 局部变量必须清零 */
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /* ① 打开 HSE，配置 PLL */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;  /* 只配外部晶振 */
  RCC_OscInitStruct.HSEState       = RCC_HSE_ON;               /* 启动 8MHz 晶振 */
  RCC_OscInitStruct.HSEPredivValue = RCC_HSE_PREDIV_DIV1;      /* HSE 不再二分频 */
  RCC_OscInitStruct.PLL.PLLState   = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource  = RCC_PLLSOURCE_HSE;        /* PLL 输入 = HSE */
  RCC_OscInitStruct.PLL.PLLMUL     = RCC_PLL_MUL9;             /* 8MHz × 9 = 72MHz */
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();                  /* HSE 没起来 → 死循环，见第 6 节 */
  }

  /* ② 切系统时钟到 PLL，并设三条总线的分频 */
  RCC_ClkInitStruct.ClockType      = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK
                                   | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource   = RCC_SYSCLKSOURCE_PLLCLK;  /* 内核用 PLL */
  RCC_ClkInitStruct.AHBCLKDivider  = RCC_SYSCLK_DIV1;          /* HCLK  = 72MHz */
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;            /* PCLK1 = 36MHz */
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;            /* PCLK2 = 72MHz */
  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2) != HAL_OK)
  {
    Error_Handler();                  /* 常见原因：HSE/PLL 起振超时、切不到 PLL；HAL 不校验分频是否超频 */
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

调用顺序不能反：`main()` 里必须先 `HAL_Init()` 再 `SystemClock_Config()`。`HAL_Init()` 负责 Flash 预取、NVIC 优先级分组和 SysTick 时基；`SystemClock_Config()` 里 HSE/PLL 的启动和切换带超时等待，依赖 `HAL_GetTick()` 的毫秒计数。先换时钟再 `HAL_Init()`，超时计数可能还没跑起来，配置会卡在等待循环里或超时失败。

逐项解释"为什么这么配、为什么不选别的"：

| 配置项 | 选的值 | 为什么不选别的 |
| --- | --- | --- |
| `OscillatorType = HSE` | 只用外部晶振 | 也可选 HSI，但精度差；选两者则要多配一路，没必要 |
| `HSEPredivValue = DIV1` | HSE 不分频 | 8MHz 已经在 PLL 输入范围（4～16MHz）内，分频会白白降低频率 |
| `PLLMUL = MUL9` | 8×9=72 | 这是唯一能到 72 的组合（×16 会到 128，超频烧片） |
| `SYSCLKSource = PLLCLK` | 用 PLL 输出 | 也可选 HSE 直连（只有 8MHz）或 HSI（8MHz） |
| `AHBCLKDivider = DIV1` | 72MHz | AHB 降频会让内核和内存一起变慢，除非要省电 |
| `APB1CLKDivider = DIV2` | 36MHz | 芯片规格要求：APB1 上限 36MHz。配 /1 时 HAL 不校验频率、照写（只校验枚举值），PCLK1 会跑到 72MHz，外设可能异常；CubeMX 在生成阶段会拦住 |
| `APB2CLKDivider = DIV1` | 72MHz | APB2 上限就是 72，没必要降 |
| `FLASH_LATENCY_2` | 2 个等待周期 | 72MHz 下 Flash 读不过来，必须加等待；填 0 会取到错指令 |

::: note `FLASH_LATENCY` 为什么必须配对
Flash 的读取速度跟不上 72MHz 的 CPU。CPU 每个周期要取一条指令，Flash 可能要 30ns 才给出数据，一个周期只有 13.9ns。

解决办法是加"等待周期"：CPU 等 2 个周期再读。等待期间 Flash 用预取缓冲（prefetch）提前把下一条指令取好，实际性能损失不大。

CubeMX 会根据你设的主频自动算这个值，**手写代码时最容易漏**。填少了会跑飞（读到错指令），填多了只是慢一点，不报错。
:::

::: note 为什么用 HAL，不直接背寄存器
等效的手写流程是往 `RCC->CR`、`RCC->CFGR` 按位写，再用 `while (!(RCC->CR & RCC_CR_HSERDY))` 死等起振（课 2 有完整对比）。HAL 多做的只有三件事：超时判断、返回错误码、把每个参数命名成能读懂的样子。代价是几百个时钟周期——主频一次上电只配一次，这点开销可以忽略。

哪些没写：`HAL_Init()`（Flash 预取 + SysTick 初始化）、`SystemInit()`（复位后由启动文件调用，先把时钟拉回 HSI）、栈/堆大小（`startup_stm32f103xb.s` 里的 1KB/512B）都不在这个函数里。`FLASH_LATENCY_2` 也不用你算，CubeMX 按 HCLK 自动生成——但如果你手工改了时钟树却忘了重新生成代码，它就会留着旧值，这是"改了主频后一切时间都错"的一个隐藏来源。
:::

---

## 代码逐行讲：每个函数改了哪个寄存器

| 调用 | 一句话动作 | 碰到的寄存器 |
| --- | --- | --- |
| `HAL_Init()` | 按复位后的 8MHz 配出 1ms SysTick | `SysTick->LOAD/CTRL`、`SCB->AIRCR` |
| `RCC_OscInitTypeDef ... = {0}` | 把栈上结构体清零，**不碰硬件** | 无 |
| `HAL_RCC_OscConfig(&RCC_OscInitStruct)` | 开 HSE → 等 HSERDY → 配 PLL → 开 PLL → 等 PLLRDY | `RCC->CR`、`RCC->CFGR` |
| `HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2)` | 提频时先写 Flash 等待 → 写三条分频 → 切 SW → 等 SWS → 重算 `SystemCoreClock` → 重配 SysTick | `RCC->CFGR`、`FLASH->ACR`、`SysTick` |
| `Error_Handler()` | 关中断后死循环 | `PRIMASK` |

### 第 1 句：`= {0}` 清零

```c
RCC_OscInitTypeDef RCC_OscInitStruct = {0};
RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};
```

- **做什么**：两个结构体是栈上的局部变量，`{0}` 把每个字段显式写 0。
- **对应寄存器**：不碰硬件，纯内存操作。
- **为什么这么写**：HAL 会把结构体里的**每个**字段读一遍再决定写什么。不清零就是"上一段代码留在栈上的垃圾值"，可能变成 `APB1 = /16` 这种荒唐配置。
- **写错会怎样**：去掉 `{0}`，现象是"同一份代码有时正常、有时跑飞"，重启几次表现还不一样——最难查的一类。

### 第 2 句：`OscillatorType` 与 `HSEState`

```c
RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
RCC_OscInitStruct.HSEState       = RCC_HSE_ON;
```

- **做什么**：告诉 HAL"这次只配 HSE，并且要打开它"。
- **对应寄存器**：`RCC->CR` 的 HSEON(bit16)，然后等 HSERDY(bit17)。
- **为什么这么写**：只列 HSE，HSI/LSI/LSE 一概不动，避免顺手动到 RTC 的时钟。
- **写错会怎样**：改成 `RCC_OSCILLATORTYPE_HSI`，晶振根本不启动，PLL 没有输入，系统停在 8MHz（有 `Error_Handler` 时则直接卡住）。

### 第 3 句：`HSEPredivValue = DIV1`

- **做什么**：HSE 进 PLL 之前不做二分频。
- **对应寄存器**：`RCC->CFGR` 的 PLLXTPRE(bit17) = 0。
- **为什么这么写**：8MHz 本身就在 PLL 输入范围内，二分频纯属自损。
- **写错会怎样**：改成 `DIV2`，PLL 输入变 4MHz，×9 只有 36MHz，所有定时慢一倍，串口全乱码。

### 第 4 句：`PLL.PLLSource` 与 `PLL.PLLMUL = MUL9`

- **做什么**：选 HSE 作 PLL 输入、倍频 9 倍，得到 72MHz。
- **对应寄存器**：`RCC->CFGR` 的 PLLSRC(bit16) = 1、PLLMUL[3:0](bit21～18) = `0b0111`。
- **为什么这么写**：8×9=72 正好是 F103 的额定上限；`0b0111` 是 ×9 的编码，不是"第 7 档"。
- **写错会怎样**：多写一位变成 `0b1111`（×16），PLL 输出 128MHz 超规格，可能"看起来能跑"，温度一高就随机死机；写成 ×8 则是 64MHz，一切时间慢 12%。

### 第 5 句：`ClockType` 与 `SYSCLKSource`

```c
RCC_ClkInitStruct.ClockType    = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK
                               | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2;
RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
```

- **做什么**：`ClockType` 是"只改这四项"，`SYSCLKSource` 是"把内核时钟切到 PLL"。
- **对应寄存器**：`RCC->CFGR` 的 SW[1:0](bit1～0) = `10`，然后等 SWS[1:0](bit3～2) 也变成 `10`。
- **为什么这么写**：`ClockType` 漏写某一项，HAL 就不动那条总线的分频，它会保留 CubeMX 上次的旧值——改了时钟树却"少了一项"，现象是某条总线频率和你想的不一样。
- **写错会怎样**：`SYSCLKSource` 填 `RCC_SYSCLKSOURCE_HSE`，系统跑在 8MHz 直连（PLL 白配了），所有定时慢 9 倍。

### 第 6～8 句：`AHBCLKDivider` / `APB1CLKDivider` / `APB2CLKDivider`

| 字段 | 寄存器位 | 本课值 | 写错的后果 |
| --- | --- | --- | --- |
| `AHBCLKDivider = RCC_SYSCLK_DIV1` | `RCC->CFGR` HPRE[3:0] | `0000` → 72MHz | 改成 /2：内核、SRAM、DMA 全降到 36MHz |
| `APB1CLKDivider = RCC_HCLK_DIV2` | `RCC->CFGR` PPRE1[2:0] | `100` → 36MHz | 改成 /1：HAL 不校验上限、照写，PCLK1 变 72MHz 超规格，外设可能异常 |
| `APB2CLKDivider = RCC_HCLK_DIV1` | `RCC->CFGR` PPRE2[2:0] | `000` → 72MHz | 改成 /2：GPIO 等 APB2 外设变 36MHz；HAL 的串口初始化按实际 PCLK2 重算 BRR，波特率不会错，手写 BRR/按 72MHz 硬编码的代码会错 |

- **为什么 APB1 必须 /2**：芯片规格上限 36MHz，这是硬约束，不是惯例。
- **注意定时器**：APB1 分频 ≠ 1 时，定时器时钟会被硬件自动 ×2 补回 72MHz（第 4 节讲的补偿通路），它不是寄存器位，不用你写。

### 第 9 句：`FLASH_LATENCY_2`

```c
HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2);
```

- **做什么**：告诉 Flash 接口"CPU 跑 72MHz 了，读你的时候要等 2 个周期"。
- **对应寄存器**：`FLASH->ACR` 的 LATENCY[2:0](bit2～0) = `0b010`；预取缓冲位 PRFTBE 已由 `HAL_Init()` 打开，这里不动它。
- **为什么这么写**：72MHz 下一个周期 13.9ns，而 Flash 读出数据要几十 ns。搭配预取缓冲，等 2 周期几乎不影响性能。
- **写错会怎样**：填 `FLASH_LATENCY_0`，CPU 在等待周期没到时就读 Flash，取到错误指令——上电就 HardFault 或跑飞；填 `3` 只是稍慢，不报错。这个值是**按主频算出来的**，手改时钟树后必须回头看它。

### 第 10 句：`Error_Handler()`

- **做什么**：两步初始化任一返回非 `HAL_OK` 就停在这里。
- **对应寄存器**：`__disable_irq()` 置 `PRIMASK`，屏蔽全部可屏蔽中断。
- **为什么这么写**：初始化失败后继续跑，会拿着一个错的时钟去配外设，故障出现在很远的地方，极难定位。
- **写错会怎样**：删掉 `Error_Handler()` 的调用（不检查返回值），HSE 坏了会停在 HSI 8MHz（`ClockConfig` 等不到 SWS 也会超时返回），现象是 CPU 和定时器全慢 9 倍。

---

## 6. HSE 挂了会发生什么

`HAL_RCC_OscConfig()` 内部会等待 HSE 起振标志（HSERDY），超时约 100ms 后返回 `HAL_TIMEOUT`（非 `HAL_OK`）。

此时如果代码里有 `Error_Handler()`，程序会停在死循环里。CubeMX 默认生成的就是上面那份 `main.c` 末尾这一段（原型声明在 `main.h`）：

**文件：`Core/Src/main.c`**（文件末尾，和上一块中的同名函数完全一样）

```c
/* Core/Src/main.c —— 文件末尾 */
void Error_Handler(void)
{
  __disable_irq();   // 关中断：SysTick 停，HAL_Delay 也不再前进
  while (1) { }      // 停住现场，等调试器来抓
}
```

为什么先关中断：不关的话，SysTick 每 1ms 还进一次中断，串口中断也可能继续往外发数据，现场会被搅乱；关掉后 CPU 卡在空循环里，所有变量冻住，连上调试器就能看清"死在哪、之前是什么状态"。为什么是空循环而不是 `return`：`Error_Handler` 一返回，初始化失败就被悄悄忽略，程序拿着一个没起来的时钟继续跑，故障会跑到更远的地方才暴露，更难查。

也有人把它改成 `NVIC_SystemReset()` 反复重启：现象是 LED 隔一会儿闪一下又灭，反而能看出"正在复位循环"。两种写法没有对错，取决于你是想保住现场调试，还是想让设备自愈。

现象：**LED 不闪，程序像死了一样**。很多人以为是烧写失败，其实是晶振没起振。

常见原因：

| 原因 | 现象 | 处理 |
| --- | --- | --- |
| 板子没焊晶振 / 晶振虚焊 | 死机在 Error_Handler | 补焊；或临时改用 HSI |
| 负载电容不对（应为 20pF 左右） | 起振慢或不起振 | 按晶振手册换电容 |
| 晶振两脚短路（焊接连锡） | 不起振 | 用放大镜看、重新焊 |

::: warn 更阴险的一种：没有 Error_Handler 的工程
有些旧工程（或者你自己写的）没检查返回值。HSE 起振失败时 `HAL_RCC_OscConfig()` 返回 `HAL_TIMEOUT`，但程序继续往下调 `HAL_RCC_ClockConfig()`：它会等 `SWS` 切到 PLL，等不到再超时返回——**SYSCLK 最终仍停在 HSI 8MHz**（`SystemCoreClock` 也不会被更新，仍是 8000000）。

现象：CPU、定时器、延时全部慢 9 倍（定时 1 秒实际 9 秒）。串口波特率由 `MX_USART1_UART_Init()` 按实际 PCLK2 现算，可能反而正常，但 CPU 处理慢了容易丢数据。不同 HAL 版本下分频寄存器的最终状态可能有差异，不要依赖这种"悄悄回落"。

**排查方法**：调试器里看 `SystemCoreClock` 变量。正常是 `72000000`，如果是 `8000000`，就是 HSE 没起来。

这个坑参考视频里作者亲身遇到过：他画的板子晶振两脚焊短路，定时器定 1 秒实际 9 秒。
:::

---

## 7. 想改主频怎么办

CubeMX 的 Clock Configuration 页可以直接改数字，改完自动算分频。

几个合法的组合（F103 上限 72MHz）：

| 目标 | HSE | PLL | AHB | APB1 | APB2 | 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| 72MHz | 8M | ×9 | /1 | /2 | /1 | 标准配置 |
| 64MHz | 8M | ×8 | /1 | /2 | /1 | 想省点功耗，仍 >36 |
| 48MHz | 8M | ×6 | /1 | /2 | /1 | USB 需要 48MHz，这个组合很常见 |
| 36MHz | 8M | ×9 | /2 | /1 | /1 | APB1 就不用分频了 |

::: note 为什么 USB 和 48MHz 绑在一起
USB 全速协议要求 48MHz ±0.25% 的时钟，F103 内部用 PLL 分频得到。如果 PLL 输出不是 48 的整数倍（比如 72），就得靠 USB 专用的 1.5 分频（72/1.5=48），可以工作但配置更绕。

做 USB 设备时直接选 48MHz 主频最省事。这也是"主频不是越高越好"的一个实际例子。
:::

::: exercise 练习 1：算三组时钟
配置为 HSE 8MHz、PLL ×6、AHB /1、APB1 /2、APB2 /1。求 SYSCLK、HCLK、PCLK1、PCLK2、TIM2 的计数时钟、TIM1 的计数时钟。
::: answer
- SYSCLK = 8 × 6 = **48 MHz**
- HCLK = 48 / 1 = **48 MHz**
- PCLK1 = 48 / 2 = **24 MHz**
- PCLK2 = 48 / 1 = **48 MHz**
- TIM2（APB1 上）：APB1 分频 ≠ 1，所以 24 × 2 = **48 MHz**
- TIM1（APB2 上）：APB2 分频 = 1，所以 = **48 MHz**

结论：**只要 AHB 不分频，且 APB1 为 /2、APB2 为 /1，所有定时器时钟都等于 SYSCLK**。APB 分频改成 /4 及以上时，定时器时钟只有 SYSCLK/2 或更低（APB1 /4 → PCLK1=18MHz → TIM2=36MHz）。这条规律比背表好用，但前提是分频没被改过。
:::
:::

::: exercise 练习 2：为什么不能 ×16
有人想把 HSE 8MHz 用 PLL ×16 超频到 128MHz，会怎样？
::: answer
**芯片根本不会按 128MHz 跑，而且可能损坏。**

1. **F103 的 PLL 倍频范围是 ×2～×16，包含 ×16**；×16 是给 4MHz HSE 用的（4×16=64MHz）。用它配 8MHz 输入，输出 128MHz，超出了 72MHz 的上限。
2. **超频后果**：内核时序不满足，取指出错、程序跑飞；Flash 等待周期不够；ADC、USB 等外设时钟超范围直接不工作。
3. **不是"更快"而是"随机崩溃"**。温度低的时候可能能跑，温度一高就死机，是最难查的一类问题。

F103 的 72MHz 是数据手册标称的**最大值**，超过就是超规格使用，没有任何保证。
:::
:::

---

## 附：PPT 原图对照

![PPT · RCC 时钟树](/assets/stm32/062.png)

*PPT 第 62 页：完整的 RCC 时钟树。正文第 2 节的图是它的简化版；这一页能看到所有分频器和每个外设的时钟来源，建议放大对照一遍。*

## 8. 本课小结

- 四个振荡源：HSI(8M, 内部RC, ±1%)、HSE(8M, 外部晶振, ±20ppm)、LSI(40k, 看门狗)、LSE(32.768k, RTC)。
- 路径：HSE 8M → PLL ×9 → SYSCLK 72M → AHB /1 → APB1 /2 = 36M、APB2 /1 = 72M。
- **APB1 上限 36MHz**，所以必须 /2；APB2 上限 72MHz。
- **定时器时钟有 ×2 补偿**：APB1 分频 ≠1 时，定时器仍得 72MHz。所以算定时一律按 72MHz。
- `FLASH_LATENCY_2` 不能漏，72MHz 下 Flash 需要等待周期。
- HSE 起振失败：有 `Error_Handler` 就死机；没有就停在 HSI 8MHz，**CPU 和定时器慢 9 倍**。
- 判断时钟是否正常：看 `SystemCoreClock` 是否为 `72000000`。

::: selfcheck 自检
- [ ] 我能说出四个振荡源和各自用途
- [ ] 我能画出 HSE→PLL→SYSCLK→APB 的路径
- [ ] 我能算出任意配置下的 PCLK1 和 PCLK2
- [ ] 我能解释定时器为什么是 72MHz 而不是 36MHz
- [ ] 我知道 `FLASH_LATENCY` 填错的后果
- [ ] 我知道 HSE 坏了怎么从现象上判断
:::

---

**下一课预告**：`s6 SysTick 与延时：做一个不阻塞的定时框架`。你会看到 `HAL_Delay` 底下那个 24 位递减计数器怎么工作，为什么它不能在中断里用，以及怎么用"时间戳差值"让三个不同周期的任务同时跑而互不阻塞。
