> [English](rtl8168-family-manual.en.md) · [**简体中文**](rtl8168-family-manual.md) · [繁體中文](rtl8168-family-manual.zh-Hant.md)

# RTL8168 家族深度技术手册：PCI Express 千兆以太网控制器（增强版）

> 本手册聚焦 Realtek **RTL8168 家族**（PCI Express 接口的 10/100/1000M 三速集成以太网控制器），以 RTL815x USB 深度手册为对标，逐项展开寄存器（公开/私有/隐藏）、描述符位段、固件字节码、RSS 多队列、CDT 线缆诊断、自检环回、硬件减负与 **Linux 调试方法**。
> 依据：Realtek **RTL8111B/8168B Registers Datasheet Rev1.0**（75 页，逐位寄存器）、官方 Linux 驱动 **r8168 v8.057.00** 源码（r8168_n.c / r8168.h / r8168_firmware.c / r8168_rss.c / rtltool.c）。

## 目录

1. 家族定位与总览
2. 型号枚举与后缀区别（37 CFG + 版本识别）
3. 通信原理与数据通路
4. 主机接口与寄存器访问机制
5. MMIO 寄存器逐项详解（G1~G14）
6. DMA 描述符逐位详解
7. PHY 寄存器：标准 MII 与私有页
8. ERI / OCP 私有与隐藏寄存器
9. 固件字节码解释器（主机执行）
10. RSS 多队列与中断
11. 硬件减负逐项
12. 自检、环回与 CDT 线缆诊断
13. EEPROM / eFuse / 电源 / WOL
14. 光纤与 Clause 45
15. Linux 调试方法大全

---

## 一、家族定位与总览

### 1.1 单芯片集成了什么

RTL8168 家族是 Realtek 出货量最大的**千兆板载网卡**单芯片，一颗芯片内集成：

- 符合 IEEE 802.3 的**三速 MAC**（10/100/1000）；
- **PCI Express 总线控制器 + PCIe PHY**（早期 PCIe 1.1，后期 2.x）；
- 片内**千兆 PHY**（与独立 RTL8211 同源）；
- DMA 引擎、收发 FIFO、描述符 ring 控制器；
- 可选外部 EEPROM（9346/93C46）或内部 **eFuse/OTP**；
- 后期型号集成管理微处理器（运行固件字节码）、RSS、DASH、PTP 等。

### 1.2 速率轴上的位置

| 家族 | 速率 | 描述符 | 队列 |
|---|---|---|---|
| RTL8101 | 百兆 | 16B | 单队列 |
| **RTL8168** | **千兆** | 16B/32B | 2TX/4RX |
| RTL8125 | 2.5G | 32B | 多队列 |

### 1.3 与 USB 家族的同源关系

RTL8168 与 RTL815x 共享同一套 MAC/PHY/描述符设计语言，差异仅在主机侧：USB 家族用 USB 端点 + 批量传输，PCIe 家族用 MMIO 寄存器 + 总线主控 DMA。间接访问通道（PHYAR/ERIAR/OCPAR）的位段编码几乎一致。

---

## 二、型号枚举与后缀区别

### 2.1 PCI Device ID

| Device ID | 说明 |
|---|---|
| 0x8168 | 主流千兆 |
| 0x8161 | 变体 |
| 0x2502 / 0x2600 | 后期/移动 |
| 0x4300 | D-Link 定制 |

同一 PCI ID 下，靠 `rtl_chip_info[]` 的 **37 个 CFG_METHOD** 与版本寄存器区分具体市场型号。

### 2.2 完整型号表（37 CFG）

| CFG | 市场型号 | 固件 | Jumbo |
|---|---|---|---|
| 1~3 | RTL8168B/8111 | — | 4K |
| 4~6 | RTL8168C/8111C | — | 6K |
| 7~8 | RTL8168CP/8111CP | — | 6K |
| 9~10 | RTL8168D/8111D | 8168D | 9K |
| 11~13 | RTL8168DP/8111DP | — | 9K |
| 14~15 | RTL8168E/8111E | 8168E | 9K |
| 16~17 | RTL8168E-VL/8111E-VL | 8168E | 9K |
| 18~19 | RTL8168F/8111F | 8168F | 9K |
| 20 | RTL8411 | 8411 | 9K |
| 21~22 | RTL8168G/8111G | 8168G | 9K |
| 23 | RTL8168EP/8111EP | 8168EP | 9K |
| 24~25 | RTL8168GU/8111GU | 8168G | 9K |
| 26 | 8411B | 8411 | 9K |
| 27~28 | RTL8168EP/8111EP | 8168EP | 9K |
| 29~30 | RTL8168H/8111H | 8168H | 9K |
| 31~34 | RTL8168FP/8111FP | 8168FP | 9K |
| 35~36 | RTL8168H/8111H | 8168H | 9K |
| 37 | RTL8168M/8111M | 8168H | 9K |
| 0xFF | Unknown | — | 1K |

### 2.3 后缀含义

- **无后缀（B/C/D/E/F/G/H）**：基础步进，每代改进工艺、功耗、PHY、减负；
- **P（CP/DP/EP/FP/CP）**：增强/修订步进（Plus），通常修 bug、改进电气；
- **VL（E-VL）**：特定板卡/低价变体；
- **U（GU）**：封装/功耗或市场细分版本；
- **M（8168M）**：后期移动/低功耗衍生；
- **8411/8411B**：衍生型号编号，独立于 8168 命名但同驱动管理。

### 2.4 版本识别机制（rtl8168_get_mac_version）

读 `TxConfig(0x40)`：版本组 = val & `0x7C800000`，ICVerID = val & `0x00700000`。版本组决定大系列，ICVerID 决定步进。

| 版本组 | 对应 CFG |
|---|---|
| 0x30000000 | 1 |
| 0x38000000 | 2~3 |
| 0x03C00000 | 4~6 |
| 0x03C80000 | 7~8 |
| 0x28000000 | 9~10 |
| 0x28800000 | 11~13 |
| 0x2C000000 | 14~15 |
| 0x2C800000 | 16~17 |
| 0x48000000 | 18~19 |
| 0x48800000 | 20 |
| 0x4C000000 | 21~22 |
| 0x50000000 | 23,27,28 |
| 0x50800000 | 24~25 |
| 0x5C800000 | 26 |
| 0x54000000 | 29~30,35,36 |
| 0x54800000 | 31~34 |
| 0x6C000000 | 37 |

CFG 35/36 需再读 OCP `0xD006`：`&0xFF00==0x0100`→35，`==0x0300`→36。无法识别的步进置 `HwIcVerUnknown`，按保守默认处理。

### 2.5 eFuse 版本随型号演进

