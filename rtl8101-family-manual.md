> [English](rtl8101-family-manual.en.md) · [**简体中文**](rtl8101-family-manual.md) · [繁體中文](rtl8101-family-manual.zh-Hant.md)

# RTL8101 家族深度技术手册：PCI Express 百兆以太网控制器（增强版）

> 本手册对标 RTL815x 深度手册的完善程度，系统讲解 Realtek **RTL8101 家族**（PCI Express 10/100M 集成以太网控制器）的型号枚举、通信原理、主机接口、寄存器逐项详解（含公开/私有/隐藏标记、位段与代码举例）、描述符、PHY 多套访问通道、硬件减负、自检/环回测试、EEPROM/OTP、MCU 补丁，以及完整的 Linux 调试方法。
>
> 依据：Realtek 官方 **RTL8101E-GR Datasheet Rev1.1**（28 页）、官方 Linux 驱动 **r8101 v1.039.00** 源码（r8101_n.c / r8101.h / rtltool.c / rtl_eeprom.h）。

---

## 目录

- 一、家族定位与单芯片集成
- 二、型号枚举与后缀区别（20 个配置方法）
- 三、通信原理：PCIe 链路、DMA 与以太网数据通路
- 四、主机接口与寄存器访问机制（MMIO + 多套间接通道）
- 五、MMIO 寄存器逐项详解（分组，含位段与代码举例）
- 六、DMA 描述符逐位详解
- 七、PHY 寄存器：标准 MII 与私有页
- 八、ERI / OCP 私有与隐藏寄存器地址全表
- 九、硬件减负（Offload）逐项
- 十、自检、环回与线缆测试
- 十一、EEPROM / OTP / MCU 补丁
- 十二、电源管理与 WOL
- 十三、Linux 调试方法大全（rtltool / ethtool / ftrace / 动态调试 / 抓包）

---

## 一、家族定位与单芯片集成

### 1.1 它是什么

RTL8101 家族是 Realtek 面向**主板板载、笔记本、嵌入式、工控**的百兆以太网单芯片控制器。一颗芯片内集成了完整以太网数据通路所需的全部模块：

| 模块 | 作用 |
|---|---|
| 10/100 MAC | 帧定界、地址过滤、CRC、VLAN、LSO、流控 |
| PCI Express 总线控制器 + PCIe PHY | 主机枚举、配置空间、MSI、电源管理、差分收发 |
| 总线主控 DMA 引擎 | 主动读写主机内存，搬运描述符与数据 |
| 10/100 以太网 PHY（DSP + AFE） | 编解码、均衡、回声/串扰消除、时钟恢复、自动协商 |
| 嵌入式内存（片内收发缓冲） | 吸收主机与网线之间的速率差、突发与抖动 |
| 串行 EEPROM 接口 / 后期 OTP | 存储 MAC、配置默认值 |
| GPIO / LED / MCU 接口 | 指示灯、通用 IO、管理与调试 |

### 1.2 关键规格

| 项目 | 规格 |
|---|---|
| 主机总线 | PCI Express **1.0a**，x1（一对发送 + 一对接收差分） |
| 以太网速率 | 10 / 100 Mbps，全/半双工 |
| 典型封装 | 64-pin QFN（RTL8101E-GR） |
| 中断 | INTx + MSI（驱动特性位预留 MSI-X） |
| 配置存储 | 93C46 / 93C56 串行 EEPROM；后期 OTP |
| 寄存器空间 | MMIO 256 字节（0x00~0xF8） |
| 描述符 | 16 字节紧凑格式，ring 默认 256（32~1024） |
| 硬件能力 | 校验和、VLAN、SG、TSO、流控、WOL |

### 1.3 与 USB 网卡（RTL8152/8153）的本质差异

| 对比维度 | RTL8101（PCIe） | RTL8152（USB 2.0 百兆） |
|---|---|---|
| 主机总线 | PCI Express | USB |
| 寄存器访问 | 直接 MMIO（`ioread32/iowrite32`） | EP0 vendor 控制传输封装 |
| 数据搬运 | 芯片做总线主控 DMA，直接读写主机内存 | USB 端点 + 片内 FIFO |
| 描述符位置 | 主机内存中的描述符环 | 帧内描述符 + 聚合缓冲 |
| 自治核心 | 以 MAC/PHY 硬件为主，部分型号有 MCU 接口 | 8051 兼容 MCU 运行固件 |
| 中断 | MSI / INTx | USB 传输完成回调 |
| 初始化握手 | 复位 + 寄存器直配，无固件加载 | OOB 握手 + AUTOLOAD_DONE + 固件 |

**一句话**：PCIe 网卡把"控制平面"和"数据平面"都做成内存映射的硬件寄存器与 DMA，CPU 可直接、低延迟地访问；USB 网卡则把一切封装进 USB 传输，需要 MCU 固件参与。

---

## 二、型号枚举与后缀区别

### 2.1 一个 PCI ID，20 种配置方法

整个家族在 PCI 配置空间只使用**一个设备 ID（0x8136）**。驱动通过读取 `TxConfig`（MMIO 偏移 0x40）中的版本字段，把芯片区分成 **20 个配置方法（CFG_METHOD_1~20）**，再映射到市场型号。

版本字段由两部分组成：

```c
reg     = TxConfig & 0x7C800000;   /* 版本组：硬件系列 */
ICVerID = TxConfig & 0x00700000;   /* IC 版本 ID：硅步进 */
```

### 2.2 配置方法与市场型号全表（rtl_chip_info[]）

| 配置方法 | 市场型号 | RxConfigMask | 说明 |
|---|---|---|---|
| CFG 1 | RTL8101E | 0xFF7E1880 | 初代 |
| CFG 2 | RTL8101E | 0xFF7E1880 | 步进 |
| CFG 3 | RTL8101E | 0xFF7E1880 | 步进 |
| CFG 4 | RTL8102E | 0xFF7E1880 | 8102E |
| CFG 5 | RTL8102E | 0xFF7E1880 | 步进 |
| CFG 6 | RTL8103E | 0xFF7E1880 | 8103E |
| CFG 7 | RTL8103E | 0xFF7E1880 | 步进 |
| CFG 8 | RTL8103E | 0xFF7E1880 | 步进 |
| CFG 9 | RTL8401 | 0xFF7E1880 | 8401 |
| CFG 10 | RTL8105E | 0xFF7E1880 | 8105E |
| CFG 11 | RTL8105E | 0xFF7E1880 | 步进 |
| CFG 12 | RTL8105E | 0xFF7E1880 | 步进 |
| CFG 13 | RTL8105E | 0xFF7E1880 | 步进 |
| CFG 14 | RTL8402 | 0xFF7E1880 | 8402 |
| CFG 15 | RTL8106E | 0xFF7E1880 | 8106E |
| CFG 16 | RTL8106E | 0xFF7E1880 | 步进 |
| CFG 17 | RTL8106EUS | 0xFF7E5880 | US 特殊配置 |
| CFG 18 | RTL8107E | 0xFF7E5880 | 8107E |
| CFG 19 | RTL8107E | 0xFF7E5880 | 步进 |
| CFG 20 | RTL8107E | 0xFF7E5880 | 需 OCP 0xD006 二次确认 |
| DEFAULT(0xFF) | Unknown | 0xFF7E5880 | 未知，按 8101E 兜底 |

### 2.3 版本组与配置方法的硬件映射（rtl8101_get_mac_version）

