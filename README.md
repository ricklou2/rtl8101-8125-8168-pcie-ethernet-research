# RTL PHY · Switch · USB Ethernet · PCIe Ethernet Research

## RTL8101 / RTL8125 / RTL8168 — PCIe Ethernet controller families

[![Type: research notes](https://img.shields.io/badge/Type-research%20notes-2d7dd2.svg)]()
[![Bus: PCI Express](https://img.shields.io/badge/Bus-PCI%20Express-8e6fbf.svg)]()
[![Language: English](https://img.shields.io/badge/English-current-success.svg)](#)
[![Language: 简体中文](https://img.shields.io/badge/简体中文-translation-inactive.svg)](README.zh-Hans.md)
[![Language: 繁體中文](https://img.shields.io/badge/繁體中文-translation-inactive.svg)](README.zh-Hant.md)

> **Read this in other languages:**
> [English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

Three deep-dive manuals on the Realtek PCI Express Ethernet controller families —
the 100M RTL8101 line, the 2.5G RTL8125 line and the GbE RTL8168 line — plus a
reference shelf of the datasheets, register maps, layout guides and vendor drivers
they were written from.

These are the NICs behind most laptop RJ-45 ports and most cheap 2.5G USB-free
PCIe cards, so the same three families show up in router builds, mini PCs and
NAS boards. The manuals are written register-first: every claim is anchored to a
datasheet page or a driver source line.

## What's inside

Three deep-dive manuals, each available in three languages. Click a language to open it:

| Manual (lines) | 简体中文 | English | 繁體中文 |
|---|---|---|---|
| RTL8101 family — PCIe 100M Ethernet controllers (1,497) | [简体中文](rtl8101-family-manual.md) | [English](rtl8101-family-manual.en.md) | [繁體中文](rtl8101-family-manual.zh-Hant.md) |
| RTL8125 family — PCIe 2.5G multi-rate controllers (1,508) | [简体中文](rtl8125-family-manual.md) | [English](rtl8125-family-manual.en.md) | [繁體中文](rtl8125-family-manual.zh-Hant.md) |
| RTL8168 family — PCIe GbE controllers (1,605) | [简体中文](rtl8168-family-manual.md) | [English](rtl8168-family-manual.en.md) | [繁體中文](rtl8168-family-manual.zh-Hant.md) |

The bare `.md` is 简体中文, `.en.md` is English and `.zh-Hant.md` is 繁體中文; every file carries cross-links to the other two at the top.

`references/` holds 41 files: datasheets, register maps, layout guides, vendor and BSD drivers, PXE/UEFI UNDI and config tools.

## The three families at a glance

| Family | Line rate | Host bus | Typical parts covered here |
|---|---|---|---|
| RTL8101 | 10/100M | PCIe 1.x x1 | RTL8101E, 8102EL, 8103EL, 8106E |
| RTL8168 | 10/100/1000M | PCIe 1.x x1 | RTL8110S/8169S, 8111B/C/D/E/F/G/H, 8111E-VL, 8411 |
| RTL8125 | 2.5G / 1G / 100M | PCIe 2.x x1 | RTL8125, 8125B, 8125BG, 8126, 8127 |

`RTL8139` (PCI, not PCIe) appears only as the historical baseline the register
model descends from.

## How each manual is organised

Every manual follows the same five-part spine, so the three can be read side by
side:

1. **家族定位** — where the family sits, what is integrated on-die (MAC + PHY +
   PCIe endpoint), and what is left to the board.
2. **型号枚举与后缀区别** — every suffix (`-CG`, `-VB`, `-VL`, `-GR`, `(N)`, …)
   and what it actually changes: package, PHY variant, LED config, strap defaults.
3. **通信原理** — PCIe link training, DMA descriptor rings, TX/RX data path, and
   for RTL8125 the 2.5G PHY encoding (PAM-16 / THP) and its implications.
4. **主机接口与寄存器访问** — BAR layout, memory-mapped register window, the
   indirect (index/data) access mechanism used for the large register space.
5. **MMIO 寄存器逐项详解** — register by register, bit by bit, with reset values
   and the driver behaviour that depends on each field.

## The reference shelf

`references/` is deliberately raw and unedited — datasheets as shipped by the
vendor, plus the driver tarballs the manuals were cross-checked against:

- **Datasheets / register maps**: RTL8101E, 8102EL, 8103EL, 8106E, 8110S-8169S,
  8111B/8168B registers, 8111C, 8111E, 8111F, 8111G, 8111H, 8125-CG, 8125B,
  8125BG, 8126-series layout guide, 8139, 8168, 8169S, 8411
- **Vendor drivers**: `r8101-1.039.00`, `r8125-9.018.00`, `r8126-10.018.00`,
  `r8127-11.017.02`, `r8168-8.057.00`, `r8168-ring-lib-8.052.01`
- **Other OS / firmware**: `rtl_bsd_drv_v1102.01`, `RtkUndiDxe` (UEFI UNDI),
  `rtnicpg` (EEPROM/NIC programming tool), PG8125, `R8111H_1.017`

## How to use this package

Read the manual for the family you are targeting first, then jump into
`references/` for the exact page. Typical jobs this material supports: writing a
minimal driver or a register-level init sequence, debugging link training or
DMA stalls, rebinding a strap pin, fixing an EEPROM, or adding a new board's
LED/PHY configuration.

## Notes

Compiled from public datasheets and vendor driver sources for technical study.
Source excerpts and datasheet pages keep their original copyright. Nothing here
is a reprint of vendor documentation in full — it is analysis with pointers.

## Disclaimer

Register-level poking on a live NIC can hang the PCIe link, corrupt the EEPROM
and leave the port dead until reflashed. Keep a second working network path, dump
the EEPROM before writing it, and do this on hardware you can afford to lose.

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