| eFuse 版本 | 适用 |
|---|---|
| NOT_SUPPORT | B/C/CP（CFG1~8） |
| V1 | D/DP（CFG9~13） |
| V2 | E（CFG14~15） |
| V3 | E-VL 及以后（CFG16+） |

---

## 三、通信原理与数据通路

### 3.1 发送路径（TX）

1. 驱动在主机内存构造 skb，映射为 DMA 地址，填入 TX 描述符（含 offload 位、MSS、VLAN）；
2. 写 `TxPoll`（NPQ/HPQ）或门铃，通知网卡；
3. 网卡 PCIe 总线主控经 DMA 读描述符与数据到 TX FIFO；
4. MAC 加帧头/补 padding/计算 CRC（或执行 TSO 分段），经 PHY 串行化到网线；
5. 完成后清描述符 DescOwn，触发 TX 中断，驱动回收。

### 3.2 接收路径（RX）

1. 驱动预先 post 一批 RX 描述符（指向空 skb 缓冲）并置 DescOwn；
2. PHY 收模拟信号→解码→MAC 校验地址/过滤；
3. 数据入 RX FIFO，网卡经 DMA 写入主机缓冲；
4. 写回描述符状态（协议、校验结果、VLAN、错误），清 DescOwn；
5. 触发 RX 中断/NAPI，驱动取帧上送协议栈并补 post 新缓冲。

### 3.3 流控与 FIFO

接收将满时，MAC 经 PHY 发 PAUSE 帧（802.3x），对端暂停发送，避免 FIFO 溢出丢帧；PHYstatus 给出 TxFlowCtrl/RxFlowCtrl 协商结果。

---

## 四、主机接口与寄存器访问机制

### 4.1 PCIe BAR 与 MMIO

网卡在 PCIe 配置空间声明一个 Memory BAR，驱动 ioremap 后通过 MMIO 直接读写寄存器。访问宽度 8/16/32 位，寄存器空间约 256 字节。

```c
#define RTL_R8(reg)   readb(tp->mmio + (reg))
#define RTL_R16(reg)  readw(tp->mmio + (reg))
#define RTL_R32(reg)  readl(tp->mmio + (reg))
#define RTL_W8(reg,v) writeb((v), tp->mmio + (reg))
```

### 4.2 六类私有访问通道

| 通道 | 寄存器 | 访问对象 |
|---|---|---|
| PHYAR | 0x60 | 片内 PHY（MDIO，reg 0~31） |
| PHYIO | 0xF8 | PHY IO |
| EPHYAR | 0x80 | 扩展 PHY（reg 0~63） |
| CSI | 0x64/0x68 | PCI 配置空间间接 |
| ERI | 0x70/0x74 | 扩展寄存器（ExGMAC/MSIX/ASF） |
| OCP | 0xB0/0xB4 | MAC OCP / GPHY OCP |

### 4.3 PHY 访问通用格式

Flag=0x80000000（忙/写），reg 移位 16（PHYAR 掩码 0x1F，EPHYAR 掩码 0x3F），data 掩码 0xFFFF。

```c
static void mdio_write(struct rtl8168_private *tp, u8 reg, u16 data)
{
    RTL_W32(tp, PHYAR, 0x80000000 | (reg << 16) | data);
    while (RTL_R32(tp, PHYAR) & 0x80000000) udelay(10);
}
```

### 4.4 ERI 与 OCP-GPHY

- ERI：Type（ExGMAC=0/MSIX=1/ASF=2）移位 16，ByteEn 移位 12，地址 4 字节对齐；
- OCP GPHY：写命令 0x8000F060、读命令 0x0000F060，标准 PHY 基页 0x0A40。

---

## 五、MMIO 寄存器逐项详解

> 标注 [公开]/[私有]/[隐藏]。[公开] = datasheet 记录；[私有] = 驱动内部；[隐藏] = 调试/测试。

### G1 MAC 地址与多播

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
- **功能**：硬件 MAC 地址高 2 字节（IDR4~IDR5）。

**操作举例**

```c
u16 idr4 = RTL_R16(tp, MAC4);
RTL_W16(tp, MAC4, *(u16 *)(sa->sa_data + 4));
```

#### `0x08` MAR0　[公开]