| 版本组 reg | ICVerID | 配置方法 |
|---|---|---|
| 0x34000000 | 0x000 / 0x020 / 0x03000000 | 1 / 2 / 3 |
| 0x34800000、0x24800000 | 0x001/002/004/005/00600000 | 4 / 5 / 6 / 7 / 8 |
| 0x24000000 | — | 9 |
| 0x2C000000 | 0x000/001/00200000 | 10 |
| 0x40800000 | 0x001/002/003/00400000 | 11 / 12 / 13 / 13 |
| 0x44000000 | — | 14 |
| 0x44800000 | 0x000 / 0x00100000 | 15 / 16 |
| 0x50800000 | 0x00100000 | 17 |
| 0x54000000 | 0x000 / 0x00100000 | 18 / 19（满足 0xD006 条件升级 20） |

### 2.4 后缀命名规律

- **数字主干**（8101/8102/8103/8105/8106/8107）：系列代际，数字越大越新。
- **E 后缀**：Enhanced 修订，主流出货型号。
- **US 后缀**（8106EUS）：特定供电/区域配置，RxConfigMask 不同（0xFF7E5880）。
- **RTL8401/8402**：同家族差异化命名。
- 同一型号下多个 CFG 对应**硅步进**，由 ICVerID 区分，软件用 RxConfigMask 统一兼容。

---

## 三、通信原理：PCIe 链路、DMA 与以太网数据通路

### 3.1 整体模块框图

```
   PCI Express 插槽
 ┌──────────────────────────────┐
 │ HSON/HSOp 发送差分            │
 │ HSIN/HSIP 接收差分            │
 │ REFCLK_P/N 100MHz 参考时钟    │
 └──────────────┬───────────────┘
                ▼
 ┌──────────────────────────────┐
 │  PCIe 控制器 + PCIe PHY       │  链路训练/枚举/电源管理/MSI
 │  8b/10b、LFSR 扰码、差分驱动  │
 ├──────────────────────────────┤
 │  总线主控 DMA 引擎            │  直接读写主机内存描述符环/缓冲
 ├──────────────────────────────┤
 │  片内收发缓冲（embedded mem） │  吸收速率差/突发
 ├──────────────────────────────┤
 │  以太网 MAC：过滤/CRC/VLAN/   │
 │  LSO/流控                     │
 ├──────────────────────────────┤
 │  10/100 PHY（DSP + AFE）      │  均衡/串扰/回声消除/CDR
 └──────────────┬───────────────┘
                ▼ MDI 差分（经变压器）→ RJ45
 ┌──────────────────────────────┐
 │ EEPROM(93C46/56) 或 OTP；GPIO │
 └──────────────────────────────┘
```

### 3.2 PCIe 链路工作原理

- **上电链路训练**：PCIe 控制器自动完成链路训练、宽度协商、极性反转、时钟补偿。
- **物理编码**：数据经 8b/10b 编码（嵌入时钟、保证 DC 平衡），再用 LFSR 扰码降低电气谐振与 EMI。
- **配置空间**：提供 BAR（内存映射基址）、电源管理能力、MSI 能力、VPD 等。
- **差分信号**：低电压差分（HSON/HSOp、HSIN/HSIP）抗共模干扰，100MHz 参考时钟。

### 3.3 发送方向（主机 → 网线）

```
协议栈 sk_buff
  ▼ 驱动在 TX ring 取描述符，填缓冲物理地址/长度/offload 位
PCIe 总线主控 DMA：芯片主动读描述符，再 DMA 读数据缓冲
  ▼
片内发送缓冲 → MAC（前导/CRC，或 VLAN/LSO/校验和）
  ▼
PHY 编码调制驱动 → MDI → 变压器 → RJ45
```

### 3.4 接收方向（网线 → 主机）

```
PHY 接收解码 → MAC 过滤/CRC
  ▼
片内接收缓冲
  ▼ 芯片按 RX ring 找到主机预先 post 的接收缓冲
PCIe 总线主控 DMA：把帧写入主机内存，回写描述符状态（Own/长度/错误）
  ▼ 触发 MSI/INTx
驱动读描述符，封装 sk_buff 上交协议栈
```

### 3.5 为什么用描述符环

描述符环是一段**主机内存中的环形数组**，每个描述符描述一个数据缓冲（物理地址 + 长度 + 控制位）。芯片与主机通过 `DescOwn` 位交接所有权，无需每个包都做寄存器握手，可批量 post、批量回收，配合 NAPI 降低中断频率，是高性能网卡的标准设计。

---

## 四、主机接口与寄存器访问机制

### 4.1 MMIO 直接访问

驱动在 probe 时把 BAR 映射到内核虚拟地址，之后用 `ioread8/16/32`、`iowrite8/16/32` 直接读写寄存器。驱动封装了宏：

```c
#define RTL_R8(tp, reg)   ioread8((tp)->mmio_addr + (reg))
#define RTL_R16(tp, reg)  ioread16((tp)->mmio_addr + (reg))
#define RTL_R32(tp, reg)  ioread32((tp)->mmio_addr + (reg))
#define RTL_W8(tp, reg, val)  iowrite8((val), (tp)->mmio_addr + (reg))
#define RTL_W16(tp, reg, val) iowrite16((val), (tp)->mmio_addr + (reg))
#define RTL_W32(tp, reg, val) iowrite32((val), (tp)->mmio_addr + (reg))
```

### 4.2 六套 PHY / 私有空间访问通道

| 通道 | 寄存器 | 访问方式 | 用途 |
|---|---|---|---|
| MDIO（xmii） | PHYAR/PHYIO，标准 Clause 22 | `rtl8101_mdio_read/write` | 标准 PHY 寄存器 |
| PHYAR | MMIO 0x60 | Flag=0x80000000，reg 移位 16 | 通用 PHY 访问 |
| PHYIO | MMIO 0xF8 | 同 PHYAR 格式 | PHY IO 访问 |
| EPHYAR | MMIO 0x80 | 扩展 PHY，reg 移位 16 | 扩展 PHY 寄存器 |
| CSI | CSIAR 0x68 / CSIDR 0x64 | Flag + ByteEn 移位 12，地址掩码 0xFFF | PCI 配置空间间接 |
| ERI | ERIAR 0x74 / ERIDR 0x70 | 4 字节对齐，Type 移位 16 | 扩展寄存器（ExGMAC/MSIX/ASF） |
| OCP | OCPAR 0xB4 / OCPDR 0xB0 | GPHY 命令 0x8000F060/0x0000F060 | OCP/GPHY 私有访问 |

### 4.3 PHYAR 访问时序

```c
/* 写 PHY 寄存器：置 Flag + reg<<16 + data */
RTL_W32(tp, PHYAR, PHYAR_Write | (reg << PHYAR_Reg_shift) | (data & PHYAR_Data_Mask));
/* 轮询 Flag 清零表示完成 */
while (RTL_R32(tp, PHYAR) & PHYAR_Flag) udelay(10);
```

### 4.4 ERI 类型与字节使能

```c
ERIAR_ExGMAC = 0;   /* 通用扩展 MAC */
ERIAR_MSIX   = 1;   /* MSI-X 表 */
ERIAR_ASF    = 2;   /* ASF 管理 */
/* Type 移位 16，ByteEn 移位 12，地址需 4 字节对齐 */
```

---

## 五、MMIO 寄存器逐项详解

> 寄存器空间 256 字节。下列逐项给出地址、名称、**[公开]/[私有]/[隐藏]** 属性、位段与可直接套用的代码。属性含义：[公开] = datasheet 明确记录；[私有] = 仅驱动/内部使用；[隐藏] = 调试/测试用途，正常软件不触碰。

### G1 MAC 地址与多播过滤

