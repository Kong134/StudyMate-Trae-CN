---
node: s14b
title: SPI 与 W25Q64（标准库版）：把数据存进 Flash
type: practice
duration: 110
---

## 这一课要解决的问题

::: goal
读完并动手做完，你能：用六根线接好 W25Q64；读出芯片 ID 确认通信成功；擦除、写入、读回一段数据并比对；看到全 FF、ID 不对、写进去读不出来时，知道分别查哪一步。
:::

::: note 这一课不需要配合视频
原理（寄存器与时序）、接线、每个函数的寄存器动作、每行代码的作用，本课全部写到。看不懂的地方直接在本课里找，不用去对视频。
:::

先看四个现象：

- 读出来的 ID 全是 `FF`——MISO 没接、CS 没拉低，或者芯片没供电。
- ID 读到了，但读数据全是 `FF`——地址发错，或者这块区域还没擦除。
- 写进去读不出来——忘了"写使能"，或者没等擦除完成。
- 只能读到第一个字节，后面全是 `FF`——CS 中途被拉高了。

---

## 1. SPI 凭什么比 I2C 快

| | I2C | SPI |
| --- | --- | --- |
| 线数 | 2 根（SCL/SDA）+ 上拉 | 4 根（SCK/MOSI/MISO/CS） |
| 电气 | 开漏，靠上拉拉高，慢 | 推挽，能主动驱动高低，快 |
| 应答 | 每个字节要 ACK | **没有应答**，发出去就发 |
| 双工 | 半双工 | **全双工**（发的同时能收） |
| 多设备 | 靠地址区分 | 靠 **CS 片选**：拉低谁，谁听话 |

四根线的分工：

| 线 | 方向 | 作用 |
| --- | --- | --- |
| `SCK` | 主机 → 从机 | 时钟，节奏由主机定 |
| `MOSI` | 主机 → 从机 | 主机发数据（Master Out） |
| `MISO` | 从机 → 主机 | 主机收数据（Master In） |
| `CS` | 主机 → 从机 | 片选，**低电平有效** |

::: warn SPI 没有"应答"，所以错不错你不知道
I2C 从机不回 ACK，程序能立刻发现。SPI 没有这个机制：线接反、芯片没响应，你收到的就是 `0xFF`（MISO 被上拉），**看起来像"数据"**。

所以 SPI 调试第一件事永远是：**读 ID**。ID 对了，说明线、模式、时钟全对；ID 不对，别急着读写数据。
:::

### 1.1 SPI1 挂在 APB2 上：9MHz 的时钟从哪来

SPI1 是**挂在 APB2 总线上的外设**，和 GPIOA 同一条总线：

| 外设 | 挂在 | 总线频率（本课工程） | 使能位 |
| --- | --- | --- | --- |
| GPIOA | APB2 | 72MHz | `RCC_APB2ENR` bit2 |
| SPI1 | APB2 | 72MHz | `RCC_APB2ENR` bit12 |
| SPI2 | APB1 | 36MHz | `RCC_APB1ENR` bit14 |

所以初始化里那一句 `RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA | RCC_APB2Periph_SPI1, ENABLE);` 同时打开了两个时钟，等价于：

```c
RCC->APB2ENR |= (1 << 2) | (1 << 12);   /* bit2 = GPIOA，bit12 = SPI1 */
```

SPI1 的 SCK 就是把这 72MHz 按 `CR1` 里的 `BR[2:0]` 分频得到的（换算见 2.2）。注意 SPI2 挂在 APB1 上只有 36MHz，同样的分频系数，SPI2 的速度是 SPI1 的一半——换外设时别忘了这一点。

### 1.2 三个寄存器就够：CR1、CR2、SR

SPI 外设内部寄存器不少，但真正决定"能不能通信"的只有三个：

| 寄存器 | 全名 | 你关心的位 | 忘了会怎样 |
| --- | --- | --- | --- |
| `SPI1->CR1` | 控制寄存器 1 | `CPHA`(bit0)、`CPOL`(bit1)、`MSTR`(bit2) 主机、`BR[2:0]`(bit5:3) 分频、`SPE`(bit6) 使能、`LSBFIRST`(bit7) 位序、`SSI`(bit8)、`SSM`(bit9)、`DFF`(bit11) 8/16 位 | `SPE=0`：SCK 一根沿都不动，写进 `DR` 的数据没人搬，读回全 `FF` |
| `SPI1->CR2` | 控制寄存器 2 | `SSOE`(bit2)、`ERRIE`(bit5)、`RXNEIE`(bit6)、`TXEIE`(bit7)、`RXDMAEN`(bit0)、`TXDMAEN`(bit1) | 本课轮询，全用默认 0；若误开 `TXEIE` 却没写中断函数，会跑进默认的死循环 |
| `SPI1->SR` | 状态寄存器 | 只读：`RXNE`(bit0) 收到数据、`TXE`(bit1) 发送区空、`BSY`(bit7) 正在移位 | 不看 `TXE` 就写：覆盖上一个字节；不看 `RXNE` 就读：读到旧值 |

一句话记法：**CR1 决定"怎么发"，SR 告诉你"发到哪一步了"，DR 是数据进出的那扇门。**

### 1.3 全双工的本质：发一个字节的同时收一个字节

SPI 内部是一条**8 位移位寄存器**，链在 MOSI 和 MISO 之间。SCK 每来一个脉冲，主机移出一位到 MOSI，同时从 MISO 移入一位：

```
主机移位寄存器 [b7 b6 b5 b4 b3 b2 b1 b0]
                 │  ← 每来一个 SCK 沿整体移一位
                 ├──→ MOSI ──→ 从机
                 └──← MISO ←── 从机
```

两个必须记住的推论：

1. **"发送"和"接收"是同一个动作**。`SPI1_SwapByte(0xFF)` 里，硬件既把 `0xFF` 推出去，也把 MISO 上那 8 位收进接收寄存器——**返回值就是收进来的字节**，这也是函数名叫 `Swap` 而不是 `Send` 的原因。
2. **想收 N 个字节，就必须发 N 个字节**。不发，SCK 就不打脉冲，从机一位都送不出来。这就是读数据时要发"哑字节"（dummy byte）的原因。读 Flash 时 MOSI 上发什么芯片根本不看，惯例发 `0xFF`（MOSI 全程高电平，示波器上最干净）。