- **域**：MAC　**访问宽度**：dword　**属性**：公开
- **功能**：多播过滤 8 字节（64 位哈希），全 1 收所有多播。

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
RTL_W32(tp, CounterAddrLow, (paddr & DMA_BIT_MASK(32)) | CounterReset);
```

#### `0x14` CounterAddrHigh　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：Tally 计数器主机物理地址高 32 位。

**操作举例**

```c
RTL_W32(tp, CounterAddrHigh, (u64)paddr >> 32);
```

#### `0x18` CustomLED　[私有]

- **域**：MAC　**访问宽度**：dword　**属性**：私有
- **功能**：自定义 LED 行为。

**操作举例**

```c
u32 led = RTL_R32(tp, CustomLED);
RTL_W32(tp, CustomLED, led | LED_BLINK_SLOW);
```

### G3 描述符环基址

#### `0x20` TxHDescStartAddrLow（HPQ）　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：高优先级 TX 环基址低 32 位。早期 B 版本 HPQ/NPQ 地址顺序与后期相反，驱动条件编译区分。

**操作举例**

```c
RTL_W32(tp, TxHDescStartAddrLow, hphy & DMA_BIT_MASK(32));
```

#### `0x24` TxHDescStartAddrHigh（HPQ）　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：高优先级 TX 环基址高 32 位。

**操作举例**

```c
RTL_W32(tp, TxHDescStartAddrHigh, (u64)hphy >> 32);
```

#### `0x28` TxDescStartAddrLow（NPQ）　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：普通 TX 环基址低 32 位。

**操作举例**

```c
RTL_W32(tp, TxDescStartAddrLow, phy & DMA_BIT_MASK(32));
```

#### `0x2C` TxDescStartAddrHigh（NPQ）　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：普通 TX 环基址高 32 位。

**操作举例**

```c
RTL_W32(tp, TxDescStartAddrHigh, (u64)phy >> 32);
```

#### `0xE4` RxDescAddrLow　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：RX 环基址低 32 位（64 位）。

**操作举例**

```c
RTL_W32(tp, RxDescAddrLow, rphy & DMA_BIT_MASK(32));
```

#### `0xE8` RxDescAddrHigh　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：RX 环基址高 32 位。

**操作举例**

```c
RTL_W32(tp, RxDescAddrHigh, (u64)rphy >> 32);
```

### G4 Flash、命令与早期接收

#### `0x30` FLASH　[私有]

- **域**：固件　**访问宽度**：dword　**属性**：私有
- **功能**：Flash/固件相关接口，配合固件加载。

**操作举例**

```c
u32 flash = RTL_R32(tp, FLASH);
```

#### `0x36` ERSR　[公开]

- **域**：MAC　**访问宽度**：byte　**属性**：公开
- **功能**：早期接收状态（Early Rx Status）。

**操作举例**

```c
u8 ersr = RTL_R8(tp, ERSR);
```

#### `0x37` ChipCmd　[公开]

- **域**：命令　**访问宽度**：byte　**属性**：公开
- **功能**：命令寄存器，控制复位、收发使能、停止。

| 位段 | 值 | 含义 |
|---|---|---|
| StopReq | 0x80 | 停止 |
| CmdReset | 0x10 | 软复位 |
| CmdRxEnb | 0x08 | 收使能 |
| CmdTxEnb | 0x04 | 发使能 |
| RxBufEmpty | 0x01 | 缓冲空 |

**操作举例**

```c
RTL_W8(tp, ChipCmd, CmdReset);
RTL_W8(tp, ChipCmd, CmdTxEnb | CmdRxEnb);
```

#### `0x38` TxPoll　[公开]

- **域**：命令　**访问宽度**：byte　**属性**：公开
- **功能**：发送轮询，通知网卡立即轮询对应环。

| 位段 | 值 | 含义 |
|---|---|---|
| HPQ | 0x80 | 轮询高优先级 |
| NPQ | 0x40 | 轮询普通 |
| FSWInt | 0x01 | 强制软中断 |

**操作举例**

```c
RTL_W8(tp, TxPoll, NPQ);
```

### G5 中断（主 + 多队列）

#### `0x3C` IntrMask　[公开]

- **域**：中断　**访问宽度**：word　**属性**：公开
- **功能**：中断屏蔽，1 表示允许。

**操作举例**

```c
RTL_W16(tp, IntrMask, RxOK | TxOK | LinkChg | RxFIFOOver);
```

#### `0x3E` IntrStatus　[公开]

- **域**：中断　**访问宽度**：word　**属性**：公开
- **功能**：中断状态，写 1 清。

| 位段 | 值 | 位段 | 值 |
|---|---|---|---|
| SYSErr | 0x8000 | RxFIFOOver | 0x0040 |
| PCSTimeout | 0x4000 | LinkChg | 0x0020 |
| SWInt | 0x0100 | RxDescUnavail | 0x0010 |
| TxDescUnavail | 0x0080 | TxErr/TxOK/RxErr/RxOK | 0x0008/4/2/1 |

**操作举例**

```c
u16 st = RTL_R16(tp, IntrStatus);
RTL_W16(tp, IntrStatus, st);
```

#### `0x84` IntrMask1　[私有]

- **域**：中断　**访问宽度**：byte　**属性**：私有
- **功能**：多队列附加中断屏蔽 1。

**操作举例**

```c
RTL_W8(tp, IntrMask1, im1);
```

#### `0x85` IntrMask2　[私有]

- **域**：中断　**访问宽度**：byte　**属性**：私有
- **功能**：多队列附加中断屏蔽 2。

**操作举例**

```c
RTL_W8(tp, IntrMask2, im2);
```

#### `0x86` IntrStatus1　[私有]

- **域**：中断　**访问宽度**：byte　**属性**：私有
- **功能**：多队列附加中断状态 1，配合 RSS 分发。

**操作举例**

```c
u8 is1 = RTL_R8(tp, IntrStatus1);
```

#### `0x87` IntrStatus2　[私有]

- **域**：中断　**访问宽度**：byte　**属性**：私有
- **功能**：多队列附加中断状态 2。

**操作举例**

```c
u8 is2 = RTL_R8(tp, IntrStatus2);
```

#### `0xC0` IntrMask3　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：第三组中断屏蔽（队列/功能事件）。

**操作举例**

```c
RTL_W32(tp, IntrMask3, im3);
```

#### `0xC1` IntrStatus3　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：第三组中断状态。

**操作举例**

```c
u32 is3 = RTL_R32(tp, IntrStatus3);
```

### G6 配置与定时器

#### `0x40` TxConfig　[公开]

- **域**：配置　**访问宽度**：dword　**属性**：公开
- **功能**：承载版本组（0x7C800000）、ICVerID（0x00700000）、TX DMA 突发（位8~10）、环回（位17）。

**操作举例**

```c
u32 tcr = RTL_R32(tp, TxConfig);
u32 group = tcr & 0x7C800000;
RTL_W32(tp, TxConfig, (tcr & ~(0x7 << 8)) | (burst << 8));
```

#### `0x44` RxConfig　[公开]

- **域**：配置　**访问宽度**：dword　**属性**：公开
- **功能**：RX DMA 突发、128 中断、9356 选择。

**操作举例**

```c
RTL_W32(tp, RxConfig, RX_DMA_BURST | RxCfg_128_int_en);
```

#### `0x48` TCTR　[公开]

- **域**：定时器　**访问宽度**：dword　**属性**：公开
- **功能**：定时器计数。

**操作举例**

```c
u32 tctr = RTL_R32(tp, TCTR);
```

### G7 EEPROM、Config0~5

#### `0x50` Cfg9346　[公开]

- **域**：EEPROM　**访问宽度**：byte　**属性**：公开
- **功能**：EEPROM 控制/状态，Unlock=0xC0/Lock=0；EECS=位3/EESK=位2/EEDI=位1/EEDO=位0。

**操作举例**

```c
RTL_W8(tp, Cfg9346, 0xC0);
RTL_W8(tp, Cfg9346, 0);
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
- **功能**：LEDS（位7/6）、MEMMAP、IOMAP、VPD、PMEnable。

**操作举例**

```c
RTL_W8(tp, Config1, (RTL_R8(tp, Config1) & ~0xC0) | LED_MODE_1);
```

#### `0x53` Config2　[公开]

- **域**：配置　**访问宽度**：byte　**属性**：公开
- **功能**：PMSTS_En 等电源状态控制。

**操作举例**

```c
RTL_W8(tp, Config2, RTL_R8(tp, Config2) | PMSTS_En);
```

#### `0x54` Config3　[公开]

- **域**：配置　**访问宽度**：byte　**属性**：公开
- **功能**：MagicPacket、LinkUp（WOL 触发）。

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
- **功能**：BWF/MWF/UWF、ECRCEN、Jumbo、LanWake、PMEStatus。

**操作举例**

```c
RTL_W8(tp, Config5, RTL_R8(tp, Config5) | Jumbo_En);
```

#### `0x57` TDFNR　[私有]

- **域**：配置　**访问宽度**：byte　**属性**：私有
- **功能**：发送 FIFO/描述符控制。

**操作举例**

```c
u8 tdfnr = RTL_R8(tp, TDFNR);
```

### G8 定时中断

