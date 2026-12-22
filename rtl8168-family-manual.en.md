> [**English**](rtl8168-family-manual.en.md) · [简体中文](rtl8168-family-manual.md) · [繁體中文](rtl8168-family-manual.zh-Hant.md)

# RTL8168 Family In-Depth Technical Manual: PCI Express Gigabit Ethernet Controller (Enhanced)

> This manual focuses on Realtek's **RTL8168 family** (PCI Express three-speed 10/100/1000M integrated Ethernet controllers). Matching the depth of the RTL815x USB manual, it covers registers (public/private/hidden), descriptor bit fields, firmware bytecode, RSS multi-queue, CDT cable diagnostics, self-test/loopback, hardware offloads and **Linux debugging methods** item by item.
> Sources: Realtek **RTL8111B/8168B Registers Datasheet Rev1.0** (75 pages, bit-by-bit registers) and official Linux driver **r8168 v8.057.00** source code (r8168_n.c / r8168.h / r8168_firmware.c / r8168_rss.c / rtltool.c).

## Contents

1. Family positioning and overview
2. Model enumeration and suffix differences (37 CFG methods + version identification)
3. Communication principles and data path
4. Host interface and register access mechanisms
5. MMIO registers in detail (G1~G14)
6. DMA descriptors bit by bit
7. PHY registers: standard MII and private pages
8. ERI / OCP private and hidden registers
9. Firmware bytecode interpreter (host-executed)
10. RSS multi-queue and interrupts
11. Hardware offloads item by item
12. Self-test, loopback and CDT cable diagnostics
13. EEPROM/eFuse/power/WOL
14. Fibre and Clause 45
15. Complete Linux debugging toolkit

---

## 1. Family positioning and overview

### 1.1 What is integrated on a single chip

The RTL8168 family is Realtek's highest-shipping **Gigabit onboard NIC** chip. One chip integrates:

- a **three-speed MAC** (10/100/1000) compliant with IEEE 802.3;
- a **PCI Express bus controller + PCIe PHY** (PCIe 1.1 in early parts, 2.x later);
- an on-chip **Gigabit PHY** (shares lineage with the standalone RTL8211);
- a DMA engine, TX/RX FIFOs and a descriptor ring controller;
- optional external EEPROM (9346/93C46) or internal **eFuse/OTP**;
- later models integrate a management microprocessor (runs firmware bytecode), RSS, DASH, PTP, etc.

### 1.2 Position on the speed ladder

| family | speed | descriptor | queue |
| --- | --- | --- | --- |
| RTL8101 | 100M | 16B | single queue |
| **RTL8168** | **Gigabit** | 16B/32B | 2TX/4RX |
| RTL8125 | 2.5G | 32B | multi-queue |

### 1.3 Shared lineage with the USB family

RTL8168 and RTL815x share the same MAC/PHY/descriptor design language, differing only on the host side: the USB family uses USB endpoints and bulk transfers, while the PCIe family uses MMIO registers and bus-master DMA. The bit-field encoding of the indirect access channels (PHYAR/ERIAR/OCPAR) is almost identical.

---

## 2. Model enumeration and suffix differences

### 2.1 PCI Device ID

| Device ID | Notes |
| --- | --- |
| 0x8168 | mainstream Gigabit |
| 0x8161 | variant |
| 0x2502 / 0x2600 | later / mobile |
| 0x4300 | D-Link custom |

Under the same PCI ID, `rtl_chip_info[]` uses **37 CFG_METHOD** entries together with version registers to distinguish specific marketing models.

### 2.2 Complete model table (37 CFG methods)

| CFG | marketing model | firmware | Jumbo |
| --- | --- | --- | --- |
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

### 2.3 Suffix meanings

- **No suffix (B/C/D/E/F/G/H)**: base steppings — each generation improves process, power, PHY and offloads;
- **P (CP/DP/EP/FP/CP)**: enhanced/revision steppings (Plus), typically fixing bugs and improving electrical behaviour;
- **VL (E-VL)**: specific-board / lower-cost variant;
- **U (GU)**: package/power or market-segment variant;
- **M (8168M)**: later mobile/low-power derivative;
- **8411/8411B**: derivative model numbers — named independently of 8168 but handled by the same driver.

### 2.4 Version identification mechanism (rtl8168_get_mac_version)

Read `TxConfig(0x40)`: version group = val & `0x7C800000`, ICVerID = val & `0x00700000`. The version group identifies the major series and ICVerID identifies the stepping.

| version group | corresponding CFG |
| --- | --- |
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
| 0x50000000 | 23, 27, 28 |
| 0x50800000 | 24~25 |
| 0x5C800000 | 26 |
| 0x54000000 | 29~30, 35, 36 |
| 0x54800000 | 31~34 |
| 0x6C000000 | 37 |

CFG 35/36 additionally require reading OCP `0xD006`: `&0xFF00==0x0100` → 35, `==0x0300` → 36. Unrecognised steppings are set to `HwIcVerUnknown` and handled with conservative defaults.

### 2.5 eFuse version evolution across models

| eFuse version | Applies to |
| --- | --- |
| NOT_SUPPORT | B/C/CP(CFG1~8) |
| V1 | D/DP(CFG9~13) |
| V2 | E(CFG14~15) |
| V3 | E-VL and later (CFG16+) |

---

## 3. Communication principles and data path

### 3.1 Transmit path (TX)

1. The driver builds an skb in host memory, maps it to DMA addresses and fills TX descriptors (including offload bits, MSS, VLAN);
2. it writes `TxPoll` (NPQ/HPQ) or rings a doorbell to notify the NIC;
3. the NIC bus-masters over PCIe to DMA-read descriptors and data into the TX FIFO;
4. the MAC adds framing/padding/computes CRC (or performs TSO segmentation) and the PHY serialises it onto the wire;
5. on completion DescOwn is cleared in the descriptor, a TX interrupt fires and the driver reclaims buffers.