---

## 2. 四种模式：CPOL 和 CPHA

- **CPOL**：时钟空闲时是高还是低（0 = 空闲低，1 = 空闲高）
- **CPHA**：在第一个边沿采样还是第二个边沿采样（0 = 第一个，1 = 第二个）

| 模式 | CPOL | CPHA | 空闲电平 | 采样边沿 |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 低 | 上升沿 |
| 1 | 0 | 1 | 低 | 下降沿 |
| 2 | 1 | 0 | 高 | 下降沿 |
| 3 | 1 | 1 | 高 | 上升沿 |

**W25Q64 支持模式 0 和模式 3**，本课用模式 0。

::: note 模式配错会怎样
数据整体**错一位**。现象很有特点：读 ID 得到 `DE 80 2E` 这类"看起来像但不对"的值，或者读出 `FF`。改模式（CPOL/CPHA 四个组合）试一遍就知道对不对——这也是为什么先读 ID。
:::

### 2.1 四种模式只是 CPOL/CPHA 的两个二值组合

CPOL 一个位、CPHA 一个位，2 × 2 = **4 种组合**，没有第五种。关键在于"采样沿"和"移出沿"永远是**交替**的：

- **CPHA = 0**：第一个边沿采样、第二个边沿移出下一位；
- **CPHA = 1**：第一个边沿移出、第二个边沿采样。

| 模式 | CPOL | CPHA | 空闲电平 | 第一个边沿 | 采样沿 |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 低 | 上升 | **上升（第 1 个）** |
| 1 | 0 | 1 | 低 | 上升 | 下降（第 2 个） |
| 2 | 1 | 0 | 高 | 下降 | 下降（第 1 个） |
| 3 | 1 | 1 | 高 | 下降 | **上升（第 2 个）** |

W25Q64 手册写明支持**模式 0 和模式 3**。这两种模式有个共同点：**都在 SCK 的上升沿采样输入、下降沿移出数据**（模式 0 的上升沿是第 1 个沿，模式 3 的上升沿是第 2 个沿）。模式 1、2 的采样沿是 SCK 的下降沿，和 W25Q64 的采样时序对不上，所以 Flash 不保证支持。

所以模式配错的现象不是"完全没反应"，而是**位对齐错了一拍**——ID 会读成 `DE 80 2E` 这种"看着像但差值"的乱码，或者整字节变成 `FF`/`00`。

### 2.2 分频：72MHz 怎么变成 9MHz

SCK 频率 = APB2 频率 ÷ 分频系数；分频系数由 `CR1` 的 `BR[2:0]` 三位决定，硬件只提供 8 档（都是 2 的幂）：

| `BR[2:0]` | 标准库宏 | 分频 | SCK（APB2 = 72MHz） |
| --- | --- | --- | --- |
| `000` | `SPI_BaudRatePrescaler_2` | /2 | 36MHz |
| `001` | `SPI_BaudRatePrescaler_4` | /4 | 18MHz |
| `010` | `SPI_BaudRatePrescaler_8` | **/8** | **9MHz（本课）** |
| `011` | `SPI_BaudRatePrescaler_16` | /16 | 4.5MHz |
| `100` | `SPI_BaudRatePrescaler_32` | /32 | 2.25MHz |
| `101` | `SPI_BaudRatePrescaler_64` | /64 | 1.125MHz |
| `110` | `SPI_BaudRatePrescaler_128` | /128 | 562.5kHz |
| `111` | `SPI_BaudRatePrescaler_256` | /256 | 281.25kHz |

算一下本课：72MHz ÷ 8 = **9MHz**，一个 SCK 周期约 111ns，一个字节 8 拍约 0.89µs。

为什么不用最快的 36MHz？三个原因：

1. W25Q64 的普通读指令 `0x03` 手册上限 **50MHz**（快速读 `0x0B` 才能上 100MHz 以上），9MHz 只用了一成多，余量充足；
2. 面包板 + 杜邦线的分布电容和串扰，跑 20MHz 以上时波形已经明显变形，会出现"偶发读错"这种最难查的间歇故障；
3. 一次页编程要等 0.7ms、一次擦除要等 45ms，那是芯片内部的高压操作时间，**和 SCK 快慢无关**——把 SCK 从 9MHz 提到 18MHz，整体写入速度几乎不变。所以教学板一律先用 9MHz 把通信跑通，提速留到 PCB 上再说。

---

## 3. 接线：六根线

<svg class="diagram" viewBox="0 0 460 260" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="W25Q64 接线：CS 接 PA4，CLK 接 PA5，DO 接 PA6，DI 接 PA7">
  <rect class="box" x="8" y="8" width="444" height="244" rx="12"/>
  <text class="label" x="20" y="34" font-size="14">W25Q64：3.3V / GND / PA4 / PA5 / PA6 / PA7</text>

  <rect class="box" x="16" y="52" width="132" height="160" rx="8"/>
  <text class="label" x="82" y="74" font-size="12" text-anchor="middle">STM32</text>
  <text class="sub" x="26" y="100" font-size="11">PA4（CS）</text>
  <text class="sub" x="26" y="126" font-size="11">PA5（SCK）</text>
  <text class="sub" x="26" y="152" font-size="11">PA6（MISO）</text>
  <text class="sub" x="26" y="178" font-size="11">PA7（MOSI）</text>
  <text class="sub" x="26" y="204" font-size="11">3.3V / GND</text>

  <rect class="box" x="300" y="52" width="140" height="160" rx="8"/>
  <text class="label" x="370" y="74" font-size="12" text-anchor="middle">W25Q64</text>
  <text class="sub" x="312" y="100" font-size="11">CS</text>
  <text class="sub" x="312" y="126" font-size="11">CLK</text>
  <text class="sub" x="312" y="152" font-size="11">DO</text>
  <text class="sub" x="312" y="178" font-size="11">DI</text>
  <text class="sub" x="312" y="204" font-size="11">VCC / GND</text>

  <line stroke="#2c3e50" x1="148" y1="96" x2="300" y2="96"/>
  <line stroke="#2c3e50" x1="148" y1="122" x2="300" y2="122"/>
  <line stroke="#2c3e50" x1="148" y1="148" x2="300" y2="148"/>
  <line stroke="#2c3e50" x1="148" y1="174" x2="300" y2="174"/>

  <text class="sub" x="16" y="232" font-size="11">DO 是芯片的数据输出，接主机 MISO（PA6）；DI 是芯片输入，接 MOSI（PA7）</text>
