> [English](rtl8125-family-manual.en.md) · [**简体中文**](rtl8125-family-manual.md) · [繁體中文](rtl8125-family-manual.zh-Hant.md)

# RTL8125 家族深度技术手册：PCI Express 2.5G 多速率以太网控制器（增强版）

> 本手册聚焦 Realtek **RTL8125 家族**（PCIe 接口的 10/100/1000/2500M 四速集成以太网控制器），以 RTL815x USB 深度手册为对标，逐项展开寄存器（公开/私有/隐藏、V1/V2/V4 多版本）、描述符位段、PTP 精确时间、固件字节码、RSS 多队列、CDT 线缆诊断、DASH、硬件减负与 **Linux 调试方法**。
> 依据：**RTL8125B/BS/BI Datasheet Rev1.6**、**RTL8125BG/BGS Datasheet**、官方 Linux 驱动 **r8125 v9.018.00** 源码（r8125_n.c / r8125.h / r8125_firmware / r8125_rss / r8125_ptp / r8125_dash / rtltool.c）。

## 目录

1. 家族定位与总览
2. 型号枚举与后缀区别（17 CFG）
3. 通信原理与 2.5G PHY 编码
4. 主机接口与寄存器访问机制
5. MMIO 寄存器逐项详解（V1/V2/V4）
6. DMA 描述符逐位详解（V3/V4）
7. PHY 寄存器与私有页
8. ERI / OCP 私有与隐藏寄存器
9. 固件字节码解释器
10. PTP 精确时间协议
11. RSS 多队列与中断
12. 硬件减负逐项
13. 自检、环回与 CDT 线缆诊断
14. EEPROM / eFuse / 电源 / WOL / DASH
15. 光纤与 Clause 45
16. Linux 调试方法大全

---

## 一、家族定位与总览

### 1.1 单芯片集成

RTL8125 是 Realtek 主流 **2.5G 板载/独立网卡**单芯片，48-QFN 封装，集成：

- 四速 MAC（10/100/1000/2500）；
- **PCIe 2.1 控制器 + PHY**（1-Lane，2.5/5Gbps）；
- 片内多速率 PHY（2.5G 用 PAM16+LDPC，千兆用 4D-PAM5）；
- DMA 引擎、FIFO、描述符 ring；
- 管理微处理器（运行固件）、PTP 硬件、RSS、DASH、双 VLAN、协议减负；
- 25MHz 晶振时钟；eFuse/可选 EEPROM。

### 1.2 速率轴定位

| 家族 | 速率 | PCIe | 描述符 | RX 队列 |
|---|---|---|---|---|
| RTL8101 | 100M | 1.x | 16B | 1 |
| RTL8168 | 1G | 1.x/2.x | 16/32B | 4 |
| **RTL8125** | **2.5G** | **2.1** | **32B/16B** | **最多16** |

### 1.3 同源关系

MAC/描述符/间接通道与 RTL8168、RTL815x 一脉相承；片内 PHY 与独立 **RTL8221 2.5G PHY 同源**。

---

## 二、型号枚举与后缀区别

### 2.1 PCI Device ID

| ID | 说明 |
|---|---|
| 0x8125 | 标准 2.5G |
| 0x8162 | 把 2.5G 型号枚举为千兆兼容型号 |

### 2.2 完整型号表（CFG2~17）

| CFG | 型号 | 固件 |
|---|---|---|
| 2~3 | RTL8125A | 8125A |
| 4~5 | RTL8125B | 8125B |
| 6~7 | RTL8168KB | 8125A/B |
| 8~9 | RTL8125BP | 8125BP |
| 10~11 | RTL8125D | 8125D |
| 12 | RTL8125CP | 8125CP |
| 13 | RTL8168KD | 8125D |
| 14~15 | RTL9151A | 9151A |
| 16 | RTL8125K | 8125K |
| 17 | RTL8125D | 8125D |
| 0xFF | Unknown | — |

### 2.3 后缀含义

- **A/B/D**：基础步进，逐代改进 PHY、功耗、减负；
- **P（BP/CP）**：增强修订步进；
- **K（8125K、8168KB/KD、9151A）**：衍生/市场细分编号；
- **8168KB/KD**：以 8168 命名的兼容/降速衍生；
- **BS**：内置开关稳压器（Buck）版本；
- **BI**：工业级（Industrial），更宽温/可靠；
- **BG/BGS**：B 步进的封装/稳压器细分。

### 2.4 版本识别

同样读 TxConfig 的版本组与 ICVerID，结合 OCP/eFuse 区分；无法识别置 Unknown 走保守路径。0x8162 枚举下驱动按千兆能力运行，保证旧平台兼容。

---

## 三、通信原理与 2.5G PHY 编码

### 3.1 发送/接收数据通路

与 RTL8168 相同的描述符 + 总线主控 DMA + FIFO + MAC 架构，区别在 PHY 编码与更宽的 FIFO/队列。

### 3.2 2.5G 物理编码（关键）

- **2.5G**：4 对双绞线、每对 **PAM16**（16 电平脉冲幅度调制，格雷码映射降低误码），符号率约 **200MBaud**，配合 **LDPC** 前向纠错，在 CAT5e 上实现 2.5Gbps；
- **1G**：沿用 **4D-PAM5**（5 电平、4 维联合编码）；
- 100M/10M：传统 PAM3/MLT-3 等。

### 3.3 流控与 FIFO

802.3x PAUSE + 更大 FIFO，突发流量不丢帧；PHYstatus 给出速率/双工/流控。

