---
node: s3
title: GPIO 输出：推挽、开漏与 LED 驱动
type: practice
duration: 80
---

::: note 这一课的文件放哪（动手前先看一眼）
- `Core/Inc/main.h`（引脚标号宏，不手写）
- `Core/Inc/gpio.h`（CubeMX 生成，不手写）
- `Core/Src/gpio.c`（CubeMX 生成，8 个 LED 脚初始化）
- `Core/Src/main.c`（只做初始化与调度）
- `App/Inc/app_marquee.h`（跑马灯接口声明）
- `App/Src/app_marquee.c`（往返跑马灯逻辑）

**在 CubeIDE 里**：文件放进对应文件夹后按 `F5` 刷新即可参与编译；**新建的文件夹**还要在 `Properties → C/C++ Build → Settings → Tool Settings → MCU GCC Compiler → Include paths` 里加一次，否则报 `fatal error: xxx.h: No such file or directory`。

**在 Keil 里（阶段二才用；阶段一只看 s2b）**：本课是 HAL 工程，用 CubeMX 生成 `MDK-ARM` 工程直接打开，`Core/Src`、`Core/Inc` 这些路径**不变**；只有你在 `Hardware/`、`App/` 下新建的 `.c` 才需要右键 Group → `Add Existing Files`，并把这两个目录加进 `Include Paths`（细节见 s2b）。**文件放对文件夹，不等于会被编译。**

