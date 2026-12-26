---
node: s2c
title: CubeIDE 使用全流程：从建工程到工作中怎么放文件
type: practice
duration: 110
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：在 CubeIDE 里建一个 F103C8T6 工程；配好引脚和时钟；新建 `Hardware\`、`App\` 下的文件并让它们参与编译；编译、下载、打断点看变量；按公司的规范组织一个工程；遇到"文件加了却编译不到""改了 .ioc 代码没了""下载报错"能自己解决。
:::

::: note 这一课不需要配合视频
建工程、配引脚与时钟、新建文件、配 Include paths、编译下载调试、`.ioc` 重生成规则，本课全部写到；生成的 `MX_GPIO_Init()` 每一句在改哪个寄存器，也在第 7 节逐行拆开。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 新建了 `led.c`，编译却说 `Undefined symbol LED_Init`。
- 明明写了 `#include "led.h"`，报 `fatal error: led.h: No such file or directory`。
- 在 CubeMX 里改了个引脚，重新生成后自己写的代码全没了。
- 点"下载"报 `No ST-LINK detected` 或 `Target not found`。

这一课不用新接线：用 s3 已经点亮的板子和 ST-Link 就行。

::: note 先分清两个名字
- **CubeIDE**：写代码、编译、下载、调试的软件。
- **CubeMX**：配引脚和时钟的图形界面。它已经被装进 CubeIDE——双击工程里的 `.ioc` 文件打开的就是它。

下文说“在 CubeMX 里改配置”，实际操作就是在 CubeIDE 里双击 `.ioc`。
:::

---

## 1. 界面就五块

| 区域 | 在哪 | 干什么 |
| --- | --- | --- |
| Project Explorer | 左侧 | 看工程里所有文件和文件夹 |
| 编辑区 | 中间 | 写代码，`.ioc` 也在这里打开 |
| Outline | 右侧（可关） | 当前文件的函数/变量列表 |
| Console | 下方 | 编译输出、下载日志、报错都在这里 |
| 工具栏 | 顶部 | 锤子=编译，绿三角=运行，虫子=调试 |

窗口乱了：`Window → Perspective → Reset Perspective` 一键复原。

---

## 2. 建工程三步

1. `File → New → STM32 Project`
2. `Target Selection` 里搜 **STM32F103C8**，选中 `STM32F103C8Tx` → Next
3. 填工程名（全小写、不带空格，例如 `stm32_led`）→ Finish

第一次会问 "Initialize all peripherals with their default Mode?"，选 **Yes**。

生成后自动进入 `.ioc` 配置界面，先做四件事：

1. **SYS → Debug** 选 `Serial Wire`（不开这个，下载一次后可能连不上）
2. **RCC → HSE** 选 `Crystal/Ceramic Resonator`
3. **Clock Configuration** 把 HCLK 填 `72`，回车让它自动算 PLL
4. **Pinout** 点引脚选功能（例如 PC13 → `GPIO_Output`）

然后 `Ctrl+S`，问是否生成代码 → Yes。

| 配置项 | 本课的值 | 配错的现象 |
| --- | --- | --- |
| SYS Debug | `Serial Wire` | 不配：第二次下载报 "no target" |
| RCC HSE | `Crystal` | 不配：跑内部 8MHz，串口乱码、定时器差 9 倍 |
| HCLK | `72` MHz | 填 72 但 HSE 没配：CubeMX 红字报错、无法生成代码（HSI 最高只能到 64MHz） |
| 引脚模式 | 按用途选 | PC13 选成 `GPIO_Input`：灯永远不亮 |

---

## 3. 目录结构：哪些能改、哪些不能碰

```
stm32_led\
├─ Core\
│  ├─ Inc\         main.h、gpio.h、stm32f1xx_hal_conf.h
│  ├─ Src\         main.c、gpio.c、stm32f1xx_it.c
│  └─ Startup\     启动文件（汇编）
├─ Drivers\        HAL 库 + CMSIS（ST 生成，别手改）
├─ Hardware\       ← 你写的驱动：led.c/h、key.c/h
├─ App\            ← 你写的业务：blink.c/h
├─ stm32_led.ioc   配置存档
└─ STM32F103C8TX_FLASH.ld   链接脚本
```