#### `0x58` TimeInt0　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：周期定时中断 0，用于轮询链路、看门狗、无中断模式。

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
- **功能**：PHY 访问，Flag=0x80000000，reg 移位16（掩码0x1F），data 掩码0xFFFF。

**操作举例**

```c
RTL_W32(tp, PHYAR, 0x80000000 | (reg << 16) | data);
while (RTL_R32(tp, PHYAR) & 0x80000000) udelay(10);
```

#### `0x6C` PHYstatus　[公开]

- **域**：PHY　**访问宽度**：byte　**属性**：公开
- **功能**：PHY 状态（只读）。

| 位段 | 值 | 含义 |
|---|---|---|
| PowerSaveStatus | 0x80 | 节能 |
| TxFlowCtrl/RxFlowCtrl | 0x40/0x20 | 流控 |
| _1000bpsF | 0x10 | 千兆全双工 |
| _100bps/_10bps | 0x08/0x04 | 百兆/十兆 |
| LinkStatus | 0x02 | 链路 |
| FullDup | 0x01 | 全双工 |

**操作举例**

```c
u8 ps = RTL_R8(tp, PHYstatus);
bool giga = ps & _1000bpsF;
```

#### `0x7C` EPHY_RXER_NUM　[私有]

- **域**：PHY　**访问宽度**：dword　**属性**：私有
- **功能**：扩展 PHY 接收错误计数。

**操作举例**

```c
u32 rxer = RTL_R32(tp, EPHY_RXER_NUM);
```

#### `0x80` EPHYAR　[公开]

- **域**：PHY　**访问宽度**：dword　**属性**：公开
- **功能**：扩展 PHY，reg 掩码0x3F（64 寄存器）。

**操作举例**

```c
RTL_W32(tp, EPHYAR, 0x80000000 | (ereg << 16) | edata);
```

#### `0xF8` PHYIO　[公开]

- **域**：PHY　**访问宽度**：dword　**属性**：公开
- **功能**：PHY IO 访问。

**操作举例**

```c
RTL_W32(tp, PHYIO, 0x80000000 | (reg << 16) | data);
```

### G10 间接通道

#### `0x64` CSIDR　[私有]

- **域**：配置　**访问宽度**：dword　**属性**：私有
- **功能**：PCI 配置间接数据。

**操作举例**

```c
u32 csi = RTL_R32(tp, CSIDR);
```

#### `0x68` CSIAR　[私有]

- **域**：配置　**访问宽度**：dword　**属性**：私有
- **功能**：PCI 配置间接地址，ByteEn 移位12，地址掩码0xFFF。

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
- **功能**：扩展寄存器间接地址，Type 移位16，ByteEn 移位12，地址4字节对齐。

**操作举例**

```c
RTL_W32(tp, ERIAR, 0x80000000 | (ExGMAC << 16) | (0xF << 12) | (offset & 0xFFF));
```

### G11 RSS 间接表

#### `0x90` Rss_indir_tbl / RSS_KEY_8168　[私有]

- **域**：RSS　**访问宽度**：byte　**属性**：私有
- **功能**：RSS 间接重定向表，决定哈希结果到接收队列的映射；同区域也承载 RSS key。

**操作举例**

```c
RTL_W8(tp, Rss_indir_tbl + i, queue_mask);
```

#### `0xB8` RSS_CTRL　[私有]

- **域**：RSS　**访问宽度**：dword　**属性**：私有
- **功能**：RSS 控制（使能/哈希类型）。

**操作举例**

```c
RTL_W32(tp, RSS_CTRL, RSS_ENABLE | RSS_HASH_IPV4_TCP);
```

#### `0xC0` Q_NUM_CTRL　[私有]

- **域**：RSS　**访问宽度**：dword　**属性**：私有
- **功能**：队列数量控制（与 IntrMask3 同地址，依版本复用）。

**操作举例**

```c
RTL_W32(tp, Q_NUM_CTRL, (nq - 1) << 8);
```

### G12 隐藏调试、电源、MCU 与 eFuse

#### `0x6D` MACDBG　[隐藏]

- **域**：调试　**访问宽度**：byte　**属性**：隐藏
- **功能**：MAC 调试，配合 CPlusCmd 的 Macdbgo_oe/Macdbgo_sel 引出内部信号。

**操作举例**

```c
u8 mdbg = RTL_R8(tp, MACDBG);
```

#### `0x6E` GPIO　[私有]

- **域**：GPIO　**访问宽度**：byte　**属性**：私有
- **功能**：通用 IO（GPIO_en=位0），控制外部器件。

**操作举例**

```c
RTL_W8(tp, GPIO, RTL_R8(tp, GPIO) | GPIO_OUT);
```

#### `0x6F` PMCH　[私有]

- **域**：电源　**访问宽度**：byte　**属性**：私有
- **功能**：电源管理通道。

**操作举例**

```c
u8 pmch = RTL_R8(tp, PMCH);
```

#### `0xD1` DBG_reg　[隐藏]

- **域**：调试　**访问宽度**：dword　**属性**：隐藏
- **功能**：内部调试观测点。

**操作举例**

```c
u32 dbg = RTL_R32(tp, DBG_reg);
```

#### `0xD2` TwiCmdReg　[私有]

- **域**：两线　**访问宽度**：dword　**属性**：私有
- **功能**：两线（TWI/I2C 风格）命令寄存器，与外部/内部从设备通信。

**操作举例**

```c
RTL_W32(tp, TwiCmdReg, twi_cmd);
```

#### `0xD3` MCUCmd_reg　[隐藏]

- **域**：MCU　**访问宽度**：dword　**属性**：隐藏
- **功能**：MCU 命令/状态：Now_is_oob=位7、Txfifo_empty=位5、Rxfifo_empty=位4。

**操作举例**

```c
u32 mcu = RTL_R32(tp, MCUCmd_reg);
```

#### `0xDA` RxMaxSize　[公开]

- **域**：MAC　**访问宽度**：word　**属性**：公开
- **功能**：最大接收帧尺寸。

**操作举例**

```c
RTL_W16(tp, RxMaxSize, 9000);
```

#### `0xDC` EFUSEAR　[私有]

- **域**：eFuse　**访问宽度**：dword　**属性**：私有
- **功能**：eFuse 访问，命令/就绪随 eFuse 版本（V1/V2/V3），地址掩码0x3FF，数据掩码0xFF，失败返回0xFF。

**操作举例**

```c
RTL_W32(tp, EFUSEAR, EFUSE_CMD_READ | (efuse_addr & 0x3FF));
u8 val = RTL_R32(tp, EFUSEAR) & 0xFF;
```

### G13 OCP

#### `0xB0` OCPDR/MACOCP　[私有]

