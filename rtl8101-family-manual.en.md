> [**English**](rtl8101-family-manual.en.md) · [简体中文](rtl8101-family-manual.md) · [繁體中文](rtl8101-family-manual.zh-Hant.md)

# RTL8101 Family In-Depth Technical Manual: PCI Express Fast Ethernet Controller (Enhanced)

> Written to the same depth as the RTL815x manual, this guide systematically covers Realtek's **RTL8101 family** (PCI Express 10/100M integrated Ethernet controllers): model enumeration, communication principles, host interface, register-by-register details (with public/private/hidden tags, bit fields and code examples), descriptors, the multiple PHY access channels, hardware offloads, self-test/loopback, EEPROM/OTP, MCU patches, and complete Linux debugging methods.
>
> Sources: official Realtek **RTL8101E-GR Datasheet Rev1.1** (28 pages) and official Linux driver **r8101 v1.039.00** source code (r8101_n.c / r8101.h / rtltool.c / rtl_eeprom.h).

---

## Contents

- 1. Family positioning and single-chip integration
- 2. Model enumeration and suffix differences (20 CFG methods)
- 3. Communication principles: PCIe link, DMA and Ethernet data path
- 4. Host interface and register access mechanisms (MMIO + multiple indirect channels)
- 5. MMIO registers in detail (grouped, with bit fields and code examples)
- 6. DMA descriptors bit by bit
- 7. PHY registers: standard MII and private pages
- 8. Complete ERI / OCP private and hidden register address tables
- 9. Hardware offloads item by item
- 10. Self-test, loopback and cable testing
- 11. EEPROM / OTP / MCU patches
- 12. Power management and WOL
- 13. Complete Linux debugging toolkit (rtltool / ethtool / ftrace / dynamic debug / packet capture)

---

## 1. Family positioning and single-chip integration

### 1.1 What it is

The RTL8101 family is Realtek's Fast Ethernet single-chip controller for **onboard motherboards, laptops, embedded and industrial systems**. One chip integrates every module needed for a complete Ethernet data path:

| Module | Purpose |
| --- | --- |
| 10/100 MAC | frame delimitation, address filtering, CRC, VLAN, LSO, flow control |
| PCI Express bus controller + PCIe PHY | host enumeration, configuration space, MSI, power management, differential TX/RX |
| Bus-master DMA engine | actively reads/writes host memory to move descriptors and data |
| 10/100 Ethernet PHY (DSP + AFE) | encoding/decoding, equalisation, echo/crosstalk cancellation, clock recovery, auto-negotiation |
| Embedded memory (on-chip TX/RX buffer) | absorbs speed mismatch, bursts and jitter between host and cable |
| Serial EEPROM interface / later OTP | stores MAC address and default configuration |
| GPIO / LED / MCU interface | status LEDs, general-purpose I/O, management and debugging |

### 1.2 Key specifications

| Item | Specification |
| --- | --- |
| Host bus | PCI Express **1.0a**, x1(one TX pair plus one RX differential pair) |
| Ethernet speed | 10 / 100 Mbps, full/half duplex |
| Typical package | 64-pin QFN(RTL8101E-GR) |
| Interrupts | INTx + MSI (MSI-X reserved in driver feature bits) |
| Configuration storage | 93C46 / 93C56 serial EEPROM; later OTP |
| Register space | MMIO 256 bytes (0x00~0xF8) |
| Descriptors | 16-byte compact format, ring default 256 (32~1024) |
| Hardware capabilities | checksum, VLAN, SG, TSO, flow control, WOL |

### 1.3 Fundamental differences from USB NICs (RTL8152/8153)

| Aspect | RTL8101 (PCIe) | RTL8152 (USB 2.0 Fast Ethernet) |
| --- | --- | --- |
| Host bus | PCI Express | USB |
| Register access | direct MMIO (`ioread32/iowrite32`) | wrapped in EP0 vendor control transfers |
| Data movement | chip does bus-master DMA directly to host memory | USB endpoints + on-chip FIFO |
| Descriptor location | descriptor ring in host memory | in-frame descriptors + aggregation buffer |
| Autonomous core | mostly MAC/PHY hardware, some models have an MCU interface | 8051-compatible MCU running firmware |
| Interrupts | MSI / INTx | USB transfer completion callback |
| Init handshake | reset + direct register configuration, no firmware load | OOB handshake + AUTOLOAD_DONE + firmware |

**In short**: a PCIe NIC turns both the control plane and data plane into memory-mapped hardware registers and DMA, directly and with low latency for the CPU; a USB NIC wraps everything into USB transfers and needs MCU firmware involvement.

---

## 2. Model enumeration and suffix differences

### 2.1 One PCI ID, 20 CFG methods

The whole family uses just **one device ID (0x8136)** in PCI configuration space. By reading the version field in `TxConfig` (MMIO offset 0x40), the driver splits the chips into **20 configuration methods (CFG_METHOD_1~20)** and then maps them to marketing model names.

The version field consists of two parts:

```c
reg     = TxConfig & 0x7C800000;   /* version group: hardware series */
ICVerID = TxConfig & 0x00700000;   /* IC version ID: silicon stepping */
```

### 2.2 Full CFG method to marketing model table (rtl_chip_info[])

| CFG method | marketing model | RxConfigMask | Notes |
| --- | --- | --- | --- |
| CFG 1 | RTL8101E | 0xFF7E1880 | first generation |
| CFG 2 | RTL8101E | 0xFF7E1880 | Stepping |
| CFG 3 | RTL8101E | 0xFF7E1880 | Stepping |
| CFG 4 | RTL8102E | 0xFF7E1880 | 8102E |
| CFG 5 | RTL8102E | 0xFF7E1880 | Stepping |
| CFG 6 | RTL8103E | 0xFF7E1880 | 8103E |
| CFG 7 | RTL8103E | 0xFF7E1880 | Stepping |
| CFG 8 | RTL8103E | 0xFF7E1880 | Stepping |
| CFG 9 | RTL8401 | 0xFF7E1880 | 8401 |
| CFG 10 | RTL8105E | 0xFF7E1880 | 8105E |
| CFG 11 | RTL8105E | 0xFF7E1880 | Stepping |
| CFG 12 | RTL8105E | 0xFF7E1880 | Stepping |
| CFG 13 | RTL8105E | 0xFF7E1880 | Stepping |
| CFG 14 | RTL8402 | 0xFF7E1880 | 8402 |
| CFG 15 | RTL8106E | 0xFF7E1880 | 8106E |
| CFG 16 | RTL8106E | 0xFF7E1880 | Stepping |
| CFG 17 | RTL8106EUS | 0xFF7E5880 | US special variant |
| CFG 18 | RTL8107E | 0xFF7E5880 | 8107E |
| CFG 19 | RTL8107E | 0xFF7E5880 | Stepping |
| CFG 20 | RTL8107E | 0xFF7E5880 | needs OCP 0xD006 secondary confirmation |
| DEFAULT(0xFF) | Unknown | 0xFF7E5880 | unknown, falls back to 8101E settings |