`main.c` 只放"调哪几个初始化 + 主循环"，细节下沉到 `Hardware\` 和 `App\`。
:::

## 这一课要解决的问题

::: goal
读完你能：画出推挽与开漏的内部电路并说出差别；算出一个 LED 该串多大电阻；用 8 个引脚做出往返跑马灯；说清 HAL 函数和直接写寄存器之间差了什么。
:::

::: note 这一课不需要配合视频
原理（寄存器、CubeMX 配置项、时序）、接线、每个 HAL 函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

课 2 你点亮了一个灯，用的就是推挽输出。但 `Output Push Pull` 这个选项到底是什么意思、什么时候必须换成 `Open Drain`，是面试里问得最勤的一类问题。这一课把它讲到底。

---

## 1. 一个引脚内部长什么样

这一节换个讲法：**先把 MOS 管这个词忘掉**，就当它是个开关。

你的引脚内部，其实只有两个开关，一头一个：

- **上开关**：闭合时，把引脚接到 **3.3V**（电源正极）
- **下开关**：闭合时，把引脚接到 **GND**（电源负极，0V）

这就是全部。所谓"推挽"和"开漏"，区别只在于：**这两个开关里，有几个是真正存在的。**

::: note 那两个"开关"其实是 MOS 管
你在 PPT 第 24 页会看到 **P-MOS** 和 **N-MOS** 两个词，它们就是上面说的两个开关，全称"场效应管"（MOSFET）。

它只有三个脚：

- **G（栅极）**：控制端，相当于开关的"手柄"，但它是用**电压**控制的，不用手
- **S（源极）**：电流入口
- **D（漏极）**：电流出口

G 和 S 之间的电压达到条件，D 和 S 之间就导通；撤掉就断开。和机械开关比，它没有触点、不会磨损、每秒能开关几百万次，而且可以做得极小——一块芯片里能塞几千万个，这也是单片机能把几十个外设做进去的原因。

两种极性正好相反：

| 类型 | 什么时候导通 | 在 GPIO 里的位置 |
| --- | --- | --- |
| **N-MOS** | 栅极给**高**电平 | 下管，负责把引脚拉到 GND |
| **P-MOS** | 栅极电压**低于**源极（源极接 3.3V） | 上管，负责把引脚接到 3.3V |

所以："推挽" = 上下两个管子都有；"开漏" = 上管（P-MOS）被去掉，只剩 N-MOS。这就是开漏只能拉低、不能拉高的根本原因。
:::

<svg class="diagram" viewBox="0 0 880 430" xmlns="http://www.w3.org/2000/svg">
  <rect class="box" x="14" y="14" width="420" height="400" rx="12"/>
  <text class="label" x="32" y="44" font-size="12.5">推挽：两个开关都有</text>

  <line x1="60" y1="80" x2="410" y2="80" stroke="#c0392b" stroke-width="2"/>
  <text class="sub" x="60" y="70" font-size="10.5">3.3V 电源轨</text>

  <line x1="205" y1="80" x2="205" y2="96" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box acc" x="150" y="96" width="110" height="44" rx="6"/>
  <text class="label" x="164" y="116" font-size="11.5">上开关</text>
  <text class="sub" x="164" y="132" font-size="9.5">输出 1 时闭合</text>

  <line x1="205" y1="140" x2="205" y2="190" stroke="#2c3e50" stroke-width="2"/>
  <circle cx="205" cy="160" r="5" fill="#2c3e50"/>

  <rect class="box acc" x="150" y="190" width="110" height="44" rx="6"/>
  <text class="label" x="164" y="210" font-size="11.5">下开关</text>
  <text class="sub" x="164" y="226" font-size="9.5">输出 0 时闭合</text>

  <line x1="205" y1="234" x2="205" y2="290" stroke="#2c3e50" stroke-width="2"/>
  <line x1="60" y1="290" x2="410" y2="290" stroke="#2c3e50" stroke-width="2"/>
  <text class="sub" x="60" y="308" font-size="10.5">GND</text>

  <line x1="210" y1="160" x2="340" y2="160" stroke="#2c3e50" stroke-width="2"/>
  <text class="sub" x="238" y="150" font-size="10">引脚 Px</text>
  <rect class="box" x="340" y="140" width="70" height="40" rx="6"/>
  <text class="label" x="352" y="165" font-size="11">负载</text>
  <line x1="410" y1="160" x2="410" y2="290" stroke="#2c3e50" stroke-width="2"/>

  <path d="M 205 90 L 205 110 M 205 250 L 205 275" stroke="#c0392b" stroke-width="2" fill="none"/>
  <text class="sub" x="46" y="360" font-size="10.5">输出 1：上开关合、下开关断</text>
  <text class="sub" x="46" y="380" font-size="10.5">→ 引脚被"推"到 3.3V，电流从电源流向负载</text>
  <text class="sub" x="46" y="400" font-size="10.5">输出 0：下开关合、上开关断 → 引脚被"拉"到 0V</text>

  <rect class="box acc" x="450" y="14" width="416" height="400" rx="12"/>
  <text class="label" x="468" y="44" font-size="12.5">开漏：只有下面一个开关</text>

  <line x1="480" y1="80" x2="846" y2="80" stroke="#c0392b" stroke-width="2"/>
  <text class="sub" x="480" y="70" font-size="10.5">3.3V 电源轨</text>

  <line x1="660" y1="80" x2="660" y2="96" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box" x="605" y="96" width="110" height="40" rx="6"/>
  <text class="label" x="619" y="116" font-size="11.5">上拉电阻</text>
  <text class="sub" x="619" y="131" font-size="9.5">外部接，约 10kΩ</text>

  <rect x="488" y="104" width="96" height="56" rx="6" fill="none" stroke="#95a5a6" stroke-width="1.5" stroke-dasharray="5 4"/>
  <text class="sub" x="500" y="128" font-size="10">上开关</text>
  <text class="sub" x="500" y="146" font-size="10">不存在</text>

  <line x1="660" y1="136" x2="660" y2="190" stroke="#2c3e50" stroke-width="2"/>
  <circle cx="660" cy="160" r="5" fill="#2c3e50"/>

  <rect class="box acc" x="605" y="190" width="110" height="44" rx="6"/>
  <text class="label" x="619" y="210" font-size="11.5">下开关</text>
  <text class="sub" x="619" y="226" font-size="9.5">输出 0 时闭合</text>

  <line x1="660" y1="234" x2="660" y2="290" stroke="#2c3e50" stroke-width="2"/>
  <line x1="480" y1="290" x2="816" y2="290" stroke="#2c3e50" stroke-width="2"/>
  <text class="sub" x="480" y="308" font-size="10.5">GND</text>

  <line x1="665" y1="160" x2="750" y2="160" stroke="#2c3e50" stroke-width="2"/>
  <text class="sub" x="690" y="150" font-size="10">引脚 Px</text>
  <rect class="box" x="750" y="140" width="66" height="40" rx="6"/>
  <text class="label" x="762" y="165" font-size="11">负载</text>
  <line x1="816" y1="160" x2="816" y2="290" stroke="#2c3e50" stroke-width="2"/>

  <text class="sub" x="482" y="340" font-size="10.5">输出 1：下开关断 → 引脚没人管（高阻）</text>
  <text class="sub" x="482" y="360" font-size="10.5">→ 靠上拉电阻把引脚"拎"到 3.3V</text>
  <text class="sub" x="482" y="380" font-size="10.5">输出 0：下开关合 → 把引脚拉到 0V</text>
  <text class="sub" x="482" y="400" font-size="10.5">注意：它没有"往上推"的能力，只能"往下拉"</text>
</svg>

![PPT · 开漏/推挽输出结构](/assets/stm32/024.png)

*PPT 第 24 页（原课件的图）。读法：图里的 **P-MOS** 就是上面说的"上开关"，**N-MOS** 是"下开关"。开漏模式等于把 P-MOS 那一路去掉，只剩 N-MOS。图看不懂不要紧，把下面两张表记住就够了。*

### 底层原理：4 位编码、三个数据寄存器、两只 MOS 管

上面讲了"开关"，这一节讲**你在代码里到底写了哪几位**。看完这节，HAL 里那些 `GPIO_MODE_OUTPUT_PP`、`GPIO_SPEED_FREQ_LOW` 就都有了具体数值。

**① 一个引脚占 4 位：CRL 管 0～7，CRH 管 8～15**

每个 GPIO 端口有两个配置寄存器，`CRL` 管低 8 个脚、`CRH` 管高 8 个脚，每个脚占 **4 位**：高 2 位叫 `CNF`（怎么用），低 2 位叫 `MODE`（多快 / 是输入还是输出）。

`MODE[1:0]`：

| MODE | 含义 |
| --- | --- |
| `00` | 输入（复位后的默认值） |
| `01` | 输出，最大 10MHz |
| `10` | 输出，最大 2MHz |
| `11` | 输出，最大 50MHz |

`CNF[1:0]` 在**输出**模式下：

| CNF | 含义 |
| --- | --- |
| `00` | 通用推挽 |
| `01` | 通用开漏 |
| `10` | 复用推挽（AF，引脚交给串口/SPI 等外设） |
| `11` | 复用开漏（AF） |

`CNF[1:0]` 在**输入**模式下：`00` 模拟输入、`01` 浮空输入、`10` 上拉/下拉输入（到底上拉还是下拉，看 ODR）、`11` 保留。

拼起来就是本课要用的几个值：

| 配置 | CNF | MODE | 4 位值 |
| --- | --- | --- | --- |
| 推挽输出 50MHz | `00` | `11` | `0b0011` = `0x3` |
| 开漏输出 50MHz | `01` | `11` | `0b0111` = `0x7` |
| 推挽输出 2MHz（`GPIO_SPEED_FREQ_LOW`） | `00` | `10` | `0b0010` = `0x2` |
| 浮空输入 | `01` | `00` | `0b0100` = `0x4` |
| 上拉/下拉输入 | `10` | `00` | `0b1000` = `0x8` |

位移算法只有一句：脚号 `n` 占 `(n % 8) * 4` 开始的 4 位；`n < 8` 去 `CRL`，`n ≥ 8` 去 `CRH`。所以配 PA0 的手写版是：

```c
GPIOA->CRL &= ~(0xFU << 0);   /* 先清掉那 4 位，别动 PA1~PA7 */
GPIOA->CRL |=  (0x3U << 0);   /* 写入 0x3：推挽输出 50MHz */
```

**② 三个数据寄存器：ODR、BSRR、BRR**

| 寄存器 | 读它得到 | 写它 | 特点 |
| --- | --- | --- | --- |
| `ODR` | 你**设定**的输出电平（不是引脚实测值） | 直接覆盖 16 个位 | 读—改—写，会覆盖别人刚改的位 |
| `BSRR` | 无意义（写专用） | 低 16 位写 1 = 置高，高 16 位写 1 = 拉低 | **单次写，硬件保证原子**；写 0 无效 |
| `BRR` | 无意义 | 写 1 = 拉低 | 等价于 BSRR 高 16 位，老代码常见 |

同一个动作的四种写法（以 PA0 为例）：

```c
GPIOA->ODR  |=  (1U << 0);    /* 置高：读—改—写，三步，有竞态 */
GPIOA->BSRR  =  (1U << 0);    /* 置高：一次写 */
GPIOA->BSRR  =  (1U << 16);   /* 拉低：一次写 */
GPIOA->BRR   =  (1U << 0);    /* 拉低：一次写 */
```

**③ HAL 的两个函数各自写了什么**

`HAL_GPIO_WritePin()`：只写 `BSRR` 或 `BRR`，**不读 ODR**（源码在第 5 节）。

`HAL_GPIO_TogglePin()`：F1 HAL 里是三行，核心就一句：

```c
void HAL_GPIO_TogglePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin)
{
  uint32_t odr = GPIOx->ODR;
  GPIOx->BSRR = ((odr & GPIO_Pin) << 16U) | (~odr & GPIO_Pin);
}
```

读一次 `ODR`，把"当前是 1 的位"搬到 BSRR 的高半区（复位），"当前是 0 的位"留在低半区（置位），**一次写**完成翻转。所以它也不是 `ODR ^=`。

**④ 推挽与开漏，在硅片里差一只管子**

| | 上管（P-MOS，接 3.3V） | 下管（N-MOS，接 GND） | 输出 1 | 输出 0 |
| --- | --- | --- | --- | --- |
| 推挽 | 有，受控 | 有，受控 | 上管导通，引脚被**顶**到 3.3V | 下管导通，引脚被**拽**到 0V |
| 开漏 | **被禁用**，永远截止 | 有，受控 | 两只管都截止，引脚**高阻** | 下管导通，引脚被拽到 0V |

- 两只管的栅极由 ODR 那一位（经反相器）驱动，**永远不会同时导通**——同时导通就是 3.3V 直接短到 GND。
- 输出的"力气"来自 MOS 管的导通电阻（几十 Ω），所以单脚电流上限 25mA（见第 2 节）。
- `MODE` 那两位选的是**输出级的最大翻转速度**（手册标称 2/10/50MHz，对应边沿斜率/驱动档位），不是"电流大小"；它确实限制引脚能可靠输出的最高频率。

::: warn 一处常被说错的结论：开漏不是"点不亮灯"
开漏只缺"主动输出高"的能力，**并不缺"拉低"的能力**。所以：

- **低电平点亮**的接法（3.3V → 电阻 → LED → 引脚，如蓝板 PC13）：开漏**照样能点亮**，因为它只需要把引脚拉到 0V（灌电流）。这正是课 2 里说"开漏也能用"的原因。
- **高电平点亮**的接法（引脚 → 电阻 → LED → GND）：开漏输出 1 时引脚悬空，灯不亮或极暗，必须外加上拉电阻。

判断口诀：**看这个电路需要引脚"出高"还是"拉低"。需要出高的，开漏就必须加上拉。**
:::

### 1.1 把每种情况列成表

::: note "输出 1" 到底指什么
它指的是**你写进输出寄存器的那一位是 1**，是一个"软件命令"，不是"引脚上量到的电压"。

对应的代码就是（这两句属于 `Core/Src/main.c` 主循环里的 `USER CODE BEGIN 3` 段；本例假设 PA0 已在 CubeMX 里点成 `GPIO_Output`、推挽，并生成了 `MX_GPIO_Init()`）：

**文件：`Core/Src/main.c`**（`main()` 的 `while (1)` 段；完整文件见 4.3 节）

```c
/* Core/Src/main.c —— main() 的 while (1) 内部 */
while (1)
{
  /* USER CODE BEGIN 3 */
  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0, GPIO_PIN_SET);    // 这就是"输出 1"
  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0, GPIO_PIN_RESET);  // 这就是"输出 0"
  /* USER CODE END 3 */
}
```

为什么用 `HAL_GPIO_WritePin` 而不是 `GPIOA->ODR |= (1 << 0)`：后者是"读—改—写"三步，主循环里看不出来，但一旦中断里也在改同一个端口的别的脚，返回时主程序可能把中断里的修改覆盖掉。`WritePin` 内部用的是 `BSRR`（单次写入），天然没有这个问题，5 节会展开。

这个 1 送进引脚内部之后，开关才按模式动作：

- **推挽**：上开关闭合 → 引脚真的变成 3.3V，"输出 1"和"高电平"是一回事
- **开漏**：没有上开关，下开关也断开 → "输出 1"只是"我不拉低"，引脚其实悬空，并不等于高电平

图上的"闭合"就是**接通**（像家里按下开关通电），"断开"就是**断开电路**。注意两个开关永远不会同时闭合——那样 3.3V 就直接短到 GND 了。
:::

**推挽（Push-Pull）**：两个开关都有。

| 你写进 ODR 的值 | 上开关 | 下开关 | 引脚电压 | 谁在给引脚供电 |
| --- | --- | --- | --- | --- |
| 1 | **闭合** | 断开 | 3.3V | 芯片自己（通过上开关） |
| 0 | 断开 | **闭合** | 0V | 芯片自己（通过下开关接到 GND） |

两种状态下，引脚都**被芯片牢牢地接到某个电平上**。这就是"推挽"这个名字的由来：往上能**推**到 3.3V，往下能**拉**到 0V，两个方向都有力气。

**开漏（Open-Drain）**：上开关根本不存在（内部结构里直接没有那个管子）。

| 你写进 ODR 的值 | 上开关 | 下开关 | 引脚电压 | 谁在给引脚供电 |
| --- | --- | --- | --- | --- |
| 1 | 不存在 | 断开 | **不确定（悬空）** | 没人。除非你外接上拉电阻 |
| 0 | 不存在 | **闭合** | 0V | 芯片自己（把引脚拽到 GND） |

所以开漏的**输出级**只有一种确定能力：**把引脚拉到 0V**；它自己不能把引脚推到 3.3V。

::: key 用一句话记住
**推挽 = 能推能拉；开漏 = 只会往下拉，高电平得靠上拉电阻。**
:::

### 1.2 "高阻态"到底是什么意思

这是最容易卡住的概念。

开漏输出 1 时，上开关**不存在**，下开关**断开**。输出级和引脚断开——它既不是 0V，也不是 3.3V，而是"**谁都不驱动它**"。专业说法叫**高阻态**（阻抗极高，接近断路）。

注意"高阻"说的是**输出级不驱动**，不是引脚和芯片彻底断开：输入通路（Schmitt 触发器）仍然接着，所以开漏脚还能把引脚电平读回来；引脚上还有 ESD 保护二极管。

打个比方：推挽像用手牢牢按住开关面板（按到上面或下面）；开漏输出 1 就像**松手**——面板停在哪儿，取决于弹簧往哪儿弹。

::: note F103 的开漏能用内部上拉吗？
**STM32F103 在输出模式下，内部上拉/下拉是关闭的**；只有"不输出、只读电平"的配置才能打开内部上拉。所以 F103 用开漏输出时，高电平必须由**外部上拉电阻**（或线另一端的上拉）提供。
:::

::: note 亲手验证一次，比看十遍图管用
把 PA0 配成 **开漏输出**，**不接任何外部电路**，然后：

1. 代码里写 `HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0, GPIO_PIN_SET);`（输出 1）
2. 用万用表电压档，红表笔接 PA0，黑表笔接 GND

你会量到一个**不确定的值**——可能是 0.3V，可能是 1.2V，手靠近时还会变。这就是悬空引脚的电压：它由周围的电荷和干扰决定，不由你决定。

现在把 PA0 旁边接一个 10kΩ 电阻到 3.3V，再量——稳定在 **3.3V** 了。

这就是"上拉电阻"存在的全部意义：**给悬空的引脚一个默认的高电平**。
:::

### 1.3 为什么两个推挽输出不能直接对接

假设你把 PA0 和 PA1 都用推挽，然后用一根线连起来：

- PA0 输出 **1** → 引脚被上开关接到 3.3V
- PA1 输出 **0** → 引脚被下开关接到 GND

这根线上就形成了 `3.3V → PA0上开关 → 导线 → PA1下开关 → GND` 的通路。中间**没有任何电阻**，只有两个开关的导通电阻（各几十欧）。电流可达几十到上百毫安，远超单个 IO 的 25mA 上限，两个 MOS 管一起发热烧毁。

::: warn 这不是"理论风险"
新手调试时很常见的操作："我把两个脚短接，让它们同步"——如果都是推挽且输出相反，第一次上电就烧。

**要短接两个引脚，至少一方必须是开漏**（或都加上拉/串联电阻）。这样最坏情况只是"谁拉低谁赢"，没有短路通路。
:::

### 1.4 开漏的第一个用途：两个 GPIO 控制同一个 LED

先做一个看得见的实验。你需要三样东西：

- 一个红色 LED：**长脚是正极（+），短脚是负极（−）**；
- 一个 470Ω 电阻：两端不分正负；
- 蓝板上的 3.3V、GND、PA0、PA1。

<svg class="diagram" viewBox="0 0 460 400" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="两个开漏 GPIO 控制同一个 LED 的接线图">
  <rect class="box" x="8" y="8" width="444" height="384" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">两个开漏输出控制同一个 LED</text>
  <text class="sub" x="20" y="52" font-size="11">PA0、PA1 都接节点 A</text>

  <line x1="30" y1="80" x2="430" y2="80" stroke="#c0392b" stroke-width="2.5"/>
  <text class="sub" x="30" y="70" font-size="11">3.3V（蓝板 3.3V 引脚）</text>

  <line x1="130" y1="80" x2="130" y2="100" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box" x="108" y="100" width="44" height="60" rx="5"/>
  <text class="label" x="160" y="128" font-size="13">470Ω</text>
  <text class="sub" x="160" y="145" font-size="10">两端不分正负</text>
  <line x1="130" y1="160" x2="130" y2="195" stroke="#2c3e50" stroke-width="2"/>

  <circle cx="130" cy="195" r="5.5" fill="#2c3e50"/>
  <text class="label" x="142" y="190" font-size="13">节点 A</text>

  <line x1="130" y1="195" x2="215" y2="195" stroke="#2c3e50" stroke-width="2"/>
  <polygon points="215,173 215,217 250,195" fill="none" stroke="#2c3e50" stroke-width="2"/>
  <line x1="250" y1="173" x2="250" y2="217" stroke="#2c3e50" stroke-width="2"/>
  <line x1="250" y1="195" x2="310" y2="195" stroke="#2c3e50" stroke-width="2"/>
  <text class="label" x="200" y="165" font-size="11">长脚 +</text>
  <text class="label" x="255" y="165" font-size="11">短脚 −</text>
  <text class="sub" x="220" y="235" font-size="10.5">红色 LED</text>

  <line x1="310" y1="195" x2="310" y2="320" stroke="#27ae60" stroke-width="2.5"/>
  <line x1="260" y1="320" x2="360" y2="320" stroke="#27ae60" stroke-width="2.5"/>
  <text class="sub" x="260" y="338" font-size="11">GND（蓝板 GND）</text>

  <line x1="130" y1="195" x2="130" y2="235" stroke="#2c3e50" stroke-width="2"/>
  <circle cx="130" cy="235" r="5" fill="#2c3e50"/>
  <line x1="75" y1="235" x2="195" y2="235" stroke="#2c3e50" stroke-width="2"/>
  <line x1="75" y1="235" x2="75" y2="255" stroke="#2c3e50" stroke-width="2"/>
  <line x1="195" y1="235" x2="195" y2="255" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box acc" x="30" y="255" width="90" height="42" rx="6"/>
  <text class="label" x="55" y="280" font-size="13">PA0</text>
  <text class="sub" x="45" y="294" font-size="9">开漏输出</text>
  <rect class="box acc" x="150" y="255" width="90" height="42" rx="6"/>
  <text class="label" x="175" y="280" font-size="13">PA1</text>
  <text class="sub" x="165" y="294" font-size="9">开漏输出</text>
</svg>

::: note 接线就 5 步，一根一根对
1. **3.3V** → 470Ω 的任意一端；
2. 470Ω 的另一端 → **节点 A**（面包板上单独的一排孔，或者几根线拧在一起的那个点）；
3. **节点 A** → LED 的**长脚（+）**；
4. LED 的**短脚（−）** → **GND**；
5. **节点 A** → **PA0**；**节点 A** → **PA1**。

| 从 | 到 |
| --- | --- |
| 3.3V | 470Ω 一端 |
| 470Ω 另一端 | 节点 A |
| 节点 A | LED 长脚（+） |
| LED 短脚（−） | GND |
| 节点 A | PA0 |
| 节点 A | PA1 |

**节点 A 是 470Ω、LED 长脚、PA0、PA1 四个东西连在一起的那个点。** PA0、PA1 不是分别接在电阻的两端。

面包板上：470Ω 一端插 3.3V 排，另一端插 A 排；LED 长脚插 A 排，短脚插 GND 排；PA0、PA1 各用一根杜邦线插到 A 排。
:::

::: note 节点 A 不是“选一个接”
节点 A 是一根导线上的同一个点，不是元件。470Ω 一端、LED 长脚、PA0、PA1 **四样东西必须同时接在这个点上**；不是“用 PA0 就连 PA0，用 PA1 就连 PA1”。

PA0、PA1 都接着，代码里让哪个拉低，哪个就起作用；另一个写 1 松手，不干扰。
:::

::: warn 接错会看到什么
- LED 长脚、短脚接反：LED 不亮。
- PA0、PA1 接到 LED 的短脚（GND 侧）：LED 会一直亮，写 0 也关不掉。
- PA0、PA1 只接了一个：另一个脚不起作用，LED 只受一个脚控制。
:::

PA0、PA1 都配成**开漏输出**，并且都接到节点 A。

现象：

- PA0、PA1 都写 1（松手）：LED 亮；
- 任意一个写 0（拉低）：LED 灭。

| PA0 | PA1 | 那个点 | LED |
| --- | --- | --- | --- |
| 1（松手） | 1（松手） | 被电阻和 LED 拉高 | 亮 |
| 0（拉低） | 1（松手） | 0V | 灭 |
| 1（松手） | 0（拉低） | 0V | 灭 |
| 0（拉低） | 0（拉低） | 0V | 灭 |

只有**两个都松手**，LED 才亮；只要有一个拉低，LED 就灭。

::: note 那个点为什么不是 3.3V？
红色 LED 导通后两端约 2V，所以 LED 亮时那个点被钳在 2V 左右，不是标准的 3.3V。这里用"亮/灭"表示"1/0"，不影响线与的道理；真要做一根标准的逻辑线，会把 LED 换成上拉电阻。
:::

::: note 为什么？看电流怎么走
- 两个都松手：电流从 3.3V → 470Ω → 那个点 → LED → GND，LED 亮。
- 任意一个拉低：电流从 3.3V → 470Ω → 那个点 → 被拉低的引脚 → GND。LED 两端都接近 0V，没有电流，所以灭。
:::

这个结果就是"**全 1 才为 1**"：把"松手"记作 1，"拉低"记作 0，只有两个都是 1，那个点才是高，LED 才亮。所以它叫**线与**（wired-AND）。

::: key 一句话记法
**开漏的 0 = "我拉低"，1 = "我松手"；只有所有人松手，线才是高。**
:::

::: warn 配错会看到什么
如果 PA0、PA1 配成**推挽**：

- 一个写 1、一个写 0：3.3V 直接对 GND，IO 会发烫，时间长了可能烧；
- LED 可能忽明忽暗，取决于两个输出谁"顶"得更狠。

开漏不会出现这种"对顶"，因为它只会拉低，不会主动顶高。
:::

### 1.5 开漏的第二个用途：用 3.3V 控制 5V 的 LED

再做一个实验。这次用 5V 电源、红色 LED、470Ω 电阻：

<svg class="diagram" viewBox="0 0 460 400" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="3.3V GPIO 控制 5V LED 的接线图">
  <rect class="box" x="8" y="8" width="444" height="384" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">用 3.3V 控制 5V 的 LED</text>
  <text class="sub" x="20" y="52" font-size="11">5V 只经过 LED 和电阻，PA0 只负责拉低</text>

  <line x1="30" y1="80" x2="430" y2="80" stroke="#c0392b" stroke-width="2.5"/>
  <text class="sub" x="30" y="70" font-size="11">5V 电源正极</text>

  <line x1="140" y1="80" x2="140" y2="100" stroke="#2c3e50" stroke-width="2"/>
  <polygon points="115,100 165,100 140,140" fill="none" stroke="#2c3e50" stroke-width="2"/>
  <line x1="115" y1="140" x2="165" y2="140" stroke="#2c3e50" stroke-width="2"/>
  <line x1="140" y1="140" x2="140" y2="165" stroke="#2c3e50" stroke-width="2"/>
  <text class="label" x="175" y="112" font-size="11">长脚 +</text>
  <text class="label" x="175" y="150" font-size="11">短脚 −</text>
  <text class="sub" x="175" y="170" font-size="10.5">红色 LED</text>

  <rect class="box" x="118" y="165" width="44" height="60" rx="5"/>
  <text class="label" x="170" y="190" font-size="13">470Ω</text>
  <text class="sub" x="170" y="207" font-size="10">两端不分正负</text>
  <line x1="140" y1="225" x2="140" y2="260" stroke="#2c3e50" stroke-width="2"/>

  <circle cx="140" cy="260" r="5" fill="#2c3e50"/>
  <rect class="box acc" x="85" y="270" width="110" height="42" rx="6"/>
  <text class="label" x="110" y="295" font-size="13">PA0</text>
  <text class="sub" x="95" y="309" font-size="9">开漏输出</text>
  <line x1="140" y1="312" x2="140" y2="340" stroke="#2c3e50" stroke-width="2" stroke-dasharray="5 4"/>
  <text class="sub" x="30" y="360" font-size="10">芯片内部开关到 GND</text>

  <line x1="30" y1="340" x2="430" y2="340" stroke="#27ae60" stroke-width="2.5"/>
  <text class="sub" x="30" y="330" font-size="11">5V 负极 → GND（共地）</text>
  <text class="sub" x="205" y="275" font-size="10.5">写 0：开关闭合，LED 亮</text>
  <text class="sub" x="205" y="295" font-size="10.5">写 1：开关断开，LED 灭</text>
</svg>

::: note 接线就 4 步
1. **5V 正极** → LED 的**长脚（+）**；
2. LED 的**短脚（−）** → 470Ω 一端；
3. 470Ω 另一端 → **PA0**；
4. **5V 负极** → **STM32 的 GND**。

| 从 | 到 |
| --- | --- |
| 5V 正极 | LED 长脚（+） |
| LED 短脚（−） | 470Ω 一端 |
| 470Ω 另一端 | PA0 |
| 5V 负极 | STM32 GND |

注意：这里没有把 5V 接到 PA0。**5V 只经过 LED 和电阻，PA0 接在电阻的下端。**

面包板上：5V 正极 → LED 长脚；LED 短脚 → 470Ω → PA0；5V 负极 → GND 排。
:::

::: warn 接错会看到什么
- LED 反接：不亮。
- 5V 负极没接 STM32 的 GND：LED 不亮或乱闪，因为两边没有共同的 0V。
- PA0 配成推挽：写 1 时 PA0 输出 3.3V，LED 两端只有 5−3.3=1.7V，低于导通压降，灯不亮（也不会倒灌）；但换成 5V 上拉的控制脚，推挽写 1 会经上管向 VDD 倒灌。
:::

PA0 仍然配成开漏输出。

现象：

- PA0 写 0：LED 亮；
- PA0 写 1：LED 灭。

::: note 5V 是谁给的？
- 写 0 时，PA0 内部的下开关闭合，把 LED 下端拉到 GND。电流从 **5V → LED → 470Ω → PA0 → GND**，LED 亮。
- 写 1 时，PA0 松手，电路断开，没有电流，LED 灭。

**5V 是外部 5V 电源提供的，PA0 从来没有输出 5V。它只负责把下端拉低。**
:::

如果外部不是 LED，而是一个"要 5V 才算高"的控制脚，把 LED 换成控制脚，再加一个上拉到 5V 的电阻：

<svg class="diagram" viewBox="0 0 460 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="开漏加 5V 上拉控制 5V 模块的接线图">
  <rect class="box" x="8" y="8" width="444" height="344" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">5V 模块控制脚：4.7kΩ 上拉</text>
  <text class="sub" x="20" y="52" font-size="11">PA0 只负责拉低，高电平由 5V 提供</text>

  <line x1="30" y1="80" x2="430" y2="80" stroke="#c0392b" stroke-width="2.5"/>
  <text class="sub" x="30" y="70" font-size="11">5V 电源正极</text>

  <line x1="140" y1="80" x2="140" y2="100" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box" x="118" y="100" width="44" height="60" rx="5"/>
  <text class="label" x="170" y="128" font-size="13">4.7kΩ</text>
  <text class="sub" x="170" y="145" font-size="10">上拉电阻</text>
  <line x1="140" y1="160" x2="140" y2="195" stroke="#2c3e50" stroke-width="2"/>

  <circle cx="140" cy="195" r="5" fill="#2c3e50"/>
  <text class="label" x="152" y="190" font-size="13">节点 B</text>

  <line x1="140" y1="195" x2="250" y2="195" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box acc" x="250" y="175" width="160" height="40" rx="6"/>
  <text class="label" x="270" y="200" font-size="12">5V 控制脚</text>

  <line x1="140" y1="195" x2="140" y2="235" stroke="#2c3e50" stroke-width="2"/>
  <rect class="box acc" x="85" y="245" width="110" height="40" rx="6"/>
  <text class="label" x="110" y="270" font-size="13">PA0</text>
  <text class="sub" x="95" y="283" font-size="9">开漏输出</text>
  <line x1="140" y1="285" x2="140" y2="315" stroke="#2c3e50" stroke-width="2" stroke-dasharray="5 4"/>
  <text class="sub" x="230" y="305" font-size="10">内部开关到 GND</text>

  <line x1="30" y1="315" x2="430" y2="315" stroke="#27ae60" stroke-width="2.5"/>
  <text class="sub" x="30" y="330" font-size="11">5V 负极 → GND（共地）</text>
  <text class="sub" x="280" y="240" font-size="10.5">控制脚只接收电平</text>
  <text class="sub" x="280" y="258" font-size="10.5">PA0=0→0V；PA0=1→5V</text>
</svg>

::: note 接线就 5 步
1. **5V 正极** → 4.7kΩ 一端；
2. 4.7kΩ 另一端 → **节点 B**；
3. **节点 B** → 5V 模块的控制脚；
4. **节点 B** → **PA0**；
5. **5V 负极** → **STM32 的 GND**。

| 从 | 到 |
| --- | --- |
| 5V 正极 | 4.7kΩ 一端 |
| 4.7kΩ 另一端 | 节点 B |
| 节点 B | 5V 模块控制脚 |
| 节点 B | PA0 |
| 5V 负极 | STM32 GND |

**节点 B 是 4.7kΩ、控制脚、PA0 三个东西连在一起的那个点。**

注意：如果模块的控制脚内部已经有上拉电阻，就不要再外加这个 4.7kΩ，否则等效上拉会变强；先查模块资料或问卖家。
:::

| PA0 写 | 控制脚 | 模块看到 |
| --- | --- | --- |
| 0 | 0V | 低 |
| 1 | 5V（电阻上拉） | 高 |

这就是**电平转换**：STM32 内部还是 3.3V，但控制脚的高电平由 5V 上拉电阻决定。STM32 只负责拉低，高电平由 5V 电源"送"上去。

推挽为什么不行：

- 推挽写 1 会把控制脚顶到 3.3V，5V 模块不认 3.3V 为高；
- 如果控制脚上本来有 5V，推挽写 1 还会把 5V 往芯片里倒灌。

::: key 一句话记法
**开漏 + 5V 上拉：STM32 只负责拉低，高电平由 5V 电源通过电阻提供。**
:::

::: warn 配错会看到什么
- 推挽直接接 5V 模块：高电平只有 3.3V，模块可能不动作；外部 5V 还可能倒灌。
- 开漏忘了上拉：PA0 松手时控制脚悬空，模块可能乱触发；用万用表量会看到电压飘。
- 非 FT 引脚接 5V 上拉：可能被保护二极管钳位、倒灌，发热甚至损坏。

只有数据手册标 **FT（5V 容忍）** 的引脚，才能在"松手"时承受 5V。非 FT 引脚的上保护二极管会把电压钳在 VDD 附近，并可能把电流倒灌进芯片。

上拉电压不能超过引脚耐压（FT 引脚通常 5.5V）。模拟功能、部分特殊引脚要单独查手册；不确定就用 3.3V 上拉，或加专用电平转换芯片。

另外，5V 电源和 STM32 必须**共地**，否则两边没有共同的 0V 参考。如果对方是**推挽输出**，也不能直接和开漏对接：对方输出高、你输出低时仍然会短路。
:::

### 1.6 到底该选哪个

| 场景 | 选择 | 原因 |
| --- | --- | --- |
| 点 LED、驱动普通负载 | 推挽 | 要主动输出高或低电平 |
| 驱动 MOS 管栅极 | 推挽 | 要快速充放电 |
| 两个开漏输出控制同一个 LED | 开漏 | 实现线与，避免短路 |
| 输出 5V 高电平 | 开漏 + 5V 上拉 | 推挽会被 3.3V 限制 |
| 不确定 | 推挽 | 默认最安全，能驱动绝大多数负载 |

![PPT · GPIO 八种模式](/assets/stm32/021.png)

*PPT 第 21 页：GPIO 的 8 种模式。本课只用"推挽输出"和"开漏输出"两种；输入那四种在 s4 讲。看这张表时只需要确认一件事：输出模式下，它是"推挽"还是"开漏"。*

::: exercise 练习 1：三个小判断
(1) 开漏输出 1、外部没接上拉，用万用表量引脚电压，读数是多少？
(2) 开漏输出 0，外部没接上拉，量到多少？
(3) 推挽输出 1，外部强行用一根线接到 GND，会发生什么？
::: answer
(1) **不确定**。引脚悬空（高阻），电压由漏电和干扰决定，可能 0.2V 也可能 2V，万用表读数会飘。这正是"输出 1 却不等于高电平"的含义。

(2) **0V**。下开关闭合，引脚被硬接到 GND，非常确定。

(3) **危险**。上开关闭合，把 3.3V 直接短到 GND，电流受限于 MOS 导通电阻，可能几十 mA。短时间可能只是发热，时间长会烧掉这个 IO，甚至影响整块芯片。正确做法是接一个电阻再短接。
:::
:::

::: exercise 练习 2：判断该用哪种
下面四个场景分别该用推挽还是开漏？
(1) 点亮一个 LED；(2) 和一个只接收电平、不主动驱动的 3.3V 芯片引脚相连；(3) 两个开漏输出控制同一个 LED；(4) 输出 5V 高电平给一个外部电路。
::: answer
(1) **推挽**。要主动提供电流。
(2) **推挽**。对方不会反向驱动，没有短路风险。
(3) **开漏**。两边都只能拉低或松手，不会短路，能实现线与。
(4) **开漏 + 5V 上拉**，但有一个前提：这个引脚必须是数据手册标 **FT** 的 5V 容忍引脚。高电平是 5V 上拉电阻提供的，不是 STM32 输出的；STM32 只负责拉低。如果推挽，最多只能输出 3.3V，而且外部 5V 会顺着上管/体二极管倒灌进芯片。

注意：F103 不是所有 IO 都能接 5V，模拟功能和部分特殊引脚要先查数据手册 pinout 表的 FT 标记；不确定就加电平转换芯片。
:::
:::

---

## 2. 一个 GPIO 能出多大电流

这个数字必须记牢，它决定你能不能直接驱动外设。

| 参数 | 数值 | 说明 |
| --- | --- | --- |
| 单个 IO 绝对最大灌/拉电流 | 25 mA | 超过就可能永久损坏 |
| 单个 IO 推荐工作电流 | ≤ 8 mA | 此时 VOL/VOH 才有保证 |
| 所有 IO 电流总和 | ≤ 150 mA | 8 个灯同时全亮要注意 |
| PC13/14/15 | 3 mA、2 MHz | 独立供电域，能力更弱 |

::: warn 为什么不能直接用 IO 驱动大电流负载
有些负载的启动电流动辄几十到几百毫安，是 IO 上限的十几倍。直接接上去的结局是：轻则电压被拉垮、单片机复位，重则 MOS 管烧穿。

正确做法是加一级"开关"：MOS 管。**GPIO 只负责给控制信号，功率由外部器件出**。
:::

---

## 3. 限流电阻怎么算

蓝板 PC13 上已经串好了电阻，所以你没操心过。但自己外接 LED 时必须算，否则要么不亮，要么烧 LED 或烧 IO。

一个 LED 的电路就是：`3.3V → 电阻 R → LED → GPIO(输出低)`。

所以要算的是：当 GPIO 拉低时，这条路上的电流。

$$I = \frac{V_{DD} - V_F - V_{OL}}{R}$$

- $V_{DD} = 3.3\text{ V}$：供电
- $V_F$：LED 正向压降。红色约 1.8～2.0V，蓝/白/绿约 2.8～3.2V
- $V_{OL}$：GPIO 输出低时的电压，8mA 下约 0.4V，可以近似当 0
- $R$：限流电阻

::: example 算一遍：红色 LED，想要 5mA
$$R = \frac{3.3 - 2.0 - 0.4}{0.005} = \frac{0.9}{0.005} = 180\ \Omega$$

取标准值 **220Ω**（电流会略小，约 4mA，亮度够）。如果嫌太亮，换 470Ω（约 1.9mA）或 1kΩ（约 0.9mA，微亮但足够当指示灯）。
:::

::: note 为什么是"GPIO 拉低"而不是"GPIO 输出高"
因为蓝板这类电路是**共阳极**接法：LED 正极接 3.3V。电流方向是 3.3V → LED → GPIO → 芯片内部 → GND。

这种接法叫**灌电流**（sink）。反过来 LED 负极接 GND、正极接 GPIO 叫**拉电流**（source）。

为什么大家偏爱灌电流？因为 STM32 内部 N-MOS 的导通电阻比 P-MOS 小，**灌电流能力通常强于拉电流**。所以能灌就灌。
:::

---

## 4. 跑马灯：先看 HAL 怎么写

### 4.1 硬件

蓝板只有 PC13 一个板载 LED。要做跑马灯，需要外接 8 个 LED。接法（共阳极）：

| LED | 正极 | 负极串电阻后接 |
| --- | --- | --- |
| D1 | 3.3V | PA0 |
| D2 | 3.3V | PA1 |
| D3 | 3.3V | PA2 |
| D4 | 3.3V | PA3 |
| D5 | 3.3V | PA4 |
| D6 | 3.3V | PA5 |
| D7 | 3.3V | PA6 |
| D8 | 3.3V | PA7 |

每个串 470Ω。手头 LED 不够也没关系，用 2～3 个也能验证逻辑，把代码里的 `LED_NUM` 改小即可。

### 4.2 CubeMX 配置

把 PA0～PA7 全部点成 `GPIO_Output`，参数照课 2 的设置：

| 配置项 | 值 | 理由 |
| --- | --- | --- |
| GPIO output level | High | 共阳极，高电平 = 灭。初始化全灭，不会一上电就亮一串 |
| GPIO mode | Output Push Pull | 要点亮，必须主动拉低 |
| Pull-up/Pull-down | No pull | 推挽不需要 |
| Maximum output speed | Low | 跑马灯切换频率只有几 Hz，低速最省电磁干扰 |

### 4.3 代码

按真实工程拆成 5 个文件：`gpio.h` / `gpio.c` 由 CubeMX 生成，只管引脚；`App/Inc/app_marquee.h` + `App/Src/app_marquee.c` 是自己写的跑马灯业务；`Core/Src/main.c` 只负责调度。**每个文件都是完整内容，可以整份对照。**

**文件：`Core/Inc/gpio.h`**（CubeMX 生成）

```c
/* Core/Inc/gpio.h */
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

