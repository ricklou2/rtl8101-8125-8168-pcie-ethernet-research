> [**English**](rtl8125-family-manual.en.md) · [简体中文](rtl8125-family-manual.md) · [繁體中文](rtl8125-family-manual.zh-Hant.md)

# RTL8125 Family In-Depth Technical Manual: PCI Express 2.5G Multi-Gig Ethernet Controller (Enhanced)

> This manual focuses on Realtek's **RTL8125 family** (PCIe four-speed 10/100/1000/2500M integrated Ethernet controllers). Matching the depth of the RTL815x USB manual, it covers registers (public/private/hidden, V1/V2/V4 revisions), descriptor bit fields, PTP precision timing, firmware bytecode, RSS multi-queue, CDT cable diagnostics, DASH, hardware offloads and **Linux debugging methods** item by item.
> Sources: **RTL8125B/BS/BI Datasheet Rev1.6**, **RTL8125BG/BGS Datasheet**, and official Linux driver **r8125 v9.018.00** source code (r8125_n.c / r8125.h / r8125_firmware / r8125_rss / r8125_ptp / r8125_dash / rtltool.c).

## Contents

1. Family positioning and overview
2. Model enumeration and suffix differences (17 CFG methods)
3. Communication principles and 2.5G PHY encoding
4. Host interface and register access mechanisms
5. MMIO registers in detail (V1/V2/V4)
6. DMA descriptors bit by bit (V3/V4)
7. PHY registers and private pages
8. ERI / OCP private and hidden registers
9. Firmware bytecode interpreter
10. PTP precision time protocol
11. RSS multi-queue and interrupts
12. Hardware offloads item by item
13. Self-test, loopback and CDT cable diagnostics
14. EEPROM/eFuse/power/WOL/DASH
15. Fibre and Clause 45
16. Complete Linux debugging toolkit

---

## 1. Family positioning and overview

### 1.1 Single-chip integration

The RTL8125 is Realtek's mainstream single-chip controller for **2.5G onboard and add-in NICs**. In a 48-pin QFN package it integrates:

- a four-speed MAC (10/100/1000/2500);
- a **PCIe 2.1 controller + PHY** (1 lane, 2.5/5 Gbps);
- an on-chip multi-rate PHY (PAM16+LDPC for 2.5G, 4D-PAM5 for Gigabit);
- a DMA engine, FIFOs and descriptor rings;
- a management microprocessor (runs firmware), PTP hardware, RSS, DASH, dual VLAN and protocol offloads;
- a 25 MHz crystal clock; eFuse / optional EEPROM.

### 1.2 Position on the speed ladder

| family | speed | PCIe | descriptor | RX queue |
| --- | --- | --- | --- | --- |
| RTL8101 | 100M | 1.x | 16B | 1 |
| RTL8168 | 1G | 1.x/2.x | 16/32B | 4 |
| **RTL8125** | **2.5G** | **2.1** | **32B/16B** | **up to 16** |

### 1.3 Shared lineage

Its MAC, descriptors and indirect channels descend from the same design as RTL8168 and RTL815x; the on-chip PHY shares its lineage with the standalone **RTL8221 2.5G PHY**.

---

## 2. Model enumeration and suffix differences

### 2.1 PCI Device ID

| ID | Notes |
| --- | --- |
| 0x8125 | standard 2.5G |
| 0x8162 | enumerates the 2.5G model as a Gigabit-compatible model |

### 2.2 Complete model table (CFG2~17)

| CFG | model | firmware |
| --- | --- | --- |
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

### 2.3 Suffix meanings

- **A/B/D**: base steppings, improving PHY, power draw and offloads generation by generation;
- **P (BP/CP)**: enhanced revision steppings;
- **K (8125K, 8168KB/KD, 9151A)**: derivative / market-segmentation designations;
- **8168KB/KD**: Gigabit-named compatible/down-speed derivatives;
- **BS**: variant with an integrated switching regulator (buck);
- **BI**: industrial grade (Industrial), wider temperature range and higher reliability;
- **BG/BGS**: package/regulator sub-variants of the B stepping.

### 2.4 Version identification

Again the version group and ICVerID in TxConfig are read and combined with OCP/eFuse information; unrecognised chips are marked Unknown and take a conservative path. Under 0x8162 enumeration the driver runs with Gigabit capabilities for backward compatibility with older platforms.

---

## 3. Communication principles and 2.5G PHY encoding

### 3.1 Transmit/receive data path

The same descriptor + bus-master DMA + FIFO + MAC architecture as RTL8168, differing mainly in PHY encoding and larger FIFOs/queues.

### 3.2 2.5G physical encoding (key points)

- **2.5G**: 4 twisted pairs, **PAM16** on each pair (16-level pulse-amplitude modulation with Gray-code mapping to reduce errors), symbol rate about **200 MBaud**, combined with **LDPC** forward error correction to reach 2.5 Gbps over CAT5e;
- **1G**: uses **4D-PAM5** (5 levels, four-dimensional joint encoding);
- 100M/10M: traditional PAM3/MLT-3, etc.

### 3.3 Flow control and FIFOs

802.3x PAUSE plus larger FIFOs prevent frame loss during bursts; PHYstatus reports speed/duplex/flow control.

---

## 4. Host interface and register access mechanisms

### 4.1 PCIe 2.1 and MMIO

PCIe 2.1 single lane (2.5/5 Gbps); after BAR mapping, MMIO is accessed in 8/16/32-bit widths.

### 4.2 Multi-revision register layout

RTL8125 registers evolved across **V1 (legacy) / V2 (interrupts/mitigation) / V4 (eFuse newer generation)**. The driver selects the register group and descriptor format via `HwCurrIsrVer`.

### 4.3 The six private access channels

PHYAR/PHYIO/EPHYAR/CSI/ERI/OCP, with bit-field encoding matching RTL8168 (PHY Flag 0x80000000, reg shifted 16, data mask 0xFFFF; OCP GPHY write/read 0x8000F060/0x0000F060, base page 0x0A40).

---

## 5. MMIO registers in detail

> Tagged [Public]/[Private]/[Hidden] plus version (V1/V2/V4).