#### `0x00` MAC0　[公开]

- **域**：MAC　**访问宽度**：dword　**属性**：公开
- **功能**：硬件 MAC 地址低 4 字节（IDR0~IDR3）。

**操作举例**

```c
u32 idr0 = RTL_R32(tp, MAC0);
RTL_W32(tp, MAC0, *(u32 *)(sa->sa_data));
```

#### `0x04` MAC4　[公开]

- **域**：MAC　**访问宽度**：word　**属性**：公开
- **功能**：硬件 MAC 地址高 2 字节（IDR4~IDR5），运行时改 MAC 掉电恢复 EEPROM/OTP 默认。

**操作举例**

```c
u16 idr4 = RTL_R16(tp, MAC4);
RTL_W16(tp, MAC4, *(u16 *)(sa->sa_data + 4));
```

#### `0x08` MAR0　[公开]

- **域**：MAC　**访问宽度**：dword　**属性**：公开
- **功能**：多播过滤表起始，8 字节（MAR0~MAR7）组成 64 位哈希位图，CRC 哈希命中对应位则接收多播。

**操作举例**

```c
RTL_W32(tp, MAR0, 0xFFFFFFFF);
RTL_W32(tp, MAR0 + 4, 0xFFFFFFFF);
```

### G2 计数器与 LED

#### `0x10` CounterAddrLow　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：Tally 计数器主机物理地址低 32 位，芯片 DMA 持续更新。

**操作举例**

```c
RTL_W32(tp, CounterAddrLow, (tp->tally_paddr & DMA_BIT_MASK(32)) | CounterReset);
```

#### `0x14` CounterAddrHigh　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：Tally 计数器主机物理地址高 32 位。

**操作举例**

```c
RTL_W32(tp, CounterAddrHigh, (u64)tp->tally_paddr >> 32);
```

#### `0x18` CustomLED　[私有]

- **域**：MAC　**访问宽度**：dword　**属性**：私有
- **功能**：自定义 LED 行为，配合 Config1 的 LEDS 位选择 LED 模式。

**操作举例**

```c
u32 led = RTL_R32(tp, CustomLED);
RTL_W32(tp, CustomLED, led | LED_BLINK_SLOW);
```

### G3 描述符环基址

#### `0x20` TxDescStartAddrLow　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：普通优先级 TX 环（NPQ）物理基址低 32 位，需 256 字节对齐。

**操作举例**

```c
RTL_W32(tp, TxDescStartAddrLow, tp->TxDescPhyAddr & DMA_BIT_MASK(32));
```

#### `0x24` TxDescStartAddrHigh　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：普通 TX 环基址高 32 位。

**操作举例**

```c
RTL_W32(tp, TxDescStartAddrHigh, (u64)tp->TxDescPhyAddr >> 32);
```

#### `0x28` TxHDescStartAddrLow　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：高优先级 TX 环（HPQ）基址低 32 位，用于管理/优先流量。

**操作举例**

```c
RTL_W32(tp, TxHDescStartAddrLow, tp->TxHDescPhyAddr & DMA_BIT_MASK(32));
```

#### `0x2C` TxHDescStartAddrHigh　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：高优先级 TX 环基址高 32 位。

**操作举例**

```c
RTL_W32(tp, TxHDescStartAddrHigh, (u64)tp->TxHDescPhyAddr >> 32);
```

#### `0xE4` RxDescAddrLow　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：RX 环物理基址低 32 位。

**操作举例**

```c
RTL_W32(tp, RxDescAddrLow, tp->RxDescPhyAddr & DMA_BIT_MASK(32));
```

#### `0xE8` RxDescAddrHigh　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：RX 环基址高 32 位。

**操作举例**

```c
RTL_W32(tp, RxDescAddrHigh, (u64)tp->RxDescPhyAddr >> 32);
```

### G4 命令与早期接收状态

#### `0x36` ERSR　[公开]

- **域**：MAC　**访问宽度**：byte　**属性**：公开
- **功能**：早期接收状态（Early Rx Status），反映接收 FIFO/早期数据状态。

**操作举例**

```c
u8 ersr = RTL_R8(tp, ERSR);
```

#### `0x37` ChipCmd　[公开]

- **域**：命令　**访问宽度**：byte　**属性**：公开
- **功能**：命令寄存器，控制复位、收发使能、停止。

| 位段 | 值 | 含义 |
|---|---|---|
| StopReq | 0x80 | 停止请求 |
| CmdReset | 0x10 | 软件复位 |
| CmdRxEnb | 0x08 | 接收使能 |
| CmdTxEnb | 0x04 | 发送使能 |
| RxBufEmpty | 0x01 | 接收缓冲空 |

**操作举例**

```c
RTL_W8(tp, ChipCmd, CmdReset);
RTL_W8(tp, ChipCmd, CmdTxEnb | CmdRxEnb);
u8 cmd = RTL_R8(tp, ChipCmd);
```

#### `0x38` TxPoll　[公开]

- **域**：命令　**访问宽度**：byte　**属性**：公开
- **功能**：发送优先级轮询，写 HPQ/NPQ 位通知芯片立即轮询对应 TX 环。

| 位段 | 值 | 含义 |
|---|---|---|
| HPQ | 0x80 | 轮询高优先级队列 |
| NPQ | 0x40 | 轮询普通队列 |
| FSWInt | 0x01 | 强制软件中断 |

**操作举例**

```c
RTL_W8(tp, TxPoll, NPQ);
```

### G5 中断屏蔽与状态

#### `0x3C` IntrMask　[公开]

- **域**：中断　**访问宽度**：word　**属性**：公开
- **功能**：中断屏蔽，1 表示允许对应中断。

**操作举例**

```c
RTL_W16(tp, IntrMask, 0);
RTL_W16(tp, IntrMask, RxOK | TxOK | LinkChg | RxFIFOOver);
```

#### `0x3E` IntrStatus　[公开]

- **域**：中断　**访问宽度**：word　**属性**：公开
- **功能**：中断状态，写 1 清对应位。

| 位段 | 值 | 含义 |
|---|---|---|
| SYSErr | 0x8000 | 系统错误 |
| PCSTimeout | 0x4000 | PCS 超时 |
| SWInt | 0x0100 | 软件中断 |
| TxDescUnavail | 0x0080 | TX 描述符不可用 |
| RxFIFOOver | 0x0040 | RX FIFO 溢出 |
| LinkChg | 0x0020 | 链路变化 |
| RxDescUnavail | 0x0010 | RX 描述符不可用 |
| TxErr/TxOK/RxErr/RxOK | 0x0008/4/2/1 | 发送/接收事件 |

**操作举例**

```c
u16 status = RTL_R16(tp, IntrStatus);
RTL_W16(tp, IntrStatus, status);
```

### G6 发送/接收配置与定时器

#### `0x40` TxConfig　[公开]

- **域**：配置　**访问宽度**：dword　**属性**：公开
- **功能**：发送配置，同时承载版本识别字段。

| 位段 | 名称 | 含义 |
|---|---|---|
| 31~26（0x7C800000） | 版本组 | 型号识别 |
| 23（位24） | TxInterFrameGapShift | 帧间隔 |
| 17 | TxMACLoopBack | MAC 环回（测试） |
| 10~8（TxDMAShift=8） | TX DMA 突发 | DMA burst 0~7 |
| 22~20（0x00700000） | ICVerID | 硅步进 |

**操作举例**

```c
u32 txcfg = RTL_R32(tp, TxConfig);
u32 reg = txcfg & 0x7C800000;
RTL_W32(tp, TxConfig, (txcfg & ~(0x7 << TxDMAShift)) | (burst << TxDMAShift));
```