### 3.2 Receive path (RX)

1. The driver pre-posts a batch of RX descriptors (pointing to empty skb buffers) and sets DescOwn;
2. the PHY receives analog signals and decodes them → MAC checks addresses/filters;
3. data enters the RX FIFO and the NIC DMA-writes it into host buffers;
4. descriptor status (protocol, checksum result, VLAN, errors) is written back and DescOwn cleared;
5. an RX interrupt/NAPI poll fires; the driver takes frames up to the stack and posts fresh buffers.

### 3.3 Flow control and FIFOs

When the receive side is about to fill, the MAC sends PAUSE frames (802.3x) via the PHY so the link partner pauses transmission, avoiding FIFO overflow loss. PHYstatus reports the negotiated TxFlowCtrl/RxFlowCtrl result.

---

## 4. Host interface and register access mechanisms

### 4.1 PCIe BAR and MMIO

The NIC declares a Memory BAR in PCI configuration space; the driver ioremaps it and reads/writes registers directly via MMIO. Access widths are 8/16/32 bits and the register window is about 256 bytes.

```c
#define RTL_R8(reg)   readb(tp->mmio + (reg))
#define RTL_R16(reg)  readw(tp->mmio + (reg))
#define RTL_R32(reg)  readl(tp->mmio + (reg))
#define RTL_W8(reg,v) writeb((v), tp->mmio + (reg))
```

### 4.2 The six private access channels

| Channel | Register | Target |
| --- | --- | --- |
| PHYAR | 0x60 | on-chip PHY(MDIO, reg 0~31) |
| PHYIO | 0xF8 | PHY IO |
| EPHYAR | 0x80 | extended PHY(reg 0~63) |
| CSI | 0x64/0x68 | PCI configuration space indirect |
| ERI | 0x70/0x74 | extended register (ExGMAC/MSIX/ASF) |
| OCP | 0xB0/0xB4 | MAC OCP/GPHY OCP |

### 4.3 PHY Access general-purpose Format

Flag=0x80000000 (busy/write), reg shifted 16 (PHYAR mask 0x1F, EPHYAR mask 0x3F), data mask 0xFFFF.

```c
static void mdio_write(struct rtl8168_private *tp, u8 reg, u16 data)
{
    RTL_W32(tp, PHYAR, 0x80000000 | (reg << 16) | data);
    while (RTL_R32(tp, PHYAR) & 0x80000000) udelay(10);
}
```

### 4.4 ERI and OCP-GPHY

- ERI: Type(ExGMAC=0/MSIX=1/ASF=2) shift 16, ByteEn shift 12, address 4-byte alignment;
- OCP GPHY: write command 0x8000F060, read command 0x0000F060, standard PHY base page 0x0A40.

---

## 5. MMIO registers in detail

> Tagged [Public]/[Private]/[Hidden]: [Public] = in the datasheet; [Private] = driver-internal; [Hidden] = debug/test.

### G1 MAC address and multicast

#### `0x00` MAC0 [Public]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Public
- **Function**: hardware MAC address low 4 bytes (IDR0~IDR3).

**Example**

```c
u32 idr0 = RTL_R32(tp, MAC0);
RTL_W32(tp, MAC0, *(u32 *)(sa->sa_data));
```

#### `0x04` MAC4 [Public]

- **Domain**: MAC  **Access width**: word  **Attribute**: Public
- **Function**: hardware MAC address high 2 bytes (IDR4~IDR5).

**Example**

```c
u16 idr4 = RTL_R16(tp, MAC4);
RTL_W16(tp, MAC4, *(u16 *)(sa->sa_data + 4));
```

#### `0x08` MAR0 [Public]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Public
- **Function**: 8-byte multicast filter (64-bit hash); all 1s accepts all multicast.

**Example**

```c
RTL_W32(tp, MAR0, 0xFFFFFFFF);
RTL_W32(tp, MAR0 + 4, 0xFFFFFFFF);
```

### G2 Counters and LED

#### `0x10` CounterAddrLow [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: low 32 bits of the host physical address of the Tally counters, continuously updated by chip DMA.

**Example**

```c
RTL_W32(tp, CounterAddrLow, (paddr & DMA_BIT_MASK(32)) | CounterReset);
```

#### `0x14` CounterAddrHigh [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: Tally counter host physical address high 32 bits.

**Example**

```c
RTL_W32(tp, CounterAddrHigh, (u64)paddr >> 32);
```

#### `0x18` CustomLED [Private]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Private
- **Function**: custom LED behaviour.

**Example**

```c
u32 led = RTL_R32(tp, CustomLED);
RTL_W32(tp, CustomLED, led | LED_BLINK_SLOW);
```

### G3 Descriptor ring base address

#### `0x20` TxHDescStartAddrLow(HPQ) [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: low 32 bits of the high-priority TX ring base address. Early B revisions reverse the HPQ/NPQ address order compared with later ones; the driver distinguishes them at compile time.

**Example**

```c
RTL_W32(tp, TxHDescStartAddrLow, hphy & DMA_BIT_MASK(32));
```

#### `0x24` TxHDescStartAddrHigh(HPQ) [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: high 32 bits of the high-priority TX ring base address.

**Example**

```c
RTL_W32(tp, TxHDescStartAddrHigh, (u64)hphy >> 32);
```

#### `0x28` TxDescStartAddrLow(NPQ) [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: low 32 bits of the normal TX ring base address.

**Example**

```c
RTL_W32(tp, TxDescStartAddrLow, phy & DMA_BIT_MASK(32));
```

#### `0x2C` TxDescStartAddrHigh(NPQ) [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: high 32 bits of the normal TX ring base address.

**Example**

```c
RTL_W32(tp, TxDescStartAddrHigh, (u64)phy >> 32);
```