### G1 MAC address and multicast

#### `0x00` MAC0 [Public]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Public
- **Function**: low 4 bytes of the hardware MAC address (IDR0~IDR3) — the currently active unicast MAC, read/write.

**Example**

```c
/* Read MAC0 (dword) */
u32 idr0 = RTL_R32(tp, MAC0);
/* Write MAC0 (change MAC at runtime; reverts to eFuse/EEPROM default after power loss) */
RTL_W32(tp, MAC0, *(u32 *)(sa->sa_data));
```

#### `0x04` MAC4 [Public]

- **Domain**: MAC  **Access width**: word  **Attribute**: Public
- **Function**: hardware MAC address high 2 bytes (IDR4~IDR5).

**Example**

```c
/* Read MAC4 (word) */
u16 idr4 = RTL_R16(tp, MAC4);
/* Write MAC4 */
RTL_W16(tp, MAC4, *(u16 *)(sa->sa_data + 4));
```

#### `0x08` MAR0 [Public]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Public
- **Function**: start of the multicast filter table; 8 bytes (MAR0~MAR7) form a 64-bit hash bitmap — a multicast is received if its CRC hash hits the corresponding bit.

**Example**

```c
/* Read low 32 bits of the multicast table */
u32 mar0 = RTL_R32(tp, MAR0);
/* All 1s = accept all multicast (read-modify-write idea: just write both words) */
RTL_W32(tp, MAR0, 0xFFFFFFFF);
RTL_W32(tp, MAR0 + 4, 0xFFFFFFFF);
```

### G2 Counters and LED

#### `0x10` CounterAddrLow [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: low 32 bits of the Tally counters' host memory physical address; chip DMA continuously writes statistics there.

**Example**

```c
/* Read low bits of the counter address */
u32 cal = RTL_R32(tp, CounterAddrLow);
/* Write counter address and reset (CounterReset = bit 0) */
RTL_W32(tp, CounterAddrLow, (tp->tally_paddr & DMA_BIT_MASK(32)) | CounterReset);
```

#### `0x14` CounterAddrHigh [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: high 32 bits of the Tally counters' host physical address (64-bit addressing).

**Example**

```c
u32 cah = RTL_R32(tp, CounterAddrHigh);
RTL_W32(tp, CounterAddrHigh, (u64)tp->tally_paddr >> 32);
```

#### `0x18` CustomLED [Private]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Private
- **Function**: custom LED behaviour; additional LEDSEL_1/2/3 registers (0x84/0x86/0x96) select LED groups.

**Example**

```c
u32 led = RTL_R32(tp, CustomLED);
RTL_W32(tp, CustomLED, led | LED_BLINK_SLOW);
```

### G3 Descriptor ring base address

#### `0x20` TxDescStartAddrLow [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: low 32 bits of the normal-priority TX descriptor ring (NPQ) physical base; must be 256-byte aligned.

**Example**

```c
u32 tdl = RTL_R32(tp, TxDescStartAddrLow);
RTL_W32(tp, TxDescStartAddrLow, tp->TxDescPhyAddr & DMA_BIT_MASK(32));
```

#### `0x24` TxDescStartAddrHigh [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: high 32 bits of the normal TX ring base address.

**Example**

```c
RTL_W32(tp, TxDescStartAddrHigh, (u64)tp->TxDescPhyAddr >> 32);
```

#### `0x28` TxHDescStartAddrLow [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: low 32 bits of the high-priority TX ring (HPQ) base address, used for management/priority traffic.

**Example**

```c
RTL_W32(tp, TxHDescStartAddrLow, tp->TxHDescPhyAddr & DMA_BIT_MASK(32));
```

#### `0x2C` TxHDescStartAddrHigh [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: high 32 bits of the high-priority TX ring base address.

**Example**

```c
RTL_W32(tp, TxHDescStartAddrHigh, (u64)tp->TxHDescPhyAddr >> 32);
```

#### `0xE4` RxDescAddrLow [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: low 32 bits of the RX descriptor ring physical base.

**Example**

```c
RTL_W32(tp, RxDescAddrLow, tp->RxDescPhyAddr & DMA_BIT_MASK(32));
```

#### `0xE8` RxDescAddrHigh [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: high 32 bits of the RX ring base address.

**Example**

```c
RTL_W32(tp, RxDescAddrHigh, (u64)tp->RxDescPhyAddr >> 32);
```

### G4 Flash, interrupt configuration, Command

#### `0x30` FLASH [Private]

- **Domain**: firmware  **Access width**: dword  **Attribute**: Private
- **Function**: Flash/firmware interface, used for firmware loading and status queries.

**Example**

```c
u32 flash = RTL_R32(tp, FLASH);
```

#### `0x34` INT_CFG0_8125 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: interrupt configuration 0 — multi-vector / interrupt mode selection.

**Example**

```c
u32 ic0 = RTL_R32(tp, INT_CFG0_8125);
RTL_W32(tp, INT_CFG0_8125, ic0 | MSIX_AUTO_CLEAR);
```

#### `0x7A` INT_CFG1_8125 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: interrupt configuration 1 — supplementary interrupt pin/vector behaviour.

**Example**

```c
RTL_W32(tp, INT_CFG1_8125, RTL_R32(tp, INT_CFG1_8125) & ~INT_PIN_SEL);
```

#### `0x36` ERSR [Public]

- **Domain**: MAC  **Access width**: byte  **Attribute**: Public
- **Function**: Early Rx Status, reflecting RX FIFO / early-data status.

**Example**

```c
u8 ersr = RTL_R8(tp, ERSR);
```

#### `0x37` ChipCmd [Public]

- **Domain**: Command  **Access width**: byte  **Attribute**: Public
- **Function**: Command register, control reset, TX/RX enable, stop.

| Field | Value |
| --- | --- |
| StopReq | 0x80 |
| CmdReset | 0x10 |
| CmdRxEnb | 0x08 |
| CmdTxEnb | 0x04 |
| RxBufEmpty | 0x01 |

**Example**