---

## 四、主机接口与寄存器访问机制

### 4.1 PCIe 2.1 与 MMIO

PCIe 2.1 单 Lane（2.5/5Gbps），BAR 映射后 MMIO 访问，支持 8/16/32 位。

### 4.2 多版本寄存器体系

RTL8125 寄存器随硬件演进分 **V1（传统）/V2（中断/缓解）/V4（eFuse 新一代）**，驱动按 `HwCurrIsrVer` 选择对应寄存器组与描述符格式。

### 4.3 六类私有通道

PHYAR/PHYIO/EPHYAR/CSI/ERI/OCP，位段编码与 RTL8168 一致（PHY Flag 0x80000000、reg 移位16、data 掩码0xFFFF；OCP GPHY 写/读 0x8000F060/0x0000F060、基页0x0A40）。

---

## 五、MMIO 寄存器逐项详解

> 标注 [公开]/[私有]/[隐藏] 及版本（V1/V2/V4）。

### G1 MAC 地址与多播

#### `0x00` MAC0　[公开]

- **域**：MAC　**访问宽度**：dword　**属性**：公开
- **功能**：硬件 MAC 地址低 4 字节（IDR0~IDR3），当前生效的单播 MAC，可读写。

**操作举例**

```c
/* 读 MAC0（dword） */
u32 idr0 = RTL_R32(tp, MAC0);
/* 写 MAC0（运行时改 MAC，掉电恢复 eFuse/EEPROM 默认） */
RTL_W32(tp, MAC0, *(u32 *)(sa->sa_data));
```

#### `0x04` MAC4　[公开]

- **域**：MAC　**访问宽度**：word　**属性**：公开
- **功能**：硬件 MAC 地址高 2 字节（IDR4~IDR5）。

**操作举例**

```c
/* 读 MAC4（word） */
u16 idr4 = RTL_R16(tp, MAC4);
/* 写 MAC4 */
RTL_W16(tp, MAC4, *(u16 *)(sa->sa_data + 4));
```

#### `0x08` MAR0　[公开]

- **域**：MAC　**访问宽度**：dword　**属性**：公开
- **功能**：多播过滤表起始，8 字节（MAR0~MAR7）组成 64 位哈希位图，CRC 哈希命中对应位则接收多播。

**操作举例**

```c
/* 读多播表低 32 位 */
u32 mar0 = RTL_R32(tp, MAR0);
/* 全 1 = 接收所有多播（读-改-写思路：直接写两字） */
RTL_W32(tp, MAR0, 0xFFFFFFFF);
RTL_W32(tp, MAR0 + 4, 0xFFFFFFFF);
```

### G2 计数器与 LED

#### `0x10` CounterAddrLow　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：Tally 计数器主机内存物理地址低 32 位，芯片 DMA 持续把统计值写入该地址。

**操作举例**

```c
/* 读计数器地址低位 */
u32 cal = RTL_R32(tp, CounterAddrLow);
/* 写计数器地址并复位（CounterReset=位0） */
RTL_W32(tp, CounterAddrLow, (tp->tally_paddr & DMA_BIT_MASK(32)) | CounterReset);
```

#### `0x14` CounterAddrHigh　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：Tally 计数器主机物理地址高 32 位（64 位寻址）。

**操作举例**

```c
u32 cah = RTL_R32(tp, CounterAddrHigh);
RTL_W32(tp, CounterAddrHigh, (u64)tp->tally_paddr >> 32);
```

#### `0x18` CustomLED　[私有]

- **域**：MAC　**访问宽度**：dword　**属性**：私有
- **功能**：自定义 LED 行为；另有 LEDSEL_1/2/3（0x84/0x86/0x96）多组 LED 选择。

**操作举例**

```c
u32 led = RTL_R32(tp, CustomLED);
RTL_W32(tp, CustomLED, led | LED_BLINK_SLOW);
```

### G3 描述符环基址

#### `0x20` TxDescStartAddrLow　[公开]

- **域**：DMA　**访问宽度**：dword　**属性**：公开
- **功能**：普通优先级 TX 描述符环（NPQ）物理基址低 32 位，需 256 字节对齐。

**操作举例**