#### `0xE4` RxDescAddrLow [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: low 32 bits of the RX ring base address (64-bit pointer).

**Example**

```c
RTL_W32(tp, RxDescAddrLow, rphy & DMA_BIT_MASK(32));
```

#### `0xE8` RxDescAddrHigh [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: high 32 bits of the RX ring base address.

**Example**

```c
RTL_W32(tp, RxDescAddrHigh, (u64)rphy >> 32);
```

### G4 Flash, command and early receive

#### `0x30` FLASH [Private]

- **Domain**: firmware  **Access width**: dword  **Attribute**: Private
- **Function**: Flash/firmware interface, used during firmware loading.

**Example**

```c
u32 flash = RTL_R32(tp, FLASH);
```

#### `0x36` ERSR [Public]

- **Domain**: MAC  **Access width**: byte  **Attribute**: Public
- **Function**: Early Rx Status.

**Example**

```c
u8 ersr = RTL_R8(tp, ERSR);
```

#### `0x37` ChipCmd [Public]

- **Domain**: Command  **Access width**: byte  **Attribute**: Public
- **Function**: Command register, control reset, TX/RX enable, stop.

| Field | Value | Meaning |
| --- | --- | --- |
| StopReq | 0x80 | stop |
| CmdReset | 0x10 | soft reset |
| CmdRxEnb | 0x08 | RX enable |
| CmdTxEnb | 0x04 | TX enable |
| RxBufEmpty | 0x01 | buffer empty |

**Example**

```c
RTL_W8(tp, ChipCmd, CmdReset);
RTL_W8(tp, ChipCmd, CmdTxEnb | CmdRxEnb);
```

#### `0x38` TxPoll [Public]

- **Domain**: Command  **Access width**: byte  **Attribute**: Public
- **Function**: TX poll — tells the NIC to poll the corresponding ring immediately.

| Field | Value | Meaning |
| --- | --- | --- |
| HPQ | 0x80 | polling high-priority |
| NPQ | 0x40 | polling normal |
| FSWInt | 0x01 | force software interrupt |

**Example**

```c
RTL_W8(tp, TxPoll, NPQ);
```

### G5 Interrupts (main plus multi-queue)

#### `0x3C` IntrMask [Public]

- **Domain**: interrupt  **Access width**: word  **Attribute**: Public
- **Function**: interrupt mask — 1 enables the interrupt.

**Example**

```c
RTL_W16(tp, IntrMask, RxOK | TxOK | LinkChg | RxFIFOOver);
```

#### `0x3E` IntrStatus [Public]

- **Domain**: interrupt  **Access width**: word  **Attribute**: Public
- **Function**: interrupt status — write 1 to clear.

| Field | Value | Field | Value |
| --- | --- | --- | --- |
| SYSErr | 0x8000 | RxFIFOOver | 0x0040 |
| PCSTimeout | 0x4000 | LinkChg | 0x0020 |
| SWInt | 0x0100 | RxDescUnavail | 0x0010 |
| TxDescUnavail | 0x0080 | TxErr/TxOK/RxErr/RxOK | 0x0008/4/2/1 |

**Example**

```c
u16 st = RTL_R16(tp, IntrStatus);
RTL_W16(tp, IntrStatus, st);
```

#### `0x84` IntrMask1 [Private]

- **Domain**: interrupt  **Access width**: byte  **Attribute**: Private
- **Function**: multi-queue additional interrupt mask 1.

**Example**

```c
RTL_W8(tp, IntrMask1, im1);
```

#### `0x85` IntrMask2 [Private]

- **Domain**: interrupt  **Access width**: byte  **Attribute**: Private
- **Function**: multi-queue additional interrupt mask 2.

**Example**

```c
RTL_W8(tp, IntrMask2, im2);
```

#### `0x86` IntrStatus1 [Private]

- **Domain**: interrupt  **Access width**: byte  **Attribute**: Private
- **Function**: multi-queue additional interrupt status 1, used with RSS dispatch.

**Example**

```c
u8 is1 = RTL_R8(tp, IntrStatus1);
```

#### `0x87` IntrStatus2 [Private]

- **Domain**: interrupt  **Access width**: byte  **Attribute**: Private
- **Function**: multi-queue additional interrupt status 2.

**Example**

```c
u8 is2 = RTL_R8(tp, IntrStatus2);
```

#### `0xC0` IntrMask3 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: third interrupt mask group (queues / functional events).

**Example**

```c
RTL_W32(tp, IntrMask3, im3);
```

#### `0xC1` IntrStatus3 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: third interrupt status group.

**Example**

```c
u32 is3 = RTL_R32(tp, IntrStatus3);
```

### G6 Configuration and timers

#### `0x40` TxConfig [Public]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Public
- **Function**: holds version group (0x7C800000), ICVerID (0x00700000), TX DMA burst (bits 8~10) and loopback (bit 17).

**Example**

```c
u32 tcr = RTL_R32(tp, TxConfig);
u32 group = tcr & 0x7C800000;
RTL_W32(tp, TxConfig, (tcr & ~(0x7 << 8)) | (burst << 8));
```

#### `0x44` RxConfig [Public]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Public
- **Function**: RX DMA burst, 128 interrupt and 9356 select.

**Example**

```c
RTL_W32(tp, RxConfig, RX_DMA_BURST | RxCfg_128_int_en);
```

#### `0x48` TCTR [Public]

- **Domain**: timer  **Access width**: dword  **Attribute**: public
- **Function**: timer counter.

**Example**

```c
u32 tctr = RTL_R32(tp, TCTR);
```

### G7 EEPROM, Config0~5

#### `0x50` Cfg9346 [Public]

- **Domain**: EEPROM  **Access width**: byte  **Attribute**: Public
- **Function**: EEPROM control/status, Unlock=0xC0/Lock=0; EECS=bit 3 / EESK=bit 2 / EEDI=bit 1 / EEDO=bit 0.

**Example**