- **域**：OCP　**访问宽度**：dword　**属性**：私有
- **功能**：OCP 数据；Reg 掩码0xFF，Data 掩码0xFFFF。

**操作举例**

```c
u32 od = RTL_R32(tp, OCPDR);
RTL_W32(tp, OCPDR, val);
```

#### `0xB4` OCPAR/SecMAC0　[私有]

- **域**：OCP　**访问宽度**：dword　**属性**：私有
- **功能**：OCP 地址（复用第二 MAC 低字）；GPHY 写 0x8000F060、读 0x0000F060。

**操作举例**

```c
RTL_W32(tp, OCPAR, 0x8000F060);
```

#### `0xB8` PHYOCP/SecMAC4　[私有]

- **域**：OCP　**访问宽度**：dword　**属性**：私有
- **功能**：PHY OCP（复用第二 MAC 高字）；基页 0x0A40。

**操作举例**

```c
RTL_W32(tp, PHYOCP, (gphy_reg << 16) | gphy_data);
```

### G14 命令增强、功能事件与中断缓解

#### `0xE0` CPlusCmd　[公开]

- **域**：命令　**访问宽度**：dword　**属性**：公开
- **功能**：命令增强，Bist、调试、强制半双工/流控、ASF、包计数、VLAN、校验、PCIDAC。

| 位段 | 名称 | 含义 |
|---|---|---|
| 15 | EnableBist | 内建自测 |
| 14 | Macdbgo_oe | 调试输出使能 |
| 13 | Normal_mode | 正常模式 |
| 12~10 | Force_halfdup/rxflow/txflow | 强制半双工/流控 |
| 8 | ASF | ASF |
| 7 | PktCntrDisable | 禁包计数 |
| 6 | RxVlan | VLAN 剥离 |
| 5 | RxChkSum | RX 校验 |
| 4 | PCIDAC | 64 位寻址 |
| 4~2 | Macdbgo_sel | 调试选择 |

**操作举例**

```c
RTL_W32(tp, CPlusCmd, RTL_R32(tp, CPlusCmd) | RxChkSum | RxVlan);
```

#### `0xE2` IntrMitigate　[私有]

- **域**：中断　**访问宽度**：word　**属性**：私有
- **功能**：中断缓解，合并中断降低 CPU 占用。

**操作举例**

```c
RTL_W16(tp, IntrMitigate, miti);
```

#### `0xEC` MTPS　[公开]

- **域**：MAC　**访问宽度**：byte　**属性**：公开
- **功能**：最大发送包大小。

**操作举例**

```c
RTL_W8(tp, MTPS, MTPS_JUMBO);
```

#### `0xF0` FuncEvent　[私有]

- **域**：功能事件　**访问宽度**：dword　**属性**：私有
- **功能**：功能事件状态。

**操作举例**

```c
u32 fe = RTL_R32(tp, FuncEvent);
```

#### `0xF2` PPSW　[私有]

- **域**：功能事件　**访问宽度**：dword　**属性**：私有
- **功能**：包处理/电源开关控制。

**操作举例**

```c
RTL_W32(tp, PPSW, ppsw_val);
```

#### `0xF4` FuncEventMask　[私有]

- **域**：功能事件　**访问宽度**：dword　**属性**：私有
- **功能**：功能事件屏蔽。

**操作举例**

```c
RTL_W32(tp, FuncEventMask, fe_mask);
```

#### `0xF8` FuncPresetState / CMAC_IBCR0　[私有]

- **域**：功能事件/in-band　**访问宽度**：byte/dword　**属性**：私有
- **功能**：功能预置状态；CMAC in-band 控制 IBCR0（光纤 SerDes 管理）。

**操作举例**

```c
RTL_W8(tp, 0xF8, preset);
RTL_W32(tp, CMAC_IBCR0, ibcr);
```

#### `0xFC` FuncForceEvent / IBCR2　[私有]

- **域**：功能事件/in-band　**访问宽度**：byte/dword　**属性**：私有
- **功能**：强制功能事件；CMAC IBCR2。

**操作举例**

```c
RTL_W8(tp, 0xFC, force_evt);
```

#### `0xFA/0xFB` CMAC_IBIMR0/IBISR0　[私有]

- **域**：in-band　**访问宽度**：dword　**属性**：私有
- **功能**：CMAC in-band 中断屏蔽/状态，主要用于光纤。

**操作举例**

```c
RTL_W32(tp, 0xFA, ibim);
u32 ibis = RTL_R32(tp, 0xFB);
```

---

## 六、DMA 描述符逐位详解

### 6.1 描述符结构

```c
struct TxDesc { u32 opts1; u32 opts2; u64 addr; };            /* 16B */
struct RxDesc { u32 opts1; u32 opts2; u64 addr; };            /* 16B */
struct RxDescV2 { u32 opts1; u32 opts2; u64 addr;
                  u32 rsvd1; u32 RSSResult; u64 rsvd2; };     /* 32B */
```

### 6.2 通用位

| 位 | 名称 | 含义 |
|---|---|---|
| 31 | DescOwn | 1=网卡所有 |
| 30 | RingEnd | 环结尾 |
| 29 | FirstFrag | 首分片 |
| 28 | LastFrag | 末分片 |

### 6.3 发送 opts1

| 位 | 名称 | 含义 |
|---|---|---|
| 27 | LargeSend | TSO |
| 26 | GiantSendv4 | GSOv4 |
| 25 | GiantSendv6 | GSOv6 |
| 18 | TxIPCS | IP 校验 |
| 17 | TxUDPCS / TxVlanTag | UDP 校验 / VLAN |
| 16 | TxTCPCS / LargeSend_DP | TCP 校验 / TSO |
| 16~26 | MSS（移位16，掩码0x7FF） | 11 位 MSS |

### 6.4 发送 opts2（C/CP 风格）

| 位 | 名称 |
|---|---|
| 31/30/29/28 | TxUDPCS_C / TxTCPCS_C / TxIPCS_C / TxIPV6F_C |

### 6.5 接收 opts1

| 位 | 名称 | 含义 |
|---|---|---|
| 18 | PID1 | 协议位1（UDP） |
| 17 | PID0 | 协议位0（TCP） |
| 16 | RxIPF / RxVlanTag | IP 失败 / VLAN |
| 15 | RxUDPF | UDP 失败 |
| 14 | RxTCPF | TCP 失败 |

协议：UDP=PID1、TCP=PID0、IP=PID1|PID0。

### 6.6 接收 opts2（C/CP 风格）

RxV6F=位31、RxV4F=位30。

### 6.7 RxDescV2 与 RSSResult

V2 描述符 32 字节，多出的 `RSSResult` 记录硬件计算的 RSS 哈希类型与值，驱动据此（或直接由硬件队列）分发到对应 CPU 核心。