```c
u32 tdl = RTL_R32(tp, TxDescStartAddrLow);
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
- **功能**：RX 描述符环物理基址低 32 位。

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

### G4 Flash、中断配置、命令

#### `0x30` FLASH　[私有]

- **域**：固件　**访问宽度**：dword　**属性**：私有
- **功能**：Flash/固件接口，配合固件加载与状态查询。

**操作举例**

```c
u32 flash = RTL_R32(tp, FLASH);
```

#### `0x34` INT_CFG0_8125　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：中断配置 0，多向量/中断模式选择。

**操作举例**

```c
u32 ic0 = RTL_R32(tp, INT_CFG0_8125);
RTL_W32(tp, INT_CFG0_8125, ic0 | MSIX_AUTO_CLEAR);
```

#### `0x7A` INT_CFG1_8125　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：中断配置 1，补充中断引脚/向量行为。

**操作举例**

```c
RTL_W32(tp, INT_CFG1_8125, RTL_R32(tp, INT_CFG1_8125) & ~INT_PIN_SEL);
```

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

| 位段 | 值 |
|---|---|
| StopReq | 0x80 |
| CmdReset | 0x10 |
| CmdRxEnb | 0x08 |
| CmdTxEnb | 0x04 |
| RxBufEmpty | 0x01 |

**操作举例**

```c
/* 软复位 */
RTL_W8(tp, ChipCmd, CmdReset);
/* 使能收发（读-改-写思路：直接写组合位） */
RTL_W8(tp, ChipCmd, CmdTxEnb | CmdRxEnb);
u8 cmd = RTL_R8(tp, ChipCmd);
```

#### `0x38` TxPoll　[公开]

- **域**：命令　**访问宽度**：byte　**属性**：公开
- **功能**：发送轮询，写 HPQ/NPQ 位通知网卡立即轮询对应 TX 环；另有 TPPOLL_8125=0x90。

| 位段 | 值 |
|---|---|
| HPQ | 0x80 |
| NPQ | 0x40 |
| FSWInt | 0x01 |

**操作举例**

```c
RTL_W8(tp, TxPoll, NPQ);   /* 通知网卡有新 TX 描述符 */
```

### G5 中断（主 + 多组 V2）

#### `0x3C` IntrMask　[公开]

- **域**：中断　**访问宽度**：word　**属性**：公开
- **功能**：中断屏蔽，1 表示允许对应中断。

**操作举例**

```c
RTL_W16(tp, IntrMask, 0);    /* 初始化屏蔽全部 */
RTL_W16(tp, IntrMask, RxOK | TxOK | LinkChg | RxFIFOOver);
```

#### `0x3E` IntrStatus　[公开]

- **域**：中断　**访问宽度**：word　**属性**：公开
- **功能**：中断状态，写 1 清对应位。

| 位段 | 值 | 位段 | 值 |
|---|---|---|---|
| SYSErr | 0x8000 | RxFIFOOver | 0x0040 |
| PCSTimeout | 0x4000 | LinkChg | 0x0020 |
| SWInt | 0x0100 | RxDescUnavail | 0x0010 |
| TxDescUnavail | 0x0080 | TxErr/TxOK/RxErr/RxOK | 0x0008/4/2/1 |

**操作举例**

```c
u16 status = RTL_R16(tp, IntrStatus);
RTL_W16(tp, IntrStatus, status);   /* 写 1 清中断 */
```

#### 多组 V2 中断（0x800~0x80A）　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：IMR0~3（0x800/804/808）与 ISR0~3（0x802/806/80A），按队列/功能分组。

**操作举例**

```c
u32 isr1 = RTL_R32(tp, 0x802);
RTL_W32(tp, 0x802, isr1);
```

#### V2 原子中断（0x0D00~0x0D18）　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：用 set/clear 寄存器避免读-改-写竞争，适合多队列并发。

| 地址 | 作用 |
|---|---|
| 0x0D00 / 0x0D0C | IMR 清/置（V2） |
| 0x0D04 | ISR（V2） |
| 0x0D08 / 0x0D0A | TDU/RDU 状态 |
| 0x0D10 / 0x0D18 | IMR L2 清/置（V4） |
| 0x0D14 | ISR L2（V4） |

**操作举例**

```c
/* 原子置位（无需先读，避免多 CPU 竞争） */
RTL_W32(tp, 0x0D0C, RxOK_MSK);
RTL_W32(tp, 0x0D00, RxFIFOOver_MSK);   /* 清屏蔽 */
```

### G6 配置与定时器

#### `0x40` TxConfig　[公开]

- **域**：配置　**访问宽度**：dword　**属性**：公开
- **功能**：发送配置，承载版本识别（版本组 0x7C800000、ICVerID 0x00700000）、DMA 突发（位8~10）、环回（位17）；V2 见 TxConfigV2=0x60B0。

**操作举例**

```c
u32 tcr = RTL_R32(tp, TxConfig);
u32 group = tcr & 0x7C800000;
/* 配置 DMA 突发（读-改-写） */
RTL_W32(tp, TxConfig, (tcr & ~(0x7 << 8)) | (burst << 8));
```

#### `0x44` RxConfig　[公开]

- **域**：配置　**访问宽度**：dword　**属性**：公开
- **功能**：接收配置，RX DMA 突发、128 中断、9356 选择。

**操作举例**

```c
u32 rcr = RTL_R32(tp, RxConfig);
RTL_W32(tp, RxConfig, RX_DMA_BURST | RxCfg_128_int_en);
```

#### `0x48` TCTR　[公开]

- **域**：定时器　**访问宽度**：dword　**属性**：公开
- **功能**：定时器计数；多组 TCTR0~3（0x48/4C/88/1C）。

**操作举例**

```c
u32 tctr = RTL_R32(tp, TCTR);
```

### G7 EEPROM、Config0~5

#### `0x50` Cfg9346　[公开]

- **域**：EEPROM　**访问宽度**：byte　**属性**：公开
- **功能**：EEPROM 控制/状态，也用于 bit-bang；Unlock=0xC0/Lock=0。

**操作举例**

```c
RTL_W8(tp, Cfg9346, Cfg9346_Unlock);   /* 解锁才能写 Config */
RTL_W8(tp, Cfg9346, Cfg9346_Lock);
```

#### `0x51` Config0　[公开]

- **域**：配置　**访问宽度**：byte　**属性**：公开
- **功能**：基础配置（电源/能力相关）。

**操作举例**

```c
u8 cfg0 = RTL_R8(tp, Config0);
```

#### `0x52` Config1　[公开]

- **域**：配置　**访问宽度**：byte　**属性**：公开
- **功能**：LED 模式（LEDS1/LEDS0 位7/6）、Speed_down、MEMMAP、IOMAP、VPD、PMEnable。

**操作举例**

```c
u8 cfg1 = RTL_R8(tp, Config1);
RTL_W8(tp, Config1, (cfg1 & ~0xC0) | LED_MODE_1);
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
- **功能**：BWF/MWF/UWF（位6/5/4）、ECRCEN、Jumbo_En、LanWake、PMEStatus。