### 2.3 Hardware mapping from version group to CFG method (rtl8101_get_mac_version)

| version group reg | ICVerID | CFG method |
| --- | --- | --- |
| 0x34000000 | 0x000/0x020/0x03000000 | 1/2/3 |
| 0x34800000, 0x24800000 | 0x001/002/004/005/00600000 | 4/5/6/7/8 |
| 0x24000000 | — | 9 |
| 0x2C000000 | 0x000/001/00200000 | 10 |
| 0x40800000 | 0x001/002/003/00400000 | 11/12/13/13 |
| 0x44000000 | — | 14 |
| 0x44800000 | 0x000/0x00100000 | 15/16 |
| 0x50800000 | 0x00100000 | 17 |
| 0x54000000 | 0x000 / 0x00100000 | 18 / 19 (promoted to 20 if the 0xD006 condition holds) |

### 2.4 Suffix naming rules

- **Numeric base** (8101/8102/8103/8105/8106/8107): generation — higher numbers are newer.
- **E suffix**: Enhanced revision, the mainstream shipping models.
- **US suffix** (8106EUS): specific power-supply/regional variant with a different RxConfigMask (0xFF7E5880).
- **RTL8401/8402**: differentiated naming within the same family.
- Multiple CFG methods under one model correspond to **silicon steppings**, distinguished by ICVerID; software uses RxConfigMask for unified compatibility.

---

## 3. Communication principles: PCIe link, DMA and Ethernet data path

### 3.1 Overall block diagram

```
   PCI Express slot
 ┌──────────────────────────────┐
 │ HSON/HSOp TX differential     │
 │ HSIN/HSIP RX differential     │
 │ REFCLK_P/N 100MHz ref clock   │
 └──────────────┬───────────────┘
                ▼
 ┌──────────────────────────────┐
 │  PCIe controller + PCIe PHY   │  Link training/enum/PM/MSI
 │  8b/10b, LFSR, TX driver      │
 ├──────────────────────────────┤
 │  Bus-master DMA engine        │  Direct host-memory ring/buffer DMA
 ├──────────────────────────────┤
 │  On-chip TX/RX buffer (SRAM)  │  Absorbs rate mismatch/bursts
 ├──────────────────────────────┤
 │  Ethernet MAC: filter/CRC/    │
 │  VLAN/LSO/flow control        │
 ├──────────────────────────────┤
 │  10/100 PHY (DSP + AFE)       │  EQ/crosstalk/echo cancel/CDR
 └──────────────┬───────────────┘
                ▼ MDI differential (via transformer) -> RJ45
 ┌──────────────────────────────┐
 │ EEPROM(93C46/56) or OTP; GPIO │
 └──────────────────────────────┘
```

### 3.2 How the PCIe link works

- **Power-up link training**: the PCIe controller automatically handles link training, width negotiation, polarity inversion and clock compensation.
- **Physical encoding**: data is 8b/10b encoded (embedding clock and ensuring DC balance) and scrambled with an LFSR to reduce electrical resonance and EMI.
- **Configuration space**: provides BARs (memory-mapped base addresses), power management capability, MSI capability, VPD, etc.
- **Differential signalling**: low-voltage differential pairs (HSON/HSOp, HSIN/HSIP) resist common-mode noise, with a 100 MHz reference clock.

### 3.3 Transmit direction (host → cable)

```
Protocol stack sk_buff
  ▼ driver takes a descriptor from the TX ring, fills buffer physical address/length/offload bits
PCIe bus-master DMA: chip fetches the descriptor, then DMA-reads the data buffer
  ▼
on-chip TX buffer → MAC (preamble/CRC, or VLAN/LSO/checksum)
  ▼
PHY encoding/modulation driver -> MDI -> transformer -> RJ45
```

### 3.4 Receive direction (cable → host)

```
PHY RX decode -> MAC filter/CRC
  ▼
On-chip RX buffer
  ▼ chip uses the RX ring to find receive buffers pre-posted by the host
PCIe bus-master DMA: writes the frame to host memory and updates descriptor status (Own/length/errors)
  ▼ Triggers MSI/INTx
driver reads the descriptor, wraps data in sk_buff and hands it to the stack
```

### 3.5 Why descriptor rings are used

A descriptor ring is a **circular array in host memory** where each descriptor describes a data buffer (physical address + length + control bits). Chip and host hand over ownership via the `DescOwn` bit, with no register handshake per packet: buffers can be posted and reclaimed in batches, and NAPI reduces interrupt rates. This is the standard design for high-performance NICs.

---

## 4. Host interface and register access mechanisms

### 4.1 MMIO direct access

During probe the driver maps the BAR into kernel virtual address space, then reads/writes registers directly with `ioread8/16/32` and `iowrite8/16/32`. The driver wraps them in macros:

```c
#define RTL_R8(tp, reg)   ioread8((tp)->mmio_addr + (reg))
#define RTL_R16(tp, reg)  ioread16((tp)->mmio_addr + (reg))
#define RTL_R32(tp, reg)  ioread32((tp)->mmio_addr + (reg))
#define RTL_W8(tp, reg, val)  iowrite8((val), (tp)->mmio_addr + (reg))
#define RTL_W16(tp, reg, val) iowrite16((val), (tp)->mmio_addr + (reg))
#define RTL_W32(tp, reg, val) iowrite32((val), (tp)->mmio_addr + (reg))
```

### 4.2 The several PHY / private-space access channels

| Channel | Register | Access method | Purpose |
| --- | --- | --- | --- |
| MDIO(xmii) | PHYAR/PHYIO, standard Clause 22 | `rtl8101_mdio_read/write` | standard PHY register |
| PHYAR | MMIO 0x60 | Flag=0x80000000, reg shift 16 | general-purpose PHY Access |
| PHYIO | MMIO 0xF8 | same format as PHYAR | PHY I/O access |
| EPHYAR | MMIO 0x80 | extended PHY, reg shift 16 | extended PHY register |
| CSI | CSIAR 0x68 / CSIDR 0x64 | Flag + ByteEn shifted 12, address mask 0xFFF | PCI config space indirect |
| ERI | ERIAR 0x74/ERIDR 0x70 | 4-byte alignment, Type shift 16 | extended register (ExGMAC/MSIX/ASF) |
| OCP | OCPAR 0xB4/OCPDR 0xB0 | GPHY Command 0x8000F060/0x0000F060 | OCP/GPHY Private Access |