**文件：`Core/Src/gpio.c`**（CubeMX 按 4.2 的表生成；8 个脚参数完全一样，可以合并成一次 `HAL_GPIO_Init`）

```c
/* Core/Src/gpio.c —— PA0~PA7 推挽输出，初始高电平（共阳极 = 全灭） */
#include "gpio.h"

void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};

  __HAL_RCC_GPIOA_CLK_ENABLE();           /* 不开时钟，下面所有写操作都会被丢弃 */

  /* 先全部置高，避免初始化过程中闪一串 */
  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0 | GPIO_PIN_1 | GPIO_PIN_2 | GPIO_PIN_3 |
                           GPIO_PIN_4 | GPIO_PIN_5 | GPIO_PIN_6 | GPIO_PIN_7,
                    GPIO_PIN_SET);

  GPIO_InitStruct.Pin   = GPIO_PIN_0 | GPIO_PIN_1 | GPIO_PIN_2 | GPIO_PIN_3
                        | GPIO_PIN_4 | GPIO_PIN_5 | GPIO_PIN_6 | GPIO_PIN_7;
  GPIO_InitStruct.Mode  = GPIO_MODE_OUTPUT_PP;      /* 推挽：要主动拉低点亮 */
  GPIO_InitStruct.Pull  = GPIO_NOPULL;              /* 推挽不需要上下拉 */
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;      /* 2MHz，跑马灯几 Hz 足够 */
  HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
}
```