</svg>

::: note 接线 6 步
1. 模块 **VCC** → **3.3V**（W25Q64 是 3.3V 器件，接 5V 会烧）；
2. 模块 **GND** → **GND**；
3. 模块 **CS** → **PA4**（软件控制，拉低选中）；
4. 模块 **CLK** → **PA5**；
5. 模块 **DO** → **PA6**（DO 是芯片的数据输出，接主机 MISO）；
6. 模块 **DI** → **PA7**（DI 是芯片的数据输入，接主机 MOSI）。

如果模块上还有 **WP（写保护）** 和 **HOLD** 两个脚，都接 3.3V（不接的话写不进、或读一半停）。
:::

::: warn 接错会看到什么
- **DO/DI 接反**：读 ID 得 `FF FF FF`，或读回全 0。
- **VCC 接 5V**：芯片发热、ID 读不出，严重会永久损坏。
- **CS 不接 / 悬空**：读出随机值，因为芯片分不清什么时候该听话。
- **WP/HOLD 悬空**：能读不能写，或读到一半中断。
:::

---

## 4. 配置表：每个参数配错会怎样

| 配置项 | 本课的值 | 为什么 | 配错的现象 |
| --- | --- | --- | --- |
| `SPI_Mode` | `Master` | 板子当主机，芯片当从机 | 选 `Slave`：SCK 不动，通信完全没反应 |
| `SPI_DataSize` | `8b` | 一个字节一交换 | 改 16b：数据错位 |
| `SPI_CPOL` / `SPI_CPHA` | `Low` / `1Edge`（模式 0） | W25Q64 支持模式 0/3 | 错一位，ID 读成乱码 |
| `SPI_NSS` | `Soft` | CS 用普通 GPIO 手动控制 | 选 `Hard`：CS 被外设占用，你拉不动 |
| `SPI_BaudRatePrescaler` | `8`（72/8=9MHz） | W25Q64 读操作支持到 50MHz，9MHz 很安全 | 太快：偶发读错；太慢：只是慢，不出错 |
| `SPI_FirstBit` | `MSB` | SPI 标准高位先出 | `LSB`：每个字节位序颠倒，ID 变成 `F7 02 E8` 之类 |
| PA5/PA7 模式 | `AF_PP` | 时钟和数据由 SPI 外设驱动 | 写成普通输出：时钟不动 |
| PA6 模式 | `IPU` | 接收脚空闲要高 | 配成输出：和芯片对顶 |
| PA4 模式 | `Out_PP` | CS 由软件拉 | 配成 `AF_PP`：被 SPI 抢走 |
| `SPI_Cmd` | `ENABLE` | 不使能，外设不工作 | 完全没反应 |

### 4.1 W25Q64 的内部结构：页和扇区

容量 64Mbit = **8MB** = 8,388,608 字节，按三层组织：

| 单位 | 大小 | 数量 | 用来做什么 |
| --- | --- | --- | --- |
| 页（Page） | **256 字节** | 32768 页 | 一次"页编程"最多写一页 |
| 扇区（Sector） | **4KB** = 16 页 | 2048 个 | **擦除的最小单位** |
| 块（Block） | 64KB = 16 扇区 | 128 个 | 也可以整块擦，本课不用 |

三条硬规则，全部来自这张表：

1. **写的最小单位是一次一页（≤256 字节）**。一次页编程超过 256 字节，芯片内部地址不会进位到下一页，而是在本页内**绕回页首**，把这一页开头的数据覆盖掉。想写 300 字节必须由软件拆成两次（见练习 2）。
2. **擦的最小单位是一个 4KB 扇区**。哪怕只想改一个字节，也要付掉 4KB 的擦除代价和时间。
3. **写之前必须先擦**（见 4.3）。

### 4.2 六条指令：本课的代码就是这六条

| 指令 | 名字 | 后面跟什么 | 谁在调用它 |
| --- | --- | --- | --- |
| `0x9F` | 读 JEDEC ID | 不跟参数，连读 3 字节 | `W25Q64_ReadID` |
| `0x06` | 写使能 | 不跟参数 | 每次写 / 擦之前 |
| `0x05` | 读状态寄存器 1 | 不跟参数，可连读 | `W25Q64_WaitBusy` |
| `0x20` | 扇区擦除（4KB） | 24 位地址 | `W25Q64_SectorErase` |
| `0x02` | 页编程（≤256 字节） | 24 位地址 + 数据 | `W25Q64_PageProgram` |
| `0x03` | 读数据 | 24 位地址，然后一直读 | `W25Q64_ReadData` |

三个细节：

- **地址永远是 24 位、高位先发**。8MB 要 23 位地址，所以发 3 个字节，分别取 `addr >> 16`、`addr >> 8`、`addr` 的低 8 位。
- **状态寄存器 1 的 bit0 是 `BUSY`**。擦除/编程期间它一直是 1，此时芯片除了"读状态"什么都不接受。`0x05` 之后可以连续读，只要 CS 保持低，一直问到 `BUSY = 0`。
- **`0x05` 读回的值里还有 `WEL`（写使能锁存位）在 bit1**。它和 `BUSY` 只差一位，写错掩码（`& 0x02` 而不是 `& 0x01`）程序照样能编译、能跑：擦写期间 WEL 碰巧也是 1，看起来也在等，但它不是忙闲标志——WEL 本来就为 0 时会立刻退出，WEL 卡在 1 时又会死等，判断忙闲必须用 bit0 `BUSY`。

### 4.3 为什么写之前必须擦

Flash 的存储单元是浮栅 MOS 管，物理上只能做两件事：

- **编程（写）**：把电子注入浮栅，把某一位从 `1` 变成 `0`；
- **擦除**：把电子抽走，把一个扇区整体从 `0` 变回 `1`。

**没有"单独把 0 变回 1"的操作**。所以：

- 目标区域是全新（擦过）的，里面全是 `0xFF`，想写什么写什么；
- 目标区域已经写过，新数据只是把更多的 `1` 变成 `0`，最终结果是**新旧数据按位与**，读回来就是乱码。