### 4.3 PHYAR access timing

```c
/* Write PHY register: set Flag + reg<<16 + data */
RTL_W32(tp, PHYAR, PHYAR_Write | (reg << PHYAR_Reg_shift) | (data & PHYAR_Data_Mask));
/* Poll until Flag clears to indicate completion */
while (RTL_R32(tp, PHYAR) & PHYAR_Flag) udelay(10);
```

### 4.4 ERI types and byte enables

```c
ERIAR_ExGMAC = 0;   /* general-purpose extended MAC */
ERIAR_MSIX   = 1;   /* MSI-X table */
ERIAR_ASF    = 2;   /* ASF management */
/* Type shifted by 16, ByteEn by 12; address must be 4-byte aligned */
```

---

## 5. MMIO registers in detail

> The register space is 256 bytes. Each entry below gives address, name, **[Public]/[Private]/[Hidden]** attribute, bit fields and ready-to-use code. Attributes: [Public] = explicitly documented in the datasheet; [Private] = driver/internal use only; [Hidden] = debug/test use, not touched by normal software.

### G1 MAC address and multicast filtering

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
- **Function**: hardware MAC address high 2 bytes (IDR4~IDR5), changing the MAC at runtime reverts after power loss to EEPROM/OTP default.

**Example**

```c
u16 idr4 = RTL_R16(tp, MAC4);
RTL_W16(tp, MAC4, *(u16 *)(sa->sa_data + 4));
```

#### `0x08` MAR0 [Public]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Public
- **Function**: start of the multicast filter table; 8 bytes (MAR0~MAR7) form a 64-bit hash bitmap — a multicast is received if its CRC hash hits the corresponding bit.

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
RTL_W32(tp, CounterAddrLow, (tp->tally_paddr & DMA_BIT_MASK(32)) | CounterReset);
```

#### `0x14` CounterAddrHigh [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: Tally counter host physical address high 32 bits.

**Example**

```c
RTL_W32(tp, CounterAddrHigh, (u64)tp->tally_paddr >> 32);
```

#### `0x18` CustomLED [Private]

- **Domain**: MAC  **Access width**: dword  **Attribute**: Private
- **Function**: custom LED behaviour, used together with the LEDS bits in Config1 to select LED mode.

**Example**

```c
u32 led = RTL_R32(tp, CustomLED);
RTL_W32(tp, CustomLED, led | LED_BLINK_SLOW);
```

### G3 Descriptor ring base address

#### `0x20` TxDescStartAddrLow [Public]

- **Domain**: DMA  **Access width**: dword  **Attribute**: Public
- **Function**: low 32 bits of the normal-priority TX ring (NPQ) physical base address; must be 256-byte aligned.

**Example**

```c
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
- **Function**: low 32 bits of the RX ring physical base address.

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

### G4 Command and Early Receive Status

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

| Field | Value | Meaning |
| --- | --- | --- |
| StopReq | 0x80 | stop request |
| CmdReset | 0x10 | software reset |
| CmdRxEnb | 0x08 | receive enable |
| CmdTxEnb | 0x04 | transmit enable |
| RxBufEmpty | 0x01 | receive buffer empty |

**Example**

```c
RTL_W8(tp, ChipCmd, CmdReset);
RTL_W8(tp, ChipCmd, CmdTxEnb | CmdRxEnb);
u8 cmd = RTL_R8(tp, ChipCmd);
```

#### `0x38` TxPoll [Public]

- **Domain**: Command  **Access width**: byte  **Attribute**: Public
- **Function**: transmit priority poll; writing the HPQ/NPQ bit tells the chip to poll the corresponding TX ring immediately.

| Field | Value | Meaning |
| --- | --- | --- |
| HPQ | 0x80 | polling high-priority queue |
| NPQ | 0x40 | polling normal queue |
| FSWInt | 0x01 | force software interrupt |

**Example**

```c
RTL_W8(tp, TxPoll, NPQ);
```

### G5 Interrupt mask and status

#### `0x3C` IntrMask [Public]

- **Domain**: interrupt  **Access width**: word  **Attribute**: Public
- **Function**: interrupt mask; 1 enables the corresponding interrupt.

**Example**

```c
RTL_W16(tp, IntrMask, 0);
RTL_W16(tp, IntrMask, RxOK | TxOK | LinkChg | RxFIFOOver);
```

#### `0x3E` IntrStatus [Public]

- **Domain**: interrupt  **Access width**: word  **Attribute**: Public
- **Function**: interrupt status; write 1 to clear the corresponding bit.

| Field | Value | Meaning |
| --- | --- | --- |
| SYSErr | 0x8000 | system error |
| PCSTimeout | 0x4000 | PCS timeout |
| SWInt | 0x0100 | software interrupt |
| TxDescUnavail | 0x0080 | TX descriptor unavailable |
| RxFIFOOver | 0x0040 | RX FIFO overflow |
| LinkChg | 0x0020 | link change |
| RxDescUnavail | 0x0010 | RX descriptor unavailable |
| TxErr/TxOK/RxErr/RxOK | 0x0008/4/2/1 | transmit/receive events |

**Example**

```c
u16 status = RTL_R16(tp, IntrStatus);
RTL_W16(tp, IntrStatus, status);
```

### G6 TX/RX configuration and timer

#### `0x40` TxConfig [Public]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Public
- **Function**: transmit configuration, also holding the version-identification fields.

| Field | Name | Meaning |
| --- | --- | --- |
| 31~26 (0x7C800000) | Version group | model identification |
| 23 (note: text says bit24) | TxInterFrameGapShift | interframe gap |
| 17 | TxMACLoopBack | MAC loopback (test) |
| 10~8 (TxDMAShift=8) | TX DMA burst | DMA burst 0~7 |
| 22~20(0x00700000) | ICVerID | silicon stepping |

**Example**

```c
u32 txcfg = RTL_R32(tp, TxConfig);
u32 reg = txcfg & 0x7C800000;
RTL_W32(tp, TxConfig, (txcfg & ~(0x7 << TxDMAShift)) | (burst << TxDMAShift));
```