#### `0x44` RxConfig　[公开]

- **域**：配置　**访问宽度**：dword　**属性**：公开
- **功能**：接收配置，含 DMA 突发、9356 选择。

| 位段 | 名称 | 含义 |
|---|---|---|
| 15 | RxCfg_128_int_en | 128 中断使能 |
| 8 | RxCfgDMAShift | RX DMA 突发 |
| 6 | RxCfg_9356SEL | 9356 EEPROM 选择 |

**操作举例**

```c
RTL_W32(tp, RxConfig, RX_DMA_BURST | RxCfg_128_int_en);
```

#### `0x48` TCTR　[公开]

- **域**：定时器　**访问宽度**：dword　**属性**：公开
- **功能**：定时器计数（Timer Counter），配合定时中断产生周期中断。

**操作举例**

```c
u32 tctr = RTL_R32(tp, TCTR);
```

### G7 EEPROM 控制与 Config0~5

#### `0x50` Cfg9346　[公开]

- **域**：EEPROM　**访问宽度**：byte　**属性**：公开
- **功能**：9346 EEPROM 控制/状态，也用于 bit-bang；EEM1/EEM0=位7/6，EECS/EESK/EEDI/EEDO=位3/2/1/0。

**操作举例**

```c
RTL_W8(tp, Cfg9346, Cfg9346_Unlock);
RTL_W8(tp, Cfg9346, Cfg9346_Lock);
```

#### `0x51` Config0　[公开]

- **域**：配置　**访问宽度**：byte　**属性**：公开
- **功能**：基础配置。

**操作举例**

```c
u8 cfg0 = RTL_R8(tp, Config0);
```

#### `0x52` Config1　[公开]

- **域**：配置　**访问宽度**：byte　**属性**：公开
- **功能**：LEDS1/LEDS0=位7/6、Speed_down=位4、MEMMAP=位3、IOMAP=位2、VPD=位1、PMEnable=位0。

**操作举例**

```c
RTL_W8(tp, Config1, (RTL_R8(tp, Config1) & ~0xC0) | LED_MODE_1);
```

#### `0x53` Config2　[私有]

- **域**：配置　**访问宽度**：byte　**属性**：私有
- **功能**：电源状态控制。

**操作举例**

```c
RTL_W8(tp, Config2, RTL_R8(tp, Config2) | PMSTS_En);
```

#### `0x54` Config3　[公开]

- **域**：配置　**访问宽度**：byte　**属性**：公开
- **功能**：MagicPacket=位5、LinkUp=位4（WOL 触发）。

**操作举例**

```c
RTL_W8(tp, Config3, RTL_R8(tp, Config3) | MagicPacket);
```

#### `0x55` Config4　[公开]

- **域**：配置　**访问宽度**：byte　**属性**：公开
- **功能**：LANWake 等唤醒配置。

**操作举例**

```c
RTL_W8(tp, Config4, RTL_R8(tp, Config4) | LANWake);
```

#### `0x56` Config5　[公开]

- **域**：配置　**访问宽度**：byte　**属性**：公开
- **功能**：BWF/MWF/UWF=位6/5/4、ECRCEN=位3、Jumbo_En=位2、LanWake=位1、PMEStatus=位0。

**操作举例**

```c
RTL_W8(tp, Config5, RTL_R8(tp, Config5) | Jumbo_En);
```

#### `0x57` TDFNR　[私有]

- **域**：配置　**访问宽度**：byte　**属性**：私有
- **功能**：发送描述符/FIFO 控制（Transmit Descriptor/FIFO）。

**操作举例**

```c
u8 tdfnr = RTL_R8(tp, TDFNR);
```

### G8 定时中断

#### `0x58` TimeInt0　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：定时中断 0，写计数周期，到点产生中断，用于轮询链路/看门狗/无中断。

**操作举例**

```c
RTL_W32(tp, TimeInt0, period);
```

#### `0x5C` TimeInt1　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：定时中断 1。

**操作举例**

```c
RTL_W32(tp, TimeInt1, period1);
```

#### `0x8C` TimeInt2　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：定时中断 2。

**操作举例**

```c
RTL_W32(tp, TimeInt2, period2);
```

#### `0xF4` TimeInt3　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：定时中断 3。

**操作举例**

```c
RTL_W32(tp, TimeInt3, period3);
```

### G9 PHY 访问与状态

#### `0x60` PHYAR　[公开]

- **域**：PHY　**访问宽度**：dword　**属性**：公开
- **功能**：PHY 访问，Flag=0x80000000、reg 移位16（掩码0x1F）、data 掩码0xFFFF。

**操作举例**

```c
RTL_W32(tp, PHYAR, PHYAR_Write | (reg << 16) | data);
while (RTL_R32(tp, PHYAR) & 0x80000000) udelay(10);
```

#### `0x6C` PHYstatus　[公开]

- **域**：PHY　**访问宽度**：byte　**属性**：公开
- **功能**：PHY 状态（只读）。

| 位段 | 值 | 含义 |
|---|---|---|
| PowerSaveStatus | 0x80 | 节能状态 |
| TxFlowCtrl/RxFlowCtrl | 0x40/0x20 | 流控 |
| _100bps/_10bps | 0x08/0x04 | 百兆/十兆 |
| LinkStatus | 0x02 | 链路 |
| FullDup | 0x01 | 全双工 |

**操作举例**

```c
u8 phy = RTL_R8(tp, PHYstatus);
bool link = phy & LinkStatus;
bool fd = phy & FullDup;
```

#### `0x80` EPHYAR　[公开]

- **域**：PHY　**访问宽度**：dword　**属性**：公开
- **功能**：扩展 PHY 访问，格式同 PHYAR，访问扩展 PHY 页。

**操作举例**

```c
RTL_W32(tp, EPHYAR, 0x80000000 | (reg << 16) | data);
```

#### `0xF8` PHYIO　[公开]

- **域**：PHY　**访问宽度**：dword　**属性**：公开
- **功能**：PHY IO 访问，格式同 PHYAR。

**操作举例**

```c
RTL_W32(tp, PHYIO, 0x80000000 | (reg << 16) | data);
```

### G10 间接访问通道

#### `0x64` CSIDR　[私有]

- **域**：配置　**访问宽度**：dword　**属性**：私有
- **功能**：PCI 配置空间间接数据。

**操作举例**

```c
u32 csi = RTL_R32(tp, CSIDR);
```

#### `0x68` CSIAR　[私有]

- **域**：配置　**访问宽度**：dword　**属性**：私有
- **功能**：PCI 配置间接地址，Flag=0x80000000、ByteEn 移位12（掩码0x0F）、地址掩码0xFFF。

**操作举例**

```c
RTL_W32(tp, CSIAR, 0x80000000 | (0xF << 12) | (offset & 0xFFF));
```

#### `0x70` ERIDR　[私有]

- **域**：扩展　**访问宽度**：dword　**属性**：私有
- **功能**：扩展寄存器间接数据。

**操作举例**

```c
u32 eri = RTL_R32(tp, ERIDR);
```

#### `0x74` ERIAR　[私有]

- **域**：扩展　**访问宽度**：dword　**属性**：私有
- **功能**：扩展寄存器间接地址，地址4字节对齐，Type（ExGMAC/MSIX/ASF）移位16，ByteEn 移位12。

**操作举例**

```c
RTL_W32(tp, ERIAR, 0x80000000 | (ERIAR_ExGMAC << 16) | (0xF << 12) | (offset & 0xFFF));
```