```c
RTL_W8(tp, Cfg9346, 0xC0);
RTL_W8(tp, Cfg9346, 0);
```

#### `0x51` Config0 [Public]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Public
- **Function**: basic configuration.

**Example**

```c
u8 cfg0 = RTL_R8(tp, Config0);
```

#### `0x52` Config1 [Public]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Public
- **Function**: LEDS (bits 7/6), MEMMAP, IOMAP, VPD, PMEnable.

**Example**

```c
RTL_W8(tp, Config1, (RTL_R8(tp, Config1) & ~0xC0) | LED_MODE_1);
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
- **Function**: MagicPacket, LinkUp(WOL trigger).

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
- **Function**: BWF/MWF/UWF, ECRCEN, Jumbo, LanWake, PMEStatus.

**Example**

```c
RTL_W8(tp, Config5, RTL_R8(tp, Config5) | Jumbo_En);
```

#### `0x57` TDFNR [Private]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Private
- **Function**: transmit FIFO/descriptor control.

**Example**

```c
u8 tdfnr = RTL_R8(tp, TDFNR);
```

### G8 Timer interrupts

#### `0x58` TimeInt0 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: periodic timer interrupt 0, for link polling, watchdog and interrupt-free mode.

**Example**

```c
RTL_W32(tp, TimeInt0, period);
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
- **Function**: timer interrupt 3.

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
| PowerSaveStatus | 0x80 | power saving |
| TxFlowCtrl/RxFlowCtrl | 0x40/0x20 | flow control |
| _1000bpsF | 0x10 | Gigabit full duplex |
| _100bps/_10bps | 0x08/0x04 | 100 Mbps / 10 Mbps |
| LinkStatus | 0x02 | link |
| FullDup | 0x01 | full duplex |

**Example**

```c
u8 ps = RTL_R8(tp, PHYstatus);
bool giga = ps & _1000bpsF;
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
- **Function**: extended PHY, reg mask 0x3F(64 register).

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
- **Function**: PCI configuration indirect data.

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

### G11 RSS indirection table

#### `0x90` Rss_indir_tbl/RSS_KEY_8168 [Private]

- **Domain**: RSS  **Access width**: byte  **Attribute**: Private
- **Function**: RSS indirection table, mapping hash results to receive queues; the same area also holds the RSS key.

**Example**

```c
RTL_W8(tp, Rss_indir_tbl + i, queue_mask);
```

#### `0xB8` RSS_CTRL [Private]

- **Domain**: RSS  **Access width**: dword  **Attribute**: Private
- **Function**: RSS control (enable/hash Type).

**Example**

```c
RTL_W32(tp, RSS_CTRL, RSS_ENABLE | RSS_HASH_IPV4_TCP);
```

#### `0xC0` Q_NUM_CTRL [Private]

- **Domain**: RSS  **Access width**: dword  **Attribute**: Private
- **Function**: queue count control (shares address with IntrMask3, multiplexed by version).

**Example**

```c
RTL_W32(tp, Q_NUM_CTRL, (nq - 1) << 8);
```

### G12 Hidden debug, power, MCU and eFuse

#### `0x6D` MACDBG [Hidden]

- **Domain**: debugging  **Access width**: byte  **Attribute**: Hidden
- **Function**: MAC debug — works with CPlusCmd's Macdbgo_oe/Macdbgo_sel to route internal signals out.

**Example**

```c
u8 mdbg = RTL_R8(tp, MACDBG);
```

#### `0x6E` GPIO [Private]

- **Domain**: GPIO  **Access width**: byte  **Attribute**: Private
- **Function**: general-purpose I/O (GPIO_en = bit 0) to control external devices.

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
- **Function**: internal debugging observation point.

**Example**

```c
u32 dbg = RTL_R32(tp, DBG_reg);
```

#### `0xD2` TwiCmdReg [Private]

- **Domain**: two-wire  **Access width**: dword  **Attribute**: private
- **Function**: two-wire (TWI/I2C-style) command register for talking to external/internal slave devices.

**Example**

```c
RTL_W32(tp, TwiCmdReg, twi_cmd);
```

#### `0xD3` MCUCmd_reg [Hidden]

- **Domain**: MCU  **Access width**: dword  **Attribute**: Hidden
- **Function**: MCU command/status: Now_is_oob=bit 7, Txfifo_empty=bit 5, Rxfifo_empty=bit 4.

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
- **Function**: eFuse access; command/ready flags depend on eFuse version (V1/V2/V3), address mask 0x3FF, data mask 0xFF, returns 0xFF on failure.

**Example**

```c
RTL_W32(tp, EFUSEAR, EFUSE_CMD_READ | (efuse_addr & 0x3FF));
u8 val = RTL_R32(tp, EFUSEAR) & 0xFF;
```

### G13 OCP

#### `0xB0` OCPDR/MACOCP [Private]

- **Domain**: OCP  **Access width**: dword  **Attribute**: Private
- **Function**: OCP data; Reg mask 0xFF, Data mask 0xFFFF.

**Example**

```c
u32 od = RTL_R32(tp, OCPDR);
RTL_W32(tp, OCPDR, val);
```

#### `0xB4` OCPAR/SecMAC0 [Private]

- **Domain**: OCP  **Access width**: dword  **Attribute**: Private
- **Function**: OCP address (aliased with second MAC low word); GPHY write 0x8000F060, read 0x0000F060.

**Example**

```c
RTL_W32(tp, OCPAR, 0x8000F060);
```

#### `0xB8` PHYOCP/SecMAC4 [Private]

- **Domain**: OCP  **Access width**: dword  **Attribute**: Private
- **Function**: PHY OCP (aliased with second MAC high word); base page 0x0A40.

**Example**

```c
RTL_W32(tp, PHYOCP, (gphy_reg << 16) | gphy_data);
```

### G14 Command enhancement, functional events and interrupt mitigation

#### `0xE0` CPlusCmd [Public]

- **Domain**: Command  **Access width**: dword  **Attribute**: Public
- **Function**: command enhancement — BIST, debug, forced half-duplex/flow control, ASF, packet counter, VLAN, checksum, PCIDAC.

| Field | Name | Meaning |
| --- | --- | --- |
| 15 | EnableBist | built-in self-test |
| 14 | Macdbgo_oe | debug output enable |
| 13 | Normal_mode | normal mode |
| 12~10 | Force_halfdup/rxflow/txflow | force half duplex / flow control |
| 8 | ASF | ASF |
| 7 | PktCntrDisable | disable packet counter |
| 6 | RxVlan | VLAN strip |
| 5 | RxChkSum | RX checksum |
| 4 | PCIDAC | 64-bit addressing |
| 4~2 | Macdbgo_sel | debug select |

**Example**

```c
RTL_W32(tp, CPlusCmd, RTL_R32(tp, CPlusCmd) | RxChkSum | RxVlan);
```

#### `0xE2` IntrMitigate [Private]

- **Domain**: interrupt  **Access width**: word  **Attribute**: Private
- **Function**: interrupt mitigation — coalesces interrupts to lower CPU usage.

**Example**

```c
RTL_W16(tp, IntrMitigate, miti);
```

#### `0xEC` MTPS [Public]

- **Domain**: MAC  **Access width**: byte  **Attribute**: Public
- **Function**: maximum transmit packet size.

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
- **Function**: packet-handling / power switch control.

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
- **Function**: function preset status; CMAC in-band control IBCR0 (fibre SerDes management).

**Example**

```c
RTL_W8(tp, 0xF8, preset);
RTL_W32(tp, CMAC_IBCR0, ibcr);
```

#### `0xFC` FuncForceEvent/IBCR2 [Private]

- **Domain**: functional event / in-band  **Access width**: byte/dword  **Attribute**: private
- **Function**: force functional event; CMAC IBCR2.

**Example**

```c
RTL_W8(tp, 0xFC, force_evt);
```

#### `0xFA/0xFB` CMAC_IBIMR0/IBISR0 [Private]

- **Domain**: in-band  **Access width**: dword  **Attribute**: Private
- **Function**: CMAC in-band interrupt mask/status, mainly for fibre.

**Example**

```c
RTL_W32(tp, 0xFA, ibim);
u32 ibis = RTL_R32(tp, 0xFB);
```

---

## 6. DMA descriptors bit by bit

### 6.1 Descriptor Structure

```c
struct TxDesc { u32 opts1; u32 opts2; u64 addr; };            /* 16B */
struct RxDesc { u32 opts1; u32 opts2; u64 addr; };            /* 16B */
struct RxDescV2 { u32 opts1; u32 opts2; u64 addr;
                  u32 rsvd1; u32 RSSResult; u64 rsvd2; };     /* 32B */