```c
/* Soft reset */
RTL_W8(tp, ChipCmd, CmdReset);
/* Enable TX/RX (read-modify-write idea: write combined bits directly) */
RTL_W8(tp, ChipCmd, CmdTxEnb | CmdRxEnb);
u8 cmd = RTL_R8(tp, ChipCmd);
```

#### `0x38` TxPoll [Public]

- **Domain**: Command  **Access width**: byte  **Attribute**: Public
- **Function**: TX poll; writing HPQ/NPQ notifies the NIC to poll the corresponding TX ring immediately. There is also TPPOLL_8125 = 0x90.

| Field | Value |
| --- | --- |
| HPQ | 0x80 |
| NPQ | 0x40 |
| FSWInt | 0x01 |

**Example**

```c
RTL_W8(tp, TxPoll, NPQ);   /* Tell the NIC there are new TX descriptors */
```

### G5 Interrupts (main plus V2 groups)

#### `0x3C` IntrMask [Public]

- **Domain**: interrupt  **Access width**: word  **Attribute**: Public
- **Function**: interrupt mask; 1 enables the corresponding interrupt.

**Example**

```c
RTL_W16(tp, IntrMask, 0);    /* Mask all interrupts at init */
RTL_W16(tp, IntrMask, RxOK | TxOK | LinkChg | RxFIFOOver);
```

#### `0x3E` IntrStatus [Public]

- **Domain**: interrupt  **Access width**: word  **Attribute**: Public
- **Function**: interrupt status; write 1 to clear the corresponding bit.

| Field | Value | Field | Value |
| --- | --- | --- | --- |
| SYSErr | 0x8000 | RxFIFOOver | 0x0040 |
| PCSTimeout | 0x4000 | LinkChg | 0x0020 |
| SWInt | 0x0100 | RxDescUnavail | 0x0010 |
| TxDescUnavail | 0x0080 | TxErr/TxOK/RxErr/RxOK | 0x0008/4/2/1 |

**Example**

```c
u16 status = RTL_R16(tp, IntrStatus);
RTL_W16(tp, IntrStatus, status);   /* Write 1 to clear interrupts */
```

#### Multiple V2 interrupt groups (0x800~0x80A)  [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: IMR0~3 (0x800/804/808) and ISR0~3 (0x802/806/80A), grouped by queue/function.

**Example**

```c
u32 isr1 = RTL_R32(tp, 0x802);
RTL_W32(tp, 0x802, isr1);
```

#### V2 atomic interrupts (0x0D00~0x0D18)  [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: uses set/clear registers to avoid read-modify-write races, ideal for multi-queue concurrency.

| Address | Purpose |
| --- | --- |
| 0x0D00 / 0x0D0C | IMR clear/set (V2) |
| 0x0D04 | ISR(V2) |
| 0x0D08/0x0D0A | TDU/RDU status |
| 0x0D10 / 0x0D18 | IMR L2 clear/set (V4) |
| 0x0D14 | ISR L2(V4) |

**Example**

```c
/* Atomic set (no prior read needed, avoids multi-CPU races) */
RTL_W32(tp, 0x0D0C, RxOK_MSK);
RTL_W32(tp, 0x0D00, RxFIFOOver_MSK);   /* Clear mask bit */
```

### G6 Configuration and timers

#### `0x40` TxConfig [Public]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Public
- **Function**: TX configuration, holding version identification (version group 0x7C800000, ICVerID 0x00700000), DMA burst (bits 8~10) and loopback (bit 17); see TxConfigV2 = 0x60B0 for V2.

**Example**

```c
u32 tcr = RTL_R32(tp, TxConfig);
u32 group = tcr & 0x7C800000;
/* Configure DMA burst (read-modify-write) */
RTL_W32(tp, TxConfig, (tcr & ~(0x7 << 8)) | (burst << 8));
```

#### `0x44` RxConfig [Public]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Public
- **Function**: RX configuration — RX DMA burst, 128 interrupt, 9356 select.

**Example**

```c
u32 rcr = RTL_R32(tp, RxConfig);
RTL_W32(tp, RxConfig, RX_DMA_BURST | RxCfg_128_int_en);
```

#### `0x48` TCTR [Public]

- **Domain**: timer  **Access width**: dword  **Attribute**: public
- **Function**: timer counter; multiple timers TCTR0~3 (0x48/4C/88/1C).

**Example**

```c
u32 tctr = RTL_R32(tp, TCTR);
```

### G7 EEPROM, Config0~5

#### `0x50` Cfg9346 [Public]

- **Domain**: EEPROM  **Access width**: byte  **Attribute**: Public
- **Function**: EEPROM control/status, also used for bit-banging; Unlock = 0xC0 / Lock = 0.

**Example**

```c
RTL_W8(tp, Cfg9346, Cfg9346_Unlock);   /* Must unlock before writing Config */
RTL_W8(tp, Cfg9346, Cfg9346_Lock);
```

#### `0x51` Config0 [Public]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Public
- **Function**: basic configuration (power/capability related).

**Example**

```c
u8 cfg0 = RTL_R8(tp, Config0);
```

#### `0x52` Config1 [Public]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Public
- **Function**: LED mode (LEDS1/LEDS0 bits 7/6), Speed_down, MEMMAP, IOMAP, VPD, PMEnable.

**Example**

```c
u8 cfg1 = RTL_R8(tp, Config1);
RTL_W8(tp, Config1, (cfg1 & ~0xC0) | LED_MODE_1);
```

#### `0x53` Config2 [Public]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Public
- **Function**: power status control such as PMSTS_En.

**Example**

```c
RTL_W8(tp, Config2, RTL_R8(tp, Config2) | PMSTS_En);
```

#### `0x54` Config3 [Public]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Public
- **Function**: MagicPacket = bit 5, LinkUp = bit 4 (WOL triggers).

**Example**

```c
RTL_W8(tp, Config3, RTL_R8(tp, Config3) | MagicPacket);
```

#### `0x55` Config4 [Public]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Public
- **Function**: wake-up configuration such as LANWake.

**Example**

```c
RTL_W8(tp, Config4, RTL_R8(tp, Config4) | LANWake);
```