现象特别有迷惑性：程序不报错，`WaitBusy` 也正常返回，就是读回来的数据不对。这就是本课自检里必须先 `SectorErase(0x000000)` 再 `PageProgram` 的原因。

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `spi.h`、`spi.c` | `Hardware\` | SPI1 初始化 + 一个字节交换 |
| `w25q64.h`、`w25q64.c` | `Hardware\` | 读 ID、读数据、擦除、页编程、自检 |
| `led.c/.h`、`delay.c/.h` | `Hardware\` / `System\` | 用于显示自检结果，s3b/s2b 已建（本课下方给全） |
| `main.c` | `User\` | 自检：成功常亮，失败闪灯 |

::: warn 本课新用到的库文件：`stm32f10x_spi.c`
本课的 `SPI_Init`、`SPI_Cmd`、`SPI_I2S_SendData`、`SPI_I2S_ReceiveData` 都在 `stm32f10x_spi.c` 里。右键 `Library` 组 → `Add Existing Files` 把它挂进去，否则编译能过、链接报 `Undefined symbol SPI_Init`。
:::

---

## 6. 完整代码

**文件：`Hardware\spi.h`**

```c
#ifndef __SPI_H
#define __SPI_H

#include "stm32f10x.h"

void    SPI1_Init(void);
uint8_t SPI1_SwapByte(uint8_t byte);   /* 发一个字节，同时收一个字节 */

#endif
```

**文件：`Hardware\spi.c`**

```c
#include "spi.h"

void SPI1_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;
    SPI_InitTypeDef  SPI_InitStructure;

    /* SPI1 和 GPIOA 都在 APB2 */
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA | RCC_APB2Periph_SPI1, ENABLE);

    /* PA5 = SCK、PA7 = MOSI：复用推挽，交给 SPI1 */
    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_AF_PP;
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_5 | GPIO_Pin_7;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    /* PA6 = MISO：上拉输入，空闲为高 */
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_6;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    /* PA4 = CS：普通推挽，软件控制，默认拉高（不选中） */
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_4;
    GPIO_Init(GPIOA, &GPIO_InitStructure);
    GPIO_SetBits(GPIOA, GPIO_Pin_4);

    /* 模式 0：空闲低、第一个边沿采样；9MHz；8 位；软件片选 */
    SPI_InitStructure.SPI_Direction         = SPI_Direction_2Lines_FullDuplex;
    SPI_InitStructure.SPI_Mode              = SPI_Mode_Master;
    SPI_InitStructure.SPI_DataSize          = SPI_DataSize_8b;
    SPI_InitStructure.SPI_CPOL              = SPI_CPOL_Low;
    SPI_InitStructure.SPI_CPHA              = SPI_CPHA_1Edge;
    SPI_InitStructure.SPI_NSS               = SPI_NSS_Soft;
    SPI_InitStructure.SPI_BaudRatePrescaler = SPI_BaudRatePrescaler_8;  /* 72MHz/8 = 9MHz */
    SPI_InitStructure.SPI_FirstBit          = SPI_FirstBit_MSB;
    SPI_InitStructure.SPI_CRCPolynomial     = 7;
    SPI_Init(SPI1, &SPI_InitStructure);

    SPI_Cmd(SPI1, ENABLE);
}

uint8_t SPI1_SwapByte(uint8_t byte)
{
    /* 等发送区空 → 写数据 → 等接收区有数据 → 读走 */
    while (SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_TXE) == RESET)
    {
    }
    SPI_I2S_SendData(SPI1, byte);

    while (SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_RXNE) == RESET)
    {
    }
    return (uint8_t)SPI_I2S_ReceiveData(SPI1);
}
```

**文件：`Hardware\w25q64.h`**

```c
#ifndef __W25Q64_H
#define __W25Q64_H

#include "stm32f10x.h"

void    W25Q64_Init(void);
void    W25Q64_ReadID(uint8_t *mid, uint16_t *did);
void    W25Q64_ReadData(uint32_t addr, uint8_t *buf, uint16_t len);
void    W25Q64_SectorErase(uint32_t addr);                        /* 擦 4KB */
void    W25Q64_PageProgram(uint32_t addr, const uint8_t *buf, uint16_t len); /* 最多 256 字节 */
uint8_t W25Q64_SelfTest(void);                                    /* 返回 0 = 通过 */

#endif
```

**文件：`Hardware\w25q64.c`**

```c
#include "w25q64.h"
#include "spi.h"

#define CS_LOW()   GPIO_ResetBits(GPIOA, GPIO_Pin_4)
#define CS_HIGH()  GPIO_SetBits(GPIOA, GPIO_Pin_4)

static void W25Q64_WriteEnable(void)
{
    CS_LOW();
    SPI1_SwapByte(0x06);      /* 写使能：不发这个，后面写/擦全无效 */
    CS_HIGH();
}

static void W25Q64_WaitBusy(void)
{
    CS_LOW();
    SPI1_SwapByte(0x05);      /* 读状态寄存器 1 */
    while (SPI1_SwapByte(0xFF) & 0x01)   /* bit0 = BUSY */
    {
    }
    CS_HIGH();
}

void W25Q64_Init(void)
{
    SPI1_Init();
}

void W25Q64_ReadID(uint8_t *mid, uint16_t *did)
{
    CS_LOW();
    SPI1_SwapByte(0x9F);                              /* 读 ID 命令 */
    *mid  = SPI1_SwapByte(0xFF);                      /* 厂商 ID：Winbond = 0xEF */
    *did  = (uint16_t)(SPI1_SwapByte(0xFF) << 8);     /* 高字节 0x40 */
    *did |= SPI1_SwapByte(0xFF);                      /* 低字节 0x17 */
    CS_HIGH();
}

void W25Q64_ReadData(uint32_t addr, uint8_t *buf, uint16_t len)
{
    CS_LOW();
    SPI1_SwapByte(0x03);                              /* 读数据命令 */
    SPI1_SwapByte((uint8_t)(addr >> 16));             /* 24 位地址，高位先发 */
    SPI1_SwapByte((uint8_t)(addr >> 8));
    SPI1_SwapByte((uint8_t)addr);
    while (len-- > 0)
    {
        *buf = SPI1_SwapByte(0xFF);                   /* 发什么都行，收才是目的 */
        buf++;
    }
    CS_HIGH();                                        /* 必须最后才拉高 */
}