```

### 6.2 Common bits

| Bit | Name | Meaning |
| --- | --- | --- |
| 31 | DescOwn | 1 = owned by NIC |
| 30 | RingEnd | end of ring |
| 29 | FirstFrag | first fragment |
| 28 | LastFrag | last fragment |

### 6.3 Transmit opts1

| Bit | Name | Meaning |
| --- | --- | --- |
| 27 | LargeSend | TSO |
| 26 | GiantSendv4 | GSOv4 |
| 25 | GiantSendv6 | GSOv6 |
| 18 | TxIPCS | IP checksum |
| 17 | TxUDPCS/TxVlanTag | UDP checksum/VLAN |
| 16 | TxTCPCS/LargeSend_DP | TCP checksum/TSO |
| 16~26 | MSS (shift 16, mask 0x7FF) | 11-bit MSS |

### 6.4 TX opts2 (C/CP style)

| Bit | Name |
| --- | --- |
| 31/30/29/28 | TxUDPCS_C/TxTCPCS_C/TxIPCS_C/TxIPV6F_C |

### 6.5 Receive opts1

| Bit | Name | Meaning |
| --- | --- | --- |
| 18 | PID1 | protocol bit 1 (UDP) |
| 17 | PID0 | protocol bit 0 (TCP) |
| 16 | RxIPF/RxVlanTag | IP failure/VLAN |
| 15 | RxUDPF | UDP failure |
| 14 | RxTCPF | TCP failure |

Protocols: UDP = PID1, TCP = PID0, IP = PID1|PID0.

### 6.6 RX opts2 (C/CP style)

RxV6F = bit 31, RxV4F = bit 30.

### 6.7 RxDescV2 and RSSResult

V2 descriptors are 32 bytes; the extra `RSSResult` field holds the RSS hash type and value computed by hardware, which the driver uses (or hardware queues directly) to steer traffic to a given CPU core.

### 6.8 Ring size

| Parameter | Value |
| --- | --- |
| default TX/RX | 1024 |
| range | 32~1024 |
| alignment | 256 bytes |
| maximum RX queue | 4 |

---

## 7. PHY registers: standard MII and private pages

### 7.1 Standard Clause 22(0x00~0x1F)

| Address | Name | Function |
| --- | --- | --- |
| 0x00 | BMCR | reset, speed, duplex, AN, power-down |
| 0x01 | BMSR | link, Capability, error |
| 0x02/0x03 | PHY ID1/2 | vendor ID |
| 0x04 | ANAR | advertised abilities |
| 0x05 | ANLPAR | partner abilities |
| 0x06 | ANER | negotiation expansion |
| 0x09 | 1000BASE-T control | Gigabit control |
| 0x0A | 1000BASE-T status | Gigabit status |
| 0x1F | page select | switch private page |

### 7.2 Private page mechanism

Write 0x1F to select a page (such as 0x0A43, 0x0A40, etc.), then access registers like 0x10~0x19, creating a large private register space. The driver heavily uses paired configuration through 0x13/0x14/0x15/0x19 (e.g. write 0x13 to select a register, 0x14 to write data).

```c
rtl8168_mdio_write(tp, 0x1f, 0x0a43);
rtl8168_mdio_write(tp, 0x13, 0x8169);
rtl8168_mdio_write(tp, 0x14, 0x18c1);
```

### 7.3 Shared lineage

The on-chip Gigabit PHY shares its lineage with the standalone **RTL8211 Gigabit PHY** (it is the integrated version); fibre models connect an external RTL8211FS (see chapter 14).

---

## 8. ERI / OCP private and hidden registers

### 8.1 ERI addresses (via ERIAR/ERIDR)

| Address | Attribute | Purpose |
| --- | --- | --- |
| 0xC0 | Private | configuration/clear to 0 |
| 0xB8/0xD4/0xDC | Private | read-modify-write configuration |
| 0xE8 | Private | Command |
| 0x1B0/0x1D0 | Hidden | channel/Function control |
| 0x1AE | Private | status bit (bit 13) |
| 0x1BC | Private | write 0x11 |
| 0x1EA | Private | read-modify-write |
| 0x2F8/0x2FC | Private | configuration/status |
| 0x3F8/0x3FC | Private | debug / clear status |
| 0x5F0 | Private | write 0x4F00/0x4000 |

### 8.2 OCP MAC addresses (via OCPAR/OCPDR)

| Address | Attribute | Purpose |
| --- | --- | --- |
| 0xD006 | Hidden | secondary version confirmation |
| 0xC140/0xC142 | Private | write 0xFFFF |
| 0xD3C0/0xD3C2 | Private | configuration |
| 0xD420 | Private | read-modify-write |
| 0xDC04/0xDC20 | Private | feature status / switch |
| 0xE052 | Private | read-modify-write |
| 0xE098 | Private | write 0x0AA2/0xC302 |
| 0xEA80 | Private | clear to 0 |
| 0xFC26/0xFC38 | Hidden | patch base address/enable |

### 8.3 GPHY OCP Constant

| Constant | Value |
| --- | --- |
| GPHY write/read | 0x8000F060 / 0x0000F060 |
| Base page | 0x0A40 |

---

## 9. Firmware bytecode interpreter (host-executed)

### 9.1 Key concept: the firmware does NOT run on the NIC's CPU

An RTL8168 `.fw` file (rtl8168d/e/f/g/h...fw) is a piece of **PHY configuration bytecode**, **executed instruction by instruction by an interpreter inside the host driver** and ultimately turned into a sequence of MDIO reads and writes — it is NOT downloaded to a CPU inside the NIC. This differs from true NIC firmware that runs on an on-chip MCU, and is important to understand.

### 9.2 Firmware header fw_info

```c
struct fw_info {
    u32 magic;                 /* magic number check */
    char version[32];          /* version string */
    __le32 fw_start;           /* bytecode start offset */
    __le32 fw_len;             /* bytecode length */
    u8 chksum;                 /* whole-file sum must be 0 */
} __packed;
```

On load the driver checks magic, length and checksum, and refuses the firmware if any check fails.

### 9.3 Instruction set (14 opcodes)

Each instruction encodes its opcode in the top 4 bits of a word (opcode = action >> 28) and parameters in the remaining bits.

| Opcode | Name | Purpose |
| --- | --- | --- |
| 0x0 | PHY_READ | read PHY register |
| 0x1 | PHY_DATA_OR | bitwise OR with the value read |
| 0x2 | PHY_DATA_AND | bitwise AND with the value read |
| 0x3 | PHY_BJMPN | conditional branch if non-zero (loop) |
| 0x4 | PHY_MDIO_CHG | switch MDIO/target |
| 0x7 | PHY_CLEAR_READCOUNT | clear read counter |
| 0x8 | PHY_WRITE | write PHY |
| 0x9 | PHY_READCOUNT_EQ_SKIP | skip if read counter equals |
| 0xA | PHY_COMP_EQ_SKIPN | skip N instructions if compare equal |
| 0xB | PHY_COMP_NEQ_SKIPN | skip N instructions if compare not equal |
| 0xC | PHY_WRITE_PREVIOUS | write back the previously read value |
| 0xD | PHY_SKIPN | unconditional skip of N instructions |
| 0xE | PHY_DELAY_MS | delay in milliseconds |

### 9.4 Execution model

```c
while (pc < fw_len) {
    action = code[pc++];
    switch (action >> 28) {
    case PHY_READ:   reg = mdio_read(action & 0x1f); break;
    case PHY_WRITE:  mdio_write(action & 0x1f, val); break;
    case PHY_DELAY_MS: msleep(action & 0xffff); break;
    case PHY_BJMPN:  if (cond) pc = target; break;
    /* ...other opcodes handle read-modify-write / branches / counters */
    }
}
```

### 9.5 Why it is designed this way

- PHY initialisation sequences are expressed as updatable bytecode, so **a new silicon stepping only needs a new `.fw` rather than driver logic changes**;
- conditionals, loops and delays let it express complex "read-check-modify-write" calibration flows;
- firmware files live in `/lib/firmware/` and are fetched with `request_firmware()`; if missing, the driver falls back to a built-in default table or reports an error.

---

## 10. RSS multi-queue and interrupts

### 10.1 Queue topology

- up to **2 TX queues and 4 RX queues** (R8168_MAX_RX_QUEUES=4);
- queue count register Q_NUM_CTRL_8168 = 0xC0, configured by writing `ilog2(queue count)`;
- each queue has its own descriptor ring and NAPI context.

### 10.2 RSS hardware components

| Component | Address | Purpose |
| --- | --- | --- |
| RSS Key | 0x90 | 40-byte hash key |
| Indirection table | starting at 0x90 | hash-to-queue mapping |
| RSS control | 0xB8 | enable/hash Type (Toeplitz) |

Hardware computes a Toeplitz hash over the incoming frame's four-tuple (or two-tuple), looks up the target queue in the indirection table, writes the frame into that RX ring and records the hash in RSSResult of RxDescV2.

### 10.3 Interrupt modes

| Mode | Notes |
| --- | --- |
| Legacy INTx | single interrupt, compatible with older platforms |
| MSI | single vector, memory-write, no sharing |
| MSI-X | up to 4 vectors, one per queue, bound to different CPUs |

With MSI-X each RX queue interrupt can be bound to a different CPU (visible in /proc/interrupts), enabling parallel packet reception and avoiding single-core bottlenecks.

### 10.4 NAPI and interrupt mitigation

After an interrupt NAPI polls in batches; combined with IntrMitigate/interrupt coalescing this cuts interrupt counts at high throughput, balancing throughput and CPU load.

---

## 11. Hardware offloads item by item

### 11.1 Capability summary

| Capability | Where executed | Descriptor/register |
| --- | --- | --- |
| RX checksum | MAC | RxIPF/RxTCPF/RxUDPF |
| TX IPv4/IPv6 checksum | MAC | TxIPCS/TxTCPCS/TxUDPCS |
| TSO / TSO6 | segmentation engine | LargeSend/GiantSendv4/v6 + MSS |
| Scatter-gather SG | DMA | multiple descriptor fragments |
| VLAN TX/RX | MAC | TxVlanTag/RxVlan |
| 64-bit DMA | PCI DAC | PCIDAC |
| RXFCS/RXALL | MAC | diagnostics/promiscuous |

### 11.2 Model differences

- early B revisions have fewer capabilities (some offloads limited);
- later models generally support IPv6 checksum, TSO6 and full VLAN offload;
- capabilities are declared dynamically per CFG; Unknown uses a minimal set for stability.

### 11.3 Flow control 802.3x

CPlusCmd force bits plus PHY auto-negotiated PAUSE work with the FIFOs to prevent frame loss.

---

## 12. Self-test, loopback and CDT cable diagnostics

### 12.1 Ethtool self-test

```bash
ethtool -t eth0          # run the self-tests registered by the driver
```

### 12.2 MAC loopback test (rtl8168_mac_loopback_test)

The driver builds a 60-byte frame (payload of incremental 0x5A patterns, EtherType 0x0800), sets the TxConfig loopback bit to loop it back to itself, then compares TX and RX data with `memcmp` to verify the internal MAC data path.

```c
RTL_W32(tp, TxConfig, (RTL_R32(tp, TxConfig) & ~0x00060000) | 0x00020000);
txd->opts1 = cpu_to_le32(DescOwn | FirstFrag | LastFrag | len);
rtl8168_doorbell(tx_ring);
/* Wait for rxd ownership to return, compare rx_len and memcmp result */
```

### 12.3 CDT cable diagnostics (Cable Diagnostic Test)

CDT is based on TDR (time-domain reflectometry) and measures each of the 4 twisted pairs in turn. The driver exposes it via the procfs nodes `/proc/net/r8168/<iface>/cdt` (and `cdt_poe`).

**Prerequisites**:
1. only on supported models such as CFG30 (others return EOPNOTSUPP);
2. testmode must be enabled first: `/sys/class/net/<iface>/rtk_adv/testmode`;
3. the PHY must not be powered down (BMCR PDOWN).

**The 4 pairs**: 1-2, 3-6, 4-5, 7-8.

**Output per pair**:

| Field | Meaning |
| --- | --- |
| length | cable length (metres), `none` if it cannot be measured |
| status | normal/short/open/mismatch/unknown |
| pp | fault distance (metres), `none` when normal |

 status Meaning:

| status | Meaning |
| --- | --- |
| normal | normal |
| short | short circuit |
| open | open circuit |
| mismatch | pair mismatch / abnormal |
| unknown | cannot be determined |

**PoE mode** (cdt_poe): runs different detection logic on powered links to avoid false readings.

### 12.4 State during the test

On entering diagnostics `netif_testing_on` is set and normal traffic pauses; when finished, `netif_testing_off` restores it.

---

## 13. EEPROM / eFuse / power / WOL

### 13.1 EEPROM bit-banging

93C46 timing is bit-banged through Cfg9346 to store MAC and configuration; use ethtool `-e` to read and `-E` to write.

### 13.2 EFuse(V1/V2/V3)

When no external EEPROM is present, on-chip eFuse stores MAC/configuration, accessed via EFUSEAR(0xDC). Three generations of eFuse use different read/write commands and ready flags, selected by model; addresses are 10 bits (0x3FF) and data 8 bits.

### 13.3 EEE (Energy-Efficient Ethernet)

- controlled by module parameter `eee_enable` (default depends on build option);
- enters LPI (Low Power Idle) when the link is idle; TX LPI timer set via OCP `0xE048`;
- EEE capability advertised through auto-negotiation (PHY 0x10, etc.);
- view and toggle with `ethtool --show-eee` / `--set-eee`.

### 13.4 WOL

Config3 MagicPacket/LinkUp, Config5 UWF/MWF/BWF/LanWake configuration wake-up frame; `ethtool -s eth0 wol g` enable magic wake-up.

---

## 14. Fibre and Clause 45

### 14.1 Fibre models

Some RTL8168H and related models attach an external **RTL8211FS** fibre PHY (SFP/optical module) via SerDes, managed with **Clause 45** (MDIO frames carry an MMD device address, unlike Clause 22's 5-bit register address).

### 14.2 In-band management

The CMAC_IBCR/IBIMR/IBISR register group handles in-band control and interrupts, providing status monitoring and event reporting for optical modules/SerDes.

### 14.3 Copper vs fibre port differences

| Aspect | Copper port (twisted pair) | Fibre port |
| --- | --- | --- |
| PHY | on-chip / RTL8211 | external RTL8211FS |
| MDIO | Clause 22 | Clause 45 |
| Medium | twisted pair | fibre / SFP |
| Negotiation | 802.3 AN | SerDes / optical module negotiation |

---

## 15. Complete Linux debugging toolkit

### 15.1 rtltool user-space direct access

The driver exposes MAC/PHY/EPHY/ERI/PCI/EEPROM/OOB/MAC-OCP/PHY-OCP read/write and PCI diagnostic toggles via `SIOCRTLTOOL` (SIOCDEVPRIVATE+1); the command set is identical to r8101.

```c
struct rtltool_cmd { unsigned cmd, offset, len, data; };
/* Command numbers: READ_MAC=0, WRITE_MAC=1, READ_PHY=2 ... see rtltool.h */
```

Complete user-space program (same as in the RTL8101 chapter, just change the command numbers):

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
    rtl(fd, n, 8, 0x1B0, 4);   /* ERI (READ_ERI=8) */
    close(fd);
    return 0;
}
```