### G11 隐藏调试、电源与 GPIO

#### `0x6D` MACDBG　[隐藏]

- **域**：调试　**访问宽度**：byte　**属性**：隐藏
- **功能**：MAC 调试，配合 CPlusCmd 的 Macdbgo_oe/Macdbgo_sel 选择内部调试信号引出，用于厂内 bring-up。

**操作举例**

```c
u8 dbg = RTL_R8(tp, MACDBG);
```

#### `0x6E` GPIO　[私有]

- **域**：GPIO　**访问宽度**：byte　**属性**：私有
- **功能**：通用 IO，GPIO_en=位0，可控制外部器件（LAN 禁用、电源使能）。

**操作举例**

```c
RTL_W8(tp, GPIO, RTL_R8(tp, GPIO) | GPIO_en);
```

#### `0x6F` PMCH　[私有]

- **域**：电源　**访问宽度**：byte　**属性**：私有
- **功能**：电源管理通道（Power Management Channel），配合电源模式切换。

**操作举例**

```c
u8 pmch = RTL_R8(tp, PMCH);
```

#### `0xD1` DBG_reg　[隐藏]

- **域**：调试　**访问宽度**：dword　**属性**：隐藏
- **功能**：内部测试/观测点。

**操作举例**

```c
u32 dbg = RTL_R32(tp, DBG_reg);
```

#### `0xD3` MCUCmd_reg　[隐藏]

- **域**：MCU　**访问宽度**：dword　**属性**：隐藏
- **功能**：MCU 命令/状态，Now_is_oob=位7、Txfifo_empty=位5、Rxfifo_empty=位4，用于与片内管理/MCU 交互。

**操作举例**

```c
u32 mcu = RTL_R32(tp, MCUCmd_reg);
```

#### `0xDA` RxMaxSize　[公开]

- **域**：MAC　**访问宽度**：word　**属性**：公开
- **功能**：接收最大帧尺寸，配合 MTU/Jumbo 设置。

**操作举例**

```c
RTL_W16(tp, RxMaxSize, size);
```

### G12 OCP 寄存器

#### `0xB0` OCPDR/MACOCP　[私有]

- **域**：OCP　**访问宽度**：dword　**属性**：私有
- **功能**：OCP 数据寄存器，承载 OCP 读写数据。

**操作举例**

```c
u32 val = RTL_R32(tp, OCPDR);
RTL_W32(tp, OCPDR, data);
```

#### `0xB4` OCPAR/SecMAC0　[私有]

- **域**：OCP　**访问宽度**：dword　**属性**：私有
- **功能**：OCP 地址寄存器（复用第二 MAC 低字），发起 OCP/GPHY 访问。GPHY 写命令 0x8000F060、读命令 0x0000F060。

**操作举例**

```c
RTL_W32(tp, OCPAR, 0x8000F060 | (addr << 16));
RTL_W32(tp, OCPDR, data);
```

#### `0xB8` PHYOCP/SecMAC4　[私有]

- **域**：OCP　**访问宽度**：dword　**属性**：私有
- **功能**：PHY OCP（复用第二 MAC 高字），标准 PHY 基页 0x0A40。

**操作举例**

```c
u32 phyocp = RTL_R32(tp, PHYOCP);
RTL_W32(tp, PHYOCP, (gphy_reg << 16) | gphy_data);
```

### G13 命令增强、中断缓解与 MTPS

#### `0xE0` CPlusCmd　[公开]

- **域**：命令　**访问宽度**：dword　**属性**：公开
- **功能**：命令增强，集中控制校验、VLAN、流控、ASF。

| 位段 | 名称 | 含义 |
|---|---|---|
| 15 | EnableBist | 内建自测 |
| 14 | Macdbgo_oe | 调试输出使能 |
| 13 | Normal_mode | 正常模式 |
| 12~10 | Force_halfdup/rxflow/txflow | 强制半双工/流控 |
| 9 | Cxpl_dbg_sel | 调试选择 |
| 8 | ASF | ASF 使能 |
| 7 | PktCntrDisable | 禁包计数 |
| 6 | RxVlan | RX VLAN 剥离 |
| 5 | RxChkSum | RX 校验 |
| 4 | PCIDAC | 64 位寻址 |
| 4~2 | Macdbgo_sel | 调试信号选择 |

**操作举例**

```c
RTL_W32(tp, CPlusCmd, RTL_R32(tp, CPlusCmd) | RxChkSum | RxVlan);
```

#### `0xE2` IntrMitigate　[私有]

- **域**：中断　**访问宽度**：word　**属性**：私有
- **功能**：中断缓解，合并中断/调节中断频率，降低 CPU 占用。

**操作举例**

```c
RTL_W16(tp, IntrMitigate, mitigation);
```

#### `0xEC` MTPS　[公开]

- **域**：MAC　**访问宽度**：byte　**属性**：公开
- **功能**：最大发送包大小（Maximum Transmit Packet Size），配合分段/Jumbo。

**操作举例**

```c
RTL_W8(tp, MTPS, MTPS_JUMBO);
```

---

## 六、DMA 描述符逐位详解

### 6.1 描述符结构（16 字节）

```c
struct TxDesc { u32 opts1; u32 opts2; u64 addr; };
struct RxDesc { u32 opts1; u32 opts2; u64 addr; };
```

- `addr`：数据缓冲的 64 位 DMA 物理地址；
- `opts1/opts2`：控制与状态位。

### 6.2 通用位（所有权与分片）

| 位 | 名称 | 含义 |
|---|---|---|
| 31 | DescOwn | 1=网卡所有，0=主机所有 |
| 30 | RingEnd | 环结尾（回绕） |
| 29 | FirstFrag | 第一分片 |
| 28 | LastFrag | 最后分片 |

### 6.3 发送描述符 opts1 位段

| 位 | 名称 | 含义 |
|---|---|---|
| 27 | LargeSend | TSO 大段发送 |
| 26 | GiantSendv4 | IPv4 GSO |
| 25 | GiantSendv6 | IPv6 GSO |
| 18 | TxIPCS | IP 校验和 |
| 17 | TxUDPCS / TxVlanTag | UDP 校验和 / VLAN 标签 |
| 16 | TxTCPCS | TCP 校验和 |
| 16~26 | MSSShift=16，Mask=0x7FF | 11 位 MSS |

### 6.4 发送描述符 opts2（RTL8102E 风格）

| 位 | 名称 | 含义 |
|---|---|---|
| 31 | TxUDPCS_C | UDP 校验 |
| 30 | TxTCPCS_C | TCP 校验 |
| 29 | TxIPCS_C | IP 校验 |
| 28 | TxIPV6F_C | IPv6 帧标志 |

### 6.5 接收描述符 opts1 位段

| 位 | 名称 | 含义 |
|---|---|---|
| 18 | PID1 | 协议 ID 位1 |
| 17 | PID0 | 协议 ID 位0 |
| 16 | RxIPF / RxVlanTag | IP 校验失败 / VLAN 标签 |
| 15 | RxUDPF | UDP 校验失败 |
| 14 | RxTCPF | TCP 校验失败 |

协议解码：UDP=PID1、TCP=PID0、IP=PID1|PID0。

### 6.6 接收错误标志（offset 0 高位）

| 位 | 名称 | 含义 |
|---|---|---|
| 22 | RxRWT | 看门狗超时 |
| 21 | RxRES | 接收错误 |
| 20 | RxRUNT | 过短帧 |
| 19 | RxCRC | CRC 错误 |

### 6.7 接收描述符 opts2（RTL8102E 风格）