#### `0x44` RxConfig [Public]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Public
- **Function**: receive configuration, including DMA burst and 9356 select.

| Field | Name | Meaning |
| --- | --- | --- |
| 15 | RxCfg_128_int_en | 128 interrupt enable |
| 8 | RxCfgDMAShift | RX DMA burst |
| 6 | RxCfg_9356SEL | 9356 EEPROM select |

**Example**

```c
RTL_W32(tp, RxConfig, RX_DMA_BURST | RxCfg_128_int_en);
```

#### `0x48` TCTR [Public]

- **Domain**: timer  **Access width**: dword  **Attribute**: public
- **Function**: timer counter (Timer Counter); works with timer interrupts to generate periodic interrupts.

**Example**

```c
u32 tctr = RTL_R32(tp, TCTR);
```

### G7 EEPROM control and Config0~5

#### `0x50` Cfg9346 [Public]

- **Domain**: EEPROM  **Access width**: byte  **Attribute**: Public
- **Function**: 9346 EEPROM control/status, also used for bit-banging; EEM1/EEM0 = bits 7/6, EECS/EESK/EEDI/EEDO = bits 3/2/1/0.

**Example**

```c
RTL_W8(tp, Cfg9346, Cfg9346_Unlock);
RTL_W8(tp, Cfg9346, Cfg9346_Lock);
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
- **Function**: LEDS1/LEDS0 = bits 7/6, Speed_down = bit 4, MEMMAP = bit 3, IOMAP = bit 2, VPD = bit 1, PMEnable = bit 0.

**Example**

```c
RTL_W8(tp, Config1, (RTL_R8(tp, Config1) & ~0xC0) | LED_MODE_1);
```

#### `0x53` Config2 [Private]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Private
- **Function**: power status control.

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
- **Function**: BWF/MWF/UWF = bits 6/5/4, ECRCEN = bit 3, Jumbo_En = bit 2, LanWake = bit 1, PMEStatus = bit 0.

**Example**

```c
RTL_W8(tp, Config5, RTL_R8(tp, Config5) | Jumbo_En);
```

#### `0x57` TDFNR [Private]

- **Domain**: configuration  **Access width**: byte  **Attribute**: Private
- **Function**: transmit descriptor/FIFO control (Transmit Descriptor/FIFO).

**Example**

```c
u8 tdfnr = RTL_R8(tp, TDFNR);
```

### G8 Timer interrupts

#### `0x58` TimeInt0 [Private]

- **Domain**: interrupt  **Access width**: dword  **Attribute**: Private
- **Function**: timer interrupt 0; write a count period and it fires an interrupt on expiry, useful for link polling/watchdog/interrupt-free operation.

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
RTL_W32(tp, PHYAR, PHYAR_Write | (reg << 16) | data);
while (RTL_R32(tp, PHYAR) & 0x80000000) udelay(10);
```

#### `0x6C` PHYstatus [Public]

- **Domain**: PHY  **Access width**: byte  **Attribute**: Public
- **Function**: PHY status (read-only).

| Field | Value | Meaning |
| --- | --- | --- |
| PowerSaveStatus | 0x80 | power saving status |
| TxFlowCtrl/RxFlowCtrl | 0x40/0x20 | flow control |
| _100bps/_10bps | 0x08/0x04 | 100 Mbps / 10 Mbps |
| LinkStatus | 0x02 | link |
| FullDup | 0x01 | full duplex |

**Example**

```c
u8 phy = RTL_R8(tp, PHYstatus);
bool link = phy & LinkStatus;
bool fd = phy & FullDup;
```

#### `0x80` EPHYAR [Public]

- **Domain**: PHY  **Access width**: dword  **Attribute**: Public
- **Function**: extended PHY access; same format as PHYAR, accesses extended PHY pages.

**Example**

```c
RTL_W32(tp, EPHYAR, 0x80000000 | (reg << 16) | data);
```

#### `0xF8` PHYIO [Public]

- **Domain**: PHY  **Access width**: dword  **Attribute**: Public
- **Function**: PHY I/O access; same format as PHYAR.

**Example**

```c
RTL_W32(tp, PHYIO, 0x80000000 | (reg << 16) | data);
```

### G10 Indirect access channel

#### `0x64` CSIDR [Private]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Private
- **Function**: PCI configuration space indirect data.

**Example**

```c
u32 csi = RTL_R32(tp, CSIDR);
```

#### `0x68` CSIAR [Private]

- **Domain**: configuration  **Access width**: dword  **Attribute**: Private
- **Function**: PCI configuration indirect address, Flag=0x80000000, ByteEn shift 12(mask 0x0F), address mask 0xFFF.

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
- **Function**: extended register indirect address, address 4 bytes alignment, Type(ExGMAC/MSIX/ASF) shift 16, ByteEn shift 12.

**Example**

```c
RTL_W32(tp, ERIAR, 0x80000000 | (ERIAR_ExGMAC << 16) | (0xF << 12) | (offset & 0xFFF));
```

### G11 Hidden debug, power and GPIO

#### `0x6D` MACDBG [Hidden]

- **Domain**: debugging  **Access width**: byte  **Attribute**: Hidden
- **Function**: MAC debug; works with CPlusCmd's Macdbgo_oe/Macdbgo_sel to bring internal debug signals out, for factory bring-up.

**Example**

```c
u8 dbg = RTL_R8(tp, MACDBG);
```

#### `0x6E` GPIO [Private]

- **Domain**: GPIO  **Access width**: byte  **Attribute**: Private
- **Function**: general-purpose I/O, GPIO_en = bit 0; can control external devices (LAN disable, power enable).

**Example**

```c
RTL_W8(tp, GPIO, RTL_R8(tp, GPIO) | GPIO_en);
```

#### `0x6F` PMCH [Private]

- **Domain**: power  **Access width**: byte  **Attribute**: Private
- **Function**: Power Management Channel, used with power mode switching.

**Example**

```c
u8 pmch = RTL_R8(tp, PMCH);
```

#### `0xD1` DBG_reg [Hidden]

- **Domain**: debugging  **Access width**: dword  **Attribute**: Hidden
- **Function**: internal test/observation point.

**Example**

```c
u32 dbg = RTL_R32(tp, DBG_reg);
```

#### `0xD3` MCUCmd_reg [Hidden]

- **Domain**: MCU  **Access width**: dword  **Attribute**: Hidden
- **Function**: MCU command/status, Now_is_oob = bit 7, Txfifo_empty = bit 5, Rxfifo_empty = bit 4; used to talk to the on-chip management block/MCU.