### 15.2 Full ethtool set

```bash
ethtool -i eth0              # driver/firmware/bus-info
ethtool -g/-G eth0           # ring sizes / adjust
ethtool -k/-K eth0           # offload states / toggle
ethtool -d eth0              # register dump
ethtool -e/-E eth0           # EEPROM read/write
ethtool -t eth0              # self-test
ethtool -S eth0              # Private statistics
ethtool --show-eee/--set-eee eth0   # EEE
ethtool -a/-c/-C eth0        # flow control / interrupt coalescing / tune
ethtool -l/-L eth0           # queue count / adjust
ethtool -x eth0              # RSS indirection table / hash
ethtool -X eth0 equal 4      # spread RSS evenly across 4 queues
ethtool -p eth0 10           # identify the NIC
```

### 15.3 Driver procfs / sysfs (r8168 specifics)

```bash
ls /proc/net/r8168/<iface>/
cat /proc/net/r8168/<iface>/cdt        # cable diagnostics (needs testmode first)
cat /proc/net/r8168/<iface>/cdt_poe    # PoE cable diagnostics
ls /sys/class/net/eth0/rtk_adv/
echo 1 > /sys/class/net/eth0/rtk_adv/testmode   # enter advanced test mode
```

### 15.4 Troubleshooting firmware loading