| 位 | 名称 | 含义 |
|---|---|---|
| 31 | RxV6F | IPv6 帧 |
| 30 | RxV4F | IPv4 帧 |

### 6.8 描述符填充举例

```c
/* 发送：填地址 + 长度 + 校验 offload，交所有权 */
txd->addr = dma_map_single(...);
txd->opts1 = DescOwn | FirstFrag | LastFrag | (len & 0x1FFF) | TxIPCS;
RTL_W8(tp, TxPoll, NPQ);

/* 接收：post 缓冲并交所有权 */
rxd->addr = rxbuf_dma;
rxd->opts1 = DescOwn | RingEnd;
```

### 6.9 环规模

| 参数 | 值 |
|---|---|
| 默认 TX/RX | 各 256 |
| 最小/最大 | 32 / 1024 |
| 对齐 | 256 字节 |

---

## 七、PHY 寄存器：标准 MII 与私有页

### 7.1 标准 Clause 22 寄存器（0x00~0x1F）

PHY 经 MDIO（Clause 22）访问，地址 0~31。标准寄存器定义：

| 地址 | 名称 | 功能 |
|---|---|---|
| 0x00 | BMCR | 控制：复位、速率、双工、AN 使能、掉电 |
| 0x01 | BMSR | 状态：链路、AN 能力、错误计数 |
| 0x02 | PHY ID1 | PHY 厂商 ID 高 |
| 0x03 | PHY ID2 | PHY 厂商 ID 低 |
| 0x04 | ANAR | 自动协商通告能力 |
| 0x05 | ANLPAR | 链路伙伴能力 |
| 0x06 | ANER | 自动协商扩展 |
| 0x07 | ANNPTR | 下一页发送 |
| 0x08 | ANLNPTR | 链路伙伴下一页 |
| 0x09 | 100BASE-TX 控制 | 百兆控制 |
| 0x10~0x19 | 私有 | Realtek 私有功能 |
| 0x1F | 页选择 | 切换私有页 |

### 7.2 BMCR 关键位

| 位 | 名称 | 含义 |
|---|---|---|
| 15 | Reset | PHY 复位 |
| 12 | AN Enable | 自动协商使能 |
| 11 | Power Down | 掉电 |
| 8 | Duplex | 全双工 |
| 13/6 | Speed | 速率选择 |

### 7.3 私有页机制（0x1F）

通过写 0x1F 选择页，再访问同地址寄存器，实现远超 32 个的私有寄存器空间。驱动中可见：

```c
rtl8101_mdio_write(tp, 0x1F, 0x0001);   /* 切到 page 1 */
gphy_val = rtl8101_mdio_read(tp, 0x1B); /* 读 page1 的 0x1B */
rtl8101_mdio_write(tp, 0x1F, 0x0000);   /* 回到 page 0 */
```

### 7.4 PHY 操作举例

```c
/* 重启自动协商 */
rtl8101_mdio_write(tp, MII_BMCR, BMCR_ANENABLE | BMCR_ANRESTART);
/* 读链路伙伴能力 */
u16 lpa = rtl8101_mdio_read(tp, MII_LPA);
/* 流控：清通告中的 pause 能力 */
u16 anar = rtl8101_mdio_read(tp, MII_ADVERTISE);
rtl8101_mdio_write(tp, MII_ADVERTISE, anar & ~(ADVERTISE_PAUSE_CAP | ADVERTISE_PAUSE_ASYM));
```

### 7.5 PHY 同源关系

- 片内百兆 PHY 与独立 **RTL8201 百兆 PHY 同源**，是其片内集成版本；
- 无独立 PHY 型号与外部引脚，MDIO 访问的是片内 PHY 模块。

---

## 八、ERI / OCP 私有与隐藏寄存器地址全表

> 这些地址经间接窗口访问，datasheet 公开文档大多不记录，属于 [私有]/[隐藏] 空间，是驱动配置高级特性与厂内调试的入口。

### 8.1 ERI 扩展寄存器地址（经 ERIAR/ERIDR）

| 地址 | 属性 | 驱动用途 |
|---|---|---|
| 0xC0 | 私有 | 配置读改写 |
| 0xC7 | 私有 | 模式控制 |
| 0x1B0 | 私有 | 写 0xED03/0，调试/通道控制 |
| 0x1D0 | 私有 | 写 0x4D02/0，功能配置 |
| 0x1DC | 私有 | 写 0x0060，参数配置 |
| 0x1EA | 私有 | 写 0xFA/0x00，状态控制 |
| 0x3F2 | 私有 | 配置读改写 |
| 0x3F8 | 私有 | 配置读改写 |
| 0x3FC | 私有 | 写 0，清状态 |

### 8.2 OCP MAC 地址（经 OCPAR/OCPDR）

| 地址 | 属性 | 驱动用途 |
|---|---|---|
| 0xD006 | 隐藏 | CFG20 识别（&0xFF00==0x0100） |
| 0xD400 | 私有 | 控制位（UPS 等） |
| 0xD408 | 私有 | 功能开关（读-改-写） |
| 0xD40A | 私有 | 关闭 UPS（清位4） |
| 0xE02C/0xE02E | 私有 | 写 0x1880/0x4880，配置 |
| 0xE052 | 私有 | 读改写配置 |
| 0xE0A2 | 私有 | 位0 控制 |
| 0xE63E | 私有 | 关闭 DMA 聚合（清位1~3） |
| 0xE8DE | 私有 | 位14/15 配置 |
| 0xF800+ | 隐藏 | MCU 补丁加载区 |
| 0xFC26~0xFC38 | 私有 | MCU 控制/补丁握手 |

### 8.3 OCP GPHY 命令常量

| 常量 | 值 | 用途 |
|---|---|---|
| GPHY 写命令 | 0x8000F060 | OCP 写 GPHY |
| GPHY 读命令 | 0x0000F060 | OCP 读 GPHY |
| 标准 PHY 基页 | 0x0A40 | GPHY 基页地址 |

### 8.4 访问举例

```c
/* OCP 读-改-写 */
u16 val = rtl8101_mac_ocp_read(tp, 0xD408);
rtl8101_mac_ocp_write(tp, 0xD408, val & ~BIT_0);
/* ERI 字访问 */
rtl8101_eri_write(tp, 0x1B0, 2, 0xED03, ERIAR_ExGMAC);
```

---

## 九、硬件减负（Offload）逐项

### 9.1 驱动声明的能力总表

| 能力 | 宏 | 执行位置 | 说明 |
|---|---|---|---|
| 接收校验和 | NETIF_F_RXCSUM | MAC + 接收描述符 | 硬件校验并标记 |
| IPv4 发送校验 | NETIF_F_IP_CSUM | 发送描述符 + MAC | 硬件计算填充 |
| IPv6 发送校验 | NETIF_F_IPV6_CSUM | 发送描述符 | 部分型号支持 |
| 分散聚合 | NETIF_F_SG | DMA 引擎 | 多物理缓冲零拷贝 |
| TCP 分段 | NETIF_F_TSO | MAC 分段引擎 | 大段自动拆分 |
| TCPv6 分段 | NETIF_F_TSO6 | MAC 分段引擎 | IPv6 大段 |
| VLAN 发送/接收 | NETIF_F_HW_VLAN_TX/RX | MAC | 插入/剥离 VLAN |
| 接收全部 | NETIF_F_RXALL | MAC 过滤 | 混杂/诊断 |
| 保留 FCS | NETIF_F_RXFCS | MAC | 保留帧校验 |
| 高位 DMA | NETIF_F_HIGHDMA | PCI DAC | 64 位寻址 |

