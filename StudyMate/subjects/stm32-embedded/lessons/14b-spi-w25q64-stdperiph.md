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
数据整体**错一位**。现象很有特点：读 ID 得到 `7F 80 2E` 这类"看起来像但不对"的值，或者读出 `FF`。改模式（CPOL/CPHA 四个组合）试一遍就知道对不对——这也是为什么先读 ID。
:::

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
| `SPI_BaudRatePrescaler` | `8`（72/8=9MHz） | W25Q64 读操作支持到 80MHz，9MHz 很安全 | 太快：偶发读错；太慢：只是慢，不出错 |
| `SPI_FirstBit` | `MSB` | SPI 标准高位先出 | `LSB`：ID 字节顺序反了 |
| PA5/PA7 模式 | `AF_PP` | 时钟和数据由 SPI 外设驱动 | 写成普通输出：时钟不动 |
| PA6 模式 | `IPU` | 接收脚空闲要高 | 配成输出：和芯片对顶 |
| PA4 模式 | `Out_PP` | CS 由软件拉 | 配成 `AF_PP`：被 SPI 抢走 |
| `SPI_Cmd` | `ENABLE` | 不使能，外设不工作 | 完全没反应 |

---

## 5. Keil 里文件放哪

| 文件 | 文件夹 | 作用 |
| --- | --- | --- |
| `spi.h`、`spi.c` | `Hardware\` | SPI1 初始化 + 一个字节交换 |
| `w25q64.h`、`w25q64.c` | `Hardware\` | 读 ID、读数据、擦除、页编程、自检 |
| `led.c/.h`、`delay.c/.h` | `Hardware\` / `System\` | 用于显示自检结果，s3b/s2b 已建（本课下方给全） |
| `main.c` | `User\` | 自检：成功常亮，失败闪灯 |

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
        for (i = 0; i < 72; i++)    /* 72 次空循环 ≈ 1µs */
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
- **为什么读数据要发 `0xFF` 而不是 `0x00`？** SPI 是全双工，"发"和"收"同时发生。发什么主机自己不看，但发 `0xFF` 能让 MOSI 保持高电平，避免某些芯片误判命令。习惯上读的时候都发 `0xFF`。
- **为什么写之前一定要擦除？** Flash 只能把 1 写成 0，不能把 0 写回 1。擦除是"整片变 1"，所以**写前必须擦**。已经写过的地址不擦直接写，读回来就是乱码。
- **为什么每次写/擦都要"写使能"？** 这是 W25Q64 的安全机制，每条写/擦命令前都要单独发一次 `0x06`，否则命令被忽略——现象是"程序不报错，但数据没变"。
- **为什么 `CS` 要一直在低电平？** CS 拉高代表"这一轮结束"，芯片会复位内部地址计数器。一次读 8 字节中间拉高，后 7 字节就废了。
:::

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

如果线接错，程序照样"执行成功"，`WaitBusy` 读到的 BUSY 位永远是 0（因为读回的是 `FF`），于是你以为擦完了，写进去的数据实际上没写进去——最后现象是"读回乱码"，但排查方向完全被带偏。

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