#### `0x56` Config5 [Public]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Public
- **Function**: BWF/MWF/UWF (bits 6/5/4), ECRCEN, Jumbo_En, LanWake, PMEStatus.

**Example**

```c
u8 cfg5 = RTL_R8(tp, Config5);
RTL_W8(tp, Config5, cfg5 | Jumbo_En);
```

#### `0x57` TDFNR [Private]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Private
- **Function**: TX FIFO/descriptor control.

**Example**

```c
u8 tdfnr = RTL_R8(tp, TDFNR);
```

### G8 Timer interrupts

#### `0x58` TimeInt0 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: timer interrupt 0 — write a count period to fire a timer interrupt on expiry (link polling/watchdog).

**Example**

```c
RTL_W32(tp, TimeInt0, period);
u32 t0 = RTL_R32(tp, TimeInt0);
```

#### `0x5C` TimeInt1 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: timer interrupt 1.

**Example**

```c
RTL_W32(tp, TimeInt1, period1);
```

#### `0x8C` TimeInt2 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: timer interrupt 2.

**Example**

```c
RTL_W32(tp, TimeInt2, period2);
```

#### `0xF4` TimeInt3 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: timer interrupt 3 (shares address space with FuncEventMask, distinguished by version).

**Example**

```c
RTL_W32(tp, TimeInt3, period3);
```

### G9 PHY access and status

#### `0x60` PHYAR [Public]

- **Domain**: PHY  **Access width**: dword  **Attribute**: Public
- **Function**: PHY Access, Flag=0x80000000, reg shift 16(mask 0x1F), data mask 0xFFFF.

**Example**

```c
RTL_W32(tp, PHYAR, 0x80000000 | (reg << 16) | data);
while (RTL_R32(tp, PHYAR) & 0x80000000) udelay(10);
```

#### `0x6C` PHYstatus [Public]

- **Domain**: PHY  **Access width**: byte  **Attribute**: Public
- **Function**: PHY status (read-only).

| Field | Value | Meaning |
| --- | --- | --- |
| PowerSaveStatus | 0x80 | power saving status |
| TxFlowCtrl/RxFlowCtrl | 0x40/0x20 | flow control |
| _2500bps | 0x10 | 2.5G (model dependent) |
| _100bps/_10bps | 0x08/0x04 | 100 Mbps / 10 Mbps |
| LinkStatus | 0x02 | link |
| FullDup | 0x01 | full duplex |

**Example**

```c
u8 ps = RTL_R8(tp, PHYstatus);
bool link = ps & LinkStatus;
bool fd = ps & FullDup;
```

#### `0x7C` EPHY_RXER_NUM [Private]

- **Domain**: PHY  **Access width**: dword  **Attribute**: Private
- **Function**: extended PHY receive error count.

**Example**

```c
u32 rxer = RTL_R32(tp, EPHY_RXER_NUM);
```

#### `0x80` EPHYAR [Public]

- **Domain**: PHY  **Access width**: dword  **Attribute**: Public
- **Function**: extended PHY Access, reg mask 0x3F(64 register).

**Example**

```c
RTL_W32(tp, EPHYAR, 0x80000000 | (ereg << 16) | edata);
```

#### `0xF8` PHYIO [Public]

- **Domain**: PHY  **Access width**: dword  **Attribute**: Public
- **Function**: PHY IO Access.

**Example**

```c
RTL_W32(tp, PHYIO, 0x80000000 | (reg << 16) | data);
```

### G10 Indirect channels

#### `0x64` CSIDR [Private]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Private
- **Function**: PCI configuration space indirect data.

**Example**

```c
u32 csi = RTL_R32(tp, CSIDR);
```

#### `0x68` CSIAR [Private]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Private
- **Function**: PCI configuration indirect address, ByteEn shift 12, address mask 0xFFF.

**Example**

```c
RTL_W32(tp, CSIAR, 0x80000000 | (0xF << 12) | (offset & 0xFFF));
```

#### `0x70` ERIDR [Private]

- **Domain**: extended  **Access width**: dword  **Attribute**: Private
- **Function**: extended register indirect data.

**Example**

```c
u32 eri = RTL_R32(tp, ERIDR);
```

#### `0x74` ERIAR [Private]

- **Domain**: extended  **Access width**: dword  **Attribute**: Private
- **Function**: extended register indirect address, Type shift 16, ByteEn shift 12, address 4 bytes alignment.

**Example**

```c
RTL_W32(tp, ERIAR, 0x80000000 | (ExGMAC << 16) | (0xF << 12) | (offset & 0xFFF));
```

### G11 Interrupt mitigation V2(0x0A00~0x0A0A)

#### `0x0A00` INT_MITI_V2_0_RX [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: queue 0 receive interrupt mitigation/coalescing.

**Example**

```c
RTL_W32(tp, 0x0A00, rx_mitigation);
```

#### `0x0A02` INT_MITI_V2_0_TX [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: queue 0 transmit interrupt mitigation.

**Example**

```c
RTL_W32(tp, 0x0A02, tx_mitigation);
```

#### `0x0A08` INT_MITI_V2_1_RX [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: queue 1 receive interrupt mitigation.

**Example**

```c
RTL_W32(tp, 0x0A08, rx_mit1);
```

#### `0x0A0A` INT_MITI_V2_1_TX [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: queue-1 TX interrupt mitigation. High throughput reduces interrupts, low latency gives fast response.

**Example**

```c
RTL_W32(tp, 0x0A0A, tx_mit1);
```

### G12 Tail pointers, close pointers and RISC

#### `0x0D30~0x0D3C` SW_TAIL_PTR/HW_CLO_PTR(8125BP) [Private]

- **Domain**: DMA  **Access width**: word  **Attribute**: Private
- **Function**: software tail pointer (queue tail written by the driver) and hardware close pointer (where hardware has processed up to); the driver uses them to judge ring occupancy and reclamation.

**Example**

```c
RTL_W16(tp, 0x0D30, tail);
u16 clos = RTL_R16(tp, 0x0D32);
```

#### `0x2800` SW_TAIL_PTR0 [Private]

- **Domain**: DMA  **Access width**: word  **Attribute**: Private
- **Function**: main-queue software tail pointer.