```bash
dmesg | grep -i firmware        # whether firmware was found / checksum failed
ls -l /lib/firmware/rtl_nic/    # whether the .fw files are in place
# Install the missing files from the linux-firmware package, or check the fw_info checksum
```

### 15.5 Multi-queue and interrupts

```bash
cat /proc/interrupts | grep eth0      # per-vector MSI-X distribution
# Bind a queue interrupt to a specific CPU
echo 08 > /proc/irq/<irq>/smp_affinity
ls /sys/class/net/eth0/queues/
```

### 15.6 Kernel logs and PCI

```bash
dmesg -w | grep -i eth0
lspci -vvv -s $(ethtool -i eth0 | awk '/bus-info/{print $2}')
modinfo r8168                 # module parameters (eee_enable, etc.)
```

### 15.7 Dynamic debug and ftrace

```bash
echo 'module r8168 +p' > /sys/kernel/debug/dynamic_debug/control
cd /sys/kernel/debug/tracing
echo function > current_tracer
echo rtl8168* > set_ftrace_filter
echo 1 > tracing_on; cat trace_pipe
```

### 15.8 Packet capture, drops and performance

```bash
tcpdump -i eth0 -nn -e -w cap.pcap
dropwatch -l kas
perf top
perf record -g -a -- sleep 10
cat /proc/net/dev
ip -s link show eth0
```