**文件：`App/Inc/app_marquee.h`**（自己写，带 include guard 和参数宏）

```c
/* App/Inc/app_marquee.h —— 单向跑马灯 */
#ifndef __APP_MARQUEE_H
#define __APP_MARQUEE_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"            /* 需要 GPIOA、GPIO_PIN_x 这些宏 */

#define LED_NUM      8U      /* 灯的数量：硬件不够就改小，但 GPIO 表要同时裁 */
#define LED_STEP_MS  120U    /* 每盏灯点亮后保持的毫秒数 */

void App_Marquee_Init(void);  /* 全灭 */
void App_Marquee_Task(void);  /* 主循环调用一次 = 走完一遍 8 个灯 */

#ifdef __cplusplus
}
#endif

#endif /* __APP_MARQUEE_H */
```

**文件：`App/Src/app_marquee.c`**（业务实现）

```c
/* App/Src/app_marquee.c —— 单向跑马灯 */
#include "app_marquee.h"

/* "第几盏灯" → "哪个引脚"。只读表：const 进 Flash，static 只在本文件可见 */
static const uint16_t led_pin[LED_NUM] = {
  GPIO_PIN_0, GPIO_PIN_1, GPIO_PIN_2, GPIO_PIN_3,
  GPIO_PIN_4, GPIO_PIN_5, GPIO_PIN_6, GPIO_PIN_7
};

void App_Marquee_Init(void)
{
  uint8_t i;

  for (i = 0; i < LED_NUM; i++)
  {
    HAL_GPIO_WritePin(GPIOA, led_pin[i], GPIO_PIN_SET);   /* 共阳极：高 = 灭 */
  }
}

void App_Marquee_Task(void)
{
  uint8_t i;

  for (i = 0; i < LED_NUM; i++)
  {
    HAL_GPIO_WritePin(GPIOA, led_pin[i], GPIO_PIN_RESET);  /* 点亮当前灯（低亮） */
    HAL_Delay(LED_STEP_MS);                                /* 亮 120ms */
    HAL_GPIO_WritePin(GPIOA, led_pin[i], GPIO_PIN_SET);    /* 熄灭，给下一个让位 */
  }
}
```