void W25Q64_SectorErase(uint32_t addr)
{
    W25Q64_WriteEnable();
    CS_LOW();
    SPI1_SwapByte(0x20);                              /* 扇区擦除（4KB） */
    SPI1_SwapByte((uint8_t)(addr >> 16));
    SPI1_SwapByte((uint8_t)(addr >> 8));
    SPI1_SwapByte((uint8_t)addr);
    CS_HIGH();
    W25Q64_WaitBusy();                                /* 擦除约 45ms，必须等 */
}

void W25Q64_PageProgram(uint32_t addr, const uint8_t *buf, uint16_t len)
{
    uint16_t i;

    if (len > 256) len = 256;                         /* 一次最多一页 */

    W25Q64_WriteEnable();
    CS_LOW();
    SPI1_SwapByte(0x02);                              /* 页编程 */
    SPI1_SwapByte((uint8_t)(addr >> 16));
    SPI1_SwapByte((uint8_t)(addr >> 8));
    SPI1_SwapByte((uint8_t)addr);
    for (i = 0; i < len; i++)
    {
        SPI1_SwapByte(buf[i]);
    }
    CS_HIGH();
    W25Q64_WaitBusy();                                /* 编程约 0.7ms，必须等 */
}

uint8_t W25Q64_SelfTest(void)
{
    uint8_t  mid;
    uint16_t did;
    uint8_t  write_buf[8] = { 'S', 'T', 'M', '3', '2', 'O', 'K', '!' };
    uint8_t  read_buf[8];
    uint8_t  i;

    W25Q64_ReadID(&mid, &did);
    if (mid != 0xEF)              /* 厂商 ID 不对，说明通信就没有成功 */
    {
        return 1;
    }

    W25Q64_SectorErase(0x000000);                     /* Flash 写前必须先擦 */
    W25Q64_PageProgram(0x000000, write_buf, 8);
    W25Q64_ReadData(0x000000, read_buf, 8);

    for (i = 0; i < 8; i++)
    {
        if (read_buf[i] != write_buf[i])
        {
            return 2;
        }
    }
    return 0;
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

    GPIO_ResetBits(GPIOB, GPIO_Pin_0);     /* 上电先灭 */
}

void LED_On(void)     { GPIO_SetBits(GPIOB, GPIO_Pin_0); }
void LED_Off(void)    { GPIO_ResetBits(GPIOB, GPIO_Pin_0); }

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

**文件：`System\delay.c`**（粗略延时，主频 72MHz）

```c
#include "delay.h"

void Delay_us(uint32_t us)
{
    uint32_t i;
    while (us-- > 0)
    {
        for (i = 0; i < 7; i++)     /* 7 次空循环 ≈ 1µs（与 s2b 的 delay.c 一致） */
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
#include "w25q64.h"
#include "led.h"
#include "delay.h"

int main(void)
{
    uint8_t result;

    LED_Init();
    W25Q64_Init();

    result = W25Q64_SelfTest();

    if (result == 0)
    {
        LED_On();              /* 常亮 = 擦除、写入、读回全部通过 */
    }
    else
    {
        while (1)              /* 闪灯 = 失败，闪得越快说明错得越早 */
        {
            LED_Toggle();
            Delay_ms(result == 1 ? 100 : 300);
        }
    }

    while (1)
    {
    }
}
```

::: note 为什么这样写（四个你可能想问的地方）
- **为什么读数据要发 `0xFF` 而不是 `0x00`？** SPI 是全双工，"发"和"收"同时发生。读的时候 MOSI 发什么芯片都不看，惯例发 `0xFF`：让 MOSI 保持高电平，最简单，示波器上也干净。
- **为什么写之前一定要擦除？** Flash 只能把 1 写成 0，不能把 0 写回 1。擦除是"整片变 1"，所以**写前必须擦**。已经写过的地址不擦直接写，读回来就是乱码。
- **为什么每次写/擦都要"写使能"？** 这是 W25Q64 的安全机制，每条写/擦命令前都要单独发一次 `0x06`，否则命令被忽略——现象是"程序不报错，但数据没变"。
- **为什么 `CS` 要一直在低电平？** CS 拉高代表"这一轮结束"，芯片会复位内部地址计数器。一次读 8 字节中间拉高，后 7 字节就废了。
:::

---

## 代码逐行讲：每个函数改了哪个寄存器

先看总表。**STM32 这一侧真正参与通信的只有 `CR1`、`SR`、`DR` 三个寄存器**，其余函数大多是在"发命令字节"，改的是 **W25Q64 芯片内部**的状态，不是 STM32 的寄存器——这一点先分清楚，后面才不会到处找"写数据的寄存器"。

| 函数 / 宏 | 一句话做什么 | 真正碰到的寄存器 |
| --- | --- | --- |
| `CS_LOW()` / `CS_HIGH()` | 把 PA4 拉低 / 拉高，选中 / 释放芯片 | `GPIOA->BRR` / `GPIOA->BSRR` |
| `SPI1_Init` | 开时钟、配 4 个引脚的 `CRL`、填 `CR1`（及 `I2SCFGR`/`CRCPR`）、置 `SPE` | `RCC->APB2ENR`、`GPIOA->CRL`、`SPI1->CR1`、`SPI1->I2SCFGR`、`SPI1->CRCPR` |
| `SPI1_SwapByte` | 等 `TXE` → 写 `DR` → 等 `RXNE` → 读 `DR` | `SPI1->SR`、`SPI1->DR` |
| `W25Q64_WriteEnable` | 发 `0x06`，置位芯片内部的写允许锁存位 | 芯片内部，STM32 侧无 |
| `W25Q64_WaitBusy` | 发 `0x05`，反复读状态直到 `BUSY = 0` | 同上 |
| `W25Q64_Init` | 只是调用 `SPI1_Init` | 同上（间接） |
| `W25Q64_ReadID` | 发 `0x9F`，连读 3 字节 | 无 |
| `W25Q64_ReadData` | 发 `0x03` + 24 位地址，再发 N 个 `0xFF` 收 N 字节 | 无 |
| `W25Q64_SectorErase` | 写使能 → `0x20` + 地址 → 等 `BUSY` | 无 |
| `W25Q64_PageProgram` | 写使能 → `0x02` + 地址 + 数据 → 等 `BUSY` | 无 |
| `W25Q64_SelfTest` | 读 ID → 擦 → 写 → 读 → 逐字节比对 | 无 |