**操作举例**

```c
u8 cfg5 = RTL_R8(tp, Config5);
RTL_W8(tp, Config5, cfg5 | Jumbo_En);
```

#### `0x57` TDFNR　[私有]

- **域**：配置　**访问宽度**：byte　**属性**：私有
- **功能**：TX FIFO/描述符控制。

**操作举例**

```c
u8 tdfnr = RTL_R8(tp, TDFNR);
```

### G8 定时中断

#### `0x58` TimeInt0　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：定时中断 0，写计数周期，到点产生定时中断（轮询链路/看门狗）。

**操作举例**

```c
RTL_W32(tp, TimeInt0, period);
u32 t0 = RTL_R32(tp, TimeInt0);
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
- **功能**：定时中断 3（与 FuncEventMask 同地址空间复用，依版本区分）。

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
| PowerSaveStatus | 0x80 | 节能状态 |
| TxFlowCtrl/RxFlowCtrl | 0x40/0x20 | 流控 |
| _2500bps | 0x10 | 2.5G（依型号） |
| _100bps/_10bps | 0x08/0x04 | 百兆/十兆 |
| LinkStatus | 0x02 | 链路 |
| FullDup | 0x01 | 全双工 |

**操作举例**

```c
u8 ps = RTL_R8(tp, PHYstatus);
bool link = ps & LinkStatus;
bool fd = ps & FullDup;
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
- **功能**：扩展 PHY 访问，reg 掩码0x3F（64 寄存器）。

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
- **功能**：PCI 配置空间间接数据。

**操作举例**

```c
u32 csi = RTL_R32(tp, CSIDR);
```

#### `0x68` CSIAR　[私有]

- **域**：配置　**访问宽度**：dword　**属性**：私有
- **功能**：PCI 配置间接地址，ByteEn 移位12、地址掩码0xFFF。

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
- **功能**：扩展寄存器间接地址，Type 移位16、ByteEn 移位12、地址4字节对齐。

**操作举例**

```c
RTL_W32(tp, ERIAR, 0x80000000 | (ExGMAC << 16) | (0xF << 12) | (offset & 0xFFF));
```

### G11 中断缓解 V2（0x0A00~0x0A0A）

#### `0x0A00` INT_MITI_V2_0_RX　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：队列0 接收中断缓解/合并。

**操作举例**

```c
RTL_W32(tp, 0x0A00, rx_mitigation);
```

#### `0x0A02` INT_MITI_V2_0_TX　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：队列0 发送中断缓解。

**操作举例**

```c
RTL_W32(tp, 0x0A02, tx_mitigation);
```

#### `0x0A08` INT_MITI_V2_1_RX　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：队列1 接收中断缓解。

**操作举例**

```c
RTL_W32(tp, 0x0A08, rx_mit1);
```

#### `0x0A0A` INT_MITI_V2_1_TX　[私有]

- **域**：中断　**访问宽度**：dword　**属性**：私有
- **功能**：队列1 发送中断缓解。高吞吐降中断，低延迟快响应。

**操作举例**

```c
RTL_W32(tp, 0x0A0A, tx_mit1);
```

### G12 尾指针、关闭指针与 RISC

#### `0x0D30~0x0D3C` SW_TAIL_PTR/HW_CLO_PTR（8125BP）　[私有]

- **域**：DMA　**访问宽度**：word　**属性**：私有
- **功能**：软件尾指针（驱动写的队列尾）与硬件关闭指针（硬件处理位置），驱动据此判断环占用与回收。

**操作举例**

```c
RTL_W16(tp, 0x0D30, tail);
u16 clos = RTL_R16(tp, 0x0D32);
```

#### `0x2800` SW_TAIL_PTR0　[私有]

- **域**：DMA　**访问宽度**：word　**属性**：私有
- **功能**：主队列软件尾指针。

**操作举例**

```c
RTL_W16(tp, 0x2800, tp->cur_tx);
```

#### `0x2802` HW_CLO_PTR0　[私有]

- **域**：DMA　**访问宽度**：word　**属性**：私有
- **功能**：主队列硬件关闭指针，反映硬件已消费到哪。

**操作举例**

```c
u16 hwclo = RTL_R16(tp, 0x2802);
```

#### `0x0D20` RISC_IMR（8125BP）　[私有]

- **域**：管理　**访问宽度**：dword　**属性**：私有
- **功能**：RISC/管理处理器中断屏蔽。

**操作举例**

```c
RTL_W32(tp, 0x0D20, risc_mask);
```

#### `0x0D22` RISC_ISR（8125BP）　[私有]

- **域**：管理　**访问宽度**：dword　**属性**：私有
- **功能**：RISC/管理处理器中断状态。

**操作举例**

```c
u32 risc_isr = RTL_R32(tp, 0x0D22);
```

### G13 隐藏调试、电源、MCU 与 eFuse

#### `0x6D` MACDBG　[隐藏]

- **域**：调试　**访问宽度**：byte　**属性**：隐藏
- **功能**：MAC 内部调试观测，配合 CPlusCmd 调试选择。

**操作举例**

```c
u8 mdbg = RTL_R8(tp, MACDBG);
```

