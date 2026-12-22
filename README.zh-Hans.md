# RTL PHY · 交换机 · USB 以太网 · PCIe 以太网 研究

## RTL8101 / RTL8125 / RTL8168 —— PCIe 以太网控制器家族

[![Type: research notes](https://img.shields.io/badge/Type-研究笔记-2d7dd2.svg)]()
[![Bus: PCI Express](https://img.shields.io/badge/Bus-PCI%20Express-8e6fbf.svg)]()
[![Language: 简体中文](https://img.shields.io/badge/简体中文-current-success.svg)](#)
[![Language: 繁體中文](https://img.shields.io/badge/繁體中文-translation-inactive.svg)](README.zh-Hant.md)
[![Language: English](https://img.shields.io/badge/English-translation-inactive.svg)](README.md)

> **其他语言：**
> [English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

三份 Realtek PCI Express 以太网控制器家族的深度手册：百兆的 RTL8101 系、2.5G 的
RTL8125 系、千兆的 RTL8168 系，外加它们所依据的 datasheet、寄存器映射、Layout
指南与厂商驱动组成的一层原始资料。

这三家家族基本就是笔记本 RJ-45 口和多数便宜 2.5G PCIe 网卡的底层芯片，所以在路由
器、迷你主机、NAS 主板上反复出现。手册是「寄存器优先」的写法：每个结论都能追到某份
datasheet 的某一页，或某个驱动源码的某一行。

## 目录内容

三份深度手册均提供三种语言版本，点击对应语言即可打开：

| 手册（行数） | 简体中文 | English | 繁體中文 |
|---|---|---|---|
| RTL8101 家族 —— PCIe 百兆以太网控制器（1497） | [简体中文](rtl8101-family-manual.md) | [English](rtl8101-family-manual.en.md) | [繁體中文](rtl8101-family-manual.zh-Hant.md) |
| RTL8125 家族 —— PCIe 2.5G 多速率控制器（1508） | [简体中文](rtl8125-family-manual.md) | [English](rtl8125-family-manual.en.md) | [繁體中文](rtl8125-family-manual.zh-Hant.md) |
| RTL8168 家族 —— PCIe 千兆以太网控制器（1605） | [简体中文](rtl8168-family-manual.md) | [English](rtl8168-family-manual.en.md) | [繁體中文](rtl8168-family-manual.zh-Hant.md) |

不带后缀的 `.md` 为简体中文、`.en.md` 为英文、`.zh-Hant.md` 为繁体中文，每篇文件顶部均有语言互跳链接。

`references/` 包含 41 个文件：datasheet、寄存器映射、Layout 指南、厂商与 BSD 驱动、PXE/UEFI UNDI、配置工具。

## 三大家族一览

| 家族 | 线速 | 主机总线 | 本包覆盖的主要型号 |
|---|---|---|---|
| RTL8101 | 10/100M | PCIe 1.x x1 | RTL8101E、8102EL、8103EL、8106E |
| RTL8168 | 10/100/1000M | PCIe 1.x x1 | RTL8110S/8169S、8111B/C/D/E/F/G/H、8111E-VL、8411 |
| RTL8125 | 2.5G / 1G / 100M | PCIe 2.x x1 | RTL8125、8125B、8125BG、8126、8127 |

`RTL8139` 是 PCI 而非 PCIe，只作为这套寄存器模型的历史源头出现。

## 每份手册的结构

三份手册共用同一条五段主线，因此可以横向对照着读：

1. **家族定位** —— 这个家族在什么位置，片上集成了什么（MAC + PHY + PCIe
   endpoint），什么留给板级。
2. **型号枚举与后缀区别** —— 所有后缀（`-CG`、`-VB`、`-VL`、`-GR`、`(N)` …）以及
   它们实际改变了什么：封装、PHY 变体、LED 配置、strap 默认值。
3. **通信原理** —— PCIe 链路训练、DMA 描述符环、TX/RX 数据通路；RTL8125 额外讲
   2.5G PHY 的编码（PAM-16 / THP）及其影响。
4. **主机接口与寄存器访问** —— BAR 布局、内存映射寄存器窗口，以及大寄存器空间用的
   间接（index/data）访问机制。
5. **MMIO 寄存器逐项详解** —— 逐个寄存器、逐位讲，带复位值和依赖该字段的驱动行为。

## 参考资料层

`references/` 保持原样不做删改 —— 厂商发布的 datasheet，加上手册交叉核对时用的驱动
源码包：

- **Datasheet / 寄存器映射**：RTL8101E、8102EL、8103EL、8106E、8110S-8169S、
  8111B/8168B 寄存器、8111C、8111E、8111F、8111G、8111H、8125-CG、8125B、
  8125BG、8126 系列 Layout 指南、8139、8168、8169S、8411
- **厂商驱动**：`r8101-1.039.00`、`r8125-9.018.00`、`r8126-10.018.00`、
  `r8127-11.017.02`、`r8168-8.057.00`、`r8168-ring-lib-8.052.01`
- **其他系统 / 固件**：`rtl_bsd_drv_v1102.01`、`RtkUndiDxe`（UEFI UNDI）、
  `rtnicpg`（EEPROM/网卡配置工具）、PG8125、`R8111H_1.017`

## 怎么用

先读目标家族那份手册，再回 `references/` 翻到具体页。这套材料能支撑的典型工作：写
最小驱动或寄存器级初始化序列、排查链路训练与 DMA 卡死、改 strap 引脚、修 EEPROM、
给新板子补 LED/PHY 配置。

## 说明

内容依据公开 datasheet 与厂商驱动源码整理，用于技术研究。引用的源码片段与 datasheet
页面保留其原始版权；这里不是对厂商文档的整篇转载，而是带指向的解析。

## 免责声明

在运行中的网卡上直接写寄存器可能导致 PCIe 链路挂死、EEPROM 损坏，甚至端口彻底不
可用只能重刷。请保留第二条可用网络通路，写之前先导出 EEPROM，并且只在自己承受得起
损失的硬件上操作。