**Example**

```c
u32 mcu = RTL_R32(tp, MCUCmd_reg);
```

#### `0xDA` RxMaxSize [Public]

- **Domain**: MAC  **Access width**: word  **Attribute**: Public
- **Function**: maximum receive frame size, set according to MTU/jumbo settings.

**Example**

```c
RTL_W16(tp, RxMaxSize, size);
```

### G12 OCP register

#### `0xB0` OCPDR/MACOCP [Private]

- **Domain**: OCP  **Access width**: dword  **Attribute**: Private
- **Function**: OCP data register, carrying data for OCP reads and writes.

**Example**

```c
u32 val = RTL_R32(tp, OCPDR);
RTL_W32(tp, OCPDR, data);
```

#### `0xB4` OCPAR/SecMAC0 [Private]

- **Domain**: OCP  **Access width**: dword  **Attribute**: Private
- **Function**: OCP address register (aliased with the second MAC low word); initiates OCP/GPHY accesses. GPHY write command 0x8000F060, read command 0x0000F060.

**Example**

```c
RTL_W32(tp, OCPAR, 0x8000F060 | (addr << 16));
RTL_W32(tp, OCPDR, data);
```

#### `0xB8` PHYOCP/SecMAC4 [Private]

- **Domain**: OCP  **Access width**: dword  **Attribute**: Private
- **Function**: PHY OCP (aliased with the second MAC high word); standard PHY base page 0x0A40.

**Example**

```c
u32 phyocp = RTL_R32(tp, PHYOCP);
RTL_W32(tp, PHYOCP, (gphy_reg << 16) | gphy_data);
```

### G13 Command enhancement, interrupt mitigation and MTPS

#### `0xE0` CPlusCmd [Public]

- **Domain**: Command  **Access width**: dword  **Attribute**: Public
- **Function**: command enhancement; centrally controls checksum, VLAN, flow control and ASF.

| Field | Name | Meaning |
| --- | --- | --- |
| 15 | EnableBist | built-in self-test |
| 14 | Macdbgo_oe | debug output enable |
| 13 | Normal_mode | normal mode |
| 12~10 | Force_halfdup/rxflow/txflow | force half duplex / flow control |
| 9 | Cxpl_dbg_sel | debug select |
| 8 | ASF | ASF enable |
| 7 | PktCntrDisable | disable packet counter |
| 6 | RxVlan | RX VLAN strip |
| 5 | RxChkSum | RX checksum |
| 4 | PCIDAC | 64-bit addressing |
| 4~2 | Macdbgo_sel | debug signal select |

**Example**

```c
RTL_W32(tp, CPlusCmd, RTL_R32(tp, CPlusCmd) | RxChkSum | RxVlan);
```

#### `0xE2` IntrMitigate [Private]

- **Domain**: interrupt  **Access width**: word  **Attribute**: Private
- **Function**: interrupt mitigation, coalescing interrupts / adjusting interrupt rate to lower CPU usage.

**Example**

```c
RTL_W16(tp, IntrMitigate, mitigation);
```

#### `0xEC` MTPS [Public]

- **Domain**: MAC  **Access width**: byte  **Attribute**: Public
- **Function**: Maximum Transmit Packet Size, used with segmentation/jumbo frames.

**Example**

```c
RTL_W8(tp, MTPS, MTPS_JUMBO);
```

---

## 6. DMA descriptors bit by bit

### 6.1 Descriptor Structure (16 bytes)

```c
struct TxDesc { u32 opts1; u32 opts2; u64 addr; };
struct RxDesc { u32 opts1; u32 opts2; u64 addr; };
```

- `addr`: 64-bit DMA physical address of the data buffer;
- `opts1/opts2`: control and status bits.

### 6.2 Common bits (ownership and fragments)

| Bit | Name | Meaning |
| --- | --- | --- |
| 31 | DescOwn | 1 = owned by NIC, 0 = owned by host |
| 30 | RingEnd | end of ring (wrap-around) |
| 29 | FirstFrag | first fragment |
| 28 | LastFrag | last fragment |

### 6.3 Transmit descriptor opts1 Field

| Bit | Name | Meaning |
| --- | --- | --- |
| 27 | LargeSend | TSO large segment transmit |
| 26 | GiantSendv4 | IPv4 GSO |
| 25 | GiantSendv6 | IPv6 GSO |
| 18 | TxIPCS | IP checksum |
| 17 | TxUDPCS/TxVlanTag | UDP checksum/VLAN tag |
| 16 | TxTCPCS | TCP checksum |
| 16~26 | MSSShift=16, Mask=0x7FF | 11-bit MSS |

### 6.4 TX descriptor opts2 (RTL8102E style)

| Bit | Name | Meaning |
| --- | --- | --- |
| 31 | TxUDPCS_C | UDP checksum |
| 30 | TxTCPCS_C | TCP checksum |
| 29 | TxIPCS_C | IP checksum |
| 28 | TxIPV6F_C | IPv6 frame flag |

### 6.5 Receive descriptor opts1 Field

| Bit | Name | Meaning |
| --- | --- | --- |
| 18 | PID1 | protocol ID bit 1 |
| 17 | PID0 | protocol ID bit 0 |
| 16 | RxIPF/RxVlanTag | IP checksum failure/VLAN tag |
| 15 | RxUDPF | UDP checksum failure |
| 14 | RxTCPF | TCP checksum failure |

Protocol decoding: UDP = PID1, TCP = PID0, IP = PID1|PID0.

### 6.6 Receive error flags (high bits of offset 0)

| Bit | Name | Meaning |
| --- | --- | --- |
| 22 | RxRWT | watchdog timeout |
| 21 | RxRES | receive error |
| 20 | RxRUNT | runt frame |
| 19 | RxCRC | CRC error |

### 6.7 RX descriptor opts2 (RTL8102E style)

| Bit | Name | Meaning |
| --- | --- | --- |
| 31 | RxV6F | IPv6 frame |
| 30 | RxV4F | IPv4 frame |

### 6.8 Descriptor fill example

```c
/* TX: fill address + length + checksum offload, hand over ownership */
txd->addr = dma_map_single(...);
txd->opts1 = DescOwn | FirstFrag | LastFrag | (len & 0x1FFF) | TxIPCS;
RTL_W8(tp, TxPoll, NPQ);

/* RX: post buffer and hand over ownership */
rxd->addr = rxbuf_dma;
rxd->opts1 = DescOwn | RingEnd;
```