#### `0x6E` GPIO　[私有]

- **域**：GPIO　**访问宽度**：byte　**属性**：私有
- **功能**：通用 IO 控制。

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
- **功能**：内部调试观测。

**操作举例**

```c
u32 dbg = RTL_R32(tp, DBG_reg);
```

#### `0xD2` TwiCmdReg　[私有]

- **域**：两线　**访问宽度**：dword　**属性**：私有
- **功能**：两线（TWI）命令接口。

**操作举例**

```c
RTL_W32(tp, TwiCmdReg, twi_cmd);
```

#### `0xD3` MCUCmd_reg　[隐藏]

- **域**：MCU　**访问宽度**：dword　**属性**：隐藏
- **功能**：MCU 命令/状态（Now_is_oob=位7、Txfifo_empty=位5、Rxfifo_empty=位4）。

**操作举例**

```c
u32 mcu = RTL_R32(tp, MCUCmd_reg);
```

#### `0xDA` RxMaxSize　[公开]

- **域**：MAC　**访问宽度**：word　**属性**：公开
- **功能**：最大接收帧大小。

**操作举例**

```c
RTL_W16(tp, RxMaxSize, 9000);
```

#### `0xDC` EFUSEAR　[私有]

- **域**：eFuse　**访问宽度**：dword　**属性**：私有
- **功能**：eFuse 访问，支持 V1/V2/V3 命令，地址掩码0x3FF、数据掩码0xFF。

**操作举例**

```c
RTL_W32(tp, EFUSEAR, EFUSE_CMD_READ | (addr & 0x3FF));
u8 val = RTL_R32(tp, EFUSEAR) & 0xFF;
```

### G14 OCP、命令增强、双 VLAN 与功能事件

#### `0xB0` OCPDR　[私有]

- **域**：OCP　**访问宽度**：dword　**属性**：私有
- **功能**：OCP 数据寄存器。

**操作举例**

```c
RTL_W32(tp, OCPDR, val);
u32 od = RTL_R32(tp, OCPDR);
```

#### `0xB4` OCPAR　[私有]

- **域**：OCP　**访问宽度**：dword　**属性**：私有
- **功能**：OCP 地址寄存器（复用第二 MAC0）。

**操作举例**

```c
RTL_W32(tp, OCPAR, 0x80000000 | ocp_addr);
```

#### `0xB8` PHYOCP　[私有]

- **域**：OCP　**访问宽度**：dword　**属性**：私有
- **功能**：PHY OCP（复用第二 MAC4）。

**操作举例**

```c
RTL_W32(tp, PHYOCP, phy_ocp_val);
```

#### `0xE0` CPlusCmd　[公开]

- **域**：命令　**访问宽度**：dword　**属性**：公开
- **功能**：命令增强，Bist、调试、强制半双工/流控、ASF、包计数、VLAN、校验、PCIDAC。

**操作举例**

```c
u32 cpc = RTL_R32(tp, CPlusCmd);
RTL_W32(tp, CPlusCmd, cpc | RxChkSum | RxVlan);
```

#### `0xE2` IntrMitigate　[私有]

- **域**：中断　**访问宽度**：word　**属性**：私有
- **功能**：中断缓解。

**操作举例**

```c
RTL_W16(tp, IntrMitigate, miti);
```

#### `0xEC` MTPS　[公开]

- **域**：MAC　**访问宽度**：byte　**属性**：公开
- **功能**：最大发送包大小（Max TX Packet Size）。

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
- **功能**：包处理/电源开关。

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
- **功能**：功能预置状态；光纤 in-band 控制 IBCR0。

**操作举例**

```c
RTL_W8(tp, 0xF8, preset);
RTL_W32(tp, CMAC_IBCR0, ibcr);
```

#### `0xFC` FuncForceEvent / IBCR2　[私有]

- **域**：功能事件/in-band　**访问宽度**：byte/dword　**属性**：私有
- **功能**：强制功能事件；光纤 IBCR2。

**操作举例**

```c
RTL_W8(tp, 0xFC, force_evt);
```

#### `0xFA/0xFB` IBIMR0/IBISR　[私有]

- **域**：in-band　**访问宽度**：dword　**属性**：私有
- **功能**：in-band 中断屏蔽与状态（光纤）。

**操作举例**

```c
RTL_W32(tp, 0xFA, ibim);
u32 ibis = RTL_R32(tp, 0xFB);
```

#### `0x1000` DOUBLE_VLAN_CONFIG　[私有]

- **域**：MAC　**访问宽度**：dword　**属性**：私有
- **功能**：双 VLAN（802.1ad QinQ）配置。

**操作举例**

```c
RTL_W32(tp, DOUBLE_VLAN_CONFIG, qinq_en);
```

#### `0x203E` TX_NEW_CTRL　[私有]

- **域**：MAC　**访问宽度**：dword　**属性**：私有
- **功能**：新发送控制。

**操作举例**

```c
RTL_W32(tp, TX_NEW_CTRL, tx_new);
```

---

## 六、DMA 描述符逐位详解

### 6.1 描述符结构

```c
struct TxDesc { u32 opts1; u32 opts2; u64 addr; u32 rsv[4]; };   /* 32B */
struct RxDesc { u32 opts1; u32 opts2; u64 addr; };              /* 16B */
struct RxDescV3 { ... RSSResult/HeaderLen/TimeStamp/opts ... }; /* 32B */
struct RxDescV4 { RSSInfo/RSSResult; opts2/opts1; };            /* 16B */
```