### 9.2 型号差异

- **CFG 1~3（初代 8101E）**：关闭 IPv6_CSUM，GSO 限制 32K；
- 较新型号：开启 IPv6_CSUM、TSO6，GSO 提升 64K；
- **Unknown/默认**：不开启 VLAN 与校验，保证兜底安全。

### 9.3 校验与分段机制

- **发送**：描述符置 TxIPCS/TxTCPCS/TxUDPCS，硬件计算；LSO 给 MSS，硬件自动分段补头/CRC。
- **接收**：硬件校验后在描述符给出 RxIPF/RxTCPF/RxUDPF，主机据此跳过软件校验或回退。

### 9.4 流控（802.3x）

CPlusCmd 的 Force_txflow/Force_rxflow 与 PHY 自动协商配合，接收缓冲将满时发 PAUSE 帧，防止丢帧。

---

## 十、自检、环回与线缆测试

### 10.1 ethtool 自检（self_test）

驱动通过 ethtool 提供网卡自检，包含寄存器/中断/环回等测试项，结果以数组返回。

```bash
ethtool -t eth0          # 离线/在线自检
ethtool -t eth0 offline
```

### 10.2 环回测试（Loopback）

| 类型 | 机制 | 用途 |
|---|---|---|
| MAC 环回 | TxConfig 的 TxMACLoopBack（位17） | 验证 MAC 内部数据通路，不经过 PHY |
| PHY 环回 | PHY 寄存器 loopback 位 | 验证 PHY 编解码 |
| 自环回诊断 | datasheet 明确支持 | 厂内/维修诊断 |

```c
/* 进入 MAC 环回：置 TxMACLoopBack，发帧应自发自收 */
RTL_W32(tp, TxConfig, RTL_R32(tp, TxConfig) | TxMACLoopBack);
```

### 10.3 线缆诊断说明

RTL8101 为百兆家族，本驱动未提供千兆/2.5G 家族那样完整的 RTCT 逐线对 TDR 寄存器接口；线缆物理层诊断主要依靠：
- PHY 状态寄存器（链路、错误、错误计数）；
- 环回测试定位故障在 MAC 还是 PHY；
- 配合外部线缆测试仪。更高阶的 RTCT 线缆测试见 RTL8168/8125 手册。

---

## 十一、EEPROM / OTP / MCU 补丁

### 11.1 EEPROM 位操作（bit-bang）

经 Cfg9346 的 EECS/EESK/EEDI/EEDO 位模拟时序，时钟速率 3。操作码（八进制）：

| 操作 | 码 | 含义 |
|---|---|---|
| READ | 06 | 读 |
| WRITE | 05 | 写 |
| ERASE | 07 | 擦除 |
| EWEN | 19 | 写使能 |
| EWDS | 16 | 写禁止 |

```c
/* 读 EEPROM 一个字（rtltool 也可用户态读） */
rtl8101_eeprom_read_sc(tp, &data, addr);
/* 写前先 EWEN，写完 EWDS 保护 */
```

### 11.2 OTP 与无 EEPROM

- 无外部 EEPROM 时，芯片从内部 OTP（一次性可编程）加载默认配置与 MAC；
- 驱动运行时写 IDR 可临时改 MAC，掉电恢复 OTP/EEPROM 默认值。

### 11.3 MCU 补丁（Patch Code）

驱动内置 `mcu_patch_code_8107e_2`、`mcu_patch_code_8107e_3` 两个补丁数组，针对 RTL8107E 等型号，在初始化时把补丁写入 OCP 0xF800 起的补丁区，经 0xFC26~0xFC38 握手加载，修正片内管理固件/PHY 行为。

```c
/* 加载 MCU 补丁：写 OCP 补丁区并握手 */
rtl8101_write_firmware(...);
```

---

## 十二、电源管理与唤醒

### 12.1 电源模式

支持 PCI 电源管理（PMEnable），PHY 提供 PowerSaveStatus（节能状态），可在低功耗状态降低功耗。

### 12.2 局域网唤醒（WOL）

| 唤醒源 | 配置位 |
|---|---|
| Magic Packet | Config3 MagicPacket |
| 链路唤醒 | Config3 LinkUp |
| 单播/多播/广播帧 | Config5 UWF/MWF/BWF |
| LAN 唤醒 | Config5 LanWake |

```c
RTL_W8(tp, Cfg9346, Cfg9346_Unlock);
RTL_W8(tp, Config3, RTL_R8(tp, Config3) | MagicPacket);
RTL_W8(tp, Cfg9346, Cfg9346_Lock);
```

### 12.3 节能特性

驱动支持 ALDPS/绿色节能（OCP 0xD400/0xD40A 控制 UPS），空闲时进入低功耗，有流量时快速唤醒。

---

## 十三、Linux 调试方法大全

> 本章覆盖从用户态寄存器直读、标准工具、内核动态调试到抓包/性能的完整手段，是 bring-up 与问题定位的实战手册。

### 13.1 rtltool：用户态直读寄存器（官方 ioctl 通道）

驱动通过 `SIOCRTLTOOL`（= SIOCDEVPRIVATE+1）ioctl 暴露私有空间读写。命令结构：

```c
struct rtltool_cmd {
    u32 cmd;     /* 命令号 */
    u32 offset;  /* 寄存器/PHY/OCP 地址 */
    u32 len;     /* 访问长度（字节） */
    u32 data;    /* 读/写数据 */
};
```

命令枚举（rtltool.h）：

| 命令 | 作用 |
|---|---|
| RTLTOOL_READ_MAC / WRITE_MAC | MMIO 寄存器（1/2/4 字节） |
| RTLTOOL_READ_PHY / WRITE_PHY | 片内 PHY（MDIO） |
| RTLTOOL_READ_EPHY / WRITE_EPHY | 扩展 PHY |
| RTLTOOL_READ_ERI / WRITE_ERI | ERI 扩展寄存器 |
| RTLTOOL_READ_PCI / WRITE_PCI | PCI 配置空间 |
| RTLTOOL_READ_EEPROM / WRITE_EEPROM | EEPROM |
| RTLTOOL_READ_OOB_MAC / WRITE_OOB_MAC | OOB MAC |
| RTLTOOL_READ_MAC_OCP / WRITE_MAC_OCP | MAC OCP |
| RTLTOOL_DIRECT_READ_PHY_OCP / WRITE_PHY_OCP | PHY OCP |
| RTLTOOL_ENABLE_PCI_DIAG / DISABLE_PCI_DIAG | PCI 诊断开关 |

完整用户态示例：

```c
/* rtltool_dump.c  gcc rtltool_dump.c -o rtltool_dump */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <net/if.h>
#include <linux/sockios.h>

#define SIOCRTLTOOL (SIOCDEVPRIVATE + 1)
struct rtltool_cmd { unsigned cmd, offset, len, data; };

/* 命令号（与内核 rtltool.h 对应） */
#define RTLTOOL_READ_MAC 0x01
#define RTLTOOL_READ_PHY 0x03
#define RTLTOOL_READ_ERI 0x07
#define RTLTOOL_READ_MAC_OCP 0x15

static int rtl_read(int fd, const char *ifname,
                    unsigned cmd, unsigned off, unsigned len)
{
    struct ifreq ifr;
    struct rtltool_cmd r;
    memset(&ifr, 0, sizeof(ifr));
    strncpy(ifr.ifr_name, ifname, IFNAMSIZ - 1);
    r.cmd = cmd; r.offset = off; r.len = len; r.data = 0;
    ifr.ifr_data = (void *)&r;
    if (ioctl(fd, SIOCRTLTOOL, &ifr) < 0) { perror("ioctl"); return -1; }
    printf("0x%04x = 0x%08x\n", off, r.data);
    return 0;
}

int main(int argc, char **argv)
{
    const char *ifname = argc > 1 ? argv[1] : "eth0";
    int fd = socket(AF_INET, SOCK_DGRAM, 0);
    rtl_read(fd, ifname, RTLTOOL_READ_MAC, 0x37, 1);  /* ChipCmd */
    rtl_read(fd, ifname, RTLTOOL_READ_MAC, 0x3E, 2);  /* IntrStatus */
    rtl_read(fd, ifname, RTLTOOL_READ_PHY, 0x01, 2);  /* BMSR */
    rtl_read(fd, ifname, RTLTOOL_READ_MAC_OCP, 0xD006, 2);
    close(fd);
    return 0;
}
```