**Example**

```c
RTL_W16(tp, 0x2800, tp->cur_tx);
```

#### `0x2802` HW_CLO_PTR0 [Private]

- **Domain**: DMA  **Access width**: word  **Attribute**: Private
- **Function**: main-queue hardware close pointer, showing how far hardware has consumed.

**Example**

```c
u16 hwclo = RTL_R16(tp, 0x2802);
```

#### `0x0D20` RISC_IMR(8125BP) [Private]

- **Domain**: management  **Access width**: dword  **Attribute**: private
- **Function**: RISC/management-processor interrupt mask.

**Example**

```c
RTL_W32(tp, 0x0D20, risc_mask);
```

#### `0x0D22` RISC_ISR(8125BP) [Private]

- **Domain**: management  **Access width**: dword  **Attribute**: private
- **Function**: RISC/management-processor interrupt status.

**Example**

```c
u32 risc_isr = RTL_R32(tp, 0x0D22);
```

### G13 Hidden debug, power, MCU and eFuse

#### `0x6D` MACDBG [Hidden]

- **Domain**: debugging  **Access width**: byte  **Attribute**: Hidden
- **Function**: MAC internal debug observation, used with CPlusCmd debug select.

**Example**

```c
u8 mdbg = RTL_R8(tp, MACDBG);
```

#### `0x6E` GPIO [Private]

- **Domain**: GPIO  **Access width**: byte  **Attribute**: Private
- **Function**: general-purpose IO control.

**Example**

```c
RTL_W8(tp, GPIO, RTL_R8(tp, GPIO) | GPIO_OUT);
```

#### `0x6F` PMCH [Private]

- **Domain**: power  **Access width**: byte  **Attribute**: Private
- **Function**: power management channel.

**Example**

```c
u8 pmch = RTL_R8(tp, PMCH);
```

#### `0xD1` DBG_reg [Hidden]

- **Domain**: debugging  **Access width**: dword  **Attribute**: Hidden
- **Function**: internal debug observation.

**Example**

```c
u32 dbg = RTL_R32(tp, DBG_reg);
```

#### `0xD2` TwiCmdReg [Private]

- **Domain**: two-wire  **Access width**: dword  **Attribute**: private
- **Function**: two-wire (TWI) command interface.

**Example**

```c
RTL_W32(tp, TwiCmdReg, twi_cmd);
```

#### `0xD3` MCUCmd_reg [Hidden]

- **Domain**: MCU  **Access width**: dword  **Attribute**: Hidden
- **Function**: MCU command/status (Now_is_oob = bit 7, Txfifo_empty = bit 5, Rxfifo_empty = bit 4).

**Example**

```c
u32 mcu = RTL_R32(tp, MCUCmd_reg);
```

#### `0xDA` RxMaxSize [Public]

- **Domain**: MAC  **Access width**: word  **Attribute**: Public
- **Function**: maximum receive frame size.

**Example**

```c
RTL_W16(tp, RxMaxSize, 9000);
```

#### `0xDC` EFUSEAR [Private]

- **Domain**: eFuse  **Access width**: dword  **Attribute**: Private
- **Function**: eFuse Access, supports V1/V2/V3 Command, address mask 0x3FF, data mask 0xFF.

**Example**

```c
RTL_W32(tp, EFUSEAR, EFUSE_CMD_READ | (addr & 0x3FF));
u8 val = RTL_R32(tp, EFUSEAR) & 0xFF;
```

### G14 OCP, command enhancement, dual VLAN and functional events

#### `0xB0` OCPDR [Private]

- **Domain**: OCP  **Access width**: dword  **Attribute**: Private
- **Function**: OCP data register.

**Example**

```c
RTL_W32(tp, OCPDR, val);
u32 od = RTL_R32(tp, OCPDR);
```

#### `0xB4` OCPAR [Private]

- **Domain**: OCP  **Access width**: dword  **Attribute**: Private
- **Function**: OCP address register (aliased with the second MAC0).

**Example**

```c
RTL_W32(tp, OCPAR, 0x80000000 | ocp_addr);
```

#### `0xB8` PHYOCP [Private]

- **Domain**: OCP  **Access width**: dword  **Attribute**: Private
- **Function**: PHY OCP (aliased with the second MAC4).

**Example**

```c
RTL_W32(tp, PHYOCP, phy_ocp_val);
```

#### `0xE0` CPlusCmd [Public]

- **Domain**: Command  **Access width**: dword  **Attribute**: Public
- **Function**: command enhancement — BIST, debug, forced half-duplex/flow control, ASF, packet counter, VLAN, checksum, PCIDAC.

**Example**

```c
u32 cpc = RTL_R32(tp, CPlusCmd);
RTL_W32(tp, CPlusCmd, cpc | RxChkSum | RxVlan);
```

#### `0xE2` IntrMitigate [Private]

- **Domain**: interrupt  **Access width**: word  **Attribute**: Private
- **Function**: interrupt mitigation.

**Example**

```c
RTL_W16(tp, IntrMitigate, miti);
```

#### `0xEC` MTPS [Public]

- **Domain**: MAC  **Access width**: byte  **Attribute**: Public
- **Function**: Maximum Transmit Packet Size (Max TX Packet Size).

**Example**

```c
RTL_W8(tp, MTPS, MTPS_JUMBO);
```

#### `0xF0` FuncEvent [Private]

- **Domain**: functional event  **Access width**: dword  **Attribute**: private
- **Function**: functional event status.

**Example**

```c
u32 fe = RTL_R32(tp, FuncEvent);
```

#### `0xF2` PPSW [Private]

- **Domain**: functional event  **Access width**: dword  **Attribute**: private
- **Function**: packet-handling / power switches.

**Example**

```c
RTL_W32(tp, PPSW, ppsw_val);
```

#### `0xF4` FuncEventMask [Private]

- **Domain**: functional event  **Access width**: dword  **Attribute**: private
- **Function**: functional event mask.

**Example**

```c
RTL_W32(tp, FuncEventMask, fe_mask);
```

#### `0xF8` FuncPresetState/CMAC_IBCR0 [Private]