### 6.2 通用位

DescOwn=位31、RingEnd=位30、FirstFrag=位29、LastFrag=位28。

### 6.3 发送 opts1

LargeSend=位27、GiantSendv4=位26、GiantSendv6=位25、TxIPCS=位18、TxUDPCS=位17、TxTCPCS=位16；MSS 移位16、掩码0x7FF。

### 6.4 RxDescV3 双字布局（关键）

| 双字 | 内容 |
|---|---|
| DDWord1 | 保留 |
| DDWord2 | RSSResult、HeaderBufferLen、HeaderInfo |
| DDWord3 | addr 或 TimeStampLow/High |
| DDWord4 | opts2/opts1（普通）或 PTP 时间戳高 |

V3 同时承载 RSS 哈希、协议头信息、硬件时间戳（PTP），是 2.5G 主力格式。

### 6.5 RxDescV4 紧凑布局

DDWord1 为 addr 或 RSSInfo/RSSResult，DDWord2 为 opts2/opts1，仅 16 字节，节省内存；eFuse 新一代型号默认 V4。

### 6.6 描述符类型

普通（NORMAL）、下一页（NEXT）、PTP 三类，驱动按帧类型解析。

### 6.7 环规模

| 参数 | 值 |
|---|---|
| 默认 TX/RX | 1024 |
| 最小 | 256（8125A 等） |
| 最大 RX 队列 | 16（V3），8125A 限 4 |
| MSI-X | 8125B/D 最多 32 向量 |

---

## 七、PHY 寄存器与私有页

### 7.1 标准 Clause 22

BMCR/BMSR、PHY ID1/2、ANAR/ANLPAR/ANER、千兆控制/状态，页选择 0x1F。

### 7.2 私有页与多速率配置

写 0x1F 选页后访问 0x10~0x19，配置 2.5G PAM16/LDPC、千兆 PAM5、MDI 交叉、TPS、FIFO 等。驱动大量用 0x13/0x14/0x15/0x19 成对访问。

### 7.3 同源关系

片内 PHY 与独立 **RTL8221 2.5G PHY 同源**；光纤型号外接 RTL8221D（见第十五章）。

---

## 八、ERI / OCP 私有与隐藏寄存器

### 8.1 OCP MAC 地址（经 OCPAR/OCPDR）

| 地址 | 属性 | 用途 |
|---|---|---|
| 0xC0A6/0xC0AA | 私有 | FIFO NF/NE 阈值 |
| 0xC0B6/0xC0BC | 私有 | 功能使能/写 0xFF |
| 0xCDD0~0xCDF2 | 私有 | 成组 PHY/DMA 配置 |
| 0xD018/0xD116 | 私有 | 间接选寄存器/写数据 |
| 0xD42C | 私有 | 状态位（位8） |
| 0xD440/0xD442 | 私有 | TPS/MDI 反向 |
| 0xD460/0xD4C0 | 私有 | 模式配置 |
| 0xDC04 | 私有 | 功能状态（位13） |
| 0xE032/0xE040/0xE080/0xE09A/0xE0C6 | 私有 | 读-改-写开关 |
| 0xE8DE | 私有 | 位14 配置 |
| 0xFC26/0xFC48 | 隐藏 | 补丁基址/使能 |

### 8.2 ERI 通道

经 ERIAR/ERIDR 访问 ExGMAC/MSIX/ASF 扩展空间，位段编码同 RTL8168。

### 8.3 GPHY OCP 常量

写/读 0x8000F060/0x0000F060，基页 0x0A40。

---

## 九、固件字节码解释器

### 9.1 主机执行模型

与 RTL8168 相同，`.fw` 是主机驱动解释执行的 PHY 配置字节码（opcode 在字高 4 位），非片内 CPU 固件。固件头 fw_info 含 magic、version、fw_start、fw_len、chksum（整文件累加和为 0）。

### 9.2 指令集（14 个，与 r8168 一致）

PHY_READ(0x0)、DATA_OR(0x1)、DATA_AND(0x2)、BJMPN(0x3)、MDIO_CHG(0x4)、CLEAR_READCOUNT(0x7)、WRITE(0x8)、READCOUNT_EQ_SKIP(0x9)、COMP_EQ/NEQ_SKIPN(0xA/B)、WRITE_PREVIOUS(0xC)、SKIPN(0xD)、DELAY_MS(0xE)。

### 9.3 设计意义

新硅步进只更新 .fw；支持条件/循环/延时，表达复杂校准；固件放 `/lib/firmware/rtl_nic/`，经 request_firmware 加载。

---

## 十、PTP 精确时间协议

### 10.1 支持标准

- **IEEE 1588 PTP v1/v2**；
- **802.1AS**（时间敏感网络 gPTP）；
- 配合 SyncE（同步以太网）。

### 10.2 PTP 寄存器组（0xE400~0xE44E）

| 地址 | 寄存器 | 作用 |
|---|---|---|
| 0xE400 | PTP_CTL | 控制/使能 |
| 0xE402/0xE404 | PTP_INER/INSR | 中断屏蔽/状态 |
| 0xE406 | PTP_SYNCE_CTL | SyncE 控制 |
| 0xE408 | PTP_GEN_CFG | 通用配置 |
| 0xE410~0xE41A | CLK/NS/S 配置 | 时钟/纳秒/秒调整 |
| 0xE420~0xE42C | TAI 配置/时间戳 | TAI 时钟 |
| 0xE430~0xE44E | TRX 时间戳 | 收发时间戳状态/值 |