**文件：`Core/Src/main.c`**（`SystemClock_Config()` 与课 2 完全一致，这里给整份文件）

```c
/* Core/Src/main.c —— 只做初始化和调用 */
#include "main.h"
#include "gpio.h"
#include "app_marquee.h"      /* App/Inc 要加进头文件搜索路径，见课 2 的 note */

/* USER CODE BEGIN Includes */
/* USER CODE END Includes */

/* USER CODE BEGIN PV */
/* USER CODE END PV */

void SystemClock_Config(void);

int main(void)
{
  /* USER CODE BEGIN 1 */
  /* USER CODE END 1 */

  HAL_Init();            /* Flash 预取 + NVIC 分组 + 1ms SysTick（等待周期在下一句改） */
  SystemClock_Config();  /* 72MHz */
  MX_GPIO_Init();        /* PA0~PA7 按 4.2 表配好，初始高电平 */

  /* USER CODE BEGIN 2 */
  App_Marquee_Init();    /* 再保险一次：全灭 */
  /* USER CODE END 2 */

  while (1)
  {
    /* USER CODE BEGIN 3 */
    App_Marquee_Task();  /* 业务在 App/ 里 */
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

`led_pin[]` 为什么放在 `App/Src/app_marquee.c` 里、加 `static const`：它是一张只读表，`const` 让编译器把它放进 Flash（不占宝贵的 20KB SRAM），`static` 让它只在本文件可见，不会和别的文件同名变量打架。放在 `App/` 而不是 `main.c`，是因为"哪个灯对哪个脚"属于跑马灯这个业务模块的私有数据。

`led_pin[]` 这张表的意义是把"第几个灯"和"哪个引脚"解耦：以后换板子只改表，循环体一个字不动。为什么不用 `switch (i)` 列 8 个 case——写起来长，改起来更痛，多一个灯就多一个分支；数组查表是 O(1)，代价只有十几个字节 Flash。

为什么不用 `GPIOA->ODR = ~(1 << i)` 一行搞定：能亮，但要处理"其余 7 个都灭"的取反逻辑，`i` 超过 7 还会波及别的位，读代码的人也看不出你想干什么。`WritePin` 把"哪个灯、亮还是灭"直接写在脸上。

哪些没写：`MX_GPIO_Init()` 里那 8 个脚的配置不在你的代码里，是 CubeMX 按 4.2 的表生成的。这就是分工：**引脚配置交给工具，业务逻辑写在你手里**。

注意这里用 `WritePin` 而不是 `TogglePin`：因为我们明确知道要"亮"还是"灭"，而不是翻转。两个函数的选择原则是——

- 要指定状态 → `WritePin(pin, SET/RESET)`
- 要切换状态，且不关心当前是什么 → `TogglePin(pin)`

::: note 为什么这里不是先全灭再点亮
因为上一轮循环结束时已经把自己熄灭了。只有一个灯亮、其余全灭，这样写最省事。

但如果你中途打断（比如调试器暂停后继续），状态可能不对。想保险可以在每次循环开头把 8 个灯全部 `SET` 一遍——多 8 次函数调用，换来状态绝对可控。这叫**幂等初始化**，工程上很常用。
:::

---

## 代码逐行讲：每个函数改了哪个寄存器

第 4 节那 5 个文件里，真正碰硬件的只有 4 个调用。总表：

| 代码里的调用 | 一句话动作 | 碰到的寄存器 |
| --- | --- | --- |
| `__HAL_RCC_GPIOA_CLK_ENABLE()` | APB2ENR 的 bit2 置 1 | `RCC->APB2ENR` |
| `HAL_GPIO_WritePin(GPIOA, 8 个脚的掩码, GPIO_PIN_SET)` | BSRR 低 16 位写 `0x00FF`，8 个脚同时置高 | `GPIOA->BSRR` |
| `HAL_GPIO_Init(GPIOA, &GPIO_InitStruct)` | 8 个脚各 4 位、全在 CRL，一次写 `0x2222_2222` | `GPIOA->CRL` |
| `HAL_GPIO_WritePin(GPIOA, led_pin[i], GPIO_PIN_RESET)` | 只拉低一个脚：BRR 写一个位 | `GPIOA->BRR` |
| `HAL_GPIO_WritePin(GPIOA, led_pin[i], GPIO_PIN_SET)` | 只置高一个脚：BSRR 低 16 位写一个位 | `GPIOA->BSRR` |
| `HAL_Delay(LED_STEP_MS)` | 忙等 `uwTick` 涨够 | SysTick（`0xE000_E010`），不碰 GPIO |
| `static const uint16_t led_pin[]` | 放进 Flash 的只读表，**不碰任何寄存器** | 无 |

### 第 1 句：`__HAL_RCC_GPIOA_CLK_ENABLE()`

```c
RCC->APB2ENR |= (1U << 2);   /* 宏展开后就是这一句 */
```

- **做什么**：给 GPIOA 供电（时钟门打开）。
- **对应寄存器**：`RCC->APB2ENR` 的 bit2（GPIOB 是 bit3，GPIOC 是 bit4）。
- **为什么这么写**：用 `|=` 保留其他外设位；放在函数第一句，因为时钟没开时后面所有写操作都被总线丢弃。
- **写错会怎样**：漏了这一句 → 编译过、下载成功、8 个灯全不亮，而且 `GPIOA->CRL` 读回来是 0，很容易误判成"引脚坏了"。

### 第 2 句：8 个脚一次置高

```c
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0 | GPIO_PIN_1 | ... | GPIO_PIN_7, GPIO_PIN_SET);
```

- **做什么**：把 PA0～PA7 一次全部置高（共阳极接法 = 全灭），避免初始化过程中闪一串。
- **对应寄存器**：`GPIOA->BSRR = 0x00FF`。`GPIO_PIN_n` 这些宏本身就是 `1 << n`，按位或起来正好是一个 8 位掩码。
- **为什么这么写**：`WritePin` 支持一次写多个脚，一次 BSRR 写完；分成 8 次调用也能达到同样效果，只是多 7 次函数调用。
- **写错会怎样**：把 `GPIO_PIN_SET` 写成 `GPIO_PIN_RESET`，8 个灯会在初始化瞬间全亮一下再灭——不致命，但上电有"闪光"，产品上会被当成 bug。

### 第 3 句：`HAL_GPIO_Init()`

```c
/* 掩码 8 个脚、推挽、无上下拉、2MHz 时的等效手写版 */
GPIOA->CRL = 0x22222222U;   /* 每个脚 4 位都是 0b0010：CNF=00 推挽，MODE=10 2MHz */
```

- **做什么**：把 PA0～PA7 逐个配成"通用推挽输出、2MHz"。
- **对应寄存器**：`GPIOA->CRL`（`0x4001_0800`）。8 个脚刚好全在 CRL 里，所以是**一次写整个寄存器**；如果换成 PA8～PA15 就落到 CRH。
- **为什么这么写**：`GPIO_SPEED_FREQ_LOW` 在 F1 的 HAL 里数值是 2，对应 `MODE=10`（2MHz）；`GPIO_MODE_OUTPUT_PP` 对应 `CNF=00`。HAL 内部对每个脚做"清 4 位 → 写入"的循环。
- **写错会怎样**：`Speed` 改成 `HIGH`（50MHz），4 位变 `0b0011` = `0x3`，功能一样、边沿更陡，跑马灯看不出来；`Mode` 改成 `GPIO_MODE_OUTPUT_OD`，4 位变 `0b0111` = `0x7`，共阳极接法仍能亮（它只需要拉低），但换成"LED 接 GND"的接法就不亮了；`Pull` 在输出模式下**不起作用**（F1 的输出结构里没有内部上下拉），选了也不报错。

### 第 4、5 句：单个脚拉低 / 置高

```c
HAL_GPIO_WritePin(GPIOA, led_pin[i], GPIO_PIN_RESET);  /* → GPIOA->BRR  = pin */
HAL_GPIO_WritePin(GPIOA, led_pin[i], GPIO_PIN_SET);    /* → GPIOA->BSRR = pin */
```

- **做什么**：只改第 `i` 个灯那一位，其他 7 位保持原样。
- **对应寄存器**：拉低走 `BRR`，置高走 `BSRR` 低 16 位。
- **为什么这么写**：`led_pin[i]` 是查表得到的单脚掩码，一次写位寄存器 = 只动一个脚，不用"关掉别人"。如果用 `GPIOA->ODR = ~(1 << i)`，就必须自己保证"其余 7 位都是 1"，`i` 一超范围就波及别的端口位。
- **写错会怎样**：把"亮"和"灭"写反，现象是 7 个灯常亮、1 个灯灭着走——共阳极接法的极性搞反就是这个样子，一眼能认出来。

### 第 6 句：`HAL_Delay(LED_STEP_MS)`

- **做什么**：忙等 120ms。
- **对应寄存器**：不碰 GPIO，只读 `uwTick`（SysTick 中断里每 1ms 加 1）。
- **为什么这么写**：单位明确是毫秒，换主频后依然准。
- **写错会怎样**：想在定时器中断里调它来"精确闪灯"——中断优先级不低于 SysTick 时 `uwTick` 不涨，直接死机；正确做法见 s6 的非阻塞定时。

### 第 7 句：`led_pin[]` 这张表

```c
static const uint16_t led_pin[LED_NUM] = { GPIO_PIN_0, ... , GPIO_PIN_7 };
```

- **做什么**：查表把"第几盏灯"翻译成"哪个引脚掩码"。
- **对应寄存器**：没有。`const` 让编译器把它塞进 Flash，`static` 让它只在本文件可见。
- **为什么这么写**：换板子只改表，循环体一个字不动；查表 O(1)，代价只有十几个字节 Flash。
- **写错会怎样**：表里写成 `GPIO_PIN_8`，掩码跑到 CRH 那边的脚上，`HAL_GPIO_WritePin` 不会报错（掩码合法），只是那盏灯永远不亮——这类错只能靠调试器看 `GPIOA->ODR` 低 8 位来抓。

---

## 5. 往下一层：HAL 函数到底做了什么

`HAL_GPIO_WritePin()` 在 `Drivers/STM32F1xx_HAL_Driver/Src/stm32f1xx_hal_gpio.c` 里，函数体就这么短：

**文件：`Drivers/STM32F1xx_HAL_Driver/Src/stm32f1xx_hal_gpio.c`**（库源码，**不用你写、不要改**）

```c
/* HAL_GPIO_WritePin() 的完整实现 */
void HAL_GPIO_WritePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin, GPIO_PinState PinState)
{
  if (PinState != GPIO_PIN_RESET)      // 只要不是 RESET 就按"置高"处理
    GPIOx->BSRR = GPIO_Pin;            // 写 BSRR 低 16 位 = 置高
  else
    GPIOx->BRR = GPIO_Pin;             // 写 BRR = 置低
}
```

判定写成"不等于 `RESET`"而不是"等于 `SET`"，是 HAL 的防御式写法：调用方传了非法值也当置高，不会把该亮的灯意外关掉。改成 `== GPIO_PIN_SET` 功能上看不出差别，语义上弱一档。

为什么不干脆教 `GPIOA->BSRR = GPIO_PIN_3;` 直接写：当然可以，而且更快（省掉函数调用和分支）。代价是读代码的人得自己记住"`BSRR` 低 16 位置位、高 16 位复位"，一旦拼错寄存器名（`BSR`）编译器只报"未定义标识符"，你会以为是芯片不支持这个功能。HAL 用函数名把意图写在表面。快多少、值不值得换，见 5.1 节。

三个寄存器，作用完全不同：

| 寄存器 | 全名 | 写 1 的效果 | 为什么存在 |
| --- | --- | --- | --- |
| `ODR` | Output Data Register | 直接设定 16 个脚的电平 | 读-改-写，会覆盖其他脚 |
| `BSRR` | Bit Set/Reset Register | 低 16 位置高，高 16 位置低 | **原子操作**，不影响其他位 |
| `BRR` | Bit Reset Register | 置低 | BSRR 的补充，老代码常用 |

::: note 深挖：为什么不用 ODR
`GPIOA->ODR |= (1 << 3)` 是三步：读 ODR → 或上 bit3 → 写回。

如果这时候来一个中断，中断里也改了 ODR 的另一个位，中断返回后主程序把**旧的**值写回去——中断里的修改就丢了。这叫**读-改-写竞态**。

`BSRR` 是单次写入，硬件直接按位操作，不存在读的阶段，天然原子。所以 HAL 用它。这是"为什么嵌入式代码偏爱位设置寄存器"的标准答案，面试常问。
:::

想亲手验证，在调试器里把表达式换成 `GPIOA->ODR`，单步执行 `WritePin`，看着某一位翻转——这比读十遍文档管用。

### 5.1 直接写寄存器有多快

调用 `HAL_GPIO_WritePin` 要经过函数调用、参数检查、分支判断，在 72MHz 下大约几十个时钟周期。

如果直接写 `GPIOA->BSRR = GPIO_PIN_0;`，编译出来是一条 `STR` 指令，**1～2 个周期**。

在 8 个灯、120ms 间隔的场景里，这个差别毫秒级，完全无感。但在高速场景（比如软件模拟高速时序，要翻转引脚到 MHz 级），HAL 函数就太慢了，必须直接写寄存器或者用硬件外设。

::: key
**这就是"会用库"和"懂单片机"的分界线**：
能用库函数把功能做出来是一层；知道库函数底下写了哪个寄存器、为什么这么写，是另一层。
面试官最爱问后者，因为前者查文档就会。
:::

---

## 6. 动手项目

::: project
**往返跑马灯（Knight Rider 效果）**

要求：8 个灯从左到右依次点亮，到最右边后**再反向**从右到左，来回循环，像霹雳游侠车头的扫描灯。

**验收标准**：
1. 最左和最右的灯各只亮一次，不会在两端"卡住"或"跳变"。
2. 每次只有一个灯亮。
3. 用调试器暂停时，`GPIOA->ODR` 的低 8 位里**有且只有一位是 0**。

**提示**：正向遍历 `i` 从 0 到 7，反向遍历 `i` 从 6 到 1（不是 7 到 0，否则两端会重复亮）。

想挑战的话：把"点亮一个灯"改成"点亮一段 3 个灯的拖尾"，用 `for` 循环处理边界。

**文件放置表**：

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `main.h` | `Core/Inc/` | CubeMX 总头文件 |
| `gpio.h` / `gpio.c` | `Core/Inc/` / `Core/Src/` | PA0～PA7 推挽输出初始化（CubeMX 生成） |
| `app_marquee.h` | `App/Inc/` | 往返跑马灯接口：宏、函数声明 |
| `app_marquee.c` | `App/Src/` | 往返逻辑：正向 0→7、反向 6→1 |
| `main.c` | `Core/Src/` | 只做初始化 + 调用 `App_Marquee_Task()` |

一、头文件

**文件：`Core/Inc/main.h`**

```c
/* Core/Inc/main.h —— CubeMX 生成 */
#ifndef __MAIN_H
#define __MAIN_H