- **Domain**: functional event / in-band  **Access width**: byte/dword  **Attribute**: private
- **Function**: function preset status; fibre in-band control IBCR0.

**Example**

```c
RTL_W8(tp, 0xF8, preset);
RTL_W32(tp, CMAC_IBCR0, ibcr);
```

#### `0xFC` FuncForceEvent/IBCR2 [Private]

- **Domain**: functional event / in-band  **Access width**: byte/dword  **Attribute**: private
- **Function**: force functional event; fibre IBCR2.

**Example**

```c
RTL_W8(tp, 0xFC, force_evt);
```

#### `0xFA/0xFB` IBIMR0/IBISR [Private]

- **Domain**: in-band  **Access width**: dword  **Attribute**: Private
- **Function**: in-band interrupt mask and status (fibre).

**Example**

```c
RTL_W32(tp, 0xFA, ibim);
u32 ibis = RTL_R32(tp, 0xFB);
```

#### `0x1000` DOUBLE_VLAN_CONFIG [Private]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Private
- **Function**: double VLAN (802.1ad QinQ) configuration.

**Example**

```c
RTL_W32(tp, DOUBLE_VLAN_CONFIG, qinq_en);
```

#### `0x203E` TX_NEW_CTRL [Private]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Private
- **Function**: new transmit control.

**Example**

```c
RTL_W32(tp, TX_NEW_CTRL, tx_new);
```

---

## 6. DMA descriptors bit by bit

### 6.1 Descriptor Structure

```c
struct TxDesc { u32 opts1; u32 opts2; u64 addr; u32 rsv[4]; };   /* 32B */
struct RxDesc { u32 opts1; u32 opts2; u64 addr; };              /* 16B */
struct RxDescV3 { ... RSSResult/HeaderLen/TimeStamp/opts ... }; /* 32B */
struct RxDescV4 { RSSInfo/RSSResult; opts2/opts1; };            /* 16B */
```

### 6.2 Common bits

DescOwn = bit 31, RingEnd = bit 30, FirstFrag = bit 29, LastFrag = bit 28.

### 6.3 Transmit opts1

LargeSend = bit 27, GiantSendv4 = bit 26, GiantSendv6 = bit 25, TxIPCS = bit 18, TxUDPCS = bit 17, TxTCPCS = bit 16; MSS shifted 16, mask 0x7FF.

### 6.4 RxDescV3 double-word layout (key format)

| Double word | Contents |
| --- | --- |
| DDWord1 | Reserved |
| DDWord2 | RSSResult, HeaderBufferLen, HeaderInfo |
| DDWord3 | addr or TimeStampLow/High |
| DDWord4 | opts2/opts1 (normal) or high part of PTP timestamp |

V3 also carries RSS hash, protocol header info and hardware timestamps (PTP) — it is the main 2.5G format.

### 6.5 RxDescV4 compact layout

DDWord1 is addr or RSSInfo/RSSResult and DDWord2 is opts2/opts1, only 16 bytes total to save memory; eFuse next-generation models default to V4.

### 6.6 Descriptor Type

Three types: normal (NORMAL), next page (NEXT) and PTP; the driver parses them according to frame type.

### 6.7 Ring size

| Parameter | Value |
| --- | --- |
| default TX/RX | 1024 |
| Minimum | 256 (8125A, etc.) |
| Max RX queues | 16 (V3), 8125A limited to 4 |
| MSI-X | up to 32 vectors on 8125B/D |

---

## 7. PHY registers and private pages

### 7.1 Standard Clause 22

BMCR/BMSR, PHY ID1/2, ANAR/ANLPAR/ANER, Gigabit control/status, with page select 0x1F.

### 7.2 Private pages and multi-rate configuration

After selecting a page via 0x1F, access 0x10~0x19 to configure 2.5G PAM16/LDPC, Gigabit PAM5, MDI crossover, TPS, FIFO, etc. The driver heavily uses paired accesses through 0x13/0x14/0x15/0x19.

### 7.3 Shared lineage

The on-chip PHY shares its design with the standalone **RTL8221 2.5G PHY**; fibre models connect an external RTL8221D (see chapter 15).

---

## 8. ERI / OCP private and hidden registers

### 8.1 OCP MAC addresses (via OCPAR/OCPDR)

| Address | Attribute | Purpose |
| --- | --- | --- |
| 0xC0A6/0xC0AA | Private | FIFO NF/NE thresholds |
| 0xC0B6/0xC0BC | Private | feature enable / write 0xFF |
| 0xCDD0~0xCDF2 | Private | grouped PHY/DMA configuration |
| 0xD018/0xD116 | Private | indirect register select / data write |
| 0xD42C | Private | status bit (bit 8) |
| 0xD440/0xD442 | Private | TPS/MDI inversion |
| 0xD460/0xD4C0 | Private | mode configuration |
| 0xDC04 | Private | feature status (bit 13) |
| 0xE032/0xE040/0xE080/0xE09A/0xE0C6 | Private | read-modify-write switches |
| 0xE8DE | Private | bit 14 configuration |
| 0xFC26/0xFC48 | Hidden | patch base address/enable |

### 8.2 ERI channel

Access the ExGMAC/MSIX/ASF extended spaces via ERIAR/ERIDR; bit-field encoding matches RTL8168.

### 8.3 GPHY OCP Constant

Write/read 0x8000F060/0x0000F060, base page 0x0A40.

---

## 9. Firmware bytecode interpreter

### 9.1 Host execution model

As with RTL8168, `.fw` is PHY configuration bytecode interpreted and executed by the host driver (opcode in the top 4 bits of a word), not firmware for an on-chip CPU. The fw_info header contains magic, version, fw_start, fw_len and chksum (the whole-file sum is 0).

### 9.2 Instruction set (14 opcodes, same as r8168)

PHY_READ(0x0), DATA_OR(0x1), DATA_AND(0x2), BJMPN(0x3), MDIO_CHG(0x4), CLEAR_READCOUNT(0x7), WRITE(0x8), READCOUNT_EQ_SKIP(0x9), COMP_EQ/NEQ_SKIPN(0xA/B), WRITE_PREVIOUS(0xC), SKIPN(0xD), DELAY_MS(0xE).