### 10.3 时间戳机制

- 接收/发送时硬件在描述符（RxDescV3/V4）或 PTP 寄存器记录纳秒/秒时间戳；
- 驱动注册 `ptp_clock_info`，经 PTP 硬件时钟（phc）接口暴露 `/dev/ptpN`；
- 发送时间戳异步返回，驱动统计 `tx_hwtstamp_timeouts`、`tx_hwtstamp_skipped`；
- `hwtstamp_config` 配置哪些帧打时间戳（all/ptp v1/v2 event）。

### 10.4 用户态

```bash
phc2sys -s eth0 -c CLOCK_REALTIME   # PHC 同步系统时钟
ptp4l -i eth0 -m -H                 # 运行 PTP（硬件时间戳）
ethtool -T eth0                     # 查看时间戳能力
testptp -d /dev/ptp0 -g             # 读 PHC 时间
```

---

## 十一、RSS 多队列与中断

### 11.1 队列能力

| 型号 | 最大 RX 队列 | MSI-X |
|---|---|---|
| RTL8125A | 4 | 较少 |
| 8125B/D | 16 | 最多 32 |

### 11.2 RSS 寄存器（独立于 MMIO 低 256 空间）

| 地址 | 作用 |
|---|---|
| 0x4500 RSS_CTRL | 使能/哈希类型 |
| 0x4600 RSS_KEY | 哈希密钥 |
| 0x4700 RSS_INDIRECTION_TBL | 间接表 |
| 0x4800 Q_NUM_CTRL | 队列数（写 ilog2） |

硬件 Toeplitz 哈希四元组→查间接表→目标队列，结果在描述符 RSSResult。

### 11.3 中断与 NAPI

MSI-X 每队列独立向量绑不同 CPU；NAPI 轮询 + 每队列中断缓解（0x0A00~0x0A0A），高吞吐低 CPU。

---

## 十二、硬件减负逐项

### 12.1 能力总表

| 能力 | 说明 |
|---|---|
| RX/TX 校验和（IPv4/IPv6/TCP/UDP） | 描述符位 |
| TSO/TSO6、GSOv4/v6 | 分段引擎 + MSS |
| SG、64 位 DMA | DMA/PCIDAC |
| 单/双 VLAN（802.1ad） | DOUBLE_VLAN_CONFIG=0x1000 |
| SCTP 校验 | 描述符/引擎 |
| PTP 时间戳 | 见第十章 |
| 协议减负（ARP/NS） | 管理处理器应答 |
| VMQ、DASH、ECMA-393、RealWoW | 虚拟化/管理/远程唤醒 |
| RXFCS/RXALL | 诊断/混杂 |

### 12.2 双 VLAN（802.1ad）

支持 QinQ 双层 VLAN 插入/剥离，DOUBLE_VLAN_CONFIG 配置，服务提供商嵌套 VLAN 场景。

### 12.3 协议减负

管理处理器可代答 ARP 请求、IPv6 NS（邻居请求），主机休眠时仍维持网络可达，配合 RealWoW/DASH。

---

## 十三、自检、环回与 CDT 线缆诊断

### 13.1 ethtool 自检

```bash
ethtool -t eth0
```

### 13.2 环回

- MAC 环回：TxConfig 环回位，自发自收验证 MAC；
- PHY 环回：PHY 寄存器 loopback，验证编解码；
- 支持多速率环回（2.5G/1G/100M）。

### 13.3 CDT 线缆诊断（TDR）

经 procfs `/proc/net/r8125/<iface>/cdt`（及 cdt_poe）暴露，需先开 testmode（rtk_adv/testmode），PHY 不能掉电。

4 个线对（1-2、3-6、4-5、7-8），每对输出：

| 字段 | 含义 |
|---|---|
| length | 长度（米），上限 110，超出按 110；无法测为 none |
| status | normal/short/open/mismatch |
| pp | 故障点距离（米），normal 为 none |

PoE 模式用于供电场景判定。测试期间 netif_testing 暂停流量。

---

## 十四、EEPROM / eFuse / 电源 / WOL / DASH

### 14.1 EEPROM 与 eFuse

可选 EEPROM（Cfg9346 位操作）或 eFuse（EFUSEAR，V1/V2/V3），存 MAC/配置；ethtool -e/-E 读写。

### 14.2 EEE

OCP 0x6048 设 TX LPI 定时器，自动协商通告 EEE；ethtool --show-eee/--set-eee。

### 14.3 WOL

MagicPacket/LinkUp/单播多播广播唤醒，ethtool -s wol；RealWoW 支持远程唤醒维持。

### 14.4 DASH 带外管理

DASH（DMTF 桌面/移动架构）经管理处理器实现带外管理：主机关机时仍可远程查询、管理、唤醒；驱动与固件经专用缓冲（RECV_FROM_FW/SEND_TO_FW，所有权位 BIT_15）通信，配合 CMAC 复位/请求标志。

---

## 十五、光纤与 Clause 45

RTL8125D 等可经 SerDes 外接 **RTL8221D 2.5G 光纤 PHY**（SFP），Clause 45 管理（MMD 设备号），CMAC in-band 寄存器监测光模块；电口用片内 PHY + Clause 22。

---

## 十六、Linux 调试方法大全

### 16.1 rtltool 用户态直读