#ifdef __cplusplus
extern "C" {
#endif

#include "stm32f1xx_hal.h"

void Error_Handler(void);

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

**文件：`App/Inc/app_marquee.h`**

```c
/* App/Inc/app_marquee.h —— 往返跑马灯 */
#ifndef __APP_MARQUEE_H
#define __APP_MARQUEE_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"

#define LED_NUM      8U      /* 灯的数量 */
#define LED_STEP_MS  120U    /* 每盏灯亮的毫秒数；调小扫描更快 */

void App_Marquee_Init(void);  /* 8 个灯全灭 */
void App_Marquee_Task(void);  /* 调用一次 = 跑完"去 + 回"一整趟 */

#ifdef __cplusplus
}
#endif

#endif /* __APP_MARQUEE_H */
```

二、驱动 .c

**文件：`Core/Src/gpio.c`**（CubeMX 生成）

```c
/* Core/Src/gpio.c —— PA0~PA7 推挽输出，初始高电平 */
#include "gpio.h"

void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};

  __HAL_RCC_GPIOA_CLK_ENABLE();

  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0 | GPIO_PIN_1 | GPIO_PIN_2 | GPIO_PIN_3 |
                           GPIO_PIN_4 | GPIO_PIN_5 | GPIO_PIN_6 | GPIO_PIN_7,
                    GPIO_PIN_SET);

  GPIO_InitStruct.Pin   = GPIO_PIN_0 | GPIO_PIN_1 | GPIO_PIN_2 | GPIO_PIN_3
                        | GPIO_PIN_4 | GPIO_PIN_5 | GPIO_PIN_6 | GPIO_PIN_7;
  GPIO_InitStruct.Mode  = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull  = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
}
```

**文件：`App/Src/app_marquee.c`**（往返逻辑全在这里）

```c
/* App/Src/app_marquee.c —— 往返跑马灯 */
#include "app_marquee.h"

static const uint16_t led_pin[LED_NUM] = {
  GPIO_PIN_0, GPIO_PIN_1, GPIO_PIN_2, GPIO_PIN_3,
  GPIO_PIN_4, GPIO_PIN_5, GPIO_PIN_6, GPIO_PIN_7
};

/* 私有小函数：点亮第 idx 盏，保持 LED_STEP_MS，再熄灭 */
static void Led_Show(uint8_t idx)
{
  HAL_GPIO_WritePin(GPIOA, led_pin[idx], GPIO_PIN_RESET);  /* 低电平点亮 */
  HAL_Delay(LED_STEP_MS);
  HAL_GPIO_WritePin(GPIOA, led_pin[idx], GPIO_PIN_SET);    /* 灭 */
}

void App_Marquee_Init(void)
{
  uint8_t i;

  for (i = 0; i < LED_NUM; i++)
  {
    HAL_GPIO_WritePin(GPIOA, led_pin[i], GPIO_PIN_SET);     /* 全灭 */
  }
}

void App_Marquee_Task(void)
{
  uint8_t i;

  /* 正向：0 → 7，最右的 7 在这里亮一次 */
  for (i = 0; i < LED_NUM; i++)
  {
    Led_Show(i);
  }

  /* 反向：LED_NUM-2 → 1，即 6 → 1；7 和 0 刚才已经亮过，不再重复 */
  for (i = LED_NUM - 2; i > 0; i--)
  {
    Led_Show(i);
  }
}
```

三、`main.c`

**文件：`Core/Src/main.c`**

```c
/* Core/Src/main.c —— 入口：初始化 + 调度 */
#include "main.h"
#include "gpio.h"
#include "app_marquee.h"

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
  App_Marquee_Init();
  /* USER CODE END 2 */

  while (1)
  {
    /* USER CODE BEGIN 3 */
    App_Marquee_Task();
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

**为什么反向是 `LED_NUM - 2` 到 1**：正向循环结束时，7 号灯刚亮完熄灭，0 号灯在本轮开头也亮过。此刻如果从 7 再往 0 走，7 会**连续亮两次**（上一轮末尾 + 本轮开头），两端就会"卡一下"。从 6 走到 1，正好接上"7 亮完 → 回 6"，两端各只亮一次。

**为什么抽一个 `Led_Show()`**：正向和反向都要"点亮—延时—熄灭"这三句，抽成函数只写一次；这也是以后加拖尾效果的唯一改动点。

**为什么不用 `for (i = 7; i >= 0; i--)`**：`i` 是 `uint8_t`，减到 0 后再减 1 会回绕成 255，条件 `i >= 0` 永远成立——死循环。这是 C 里最经典的坑之一，所以反向循环用 `i > 0` 且从 `LED_NUM - 2` 起。

**哪些没写**：8 个脚的初始化由 CubeMX 生成（`gpio.c`），`main.c` 里没有一行点灯代码；这些都换到 `App/` 和 `Core/` 各自的文件里，重新生成代码也不会丢。

**验收对照**：调试器里把 `GPIOA->ODR` 加进 Live Expressions，暂停时低 8 位应只有一个 0（其余为 1），例如 `0x007F` 表示 PA7 正亮着（PA8～PA15 未配置，ODR 高 8 位为 0）。
:::

::: exercise 练习 3：算电阻和电流
用 3.3V 供电、蓝色 LED（小电流下 $V_F$ 约 2.7–2.8V，批次有差异）、串 220Ω 电阻，电流大约是多少？这个电流对 GPIO 安全吗？如果换成 100Ω 呢？
::: answer
按 $V_F \approx 2.7V$、忽略 GPIO 压降估算：

$$I \approx \frac{3.3-2.7}{220} \approx 2.7\text{ mA}$$

能微亮，但余量很小：如果这颗 LED 的 $V_F$ 偏高到 3.1V，电流只剩不到 1mA，看起来就会很暗。

换成 100Ω：

$$I \approx \frac{3.3-2.7}{100} \approx 6\text{ mA}$$

会亮一些，但仍受 $V_F$ 分散和温度影响。

结论：3.3V 能点亮蓝/白 LED，但亮度低、批次差异大；要稳定亮度，用 5V 串电阻、恒流驱动或升压恒流。选 LED 时先看 $V_F$ 和测试电流，这是很多人接线失败的真实原因。
:::
:::

---

## 7. 本课小结

- 推挽 = 上下管都工作，能主动输出高低；开漏 = 只有下管，高电平靠外部上拉。
- **多个输出共用一根线时必须开漏**，否则一个输出高一个输出低就是短路。
- 单 IO 绝对上限 25mA，推荐 ≤ 8mA；大电流负载必须外加驱动。
- 限流电阻 $R = (3.3 - V_F - V_{OL}) / I$，注意 LED 的 $V_F$ 可能大于 3.3V。
- 蓝板 LED 是共阳极，**低电平点亮**，属于灌电流。
- `BSRR` 是原子置位，`ODR` 是读-改-写有竞态，HAL 用 BSRR。
- HAL 函数与直接写寄存器差几十个时钟周期，高速场景必须下沉到寄存器。

::: selfcheck 自检
- [ ] 我能画出推挽和开漏的内部结构，说出上管的差别
- [ ] 我能解释两个开漏输出控制同一个 LED 时，为什么不会短路
- [ ] 我能算出一个红色 LED 串 470Ω 时的电流
- [ ] 我知道单个 IO 的安全电流范围
- [ ] 我能说出 BSRR 比 ODR 好在哪
- [ ] 我知道为什么 PC13 不能驱动大电流负载
:::

---

**下一课预告**：`s4 GPIO 输入：上下拉、浮空与按键消抖`。你会知道为什么"什么都不接"的输入脚会疯狂乱跳，为什么按键几乎总配上拉，以及怎么用 20ms 消抖把一个抖成十几个脉冲的按键变成一次干净的触发。