### 15.9 Common issue diagnosis

| Symptom | Troubleshooting |
| --- | --- |
| Detected as Unknown | version group/ICVerID, HwIcVerUnknown, driver version too old |
| Link problems | PHYstatus, loopback, CDT, PHY power-down state |
| packet loss | -S statistics, FIFO overflow, dropwatch, ring/interrupt |
| Multi-queue not parallel | whether MSI-X is active, RSS config (-x), IRQ affinity |
| Firmware errors | dmesg, .fw integrity/checksum, linux-firmware |
| Stalls caused by EEE | --set-eee off, LPI timer |
| Fibre port abnormal | Clause 45, CMAC in-band, optical module status |

### 15.10 Notes and cautions

1. CDT requires testmode first and interrupts traffic;
2. Dump a backup before writing eFuse/EEPROM — bad data can prevent enumeration;
3. Private/hidden addresses change across steppings — read and back up before modifying;
4. Firmware bytecode is interpreted by the host — when debugging PHY init you can step through the opcodes directly.

---

## 16. Appendix: quick reference and sources

### 16.1 Key addresses

| Address | register | Address | register |
| --- | --- | --- | --- |
| 0x00 | MAC0 | 0x37 | ChipCmd |
| 0x10 | CounterAddr | 0x3E | IntrStatus |
| 0x30 | FLASH | 0x40 | TxConfig |
| 0x50 | Cfg9346 | 0x60 | PHYAR |
| 0x70 | ERI | 0x80 | EPHYAR |
| 0x90 | RSS Key / indirection table | 0xB0 | OCPDR |
| 0xDC | EFUSEAR | 0xE0 | CPlusCmd |
| 0xF8 | PHYIO | — | — |

### 16.2 References

- Realtek RTL8111B/8168B Registers Datasheet Rev1.0
- r8168 v8.057.00 source code: r8168_n.c/r8168.h/r8168_firmware.c/r8168_rss.c/rtltool.c
- Companion material: RTL8101 (Fast Ethernet), RTL8125 (2.5G), RTL815x USB In-Depth Manual, RTL8211/8211FS

> Register, bit-field and descriptor values follow official driver source code, corroborated by the datasheet. Private/hidden content may change with silicon stepping; always check the driver version for your specific model.