经 SIOCRTLTOOL（SIOCDEVPRIVATE+1）暴露 MAC/PHY/EPHY/ERI/PCI/EEPROM/OOB/MAC-OCP/PHY-OCP 读写与 PCI 诊断，命令集与 r8101/8168 一致。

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
    rtl(fd, n, 14, 0xD440, 2); /* MAC OCP（READ_MAC_OCP=14） */
    close(fd);
    return 0;
}
```

### 16.2 ethtool 全量（含 PTP/时间戳）

```bash
ethtool -i eth0                  # 驱动/固件/bus
ethtool -g/-G eth0               # 环
ethtool -k/-K eth0               # 减负（含双VLAN/SCTP）
ethtool -d eth0                  # 寄存器
ethtool -e/-E eth0               # EEPROM/eFuse
ethtool -t eth0                  # 自检
ethtool -S eth0                  # 统计（含 hwtstamp 超时/跳过）
ethtool -T eth0                  # 时间戳/PTP 能力
ethtool -x/-X eth0               # RSS 间接表/调整
ethtool -l/-L eth0               # 队列
ethtool --show-eee/--set-eee eth0 # EEE
ethtool -a/-c/-C eth0            # 流控/中断合并
ethtool -p eth0                  # 定位
```

### 16.3 PTP/PHC 调试

```bash
ls /dev/ptp*
phc2sys -s eth0 -c CLOCK_REALTIME -m
ptp4l -i eth0 -m -H
testptp -d /dev/ptp0 -g          # 读 PHC
testptp -d /dev/ptp0 -p 1000000000   # 周期输出
```

### 16.4 procfs / sysfs（CDT/testmode/DASH）

```bash
ls /proc/net/r8125/<iface>/
cat /proc/net/r8125/<iface>/cdt        # 线缆诊断
echo 1 > /sys/class/net/eth0/rtk_adv/testmode
ls /sys/class/net/eth0/queues/
```

### 16.5 固件与多队列

```bash
dmesg | grep -i firmware
ls /lib/firmware/rtl_nic/rtl8125*
cat /proc/interrupts | grep eth0       # 32 MSI-X 向量分布
echo <mask> > /proc/irq/<irq>/smp_affinity
```

### 16.6 日志与 PCI

```bash
dmesg -w | grep -i eth0
lspci -vvv -s $(ethtool -i eth0 | awk '/bus-info/{print $2}')
modinfo r8125
```

### 16.7 动态调试与 ftrace

```bash
echo 'module r8125 +p' > /sys/kernel/debug/dynamic_debug/control
cd /sys/kernel/debug/tracing
echo function > current_tracer
echo rtl8125* > set_ftrace_filter
echo 1 > tracing_on; cat trace_pipe
```

### 16.8 抓包/丢包/性能

```bash
tcpdump -i eth0 -nn -e -w cap.pcap
dropwatch -l kas
perf top
ip -s link show eth0
cat /proc/net/dev
```

### 16.9 典型问题定位

| 现象 | 排查 |
|---|---|
| 2.5G 协商失败 | PHY 私有页、PAM16/LDPC、对端能力、CAT5e 以上线缆 |
| 降为千兆 | Device ID 0x8162、自动协商、固件、驱动版本 |
| PTP 异常 | ethtool -T、hwtstamp 配置、tx 时间戳超时统计、PHC |
| 多队列不并行 | MSI-X、RSS(-x)、中断亲和、队列数 |
| DASH 不通 | 固件、DASH 缓冲所有权、CMAC 复位 |
| 丢包 | FIFO、环、dropwatch、中断缓解、CDT 线缆 |
| EEE 卡顿 | 关 EEE、LPI 定时器 |

### 16.10 注意事项

1. CDT 需 testmode 且中断流量；
2. 写 eFuse/EEPROM 前备份，错误可致无法枚举；
3. V1/V2/V4 寄存器与描述符随型号不同，先确认 HwCurrIsrVer；
4. PTP 时间戳分普通/PTP 描述符，解析需按类型；
5. 固件字节码由主机解释，可对照 opcode 单步调试 PHY 初始化。

---

## 十七、附录：速查与参考

### 17.1 关键地址

| 地址 | 寄存器 | 地址 | 寄存器 |
|---|---|---|---|
| 0x00 | MAC0 | 0x37 | ChipCmd |
| 0x10 | CounterAddr | 0x40 | TxConfig |
| 0x30 | FLASH | 0x60 | PHYAR |
| 0x70 | ERI | 0x80 | EPHYAR |
| 0xB0 | OCPDR | 0xDC | EFUSEAR |
| 0xE0 | CPlusCmd | 0x1000 | DOUBLE_VLAN |
| 0x4500 | RSS_CTRL | 0x4600 | RSS_KEY |
| 0x4700 | RSS 间接表 | 0x4800 | Q_NUM_CTRL |
| 0x6048 | EEE LPI | 0x60B0 | TxConfigV2 |
| 0xE400~0xE44E | PTP 组 | — | — |

### 17.2 参考

- RTL8125B/BS/BI Datasheet Rev1.6、RTL8125BG/BGS Datasheet
- r8125 v9.018.00 源码：r8125_n.c / r8125.h / firmware / rss / ptp / dash / rtltool
- 对照：RTL8101（百兆）、RTL8168（千兆）、RTL815x USB 深度手册、RTL8221/8221D
- Linux：linuxptp（ptp4l/phc2sys）、ethtool、Documentation/networking/

> 寄存器/位段/描述符以官方驱动源码为准，datasheet 佐证；私有/隐藏内容可能随硅步进变化，以具体型号驱动版本为准。