### 第 1 句：`SPI1_Init` 第一行，一句话开了两个时钟

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA | RCC_APB2Periph_SPI1, ENABLE);
/* 等价于 */
RCC->APB2ENR |= (1 << 2) | (1 << 12);   /* bit2 = GPIOA，bit12 = SPI1 */
```

- 为什么用 `|=`：`APB2ENR` 里还挂着 AFIO、USART1、TIM1、ADC1 等使能位，直接赋值会把别的外设一起关掉。
- 漏掉 `RCC_APB2Periph_SPI1` 会怎样：GPIO 配好了、CS 也能拉低，但 `SPE` 写不进有效值，`SPI1_SwapByte` 的**第二个** `while`（等 `RXNE`）会永远转下去——因为 `SR` 复位值是 `TXE = 1`，第一个 `while` 直接通过，写进 `DR` 的数据却没人搬走。

### 第 2~4 句：三个 `GPIO_Init`，写的是 `GPIOA->CRL` 的不同 4 位

`CRL` 管 PA0~PA7，每脚 4 位：高 2 位 `CNF`、低 2 位 `MODE`，位置 = `脚号 × 4`。

| 引脚 | 角色 | `GPIO_Mode` | CNF MODE | 4 位值 | 落在 `CRL` 的哪几位 |
| --- | --- | --- | --- | --- | --- |
| PA5 | SCK | `GPIO_Mode_AF_PP` | `10` `11` | `0xB` | bit23:20 |
| PA7 | MOSI | `GPIO_Mode_AF_PP` | `10` `11` | `0xB` | bit31:28 |
| PA6 | MISO | `GPIO_Mode_IPU` | `10` `00` | `0x8` | bit27:24 |
| PA4 | CS | `GPIO_Mode_Out_PP` | `00` `11` | `0x3` | bit19:16 |

三个为什么：

- **PA5/PA7 必须是 `AF_PP`（复用推挽）**：只有复用模式才把引脚交给 SPI 外设驱动。配成普通 `Out_PP`，引脚由 `ODR` 驱动，SPI 自己产生的 SCK/MOSI 出不来，现象是"CS 拉低了，SCK 一动不动"。
- **PA6 必须是输入（本课用 `IPU` 上拉）**：它是数据流入方向。两边都配成输出，芯片的 DO 和 MCU 引脚会"对顶"，读回来恒为某个值。上拉的作用是没接芯片时读 `FF`，一眼能看出"线没接"。
- **PA4 必须是普通输出，不能是 `AF_PP`**：`AF_PP` 会让 `NSS` 接管这个脚，`GPIO_SetBits/ResetBits` 拉它没反应，芯片永远选不中，读 ID 得 `FF`。

三次 `GPIO_Init` 都是"读 `CRL` → 清掉那 4 位 → 写入新值 → 写回"，所以改 PA5 不会动到 PA6/PA7/PA4。

### 第 5 句：`SPI_Init` 到底往 `CR1` 里写了什么（`CR2` 保持默认）

结构体本身不碰硬件，它只是一张"配置清单"；真正写寄存器的是 `SPI_Init`：

| 结构体字段 | 本课的值 | 落到 `CR1` 的位 | 含义 |
| --- | --- | --- | --- |
| `SPI_Mode` | `SPI_Mode_Master` | `MSTR`(bit2) = 1；**这个宏的值 `0x0104` 本身就带 `SSI`(bit8) = 1** | 主机，SCK 由自己产生 |
| `SPI_DataSize` | `SPI_DataSize_8b` | `DFF`(bit11) = 0 | 8 位一帧 |
| `SPI_CPOL` | `SPI_CPOL_Low` | `CPOL`(bit1) = 0 | 空闲时 SCK 低 |
| `SPI_CPHA` | `SPI_CPHA_1Edge` | `CPHA`(bit0) = 0 | 第一个边沿采样 |
| `SPI_NSS` | `SPI_NSS_Soft` | `SSM`(bit9) = 1、`SSI`(bit8) = 1 | 片选由软件决定，且内部 NSS 视为高 |
| `SPI_BaudRatePrescaler` | `SPI_BaudRatePrescaler_8` | `BR[2:0]`(bit5:3) = `010` | 72MHz / 8 = 9MHz |
| `SPI_FirstBit` | `SPI_FirstBit_MSB` | `LSBFIRST`(bit7) = 0 | 高位先出 |
| `SPI_Direction` | `2Lines_FullDuplex` | `BIDIMODE`(bit15) = 0、`RXONLY`(bit10) = 0 | 标准双线全双工 |

`SSM`/`SSI` 这一对值得单独说：`SSM = 1` 表示"NSS 由软件控制，别去找硬件 NSS 引脚"；`SSI = 1` 告诉外设"我自己的 NSS 是高电平"。**少了 `SSI`，主机会误判"总线上还有别的 master"（模式错误 `MODF`），`MSTR` 位被硬件自动清掉，SPI 立刻罢工**——现象是"配了主机却一动不动"。标准库里这两位来自不同地方：`SSM` 由 `SPI_NSS_Soft`（值 `0x0200`）带来，`SSI` 藏在 `SPI_Mode_Master`（值 `0x0104`）里。这也是"照着手册自己写 CR1 版"最容易漏的一位。

`CR2` 本课全用默认值（`SSOE = 0`、中断与 DMA 使能位全 0），因为我们用**轮询**，不用中断也不上 DMA。

最后 `SPI_Cmd(SPI1, ENABLE)` 置的是 `CR1` 的 `SPE`(bit6)——**总开关**。没置位，前面配的全是"预置状态"，一个 SCK 都不会发出来。

### 第 6 句：`SPI1_SwapByte` —— 整个通信的核心

```c
while (SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_TXE) == RESET) { }   /* 读 SR.bit1 */
SPI_I2S_SendData(SPI1, byte);                                        /* 写 DR       */
while (SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_RXNE) == RESET) { }  /* 读 SR.bit0 */
return (uint8_t)SPI_I2S_ReceiveData(SPI1);                           /* 读 DR       */
```

| 调用 | 实际动作 | 寄存器 |
| --- | --- | --- |
| `SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_TXE)` | 读 `SR` 的 bit1 | `SPI1->SR` |
| `SPI_I2S_SendData(SPI1, byte)` | 写 `DR`（低 8 位） | `SPI1->DR` |
| `...SPI_I2S_FLAG_RXNE` | 读 `SR` 的 bit0 | `SPI1->SR` |
| `SPI_I2S_ReceiveData(SPI1)` | 读 `DR` | `SPI1->DR` |

四个为什么：

- **为什么先等 `TXE`**：`TXE = 1` 表示发送缓冲区空、可以装新数据。不等就写，会把上一个还没移走的字节覆盖掉，数据静默丢失。
- **为什么写 `DR` 就自动开始**：写 `DR` 是"装弹"，硬件检测到发送区有数据就自己启动移位，**SCK 的 8 个脉冲由外设产生，不需要软件翻转引脚**。
- **为什么发完还要等 `RXNE`**：见 1.3，发一个字节必然同时收一个字节，8 个脉冲打完，收的那 8 位才凑齐，`RXNE` 才置 1。
- **为什么读 `DR` 能清 `RXNE`**：硬件约定"读 `SR` 再读 `DR`"即清除，不用手写清标志。

写错会怎样：把 `RXNE` 和 `TXE` 两个标志弄反（先等 `RXNE` 再发），第一字节就永远等不到；把 `SPI1` 写成 `SPI2`，`SPI2->SR` 停在复位值（`TXE = 1`、`RXNE = 0`），程序卡在第二个 `while`。

### 第 7 句：`CS_LOW()` / `CS_HIGH()`

```c
#define CS_LOW()   GPIO_ResetBits(GPIOA, GPIO_Pin_4)   /* GPIOA->BRR  = 0x0010 */
#define CS_HIGH()  GPIO_SetBits(GPIOA, GPIO_Pin_4)     /* GPIOA->BSRR = 0x0010 */
```

- 用 `BRR`/`BSRR` 而不是读改写 `ODR`：一条写指令完成，天然原子，且顺手改不到 PA0~PA3、PA5~PA7。
- 时序规则：**一条完整命令从 `CS_LOW()` 开始，到 `CS_HIGH()` 结束，中间绝不能拉高**。W25Q64 在 CS 的上升沿"结账"：这时才把收到的命令、地址、数据真正执行。中途拉高，芯片判定命令被截断，整条丢弃。

### 第 8 句：`W25Q64_ReadID`

```c
CS_LOW();
SPI1_SwapByte(0x9F);                          /* 命令：读 JEDEC ID */
*mid  = SPI1_SwapByte(0xFF);                  /* 第 1 字节：厂商 0xEF */
*did  = (uint16_t)(SPI1_SwapByte(0xFF) << 8); /* 第 2 字节：0x40 */
*did |= SPI1_SwapByte(0xFF);                  /* 第 3 字节：0x17 */
CS_HIGH();
```

- 后三次调用的**参数毫无意义**（芯片此时只看 SCK），返回值才是数据。发 `0xFF` 只是惯例。
- `(uint16_t)(x << 8)` 的强转不能省：`SPI1_SwapByte` 返回 `uint8_t`，参与移位会被整型提升为 `int`，再截回 `uint16_t` 才是想要的高字节。
- 正确结果是 `EF 40 17`。**这一步就是物理层自检**：ID 对了，说明供电、接线、模式、分频全对。

写错会怎样：
- 三个字节的读取顺序颠倒 → 得到 `EF 17 40`，拼出的 `did = 0x1740`，"看起来也是数据"。
- 在 `0x9F` 后多发一个地址字节（把读数据命令的格式套过来）→ ID 命令后面本来不需要地址，多发的那一字节会推进一位，第 3 字节就不是 `0x17`。

### 第 9 句：`W25Q64_WriteEnable` 和 `W25Q64_WaitBusy`

```c
static void W25Q64_WriteEnable(void)
{
    CS_LOW();  SPI1_SwapByte(0x06);  CS_HIGH();   /* CS 上升沿才真正生效 */
}