### 9.3 Why it is designed this way

New silicon steppings only need a `.fw` update; conditionals, loops and delays let it express complex calibration. Firmware lives in `/lib/firmware/rtl_nic/` and is loaded with request_firmware.

---

## 10. PTP precision time protocol

### 10.1 Supported standards

- **IEEE 1588 PTP v1/v2**;
- **802.1AS** (gPTP for Time-Sensitive Networking);
- works together with SyncE (Synchronous Ethernet).

### 10.2 PTP register group (0xE400~0xE44E)

| Address | register | Purpose |
| --- | --- | --- |
| 0xE400 | PTP_CTL | control/enable |
| 0xE402/0xE404 | PTP_INER/INSR | interrupt mask/status |
| 0xE406 | PTP_SYNCE_CTL | SyncE control |
| 0xE408 | PTP_GEN_CFG | general-purpose configuration |
| 0xE410~0xE41A | CLK/NS/S configuration | clock/nanosecond/second adjustment |
| 0xE420~0xE42C | TAI configuration/timestamp | TAI clock |
| 0xE430~0xE44E | TRX timestamp | TX/RX timestamp status/Value |

### 10.3 Timestamp Mechanism

- On RX/TX hardware records nanosecond/second timestamps in descriptors (RxDescV3/V4) or PTP registers;
- the driver registers `ptp_clock_info` and exposes `/dev/ptpN` through the PTP hardware clock (PHC) interface;
- TX timestamps return asynchronously; the driver tracks `tx_hwtstamp_timeouts` and `tx_hwtstamp_skipped`;
- `hwtstamp_config` selects which frames get timestamped (all / ptp v1 / v2 event).

### 10.4 User space

```bash
phc2sys -s eth0 -c CLOCK_REALTIME   # sync system clock from the PHC
ptp4l -i eth0 -m -H                 # run PTP(hardware timestamp)
ethtool -T eth0                     # show timestamping capabilities
testptp -d /dev/ptp0 -g             # read PHC time
```

---

## 11. RSS multi-queue and interrupts

### 11.1 Queue Capability

| model | maximum RX queue | MSI-X |
| --- | --- | --- |
| RTL8125A | 4 | fewer |
| 8125B/D | 16 | up to 32 |

### 11.2 RSS registers (outside the low 256-byte MMIO space)

| Address | Purpose |
| --- | --- |
| 0x4500 RSS_CTRL | enable/hash Type |
| 0x4600 RSS_KEY | hash key |
| 0x4700 RSS_INDIRECTION_TBL | indirection table |
| 0x4800 Q_NUM_CTRL | queue count (write ilog2) |

Hardware hashes the Toeplitz four-tuple → looks up the indirection table → picks the target queue; the result appears in the descriptor's RSSResult.

### 11.3 Interrupts and NAPI

MSI-X gives each queue its own vector bound to different CPUs; NAPI polling plus per-queue interrupt mitigation (0x0A00~0x0A0A) delivers high throughput with low CPU usage.

---

## 12. Hardware offloads item by item

### 12.1 Capability summary

| Capability | Notes |
| --- | --- |
| RX/TX checksums (IPv4/IPv6/TCP/UDP) | descriptor bits |
| TSO/TSO6, GSOv4/v6 | segmentation engine + MSS |
| SG, 64-bit DMA | DMA/PCIDAC |
| Single/double VLAN (802.1ad) | DOUBLE_VLAN_CONFIG=0x1000 |
| SCTP checksum | descriptor/engine |
| PTP timestamps | see chapter 10 |
| Protocol offloads (ARP/NS) | answered by management processor |
| VMQ, DASH, ECMA-393, RealWoW | virtualisation/management/remote wake |
| RXFCS/RXALL | diagnostics/promiscuous |

### 12.2 Double VLAN (802.1ad)

Supports QinQ double-VLAN insertion/stripping, configured via DOUBLE_VLAN_CONFIG, for service-provider stacked VLAN scenarios.

### 12.3 Protocol offloads

The management processor can answer ARP requests and IPv6 NS (neighbour solicitations) on the host's behalf, keeping the host reachable while asleep, together with RealWoW/DASH.

---

## 13. Self-test, loopback and CDT cable diagnostics

### 13.1 Ethtool self-test

```bash
ethtool -t eth0
```

### 13.2 Loopback

- MAC loopback: TxConfig loopback bit, loop sent frames back to verify the MAC;
- PHY loopback: PHY register loopback bit, verifies encoding/decoding;
- multi-rate loopback is supported (2.5G/1G/100M).

### 13.3 CDT cable diagnostics (TDR)

Exposed via procfs `/proc/net/r8125/<iface>/cdt` (and cdt_poe); testmode must be enabled first (rtk_adv/testmode) and the PHY must not be powered down.

Four pairs (1-2, 3-6, 4-5, 7-8), each producing:

| Field | Meaning |
| --- | --- |
| length | length (metres), capped at 110 — above that reported as 110; `none` if unmeasurable |
| status | normal/short/open/mismatch |
| pp | fault distance (metres), `none` when normal |

PoE mode is used for powered-link diagnosis. netif_testing pauses traffic during the test.

---

## 14. EEPROM / eFuse / power / WOL / DASH

### 14.1 EEPROM and eFuse

Optional EEPROM (bit-banged via Cfg9346) or eFuse (EFUSEAR, V1/V2/V3) stores MAC/configuration; read/write with ethtool -e/-E.

### 14.2 EEE

OCP 0x6048 sets the TX LPI timer and EEE is advertised via auto-negotiation; see ethtool --show-eee/--set-eee.

### 14.3 WOL

MagicPacket/LinkUp/unicast-multicast-broadcast wake via ethtool -s wol; RealWoW supports persistent remote wake.

### 14.4 DASH out-of-band management

DASH (DMTF Desktop/Mobile Architecture) provides out-of-band management through the management processor: even when the host is powered off it can be queried, managed and woken remotely. Driver and firmware exchange messages through dedicated buffers (RECV_FROM_FW/SEND_TO_FW, ownership bit BIT_15) along with CMAC reset/request flags.