三条硬规矩：

1. **`Core\`、`Drivers\` 不改名**——CubeMX 重新生成会按这两个名字找。
2. **自己的代码不放 `Core\Src`**——虽然不一定会被删，但重新生成时容易和你同名冲突。
3. **`build\`、`Debug\` 不进 Git**——那是编译产物。

---

## 4. 新建文件：五步（和 Keil 的差别在这）

| 步骤 | 操作 |
| --- | --- |
| 1 | 在 Project Explorer 里右键 `Hardware` 文件夹 → `New → Source File`（或 `Header File`） |
| 2 | 文件名填 `led.c`，Finish |
| 3 | **不需要**手动"加入工程"——CubeIDE 会自动编译工程目录下的 `.c` |
| 4 | 加头文件路径：右键工程 → `Properties → C/C++ Build → Settings → MCU GCC Compiler`（新版叫 `MCU/MPU GCC Compiler`）→ `Include paths`，添加 `../Hardware`、`../App`（若工程用 `Hardware/Inc/*.h` 的分层布局，就加 `../Hardware/Inc`、`../App/Inc`，路径要和实际放 `.h` 的目录一一对应）。<br>这些路径是**相对 `Debug/` 构建目录**解析的，所以从 `..` 开始；别改成 `D:\...` 这类绝对路径 |
| 5 | 写代码，`Ctrl+B` 编译 |

::: warn 和 Keil 最容易混的一点
- **Keil**：新建的 `.c` 必须右键 Group → `Add Existing Files`，否则不编译。
- **CubeIDE**：工程目录里的 `.c` **自动**参与编译；但**头文件路径必须手动加**，否则 `No such file or directory`。

所以从 Keil 转过来的人常常"文件放进工程目录就能编译"，却卡在头文件路径上。
:::

---

## 5. 工程属性对照表（Keil 魔术棒 ↔ CubeIDE）

| 要改什么 | Keil 在哪 | CubeIDE 在哪 |
| --- | --- | --- |
| 头文件路径 | 魔术棒 → C/C++ → Include Paths | Properties → C/C++ Build → Settings → Include paths |
| 宏定义 | 魔术棒 → C/C++ → Define | 同上 → Preprocessor → Defined symbols |
| 优化等级 | 魔术棒 → C/C++ → Optimization | 同上 → Optimization |
| 输出 hex | 魔术棒 → Output → Create HEX | Properties → C/C++ Build → Settings → `MCU Post build outputs`（新版 `MCU/MPU Post build outputs`） |
| 调试器 | 魔术棒 → Debug | `Run → Debug Configurations → Debugger` |
| 下载后复位运行 | 魔术棒 → Utilities | Debug Configurations → Startup |

---

## 6. 编译、下载、调试

| 动作 | 快捷键 | 看哪里 |
| --- | --- | --- |
| 编译 | `Ctrl+B` | Console 最后一行 `Build Finished` |
| 下载 | 工具栏绿三角 / `Run` | Console 出现 `Download verified successfully` |
| 调试 | 虫子图标 / `F11` | 停在 `main()` 第一行 |
| 单步跳过 | `F6` | 逐行执行，不进函数 |
| 单步进入 | `F5` | 进入函数内部 |
| 继续 | `F8` | 跑到下一个断点 |
| 看变量 | `Window → Show View → Variables` | 断点时实时显示 |
| 看寄存器 | `Window → Show View → Registers` | 直接看 `GPIOB->ODR` 等 |

::: note 断点相关的两个常见问题（不是一回事）
1. **断点打不上、或者显示成灰色**：这一行被优化掉了，或者根本没进调试模式（还在运行模式）。改优化等级为 `-O0`，再用虫子图标启动调试。
2. **断点停了，但变量显示 `<optimized out>`**：变量被优化掉了。给这个变量加 `volatile`，或临时把优化改成 `-O0`。
:::

---

## 6.1 代码逐行讲：CubeMX 生成的初始化到底做了什么

你在 `.ioc` 里点的每一脚，最后都会变成 `Core\Src\gpio.c` 里的 `MX_GPIO_Init()`。以 PC13 输出为例，展开成寄存器动作就是：

| 生成的调用 | 实际动作 | 对应寄存器 |
| --- | --- | --- |
| `__HAL_RCC_GPIOC_CLK_ENABLE()` | GPIOC 时钟位置 1 | `RCC->APB2ENR` bit4 |
| `HAL_GPIO_Init(GPIOC, &GPIO_InitStruct)` | 算出 PC13 在 CRH 的 bit20～23，写入模式 | `GPIOC->CRH` |
| `HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET)` | 置位或复位 | `GPIOC->BSRR` / `BRR` |

`GPIO_InitStruct` 四个字段，和寄存器是硬对应：

```c
GPIO_InitStruct.Pin   = GPIO_PIN_13;      /* 哪一脚 */
GPIO_InitStruct.Mode  = GPIO_MODE_OUTPUT_PP;  /* CNF=00 推挽 */
GPIO_InitStruct.Pull  = GPIO_NOPULL;      /* 输出模式下无意义 */
GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;  /* MODE=10 → 2MHz */
HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);
```

三个容易被忽略的点：

1. **`Mode` 决定 CNF/MODE**：`OUTPUT_PP` = 推挽（0x3/0x2），`OUTPUT_OD` = 开漏（0x7/0x6），`INPUT` + `Pull` 决定上拉/下拉还是浮空。
2. **`Speed` 不是信号频率**：它是输出级翻转斜率档位（Low 2MHz / Medium 10MHz / High 50MHz），点灯用 Low 就够。
3. **`HAL_GPIO_WritePin` 写的是 BSRR/BRR**，不是 `ODR |=`，所以不会影响同端口其他引脚。

`main.c` 的调用顺序也是固定的，顺序错了会出问题：

```c
HAL_Init();              /* 1. 开 Flash 预取、配 SysTick、设 NVIC 分组 */
SystemClock_Config();    /* 2. 配 72MHz，之后才有正确的延时和串口 */
MX_GPIO_Init();          /* 3. 配引脚（时钟已在里面开） */
/* USER CODE BEGIN 2 */
LED_Init();              /* 4. 你的驱动 */
```

若把 `MX_GPIO_Init()` 写在 `SystemClock_Config()` 之前，GPIO 本身还能配（GPIO 不依赖 72MHz），但任何依赖系统时钟的初始化（串口、定时器）都会算错。

---

## 7. 改了 `.ioc` 会怎样

CubeMX 重新生成时，只会保留每个 `USER CODE BEGIN` 与对应 `USER CODE END` **之间**的代码，`main.c` 里至少有五处：

```c
/* USER CODE BEGIN 0 */    /* USER CODE BEGIN 2 */    /* USER CODE BEGIN WHILE */
/* 全局变量、函数原型 */    /* 初始化之后、主循环之前 */   /* while(1) 里的内容 */
/* USER CODE END 0 */      /* USER CODE END 2 */      /* USER CODE END WHILE */
```
还有 `USER CODE BEGIN 1`（`main` 开头、`HAL_Init` 之前）和 `USER CODE BEGIN 3`（`while(1)` 循环体末尾，放每轮循环执行的代码）。

**写在 `USER CODE` 区外面的代码会被覆盖**。所以规矩是：

- 所有自己写的东西，要么放进 `USER CODE` 区，要么**放到 `Hardware\`、`App\` 的独立文件里**；
- 后者更稳：`.ioc` 怎么改都动不到你的文件。

这也是本课程一直让你把驱动和业务拆出去的真正原因。

---

## 8. 工作中怎么组织一个工程

| 规矩 | 做法 | 为什么 |
| --- | --- | --- |
| 命名 | 全小写 + 下划线：`stm32_env_monitor` | 跨平台（Linux 区分大小写）、命令行友好 |
| 一个外设一对文件 | `led.c/led.h`、`key.c/key.h` | 改一个外设不用翻两千行 |
| 业务单独一层 | `App\app_xxx.c` | 需求变了只改 App，驱动不动 |
| 提交什么 | `.ioc`、`Core\`、`Hardware\`、`App\`、`.ld` | 别人拿到能复现工程 |
| 不提交什么 | `build\`、`Debug\` | 编译产物，一般几十 MB，带调试符号可上百 MB |
| 每次提交 | 一句话说清"改了什么、为什么" | 出问题能回溯 |
| 交付前 | 打开 `.ioc` 触发一次代码生成（不必真改配置），确认还能编译 | 防止"只有你电脑能编译" |

`.metadata\` 不用管：它是 CubeIDE 的工作空间配置，本来就在工程目录外面。

::: note 代码评审最常被问的三件事
1. 这个函数在中断里被调用吗？在中断里就不能有 `HAL_Delay`。
2. 这个全局变量中断和主循环都用吗？用了就必须 `volatile`。
3. 这个 `while` 等标志的循环，有没有超时退出？没有就是死等的隐患。
:::

---

## 9. 踩坑会看到什么

| 现象 | 最可能的原因 | 怎么解决 |
| --- | --- | --- |
| `Undefined symbol LED_Init` | 函数名拼错 / `led.c` 没保存 / 没编译 | 先确认文件在工程目录里，再 `Ctrl+B` 全量编译 |
| `fatal error: led.h: No such file` | Include paths 没加 `../Hardware` | Properties 里补路径 |
| 改了 `.ioc` 后代码消失 | 写在了 `USER CODE` 区外 | 从 Git 恢复，写到 `Hardware\` |
| `No ST-LINK detected` | USB 没插好 / 驱动没装 / 被别的软件占用 | 换口、装驱动、关掉 Keil |
| 下载一次后连不上 | SYS Debug 没选 `Serial Wire` | 按住复位 → 点下载 → 出现连接成功提示后松开复位，再改配置 |
| 断点灰的、打不上 | 优化等级高 / 没进调试模式 | 改 `-O0`，用虫子图标启动 |
| 链接时报 `region FLASH overflowed` | Flash 超 64KB | 看 `.map` 文件，砍掉没用的大数组/字库 |
| 程序跑飞、HardFault | 栈溢出 / 野指针 / 中断里延时 | 看 `Registers` 里的 PC/LR，定位出错函数 |

---

## 10. 练习

::: exercise 练习 1：加一个 LED 驱动
在 CubeIDE 里新建 `Hardware\led.c` 和 `led.h`，需要几步？哪一步最容易漏？
:::
::: answer
四步：
1. 右键 `Hardware` 文件夹 → New → Source File，写 `led.c`；
2. 同样方式建 `led.h`；
3. Properties → Include paths 加 `../Hardware`（分层布局则是 `../Hardware/Inc`，**最容易漏**）；
4. `Ctrl+B` 编译。

CubeIDE 不需要"把文件加进组"，这是和 Keil 最大的不同。
:::

::: exercise 练习 2：为什么不用 CubeMX 生成 LED 初始化
CubeMX 里点 PC13 为 `GPIO_Output` 就已经生成了初始化，为什么还要自己写 `LED_Init`？
:::
::: answer
两种都行，但本课程选自己写，原因有三：

1. **业务语义**：`LED_Init()` 比 `MX_GPIO_Init()` 更清楚"这是点灯用的"；
2. **可移植**：换引脚只改 `led.c` 一处，不碰 `.ioc`；
3. **可测试**：驱动层能单独复用、单独看。

CubeMX 生成的 `MX_GPIO_Init` 适合"一次性引脚配置"，驱动层适合"这个外设以后还要改"。
:::

::: exercise 练习 3：提交前检查清单
把工程发给同事前，要确认哪三件事？
:::
::: answer
1. `.ioc` 是最新的，且**别人重新生成后能编译**；
2. `build\`、`Debug\` 没有被提交（`.gitignore` 里排除）；
3. 代码里没有写死本机路径（比如 `D:\我的工程\...`）。
:::

::: selfcheck 自检
- [ ] 我能不看笔记，从零建出一个 F103C8T6 的 CubeIDE 工程
- [ ] 我知道 SYS Debug 必须选 Serial Wire，否则第二次下载会连不上
- [ ] 我知道 CubeIDE 不用手动加 `.c`，但必须加 Include paths
- [ ] 我知道 `USER CODE` 区外的代码会被 CubeMX 覆盖
- [ ] 我能说清工作中哪些文件要提交、哪些不要
- [ ] 我看到 `Undefined symbol` / `No such file` 能分别定位
:::