### 6.8 环规模

| 参数 | 值 |
|---|---|
| 默认 TX/RX | 1024 |
| 范围 | 32~1024 |
| 对齐 | 256 字节 |
| 最大 RX 队列 | 4 |

---

## 七、PHY 寄存器：标准 MII 与私有页

### 7.1 标准 Clause 22（0x00~0x1F）

| 地址 | 名称 | 功能 |
|---|---|---|
| 0x00 | BMCR | 复位、速率、双工、AN、掉电 |
| 0x01 | BMSR | 链路、能力、错误 |
| 0x02/0x03 | PHY ID1/2 | 厂商 ID |
| 0x04 | ANAR | 通告能力 |
| 0x05 | ANLPAR | 伙伴能力 |
| 0x06 | ANER | 协商扩展 |
| 0x09 | 1000BASE-T 控制 | 千兆控制 |
| 0x0A | 1000BASE-T 状态 | 千兆状态 |
| 0x1F | 页选择 | 切私有页 |

### 7.2 私有页机制

写 0x1F 选页（如 0x0A43、0x0A40 等），再访问 0x10~0x19 等寄存器，实现庞大私有空间。驱动中大量使用 0x13/0x14/0x15/0x19 成对配置（如写 0x13 选寄存器、0x14 写数据）。

```c
rtl8168_mdio_write(tp, 0x1f, 0x0a43);
rtl8168_mdio_write(tp, 0x13, 0x8169);
rtl8168_mdio_write(tp, 0x14, 0x18c1);
```

### 7.3 同源关系

片内千兆 PHY 与独立 **RTL8211 千兆 PHY 同源**，是其集成版本；光纤型号外接 RTL8211FS（见第十四章）。

---

## 八、ERI / OCP 私有与隐藏寄存器

### 8.1 ERI 地址（经 ERIAR/ERIDR）

| 地址 | 属性 | 用途 |
|---|---|---|
| 0xC0 | 私有 | 配置/清 0 |
| 0xB8/0xD4/0xDC | 私有 | 读-改-写配置 |
| 0xE8 | 私有 | 命令 |
| 0x1B0/0x1D0 | 隐藏 | 通道/功能控制 |
| 0x1AE | 私有 | 状态位（位13） |
| 0x1BC | 私有 | 写 0x11 |
| 0x1EA | 私有 | 读改写 |
| 0x2F8/0x2FC | 私有 | 配置/状态 |
| 0x3F8/0x3FC | 私有 | 调试/清状态 |
| 0x5F0 | 私有 | 写 0x4F00/0x4000 |

### 8.2 OCP MAC 地址（经 OCPAR/OCPDR）

| 地址 | 属性 | 用途 |
|---|---|---|
| 0xD006 | 隐藏 | 版本二次确认 |
| 0xC140/0xC142 | 私有 | 写 0xFFFF |
| 0xD3C0/0xD3C2 | 私有 | 配置 |
| 0xD420 | 私有 | 读改写 |
| 0xDC04/0xDC20 | 私有 | 功能状态/开关 |
| 0xE052 | 私有 | 读改写 |
| 0xE098 | 私有 | 写 0x0AA2/0xC302 |
| 0xEA80 | 私有 | 清 0 |
| 0xFC26/0xFC38 | 隐藏 | 补丁基址/使能 |

### 8.3 GPHY OCP 常量

| 常量 | 值 |
|---|---|
| GPHY 写/读 | 0x8000F060 / 0x0000F060 |
| 基页 | 0x0A40 |

---

## 九、固件字节码解释器（主机执行）

### 9.1 关键概念：固件不是在网卡 CPU 上跑

RTL8168 的 `.fw` 文件（rtl8168d/e/f/g/h...fw）是一段 **PHY 配置字节码**，由**主机驱动里的解释器逐条执行**，最终翻译成一系列 MDIO 读写，而不是下载到网卡内部 CPU 运行。这与真正的网卡固件（在片内 MCU 执行）不同，需特别注意。

### 9.2 固件头 fw_info

```c
struct fw_info {
    u32 magic;                 /* 魔数校验 */
    char version[32];          /* 版本字符串 */
    __le32 fw_start;           /* 字节码起始偏移 */
    __le32 fw_len;             /* 字节码长度 */
    u8 chksum;                 /* 整文件累加和应为 0 */
} __packed;
```

驱动加载时校验 magic、长度、校验和，失败则拒绝使用。

### 9.3 指令集（14 个 opcode）

每条指令编码在一个字的高 4 位（opcode = action >> 28），其余为参数。

| Opcode | 名称 | 作用 |
|---|---|---|
| 0x0 | PHY_READ | 读 PHY 寄存器 |
| 0x1 | PHY_DATA_OR | 读出值按位或 |
| 0x2 | PHY_DATA_AND | 读出值按位与 |
| 0x3 | PHY_BJMPN | 条件非零跳转（循环） |
| 0x4 | PHY_MDIO_CHG | 切换 MDIO/目标 |
| 0x7 | PHY_CLEAR_READCOUNT | 清读计数 |
| 0x8 | PHY_WRITE | 写 PHY |
| 0x9 | PHY_READCOUNT_EQ_SKIP | 读计数相等则跳过 |
| 0xA | PHY_COMP_EQ_SKIPN | 比较相等跳过 N 条 |
| 0xB | PHY_COMP_NEQ_SKIPN | 比较不等跳过 N 条 |
| 0xC | PHY_WRITE_PREVIOUS | 写前一次读出的值 |
| 0xD | PHY_SKIPN | 无条件跳 N 条 |
| 0xE | PHY_DELAY_MS | 延时毫秒 |

### 9.4 执行模型

```c
while (pc < fw_len) {
    action = code[pc++];
    switch (action >> 28) {
    case PHY_READ:   reg = mdio_read(action & 0x1f); break;
    case PHY_WRITE:  mdio_write(action & 0x1f, val); break;
    case PHY_DELAY_MS: msleep(action & 0xffff); break;
    case PHY_BJMPN:  if (cond) pc = target; break;
    /* ...其余 opcode 处理读改写/跳转/计数 */
    }
}
```

### 9.5 设计意义

- 用可更新的字节码描述 PHY 初始化序列，**新硅步进只需更新 .fw 而不必改驱动逻辑**；
- 支持条件判断、循环、延时，可表达"读-判断-改-写"的复杂校准流程；
- 固件文件放在 `/lib/firmware/`，经 `request_firmware()` 获取；缺失时驱动用内置默认表或报错。

---

## 十、RSS 多队列与中断

### 10.1 队列拓扑