### 6.9 Ring size

| Parameter | Value |
| --- | --- |
| Default TX/RX | 256 each |
| minimum/maximum | 32/1024 |
| alignment | 256 bytes |

---

## 7. PHY registers: standard MII and private pages

### 7.1 Standard Clause 22 register (0x00~0x1F)

The PHY is accessed over MDIO (Clause 22) at addresses 0~31. Standard register definitions:

| Address | Name | Function |
| --- | --- | --- |
| 0x00 | BMCR | control: reset, speed, duplex, AN enable, power-down |
| 0x01 | BMSR | status: link, AN Capability, error count |
| 0x02 | PHY ID1 | PHY vendor ID high |
| 0x03 | PHY ID2 | PHY vendor ID low |
| 0x04 | ANAR | auto-negotiation advertised ability |
| 0x05 | ANLPAR | link partner Capability |
| 0x06 | ANER | auto-negotiation extended |
| 0x07 | ANNPTR | next page transmit |
| 0x08 | ANLNPTR | link partner next page |
| 0x09 | 100BASE-TX control | Fast Ethernet control |
| 0x10~0x19 | Private | Realtek private features |
| 0x1F | page select | switch private page |

### 7.2 Key BMCR bits

| Bit | Name | Meaning |
| --- | --- | --- |
| 15 | Reset | PHY reset |
| 12 | AN Enable | auto-negotiation enable |
| 11 | Power Down | power-down |
| 8 | Duplex | full duplex |
| 13/6 | Speed | speed select |

### 7.3 Private page mechanism (0x1F)

Writing 0x1F selects a page, and then accessing a register address reaches a private register space far larger than 32 registers. Seen in the driver:

```c
rtl8101_mdio_write(tp, 0x1F, 0x0001);   /* switch to page 1 */
gphy_val = rtl8101_mdio_read(tp, 0x1B); /* read 0x1B on page 1 */
rtl8101_mdio_write(tp, 0x1F, 0x0000);   /* return to page 0 */
```

### 7.4 PHY **Example**

```c
/* Restart auto-negotiation */
rtl8101_mdio_write(tp, MII_BMCR, BMCR_ANENABLE | BMCR_ANRESTART);
/* Read link partner abilities */
u16 lpa = rtl8101_mdio_read(tp, MII_LPA);
/* Flow control: clear pause capability from advertisement */
u16 anar = rtl8101_mdio_read(tp, MII_ADVERTISE);
rtl8101_mdio_write(tp, MII_ADVERTISE, anar & ~(ADVERTISE_PAUSE_CAP | ADVERTISE_PAUSE_ASYM));
```

### 7.5 PHY lineage

- The on-chip Fast Ethernet PHY **shares its design with the standalone RTL8201 Fast Ethernet PHY** — it is its integrated on-chip version;
- it has no separate PHY part number or external PHY pins; MDIO accesses the on-chip PHY module.

---

## 8. Complete ERI / OCP private and hidden register address tables

> These addresses are reached through indirect windows and are mostly undocumented in the public datasheet. They belong to the [Private]/[Hidden] space and are the entry points the driver uses for advanced features and factory debugging.

### 8.1 ERI extended register addresses (via ERIAR/ERIDR)

| Address | Attribute | Driver use |
| --- | --- | --- |
| 0xC0 | Private | configuration read-modify-write |
| 0xC7 | Private | mode control |
| 0x1B0 | Private | write 0xED03/0, debug/channel control |
| 0x1D0 | Private | write 0x4D02/0, feature configuration |
| 0x1DC | Private | write 0x0060, parameter configuration |
| 0x1EA | Private | write 0xFA/0x00, state control |
| 0x3F2 | Private | configuration read-modify-write |
| 0x3F8 | Private | configuration read-modify-write |
| 0x3FC | Private | write 0 to clear status |

### 8.2 OCP MAC addresses (via OCPAR/OCPDR)

| Address | Attribute | Driver use |
| --- | --- | --- |
| 0xD006 | Hidden | CFG20 identification (&0xFF00==0x0100) |
| 0xD400 | Private | control bits (UPS, etc.) |
| 0xD408 | Private | feature switch (read-modify-write) |
| 0xD40A | Private | disable UPS(clear bits 4) |
| 0xE02C/0xE02E | Private | write 0x1880/0x4880, configuration |
| 0xE052 | Private | read-modify-write configuration |
| 0xE0A2 | Private | bit 0 control |
| 0xE63E | Private | disable DMA aggregation (clear bits 1~3) |
| 0xE8DE | Private | bits 14/15 configuration |
| 0xF800+ | Hidden | MCU patch loading area |
| 0xFC26~0xFC38 | Private | MCU control/patch handshake |

### 8.3 OCP GPHY Command Constant

| Constant | Value | Purpose |
| --- | --- | --- |
| GPHY write command | 0x8000F060 | OCP write to GPHY |
| GPHY read command | 0x0000F060 | OCP read from GPHY |
| Standard PHY base page | 0x0A40 | GPHY base page address |

### 8.4 Access Example

```c
/* OCP read-modify-write */
u16 val = rtl8101_mac_ocp_read(tp, 0xD408);
rtl8101_mac_ocp_write(tp, 0xD408, val & ~BIT_0);
/* ERI word access */
rtl8101_eri_write(tp, 0x1B0, 2, 0xED03, ERIAR_ExGMAC);
```

---

## 9. Hardware offloads item by item

### 9.1 Summary of capabilities declared by the driver

| Capability | Macro | Where executed | Notes |
| --- | --- | --- | --- |
| receive checksum | NETIF_F_RXCSUM | MAC + receive descriptor | verified and flagged by hardware |
| IPv4 TX checksum | NETIF_F_IP_CSUM | TX descriptor + MAC | computed and filled by hardware |
| IPv6 transmit checksum | NETIF_F_IPV6_CSUM | transmit descriptor | partial model supports |
| Scatter-gather | NETIF_F_SG | DMA engine | zero-copy across multiple physical buffers |
| TCP segmentation | NETIF_F_TSO | MAC segmentation engine | large segments automatically split |
| TCPv6 segmentation | NETIF_F_TSO6 | MAC segmentation engine | IPv6 large segments |
| VLAN transmit/receive | NETIF_F_HW_VLAN_TX/RX | MAC | insert/strip VLAN |
| Receive all | NETIF_F_RXALL | MAC filtering | promiscuous/diagnostics |
| Reserved FCS | NETIF_F_RXFCS | MAC | keep frame FCS |
| High DMA | NETIF_F_HIGHDMA | PCI DAC | 64-bit addressing |