---

## 15. Fibre and Clause 45

RTL8125D and similar models can attach an external **RTL8221D 2.5G fibre PHY** (SFP) via SerDes, managed with Clause 45 (MMD device addresses); CMAC in-band registers monitor the optical module, while copper ports use the on-chip PHY with Clause 22.

---

## 16. Complete Linux debugging toolkit

### 16.1 rtltool user-space direct access

Exposed via SIOCRTLTOOL (SIOCDEVPRIVATE+1) for MAC/PHY/EPHY/ERI/PCI/EEPROM/OOB/MAC-OCP/PHY-OCP read/write and PCI diagnostics; the command set matches r8101/8168.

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
    rtl(fd, n, 14, 0xD440, 2); /* MAC OCP (READ_MAC_OCP=14) */
    close(fd);
    return 0;
}
```

### 16.2 Full ethtool set (including PTP/timestamps)

```bash
ethtool -i eth0                  # driver/firmware/bus
ethtool -g/-G eth0               # ring
ethtool -k/-K eth0               # offloads (including double VLAN/SCTP)
ethtool -d eth0                  # register
ethtool -e/-E eth0               # EEPROM/eFuse
ethtool -t eth0                  # self-test
ethtool -S eth0                  # statistics (including hwtstamp timeouts/skips)
ethtool -T eth0                  # timestamp/PTP Capability
ethtool -x/-X eth0               # RSS indirection table / tuning
ethtool -l/-L eth0               # queue
ethtool --show-eee/--set-eee eth0 # EEE
ethtool -a/-c/-C eth0            # flow control/interrupt coalescing
ethtool -p eth0                  # locate the NIC
```

### 16.3 PTP/PHC debugging

```bash
ls /dev/ptp*
phc2sys -s eth0 -c CLOCK_REALTIME -m
ptp4l -i eth0 -m -H
testptp -d /dev/ptp0 -g          # read the PHC
testptp -d /dev/ptp0 -p 1000000000   # periodic output
```

### 16.4 Procfs/sysfs(CDT/testmode/DASH)

```bash
ls /proc/net/r8125/<iface>/
cat /proc/net/r8125/<iface>/cdt        # cable diagnostics
echo 1 > /sys/class/net/eth0/rtk_adv/testmode
ls /sys/class/net/eth0/queues/
```

### 16.5 Firmware and multi-queue

```bash
dmesg | grep -i firmware
ls /lib/firmware/rtl_nic/rtl8125*
cat /proc/interrupts | grep eth0       # distribution of the 32 MSI-X vectors
echo <mask> > /proc/irq/<irq>/smp_affinity
```

### 16.6 Logs and PCI

```bash
dmesg -w | grep -i eth0
lspci -vvv -s $(ethtool -i eth0 | awk '/bus-info/{print $2}')
modinfo r8125
```

### 16.7 Dynamic debug and ftrace

```bash
echo 'module r8125 +p' > /sys/kernel/debug/dynamic_debug/control
cd /sys/kernel/debug/tracing
echo function > current_tracer
echo rtl8125* > set_ftrace_filter
echo 1 > tracing_on; cat trace_pipe
```

### 16.8 Packet capture / drops / performance

```bash
tcpdump -i eth0 -nn -e -w cap.pcap
dropwatch -l kas
perf top
ip -s link show eth0
cat /proc/net/dev
```

### 16.9 Common issue diagnosis

| Symptom | Troubleshooting |
| --- | --- |
| 2.5G negotiation fails | PHY private pages, PAM16/LDPC, link partner abilities, CAT5e or better cable |
| Falls back to Gigabit | Device ID 0x8162, auto-negotiation, firmware, driver version |
| PTP abnormal | ethtool -T, hwtstamp configuration, tx timestamp timeout statistics, PHC |
| Multi-queue not parallel | MSI-X, RSS (-x), IRQ affinity, queue count |
| DASH not working | firmware, DASH buffer ownership, CMAC reset |
| packet loss | FIFO, ring, dropwatch, interrupt mitigation, CDT cable |
| EEE stalls | disable EEE, LPI timer |

### 16.10 Notes and cautions

1. CDT requires testmode and interrupts traffic;
2. Back up before writing eFuse/EEPROM — bad values can prevent enumeration;
3. V1/V2/V4 registers and descriptors vary by model; check HwCurrIsrVer first;
4. PTP timestamps come in normal vs PTP descriptors, so parse by type;
5. Firmware bytecode is interpreted by the host — you can single-step PHY init against the opcodes.

---

## 17. Appendix: quick reference and sources

### 17.1 Key addresses

| Address | register | Address | register |
| --- | --- | --- | --- |
| 0x00 | MAC0 | 0x37 | ChipCmd |
| 0x10 | CounterAddr | 0x40 | TxConfig |
| 0x30 | FLASH | 0x60 | PHYAR |
| 0x70 | ERI | 0x80 | EPHYAR |
| 0xB0 | OCPDR | 0xDC | EFUSEAR |
| 0xE0 | CPlusCmd | 0x1000 | DOUBLE_VLAN |
| 0x4500 | RSS_CTRL | 0x4600 | RSS_KEY |
| 0x4700 | RSS indirection table | 0x4800 | Q_NUM_CTRL |
| 0x6048 | EEE LPI | 0x60B0 | TxConfigV2 |
| 0xE400~0xE44E | PTP group | — | — |

### 17.2 References

- RTL8125B/BS/BI Datasheet Rev1.6, RTL8125BG/BGS Datasheet
- r8125 v9.018.00 source code: r8125_n.c/r8125.h/firmware/rss/ptp/dash/rtltool
- Companion material: RTL8101 (Fast Ethernet), RTL8168 (Gigabit), RTL815x USB In-Depth Manual, RTL8221/8221D
- Linux: linuxptp(ptp4l/phc2sys), ethtool, Documentation/networking/

> Register, bit-field and descriptor values follow official driver source code, corroborated by the datasheet. Private/hidden content may change with silicon stepping; always check the driver version for your specific model.