- 最多 **2 个 TX 队列、4 个 RX 队列**（R8168_MAX_RX_QUEUES=4）；
- 队列数量寄存器 Q_NUM_CTRL_8168=0xC0，写 `ilog2(队列数)` 配置；
- 每队列独立描述符环与 NAPI 上下文。

### 10.2 RSS 硬件组成

| 组件 | 地址 | 作用 |
|---|---|---|
| RSS Key | 0x90 | 40 字节哈希密钥 |
| 间接表 | 0x90 起 | 哈希→队列映射 |
| RSS 控制 | 0xB8 | 使能/哈希类型（Toeplitz） |

硬件对入帧四元组（或二元组）做 Toeplitz 哈希，查间接表得到目标队列，把帧写入对应 RX 环并在 RxDescV2 的 RSSResult 给出哈希值。

### 10.3 中断方式

| 方式 | 说明 |
|---|---|
| 传统 INTx | 单中断，兼容旧平台 |
| MSI | 单向量、内存写、无共享 |
| MSI-X | 最多 4 向量，每队列一个，绑不同 CPU |

MSI-X 下各 RX 队列中断可绑到不同 CPU（/proc/interrupts 查看），实现收包并行，避免单核瓶颈。

### 10.4 NAPI 与中断缓解

中断触发后 NAPI 轮询批量收包，配合 IntrMitigate/中断合并（coalesce）在高吞吐时减少中断次数，兼顾吞吐与 CPU。

---

## 十一、硬件减负逐项

### 11.1 能力总表

| 能力 | 执行位置 | 描述符/寄存器 |
|---|---|---|
| RX 校验和 | MAC | RxIPF/RxTCPF/RxUDPF |
| TX IPv4/IPv6 校验 | MAC | TxIPCS/TxTCPCS/TxUDPCS |
| TSO / TSO6 | 分段引擎 | LargeSend/GiantSendv4/v6 + MSS |
| 分散聚合 SG | DMA | 多描述符分片 |
| VLAN TX/RX | MAC | TxVlanTag/RxVlan |
| 64 位 DMA | PCI DAC | PCIDAC |
| RXFCS/RXALL | MAC | 诊断/混杂 |

### 11.2 型号差异

- 早期 B 版本能力较弱（部分 offload 受限）；
- 后期型号普遍支持 IPv6 校验、TSO6、完整 VLAN；
- 能力随 CFG 动态声明，Unknown 走最小集，保证稳定。

### 11.3 流控 802.3x

CPlusCmd 强制位 + PHY 自动协商 pause，配合 FIFO 防丢帧。

---

## 十二、自检、环回与 CDT 线缆诊断

### 12.1 ethtool 自检

```bash
ethtool -t eth0          # 触发驱动注册的自检项
```

### 12.2 MAC 环回测试（rtl8168_mac_loopback_test）

驱动构造 60 字节帧（载荷为递增的 0x5A 模式，类型 0x0800），置 TxConfig 环回位使帧自发自收，再 `memcmp` 比对收发数据，验证 MAC 内部数据通路。

```c
RTL_W32(tp, TxConfig, (RTL_R32(tp, TxConfig) & ~0x00060000) | 0x00020000);
txd->opts1 = cpu_to_le32(DescOwn | FirstFrag | LastFrag | len);
rtl8168_doorbell(tx_ring);
/* 等待 rxd 所有权回归，比对 rx_len 与 memcmp 结果 */
```

### 12.3 CDT 线缆诊断（Cable Diagnostic Test）

CDT 基于 TDR（时域反射）原理，对 4 个双绞线对逐对测量。驱动通过 procfs 节点 `/proc/net/r8168/<iface>/cdt`（及 `cdt_poe`）暴露。

**前置条件**：
1. 仅 CFG30 等支持的型号（其他返回 EOPNOTSUPP）；
2. 必须先开 testmode：`/sys/class/net/<iface>/rtk_adv/testmode`；
3. PHY 不能处于掉电（BMCR PDOWN）。

**4 个线对**：1-2、3-6、4-5、7-8。

**每对输出**：

| 字段 | 含义 |
|---|---|
| length | 线缆长度（米），无法测得为 none |
| status | normal / short / open / mismatch / unknown |
| pp | 故障点距离（米），normal 时为 none |

状态含义：

| 状态 | 含义 |
|---|---|
| normal | 正常 |
| short | 短路 |
| open | 开路 |
| mismatch | 线对失配/异常 |
| unknown | 无法判定 |

**PoE 模式**（cdt_poe）：在供电场景下用不同判定逻辑检测，避免误判。

### 12.4 测试期间状态

进入诊断时 `netif_testing_on`，正常流量暂停；结束后 `netif_testing_off` 恢复。

---

## 十三、EEPROM / eFuse / 电源 / WOL

### 13.1 EEPROM 位操作

经 Cfg9346 位模拟 93C46 时序，存放 MAC、配置；支持 ethtool `-e` 读、`-E` 写。

### 13.2 eFuse（V1/V2/V3）

无外部 EEPROM 时用片内 eFuse 存 MAC/配置，经 EFUSEAR(0xDC) 访问。三代 eFuse 读写命令与就绪标志不同，驱动按型号选择，地址 10 位（0x3FF）、数据 8 位。

### 13.3 EEE 节能以太网

- 模块参数 `eee_enable` 控制（默认依编译选项）；
- 链路空闲时进入 LPI（低功耗空闲），经 OCP `0xE048` 设 TX LPI 定时器；
- 通过自动协商通告 EEE 能力（PHY 0x10 等）；
- `ethtool --show-eee` / `--set-eee` 查看与开关。

### 13.4 WOL

Config3 MagicPacket/LinkUp、Config5 UWF/MWF/BWF/LanWake 配置唤醒帧；`ethtool -s eth0 wol g` 使能 magic 唤醒。

---

## 十四、光纤与 Clause 45

### 14.1 光纤型号

部分 RTL8168H 等通过 SerDes 外接 **RTL8211FS** 光纤 PHY（SFP/光模块），管理协议采用 **Clause 45**（MDIO 帧带设备号 MMD，区别于 Clause 22 的 5 位寄存器地址）。

### 14.2 in-band 管理

CMAC_IBCR/IBIMR/IBISR 寄存器组处理 in-band 控制与中断，实现对光模块/SerDes 的状态监测与事件上报。

### 14.3 电口/光口差异

| 维度 | 电口（铜缆） | 光口 |
|---|---|---|
| PHY | 片内/RTL8211 | 外接 RTL8211FS |
| MDIO | Clause 22 | Clause 45 |
| 介质 | 双绞线 | 光纤/SFP |
| 协商 | 802.3 AN | SerDes/光模块协商 |

---

## 十五、Linux 调试方法大全

### 15.1 rtltool 用户态直读

