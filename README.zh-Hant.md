# RTL PHY · 交換器 · USB 乙太網路 · PCIe 乙太網路 研究

## RTL8101 / RTL8125 / RTL8168 —— PCIe 乙太網路控制器家族

[![Type: research notes](https://img.shields.io/badge/Type-研究筆記-2d7dd2.svg)]()
[![Bus: PCI Express](https://img.shields.io/badge/Bus-PCI%20Express-8e6fbf.svg)]()
[![Language: 繁體中文](https://img.shields.io/badge/繁體中文-current-success.svg)](#)
[![Language: 简体中文](https://img.shields.io/badge/简体中文-translation-inactive.svg)](README.zh-Hans.md)
[![Language: English](https://img.shields.io/badge/English-translation-inactive.svg)](README.md)

> **其他語言：**
> [English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

三份 Realtek PCI Express 乙太網路控制器家族的深度手冊：百兆的 RTL8101 系、2.5G 的
RTL8125 系、千兆的 RTL8168 系，外加它們所依據的 datasheet、暫存器映射、Layout
指南與廠商驅動組成的一層原始資料。

這三個家族基本上就是筆電 RJ-45 埠與多數便宜 2.5G PCIe 網卡的底層晶片，所以在路由
器、迷你主機、NAS 主機板上反覆出現。手冊採「暫存器優先」寫法：每個結論都能追到某份
datasheet 的某一頁，或某個驅動原始碼的某一行。

## 目錄內容

三份深度手冊均提供三種語言版本，點擊對應語言即可開啟：

| 手冊（行數） | 簡體中文 | English | 繁體中文 |
|---|---|---|---|
| RTL8101 家族 —— PCIe 百兆乙太網路控制器（1497） | [簡體中文](rtl8101-family-manual.md) | [English](rtl8101-family-manual.en.md) | [繁體中文](rtl8101-family-manual.zh-Hant.md) |
| RTL8125 家族 —— PCIe 2.5G 多速率控制器（1508） | [簡體中文](rtl8125-family-manual.md) | [English](rtl8125-family-manual.en.md) | [繁體中文](rtl8125-family-manual.zh-Hant.md) |
| RTL8168 家族 —— PCIe 千兆乙太網路控制器（1605） | [簡體中文](rtl8168-family-manual.md) | [English](rtl8168-family-manual.en.md) | [繁體中文](rtl8168-family-manual.zh-Hant.md) |

不帶後綴的 `.md` 為簡體中文、`.en.md` 為英文、`.zh-Hant.md` 為繁體中文，每篇檔案頂部均有語言互跳連結。

`references/` 包含 41 個檔案：datasheet、暫存器映射、Layout 指南、廠商與 BSD 驅動、PXE/UEFI UNDI、設定工具。

## 三大家族一覽

| 家族 | 線速 | 主機匯流排 | 本包涵蓋的主要型號 |
|---|---|---|---|
| RTL8101 | 10/100M | PCIe 1.x x1 | RTL8101E、8102EL、8103EL、8106E |
| RTL8168 | 10/100/1000M | PCIe 1.x x1 | RTL8110S/8169S、8111B/C/D/E/F/G/H、8111E-VL、8411 |
| RTL8125 | 2.5G / 1G / 100M | PCIe 2.x x1 | RTL8125、8125B、8125BG、8126、8127 |

`RTL8139` 是 PCI 而非 PCIe，只作為這套暫存器模型的歷史源頭出現。

## 每份手冊的結構

三份手冊共用同一條五段主線，因此可以橫向對照著讀：

1. **家族定位** —— 這個家族在什麼位置，晶片上整合了什麼（MAC + PHY + PCIe
   endpoint），什麼留給板級。
2. **型號列舉與後綴區別** —— 所有後綴（`-CG`、`-VB`、`-VL`、`-GR`、`(N)` …）以及
   它們實際改變了什麼：封裝、PHY 變體、LED 設定、strap 預設值。
3. **通訊原理** —— PCIe 鏈路訓練、DMA 描述符環、TX/RX 資料通路；RTL8125 額外講
   2.5G PHY 的編碼（PAM-16 / THP）及其影響。
4. **主機介面與暫存器存取** —— BAR 佈局、記憶體映射暫存器視窗，以及大暫存器空間用的
   間接（index/data）存取機制。
5. **MMIO 暫存器逐項詳解** —— 逐個暫存器、逐位講，帶重置值和依賴該欄位的驅動行為。

## 參考資料層

`references/` 保持原樣不做刪改 —— 廠商發佈的 datasheet，加上手冊交叉核對時用的驅動
原始碼包：

- **Datasheet / 暫存器映射**：RTL8101E、8102EL、8103EL、8106E、8110S-8169S、
  8111B/8168B 暫存器、8111C、8111E、8111F、8111G、8111H、8125-CG、8125B、
  8125BG、8126 系列 Layout 指南、8139、8168、8169S、8411
- **廠商驅動**：`r8101-1.039.00`、`r8125-9.018.00`、`r8126-10.018.00`、
  `r8127-11.017.02`、`r8168-8.057.00`、`r8168-ring-lib-8.052.01`
- **其他系統／韌體**：`rtl_bsd_drv_v1102.01`、`RtkUndiDxe`（UEFI UNDI）、
  `rtnicpg`（EEPROM／網卡設定工具）、PG8125、`R8111H_1.017`

## 怎麼用

先讀目標家族那份手冊，再回 `references/` 翻到具體頁。這套材料能支撐的典型工作：寫
最小驅動或暫存器級初始化序列、排查鏈路訓練與 DMA 卡死、改 strap 腳位、修 EEPROM、
給新板子補 LED／PHY 設定。

## 說明

內容依據公開 datasheet 與廠商驅動原始碼整理，用於技術研究。引用的原始碼片段與
datasheet 頁面保留其原始著作權；這裡不是對廠商文件的整篇轉載，而是帶指向的解析。

## 免責聲明

在運行中的網卡上直接寫暫存器可能導致 PCIe 鏈路掛死、EEPROM 損毀，甚至連接埠徹底
不可用只能重刷。請保留第二條可用網路通路，寫之前先匯出 EEPROM，並且只在自己承受得
起損失的硬體上操作。