### 9.2 Model differences

- **CFG 1~3 (first-gen 8101E)**: IPv6_CSUM disabled, GSO limited to 32K;
- newer models: IPv6_CSUM and TSO6 enabled, GSO raised to 64K;
- **Unknown/default**: VLAN and checksum offloads left off for safe fallback.

### 9.3 Checksum and segmentation mechanism

- **Transmit**: set TxIPCS/TxTCPCS/TxUDPCS in the descriptor and hardware computes them; LSO takes an MSS and hardware segments automatically, adding headers and CRC.
- **Receive**: after hardware verification the descriptor carries RxIPF/RxTCPF/RxUDPF, which the host uses to skip software checksums or fall back.

### 9.4 Flow control (802.3x)

CPlusCmd's Force_txflow/Force_rxflow work with PHY auto-negotiation to send PAUSE frames when the receive buffer is about to fill, preventing frame loss.

---

## 10. Self-test, loopback and cable testing

### 10.1 Ethtool self-test (self_test)

The driver exposes NIC self-tests via ethtool, covering register/interrupt/loopback tests, with results returned as an array.

```bash
ethtool -t eth0          # offline/online self-test
ethtool -t eth0 offline
```

### 10.2 Loopback testing (Loopback)

| Type | Mechanism | Purpose |
| --- | --- | --- |
| MAC loopback | TxMACLoopBack in TxConfig (bit 17) | verifies the internal MAC data path, bypassing the PHY |
| PHY loopback | loopback bit in PHY registers | verifies PHY encoding/decoding |
| Self-loopback diagnostics | explicitly supported in the datasheet | factory/service diagnostics |

```c
/* Enter MAC loopback: set TxMACLoopBack; frames sent should be received back */
RTL_W32(tp, TxConfig, RTL_R32(tp, TxConfig) | TxMACLoopBack);
```

### 10.3 Cable diagnostics Notes

RTL8101 is a Fast Ethernet family, and this driver does not provide the full per-pair RTCT TDR register interface found in the Gigabit/2.5G families. Physical-layer cable diagnosis relies mainly on:
- PHY status register (link, error, error count);
- loopback tests to tell whether the fault is in the MAC or the PHY;
- an external cable tester. For more advanced RTCT cable testing see the RTL8168/8125 manual.

---

## 11. EEPROM / OTP / MCU patches

### 11.1 EEPROM bit-banging (bit-bang)

Timing is bit-banged through Cfg9346's EECS/EESK/EEDI/EEDO bits, with clock rate 3. Opcodes (octal):

| Operation | Code | Meaning |
| --- | --- | --- |
| READ | 06 | read |
| WRITE | 05 | write |
| ERASE | 07 | erase |
| EWEN | 19 | write enable |
| EWDS | 16 | write disable |

```c
/* Read one EEPROM word (rtltool can also read from user space) */
rtl8101_eeprom_read_sc(tp, &data, addr);
/* Issue EWEN before writing, and EWDS afterwards to protect */
```

### 11.2 OTP and EEPROM-less operation

- When no external EEPROM is present, the chip loads default configuration and MAC from internal OTP (one-time programmable);
- writing IDR at runtime temporarily changes the MAC; after power loss it reverts to the OTP/EEPROM default.

### 11.3 MCU patch (Patch Code)

The driver embeds two patch arrays, `mcu_patch_code_8107e_2` and `mcu_patch_code_8107e_3`, for RTL8107E and related models. During init they are written into the OCP patch area starting at 0xF800 and loaded via the 0xFC26~0xFC38 handshake, correcting on-chip management firmware/PHY behaviour.

```c
/* Load MCU patch: write the OCP patch area and run the handshake */
rtl8101_write_firmware(...);
```

---

## 12. Power management and wake-up

### 12.1 Power modes

PCI power management is supported (PMEnable), and the PHY provides PowerSaveStatus so power draw drops in low-power states.

### 12.2 Wake-on-LAN (WOL)

| Wake source | Configuration bit |
| --- | --- |
| Magic Packet | Config3 MagicPacket |
| link wake-up | Config3 LinkUp |
| unicast/multicast/broadcast frame | Config5 UWF/MWF/BWF |
| LAN wake-up | Config5 LanWake |

```c
RTL_W8(tp, Cfg9346, Cfg9346_Unlock);
RTL_W8(tp, Config3, RTL_R8(tp, Config3) | MagicPacket);
RTL_W8(tp, Cfg9346, Cfg9346_Lock);
```

### 12.3 Power-saving features

The driver supports ALDPS/green Ethernet (OCP 0xD400/0xD40A control UPS), entering low power when idle and waking quickly on traffic.

---

## 13. Complete Linux debugging toolkit

> This chapter covers the full toolkit from direct user-space register reads and standard tools to kernel dynamic debug and packet capture/performance analysis — a practical guide for bring-up and fault finding.

### 13.1 rtltool: direct user-space register access (official ioctl channel)

The driver exposes private-space access through the `SIOCRTLTOOL` (= SIOCDEVPRIVATE+1) ioctl. Command structure:

```c
struct rtltool_cmd {
    u32 cmd;     /* command number */
    u32 offset;  /* register/PHY/OCP address */
    u32 len;     /* Access length (bytes) */
    u32 data;    /* read/write data */
};
```

Command enum (rtltool.h):

| Command | Purpose |
| --- | --- |
| RTLTOOL_READ_MAC/WRITE_MAC | MMIO register (1/2/4 bytes) |
| RTLTOOL_READ_PHY/WRITE_PHY | on-chip PHY(MDIO) |
| RTLTOOL_READ_EPHY/WRITE_EPHY | extended PHY |
| RTLTOOL_READ_ERI/WRITE_ERI | ERI extended register |
| RTLTOOL_READ_PCI / WRITE_PCI | PCI configuration space |
| RTLTOOL_READ_EEPROM/WRITE_EEPROM | EEPROM |
| RTLTOOL_READ_OOB_MAC/WRITE_OOB_MAC | OOB MAC |
| RTLTOOL_READ_MAC_OCP/WRITE_MAC_OCP | MAC OCP |
| RTLTOOL_DIRECT_READ_PHY_OCP/WRITE_PHY_OCP | PHY OCP |
| RTLTOOL_ENABLE_PCI_DIAG / DISABLE_PCI_DIAG | PCI diagnostic switch |

 full user space Example:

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