static void W25Q64_WaitBusy(void)
{
    CS_LOW();
    SPI1_SwapByte(0x05);                      /* 读状态寄存器 1 */
    while (SPI1_SwapByte(0xFF) & 0x01) { }    /* bit0 = BUSY */
    CS_HIGH();
}
```

- 这两个函数**不碰 STM32 任何寄存器**，改的是芯片内部的"写允许锁存位 `WEL`"和"状态寄存器"。
- `0x06` 后面紧跟 `CS_HIGH()` 不是多余动作：写使能被 CS 上升沿"确认"，而且它是**一次性**的——下一次擦/写执行完就失效，所以每条写/擦命令前都要重新发一次。
- `WaitBusy` 里 `0x05` 之后连续读：芯片允许在 CS 保持低的情况下反复输出状态字节，`while` 可以一直问。`& 0x01` 判断的正是 `BUSY`。

写错会怎样：把 `& 0x01` 写成 `& 0x02`（那就成了 `WEL`）——擦写期间 WEL 碰巧是 1，`while` 会继续等，看起来"也能等到结束"；但如果写使能没生效（WEL = 0），`while` 会立刻退出，下一条命令在芯片还在擦的时候发过去被丢弃，读回来是乱码。**这是本课最典型的"流程看着全对但数据不对"。**

### 第 10 句：`W25Q64_ReadData` 的地址怎么发

```c
SPI1_SwapByte(0x03);                    /* 命令 */
SPI1_SwapByte((uint8_t)(addr >> 16));   /* bit23:16 先发 */
SPI1_SwapByte((uint8_t)(addr >> 8));    /* bit15:8 */
SPI1_SwapByte((uint8_t)addr);           /* bit7:0 */
while (len-- > 0) { *buf = SPI1_SwapByte(0xFF); buf++; }  /* 发哑字节，收数据 */
CS_HIGH();
```

- **高位先发（大端）**：芯片把先收到的当地址高位。三个字节顺序颠倒，地址就变成完全不同的位置（`0x0000FF` 变成 `0xFF0000`），现象是"能读，但读到的不是刚写的"。
- `(uint8_t)(addr >> 16)` 的强转是给编译器和读者看的：`addr` 是 `uint32_t`，传进 `uint8_t` 形参会隐式截断，强转把"只要低 8 位"的意图写明。
- 读循环里的 `SPI1_SwapByte(0xFF)`：**每调一次产生 8 个 SCK，从机吐出 1 个字节**，所以循环次数 = 要读的字节数。这里如果误用 `SPI1_SwapByte(0x00)` 也能工作，只是 MOSI 全程低，硬件上更容易被干扰误判。
- `CS_HIGH()` 必须在循环**之后**：中途拉高，芯片复位内部地址计数器，之后读到的字节从头开始。

### 第 11 句：`W25Q64_SectorErase` 和 `W25Q64_PageProgram` 的差异

两者结构几乎一样，只有首字节和"后面跟什么"不同：

| | 扇区擦除 | 页编程 |
| --- | --- | --- |
| 命令 | `0x20` | `0x02` |
| 命令后跟 | 24 位地址 | 24 位地址 + 最多 256 字节数据 |
| 典型耗时 | 约 45ms（最大 400ms） | 约 0.7ms（最大 3ms） |
| 是否必须 `WaitBusy` | 必须 | 必须 |

- `if (len > 256) len = 256;` 是**保护**：超过一页，芯片内部地址在页内绕回，会覆盖本页开头。要写 300 字节必须在调用方拆成两次（练习 2）。
- 两个函数都先调 `W25Q64_WriteEnable()`：没有写使能，`0x20`/`0x02` 会被**静默忽略**——不报错、`BUSY` 也不置位，`WaitBusy` 立刻返回，你只会看到"数据没变"。
- 擦除耗时是毫秒级，`WaitBusy` 里的 `while` 会空转 45ms 左右。这期间 CPU 什么都不能干，这也是后面课程里改用"检查 + 状态机"而不是死等的原因。

### 第 12 句：`W25Q64_SelfTest` 的五步顺序不能换

```c
W25Q64_ReadID(&mid, &did);                   /* 1. 先确认通信通了 */
if (mid != 0xEF) return 1;                   /*    不通 → 返回 1      */
W25Q64_SectorErase(0x000000);                /* 2. 擦成全 FF           */
W25Q64_PageProgram(0x000000, write_buf, 8);  /* 3. 写 8 字节           */
W25Q64_ReadData(0x000000, read_buf, 8);      /* 4. 读回来              */
/* 5. 逐字节比对，不等则 return 2 */
```

- `return 1` / `return 2` 是"错在哪一步"的编码：`1` = 通信没通（查接线、模式、分频），`2` = 写进去读不对（查擦除、写使能、BUSY 判断）。`main.c` 按返回值用不同闪灯频率提示，就是为了让这两个错误**一眼可分**。
- 顺序不能换：没擦就写，读回来是"新旧按位与"的乱码；没读 ID 就先擦，通信根本没通时你会把"擦除成功"当真。
- 擦的是整个 4KB 扇区、写只用前 8 字节——这就是 Flash 的正常用法：**用一页，付一个扇区的擦除代价**。

---

## 7. 配错会看到什么

| 现象 | 最可能的原因 | 怎么确认 |
| --- | --- | --- |
| ID 读到 `FF FF FF` | MISO 没接 / CS 没拉低 / 芯片没供电 | 量 VCC 3.3V，检查 PA6 是否接到 DO |
| ID 读到 `00 00 00` | MISO 被固定拉低（短路或接错地） | 断开 PA6 再读，应变成 FF |
| ID 是 `EF` 但型号不对 | 模式错一位（CPOL/CPHA） | 依次试模式 0/3 |
| 写入返回正常，读回全 `FF` | 写前没擦除 | 先 `SectorErase` 再写 |
| 读回旧数据没变 | 没发写使能 `0x06`，或没等 BUSY | 加 `W25Q64_WriteEnable()` 和 `WaitBusy()` |
| 只有第一字节对，后面全 `FF` | 读数据中途 CS 被拉高 | 检查 `CS_HIGH()` 是否在循环外 |
| 擦除后整片变 0 | 地址越界或芯片是别的型号 | 读 ID 确认是 `EF 40 17` |
| 编译报 `SPI_I2S_SendData` 未定义 | 工程没加 `stm32f10x_spi.c` | 从 Library 里加进组 |

---

## 8. 练习

::: exercise 练习 1：从 ID 判断型号与容量
读回 ID 是 `EF 40 17`。`0x17` 是什么？W25Q64 一共多少字节？
:::
::: answer
`EF` 是厂商（Winbond），`0x4017` 是器件型号。

`0x17` 是"容量代码"，查手册可知它对应 **64Mbit**：
64Mbit ÷ 8 = **8MB** = 8,388,608 字节。

注意：**不要试图用 `0x17` 直接算容量**（它不是指数）。正确做法是查表或查手册，不同型号的编码规则不一样。代码里只需要判断"型号对不对"，容量留给上层业务按型号定义。
:::

::: exercise 练习 2：写 300 字节
`W25Q64_PageProgram` 一次最多 256 字节，要写 300 字节怎么办？
:::
::: answer
分两次，第二次地址要跟着加：
```c
W25Q64_PageProgram(0x000000, buf, 256);
W25Q64_PageProgram(0x000100, buf + 256, 44);
```
注意 300 字节会跨页（256 字节一页），**跨页必须手动拆**，否则芯片会绕回页首覆盖前面的数据。
:::

::: exercise 练习 3：为什么先读 ID
如果跳过读 ID，直接擦除 0x000000，会发生什么？
:::
::: answer
擦除命令发出去后**没有任何返回值**。SPI 没有应答，你无法知道芯片有没有收到。

如果线接错，程序照样"执行成功"，不会有任何报错：若 MISO 悬空读回 `FF`，`0xFF & 0x01 = 1`，BUSY 永远是 1，程序会**卡死在 `WaitBusy` 的 while 里**；若 MISO 被拉低读回 `00`，才会误以为擦完了。两种都不会报错，但都会让排查方向被带偏。

**先读 ID 是唯一能确认"物理层通了"的手段。**
:::

::: selfcheck 自检
- [ ] 我能说出 SPI 四根线各自的方向
- [ ] 我知道 CS 低电平有效、为什么读数据期间不能拉高
- [ ] 我知道 W25Q64 用模式 0 或 3
- [ ] 我知道 Flash 写前必须先擦除，为什么
- [ ] 我知道每次写/擦前要发 `0x06` 写使能
- [ ] 我能解释为什么调试第一步是读 ID
:::