> 注意：内核侧对 PHY/ERI/OCP 访问用 `spin_lock_irqsave` 保护，用户态可安全调用；写操作会影响硬件，务必先确认地址含义。

### 13.2 ethtool 标准工具

```bash
ethtool -i eth0          # 驱动名/版本/固件/bus-info（PCI 地址）
ethtool eth0             # 链路状态、速率、双工、自动协商
ethtool -g eth0          # 描述符环（ring）当前/最大
ethtool -G eth0 rx 512 tx 512   # 调整环大小
ethtool -k eth0          # 硬件减负开关状态（校验/TSO/VLAN/gro/gso）
ethtool -K eth0 tso on rx on tx on gso off   # 开关减负
ethtool -d eth0          # 寄存器 dump
ethtool -e eth0          # EEPROM dump
ethtool -t eth0          # 网卡自检
ethtool --show-eee eth0  # EEE 节能状态
ethtool -S eth0          # 网卡私有统计计数器
ethtool -a eth0          # 流控（pause）状态
ethtool -c eth0          # 中断合并（coalesce）
ethtool -C eth0 rx-usecs 50   # 调中断缓解
ethtool -P eth0          # 永久 MAC 地址
ethtool -p eth0 10       # 定位网卡（LED 闪烁）
```

### 13.3 ip / 链路与地址

```bash
ip link show eth0                 # 链路、MAC、UP/DOWN、offload 标志
ip -s link show eth0              # 收发包/错误/丢弃统计
ip addr show eth0                 # IP 地址
ip -d link show eth0              # 驱动细节
ethtool -i eth0 | grep bus-info   # 得到 PCI 槽位
```

### 13.4 内核日志与启动参数

```bash
dmesg | grep -i eth0              # 枚举/版本/链路/错误
dmesg -w                          # 实时跟踪链路变化与中断
lspci -vvv -s 02:00.0             # PCI 配置、能力、LnkSta 速率
```

驱动模块参数（以 r8101 为例）：

```bash
modinfo r8101                     # 查看可用参数
modprobe r8101 debug=1            # 打开调试输出（若支持）
```

### 13.5 动态调试（Dynamic Debug）

```bash
# 打开驱动所有 pr_debug/dev_dbg
echo 'module r8101 +p' > /sys/kernel/debug/dynamic_debug/control
# 只打开某个文件
echo 'file r8101_n.c +p' > /sys/kernel/debug/dynamic_debug/control
# 关闭
echo 'module r8101 -p' > /sys/kernel/debug/dynamic_debug/control
cat /sys/kernel/debug/dynamic_debug/control | grep r8101
```

### 13.6 ftrace / tracepoint

```bash
cd /sys/kernel/debug/tracing
echo function > current_tracer
echo r8101* > set_ftrace_filter
echo 1 > tracing_on
cat trace_pipe                    # 跟踪驱动函数调用
# 网络事件 tracepoint
echo 1 > events/net/enable
echo 1 > events/net/netif_receive_skb/enable
```

### 13.7 sysfs / procfs

```bash
ls /sys/class/net/eth0/device/    # 设备模型、驱动链接、资源
cat /sys/class/net/eth0/device/uevent
ls /sys/class/net/eth0/queues/    # 收发队列
cat /proc/interrupts | grep eth0  # 各中断在 CPU 上的分布
cat /proc/net/dev                 # 内核网络统计
```

### 13.8 抓包与丢包定位

```bash
tcpdump -i eth0 -nn -e -vv        # 抓包（-e 含 MAC，-vv 细节）
tcpdump -i eth0 -w cap.pcap       # 存盘后 Wireshark 分析
# 内核丢包点
dropwatch -l kas                  # 监控内核丢弃位置
perf top                          # CPU 热点（驱动/软中断）
perf record -g -a -- sleep 10
```

### 13.9 PHY 层调试

```bash
# 内核 PHY 子系统（较新内核）
ls /sys/class/mdio_bus/
cat /sys/kernel/debug/mdio/*/phy-*/phy_registers 2>/dev/null
# 用 devmem2 直读 MMIO（需知道 BAR 映射后的物理地址）
devmem2 0xFxxxxxxx                # 读寄存器（谨慎）
```

### 13.10 典型问题定位流程

| 现象 | 排查顺序 |
|---|---|
| 网卡不识别 | lspci → dmesg → 驱动是否加载/版本识别是否 Unknown |
| 链路不通 | ethtool eth0 → PHYstatus → PHY 环回 → 线缆/对端 |
| 丢包 | ip -s → ethtool -S → dropwatch → 环大小/中断 → FIFO 溢出 |
| 性能低 | 减负是否生效(-k) → 中断分布 → 中断合并 → DMA 突发/流控 |
| 校验错误 | 描述符校验失败标志 → 关硬件校验(-K)对比 → PHY/线缆 |
| 无法唤醒 | Config3/5 WOL 位 → ethtool 唤醒设置 → PME/电源 |

### 13.11 调试注意事项

1. 寄存器写前先 `Cfg9346 Unlock`，写完 `Lock`；
2. 私有/隐藏地址（ERI/OCP）无公开文档，改动前先读并备份原值；
3. 环回测试会中断正常收发，建议在维护窗口执行；
4. rtltool 写 EEPROM/OTP 风险高，错误内容可能导致无法枚举，务必先 dump 备份。

---

## 十四、附录：速查与参考

### 14.1 关键地址速查

| 地址 | 寄存器 | 地址 | 寄存器 |
|---|---|---|---|
| 0x00 | MAC0 | 0x37 | ChipCmd |
| 0x08 | MAR0 | 0x3E | IntrStatus |
| 0x20 | TxDescAddr | 0x40 | TxConfig |
| 0x36 | ERSR | 0x50 | Cfg9346 |
| 0x60 | PHYAR | 0x70 | ERIDR |
| 0x74 | ERIAR | 0x80 | EPHYAR |
| 0xB0 | OCPDR | 0xB4 | OCPAR |
| 0xE0 | CPlusCmd | 0xF8 | PHYIO |

### 14.2 参考资料

- Realtek RTL8101E-GR Datasheet Rev1.1（2006）
- Realtek r8101 官方 Linux 驱动源码 r8101_n.c / r8101.h / rtltool.c / rtl_eeprom.h
- Linux 内核文档：Documentation/networking/、dynamic-debug-howto
- 对照阅读：RTL815x 深度技术手册（USB 同源架构）、RTL8168/8125 手册（速率演进）

> 本手册寄存器/位段/描述符值均以官方驱动源码为准，datasheet 佐证；标注为私有/隐藏的内容可能随硅步进变化，实际调试请以具体型号的驱动版本为准。