/* Command numbers (matching kernel rtltool.h) */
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

> Note: on the kernel side PHY/ERI/OCP accesses are protected by `spin_lock_irqsave`, so user space can call them safely; writes affect hardware, so always confirm what an address does first.

### 13.2 Standard ethtool usage

```bash
ethtool -i eth0          # driver name/version/firmware/bus-info (PCI address)
ethtool eth0             # link status, speed, duplex, auto-negotiation
ethtool -g eth0          # descriptor ring (ring) current/maximum
ethtool -G eth0 rx 512 tx 512   # change ring sizes
ethtool -k eth0          # hardware offload states (csum/TSO/VLAN/gro/gso)
ethtool -K eth0 tso on rx on tx on gso off   # toggle offloads
ethtool -d eth0          # register dump
ethtool -e eth0          # EEPROM dump
ethtool -t eth0          # NIC self-test
ethtool --show-eee eth0  # EEE power saving status
ethtool -S eth0          # NIC private statistic counters
ethtool -a eth0          # flow control (pause) status
ethtool -c eth0          # interrupt coalescing (coalesce)
ethtool -C eth0 rx-usecs 50   # tune interrupt mitigation
ethtool -P eth0          # permanent MAC address
ethtool -p eth0 10       # identify the NIC (blink LEDs)
```

### 13.3 ip / link and address inspection

```bash
ip link show eth0                 # link, MAC, UP/DOWN, offload flags
ip -s link show eth0              # TX/RX packets/error/drop statistics
ip addr show eth0                 # IP address
ip -d link show eth0              # driver details
ethtool -i eth0 | grep bus-info   # get the PCI slot address
```

### 13.4 Kernel logs and module parameters

```bash
dmesg | grep -i eth0              # enumeration/version/link/errors
dmesg -w                          # follow link changes and interrupts live
lspci -vvv -s 02:00.0             # PCI configuration, Capability, LnkSta speed
```

Driver module parameters (using r8101 as an example):

```bash
modinfo r8101                     # list available parameters
modprobe r8101 debug=1            # enable debug output (if supported)
```

### 13.5 Dynamic debug

```bash
# Enable all pr_debug/dev_dbg in the driver
echo 'module r8101 +p' > /sys/kernel/debug/dynamic_debug/control
# Enable only one source file
echo 'file r8101_n.c +p' > /sys/kernel/debug/dynamic_debug/control
# Disable
echo 'module r8101 -p' > /sys/kernel/debug/dynamic_debug/control
cat /sys/kernel/debug/dynamic_debug/control | grep r8101
```

### 13.6 Ftrace/tracepoint

```bash
cd /sys/kernel/debug/tracing
echo function > current_tracer
echo r8101* > set_ftrace_filter
echo 1 > tracing_on
cat trace_pipe                    # trace driver function calls
# Network event tracepoints
echo 1 > events/net/enable
echo 1 > events/net/netif_receive_skb/enable
```

### 13.7 Sysfs/procfs

```bash
ls /sys/class/net/eth0/device/    # device model, driver link, resources
cat /sys/class/net/eth0/device/uevent
ls /sys/class/net/eth0/queues/    # TX/RX queues
cat /proc/interrupts | grep eth0  # per-CPU interrupt distribution
cat /proc/net/dev                 # kernel network statistics
```

### 13.8 Packet capture and drop diagnosis

```bash
tcpdump -i eth0 -nn -e -vv        # capture packets (-e shows MACs, -vv detail)
tcpdump -i eth0 -w cap.pcap       # save to file for Wireshark analysis
# Kernel drop locations
dropwatch -l kas                  # monitor kernel drop points
perf top                          # CPU hot spots (driver/softirq)
perf record -g -a -- sleep 10
```

### 13.9 PHY-layer debugging

```bash
# Kernel PHY subsystem (newer kernels)
ls /sys/class/mdio_bus/
cat /sys/kernel/debug/mdio/*/phy-*/phy_registers 2>/dev/null
# Read MMIO directly with devmem2 (needs the physical address of the BAR mapping)
devmem2 0xFxxxxxxx                # read a register (use with care)
```

### 13.10 Common troubleshooting flows

| Symptom | Troubleshooting order |
| --- | --- |
| NIC not detected | lspci → dmesg → is the driver loaded / does version detection return Unknown |
| No link | ethtool eth0 → PHYstatus → PHY loopback → cable/link partner |
| packet loss | ip -s → ethtool -S → dropwatch → ring size/interrupt → FIFO overflow |
| Poor performance | are offloads active (-k) → interrupt distribution → interrupt coalescing → DMA burst/flow control |
| Checksum errors | descriptor checksum error flags → compare with hardware checksum off (-K) → PHY/cable |
| Cannot wake up | Config3/5 WOL bits → ethtool WOL settings → PME/power state |

### 13.11 Debugging Notes and cautions

1. Unlock with `Cfg9346 Unlock` before writing registers, then `Lock` afterwards;
2. Private/hidden addresses (ERI/OCP) have no public documentation — read and back up the original value before changing anything;
3. Loopback tests interrupt normal traffic; run them in a maintenance window;
4. Writing EEPROM/OTP with rtltool is high-risk — bad contents can prevent enumeration, so always dump a backup first.

---

## 14. Appendix: quick reference and sources

### 14.1 Key address quick reference

| Address | register | Address | register |
| --- | --- | --- | --- |
| 0x00 | MAC0 | 0x37 | ChipCmd |
| 0x08 | MAR0 | 0x3E | IntrStatus |
| 0x20 | TxDescAddr | 0x40 | TxConfig |
| 0x36 | ERSR | 0x50 | Cfg9346 |
| 0x60 | PHYAR | 0x70 | ERIDR |
| 0x74 | ERIAR | 0x80 | EPHYAR |
| 0xB0 | OCPDR | 0xB4 | OCPAR |
| 0xE0 | CPlusCmd | 0xF8 | PHYIO |

### 14.2 References

- Realtek RTL8101E-GR Datasheet Rev1.1(2006)
- Realtek r8101 official Linux driver source code r8101_n.c/r8101.h/rtltool.c/rtl_eeprom.h
- Linux kernel documentation: Documentation/networking/, dynamic-debug-howto
- Companion reading: RTL815x In-Depth Technical Manual (USB counterpart architecture), RTL8168/8125 manuals (speed evolution)

> Register, bit-field and descriptor values in this manual are taken from official driver source code and corroborated by the datasheet. Content marked private/hidden may change with silicon stepping; when debugging, follow the driver version specific to your model.