驱动经 `SIOCRTLTOOL`（SIOCDEVPRIVATE+1）暴露 MAC/PHY/EPHY/ERI/PCI/EEPROM/OOB/MAC-OCP/PHY-OCP 读写与 PCI 诊断开关，命令集与 r8101 完全一致。

```c
struct rtltool_cmd { unsigned cmd, offset, len, data; };
/* 命令号：READ_MAC=0, WRITE_MAC=1, READ_PHY=2 ... 见 rtltool.h */
```

完整用户态程序（与 RTL8101 章节相同，改命令号即可）：

```c
/* rtltool_dump.c  gcc rtltool_dump.c -o rtltool_dump */
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <net/if.h>
#include <linux/sockios.h>
#define SIOCRTLTOOL (SIOCDEVPRIVATE + 1)
struct rtltool_cmd { unsigned cmd, offset, len, data; };

static int rtl(int fd, const char *n, unsigned c, unsigned o, unsigned l)
{
    struct ifreq ifr; struct rtltool_cmd r;
    memset(&ifr, 0, sizeof(ifr));
    strncpy(ifr.ifr_name, n, IFNAMSIZ - 1);
    r.cmd = c; r.offset = o; r.len = l; r.data = 0;
    ifr.ifr_data = (void *)&r;
    if (ioctl(fd, SIOCRTLTOOL, &ifr) < 0) { perror("ioctl"); return -1; }
    printf("0x%04x = 0x%08x\n", o, r.data);
    return 0;
}
int main(int ac, char **av)
{
    const char *n = ac > 1 ? av[1] : "eth0";
    int fd = socket(AF_INET, SOCK_DGRAM, 0);
    rtl(fd, n, 0, 0x37, 1);    /* ChipCmd */
    rtl(fd, n, 2, 0x01, 2);    /* PHY BMSR */
    rtl(fd, n, 8, 0x1B0, 4);   /* ERI（READ_ERI=8） */
    close(fd);
    return 0;
}
```

### 15.2 ethtool 全量

```bash
ethtool -i eth0              # 驱动/固件/bus-info
ethtool -g/-G eth0           # 环大小/调整
ethtool -k/-K eth0           # 减负状态/开关
ethtool -d eth0              # 寄存器 dump
ethtool -e/-E eth0           # EEPROM 读/写
ethtool -t eth0              # 自检
ethtool -S eth0              # 私有统计
ethtool --show-eee/--set-eee eth0   # EEE
ethtool -a/-c/-C eth0        # 流控/中断合并/调整
ethtool -l/-L eth0           # 队列数/调整
ethtool -x eth0              # RSS 间接表/哈希
ethtool -X eth0 equal 4      # RSS 均匀分到 4 队列
ethtool -p eth0 10           # 定位
```

### 15.3 驱动 procfs / sysfs（r8168 特色）

```bash
ls /proc/net/r8168/<iface>/
cat /proc/net/r8168/<iface>/cdt        # 线缆诊断（需先开 testmode）
cat /proc/net/r8168/<iface>/cdt_poe    # PoE 线缆诊断
ls /sys/class/net/eth0/rtk_adv/
echo 1 > /sys/class/net/eth0/rtk_adv/testmode   # 进高级测试模式
```

### 15.4 固件加载排查

```bash
dmesg | grep -i firmware        # 固件是否找到/校验失败
ls -l /lib/firmware/rtl_nic/    # .fw 是否就位
# 缺失时用 linux-firmware 包补齐，或检查 fw_info 校验和
```

### 15.5 多队列与中断

```bash
cat /proc/interrupts | grep eth0      # 各 MSI-X 向量分布
# 把队列中断绑到指定 CPU
echo 08 > /proc/irq/<irq>/smp_affinity
ls /sys/class/net/eth0/queues/
```

### 15.6 内核日志与 PCI

```bash
dmesg -w | grep -i eth0
lspci -vvv -s $(ethtool -i eth0 | awk '/bus-info/{print $2}')
modinfo r8168                 # 模块参数（eee_enable 等）
```

### 15.7 动态调试与 ftrace

```bash
echo 'module r8168 +p' > /sys/kernel/debug/dynamic_debug/control
cd /sys/kernel/debug/tracing
echo function > current_tracer
echo rtl8168* > set_ftrace_filter
echo 1 > tracing_on; cat trace_pipe
```

### 15.8 抓包与丢包/性能

```bash
tcpdump -i eth0 -nn -e -w cap.pcap
dropwatch -l kas
perf top
perf record -g -a -- sleep 10
cat /proc/net/dev
ip -s link show eth0
```

### 15.9 典型问题定位

| 现象 | 排查 |
|---|---|
| 识别为 Unknown | 版本组/ICVerID、HwIcVerUnknown、驱动版本过旧 |
| 链路问题 | PHYstatus、环回、CDT、PHY 掉电状态 |
| 丢包 | -S 统计、FIFO 溢出、dropwatch、环/中断 |
| 多队列不并行 | MSI-X 是否生效、RSS 配置(-x)、中断亲和 |
| 固件报错 | dmesg、.fw 完整性/校验和、linux-firmware |
| EEE 引发卡顿 | --set-eee off、LPI 定时器 |
| 光口异常 | Clause 45、CMAC in-band、光模块状态 |

### 15.10 注意事项

1. CDT 需先开 testmode 且会中断流量；
2. 写 eFuse/EEPROM 前先 dump 备份，错误可致无法枚举；
3. 私有/隐藏地址随步进变化，改前读备份；
4. 固件字节码由主机解释，调试 PHY 初始化可直接对照 opcode 单步理解。

---

## 十六、附录：速查与参考

### 16.1 关键地址

| 地址 | 寄存器 | 地址 | 寄存器 |
|---|---|---|---|
| 0x00 | MAC0 | 0x37 | ChipCmd |
| 0x10 | CounterAddr | 0x3E | IntrStatus |
| 0x30 | FLASH | 0x40 | TxConfig |
| 0x50 | Cfg9346 | 0x60 | PHYAR |
| 0x70 | ERI | 0x80 | EPHYAR |
| 0x90 | RSS Key/间接表 | 0xB0 | OCPDR |
| 0xDC | EFUSEAR | 0xE0 | CPlusCmd |
| 0xF8 | PHYIO | — | — |

### 16.2 参考

- Realtek RTL8111B/8168B Registers Datasheet Rev1.0
- r8168 v8.057.00 源码：r8168_n.c / r8168.h / r8168_firmware.c / r8168_rss.c / rtltool.c
- 对照：RTL8101（百兆）、RTL8125（2.5G）、RTL815x USB 深度手册、RTL8211/8211FS

> 寄存器/位段/描述符以官方驱动源码为准，datasheet 佐证；私有/隐藏内容可能随硅步进变化，以具体型号驱动版本为准。
