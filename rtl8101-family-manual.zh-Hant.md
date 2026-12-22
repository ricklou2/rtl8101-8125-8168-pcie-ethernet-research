> [English](rtl8101-family-manual.en.md) · [简体中文](rtl8101-family-manual.md) · [**繁體中文**](rtl8101-family-manual.zh-Hant.md)

# RTL8101 家族深度技術手冊：PCI Express 100M乙太網路控制器（增強版）

> 本手冊對標 RTL815x 深度手冊的完善程度，系統講解 Realtek **RTL8101 家族**（PCI Express 10/100M 整合乙太網路控制器）的型號列舉、通訊原理、主機介面、暫存器逐項詳解（含公開/私有/隱藏標記、位段與程式碼舉例）、描述符、PHY 多套訪問通道、硬體卸載、自檢/回路測試、EEPROM/OTP、MCU 補丁，以及完整的 Linux 除錯方法。
>
> 依據：Realtek 官方 **RTL8101E-GR Datasheet Rev1.1**（28 頁）、官方 Linux 驅動 **r8101 v1.039.00** 原始碼（r8101_n.c / r8101.h / rtltool.c / rtl_eeprom.h）。

---

## 目錄

- 一、家族定位與單晶片整合
- 二、型號列舉與字尾區別（20 個設定方法）
- 三、通訊原理：PCIe 鏈路、DMA 與乙太網路資料通路
- 四、主機介面與暫存器訪問機制（MMIO + 多套間接通道）
- 五、MMIO 暫存器逐項詳解（分組，含位段與程式碼舉例）
- 六、DMA 描述符逐位詳解
- 七、PHY 暫存器：標準 MII 與私有頁
- 八、ERI / OCP 私有與隱藏暫存器位址全表
- 九、硬體卸載（Offload）逐項
- 十、自檢、回路與線纜測試
- 十一、EEPROM / OTP / MCU 補丁
- 十二、電源管理與 WOL
- 十三、Linux 除錯方法大全（rtltool / ethtool / ftrace / 動態除錯 / 抓包）

---

## 一、家族定位與單晶片整合

### 1.1 它是什麼

RTL8101 家族是 Realtek 面向**主機板板載、筆記本、嵌入式、工控**的100M乙太網路單晶片控制器。一顆晶晶片內整合了完整乙太網路資料通路所需的全部模組：

| 模組 | 作用 |
|---|---|
| 10/100 MAC | 幀定界、位址過濾、CRC、VLAN、LSO、流控 |
| PCI Express 匯流排控制器 + PCIe PHY | 主機列舉、設定空間、MSI、電源管理、差分收發 |
| 匯流排主控 DMA 引擎 | 主動讀寫主機記憶體，搬運描述符與資料 |
| 10/100 乙太網路 PHY（DSP + AFE） | 編解碼、均衡、回聲/串擾消除、時脈恢復、自動協商 |
| 嵌入式記憶體（晶片內收發緩衝） | 吸收主機與網線之間的速率差、突發與抖動 |
| 序列 EEPROM 介面 / 後期 OTP | 儲存 MAC、設定預設值 |
| GPIO / LED / MCU 介面 | 指示燈、通用 IO、管理與除錯 |

### 1.2 關鍵規格

| 專案 | 規格 |
|---|---|
| 主機匯流排 | PCI Express **1.0a**，x1（一對傳送 + 一對接收差分） |
| 乙太網路速率 | 10 / 100 Mbps，全/半雙工 |
| 典型封裝 | 64-pin QFN（RTL8101E-GR） |
| 中斷 | INTx + MSI（驅動特性位預留 MSI-X） |
| 設定儲存 | 93C46 / 93C56 序列 EEPROM；後期 OTP |
| 暫存器空間 | MMIO 256 位元組（0x00~0xF8） |
| 描述符 | 16 位元組緊湊格式，ring 預設 256（32~1024） |
| 硬體能力 | 校驗和、VLAN、SG、TSO、流控、WOL |

### 1.3 與 USB 網絡卡（RTL8152/8153）的本質差異

| 對比維度 | RTL8101（PCIe） | RTL8152（USB 2.0 100M） |
|---|---|---|
| 主機匯流排 | PCI Express | USB |
| 暫存器訪問 | 直接 MMIO（`ioread32/iowrite32`） | EP0 vendor 控制傳輸封裝 |
| 資料搬運 | 晶片做匯流排主控 DMA，直接讀寫主機記憶體 | USB 端點 + 晶片內 FIFO |
| 描述符位置 | 主機記憶體中的描述符環 | 幀內描述符 + 聚合緩衝 |
| 自治核心 | 以 MAC/PHY 硬體為主，部分型號有 MCU 介面 | 8051 相容 MCU 執行韌體 |
| 中斷 | MSI / INTx | USB 傳輸完成回撥 |
| 初始化握手 | 復位 + 暫存器直配，無韌體載入 | OOB 握手 + AUTOLOAD_DONE + 韌體 |

**一句話**：PCIe 網絡卡把"控制平面"和"資料平面"都做成記憶體對映的硬體暫存器與 DMA，CPU 可直接、低延遲地訪問；USB 網絡卡則把一切封裝進 USB 傳輸，需要 MCU 韌體參與。

---

## 二、型號列舉與字尾區別

### 2.1 一個 PCI ID，20 種設定方法

整個家族在 PCI 設定空間只使用**一個裝置 ID（0x8136）**。驅動透過讀取 `TxConfig`（MMIO 偏移 0x40）中的版本欄位，把晶片區分成 **20 個設定方法（CFG_METHOD_1~20）**，再對映到市場型號。

版本欄位由兩部分組成：

```c
reg     = TxConfig & 0x7C800000;   /* 版本組：硬體系列 */
ICVerID = TxConfig & 0x00700000;   /* IC 版本 ID：矽步進 */
```

### 2.2 設定方法與市場型號全表（rtl_chip_info[]）

| 設定方法 | 市場型號 | RxConfigMask | 說明 |
|---|---|---|---|
| CFG 1 | RTL8101E | 0xFF7E1880 | 初代 |
| CFG 2 | RTL8101E | 0xFF7E1880 | 步進 |
| CFG 3 | RTL8101E | 0xFF7E1880 | 步進 |
| CFG 4 | RTL8102E | 0xFF7E1880 | 8102E |
| CFG 5 | RTL8102E | 0xFF7E1880 | 步進 |
| CFG 6 | RTL8103E | 0xFF7E1880 | 8103E |
| CFG 7 | RTL8103E | 0xFF7E1880 | 步進 |
| CFG 8 | RTL8103E | 0xFF7E1880 | 步進 |
| CFG 9 | RTL8401 | 0xFF7E1880 | 8401 |
| CFG 10 | RTL8105E | 0xFF7E1880 | 8105E |
| CFG 11 | RTL8105E | 0xFF7E1880 | 步進 |
| CFG 12 | RTL8105E | 0xFF7E1880 | 步進 |
| CFG 13 | RTL8105E | 0xFF7E1880 | 步進 |
| CFG 14 | RTL8402 | 0xFF7E1880 | 8402 |
| CFG 15 | RTL8106E | 0xFF7E1880 | 8106E |
| CFG 16 | RTL8106E | 0xFF7E1880 | 步進 |
| CFG 17 | RTL8106EUS | 0xFF7E5880 | US 特殊設定 |
| CFG 18 | RTL8107E | 0xFF7E5880 | 8107E |
| CFG 19 | RTL8107E | 0xFF7E5880 | 步進 |
| CFG 20 | RTL8107E | 0xFF7E5880 | 需 OCP 0xD006 二次確認 |
| DEFAULT(0xFF) | Unknown | 0xFF7E5880 | 未知，按 8101E 兜底 |

### 2.3 版本組與設定方法的硬體對映（rtl8101_get_mac_version）

| 版本組 reg | ICVerID | 設定方法 |
|---|---|---|
| 0x34000000 | 0x000 / 0x020 / 0x03000000 | 1 / 2 / 3 |
| 0x34800000、0x24800000 | 0x001/002/004/005/00600000 | 4 / 5 / 6 / 7 / 8 |
| 0x24000000 | — | 9 |
| 0x2C000000 | 0x000/001/00200000 | 10 |
| 0x40800000 | 0x001/002/003/00400000 | 11 / 12 / 13 / 13 |
| 0x44000000 | — | 14 |
| 0x44800000 | 0x000 / 0x00100000 | 15 / 16 |
| 0x50800000 | 0x00100000 | 17 |
| 0x54000000 | 0x000 / 0x00100000 | 18 / 19（滿足 0xD006 條件升級 20） |

### 2.4 字尾命名規律

- **數字主幹**（8101/8102/8103/8105/8106/8107）：系列代際，數字越大越新。
- **E 字尾**：Enhanced 修訂，主流出貨型號。
- **US 字尾**（8106EUS）：特定供電/區域設定，RxConfigMask 不同（0xFF7E5880）。
- **RTL8401/8402**：同家族差異化命名。
- 同一型號下多個 CFG 對應**矽步進**，由 ICVerID 區分，軟體用 RxConfigMask 統一相容。

---

## 三、通訊原理：PCIe 鏈路、DMA 與乙太網路資料通路

### 3.1 整體模組框圖

```
   PCI Express 插槽
 ┌──────────────────────────────┐
 │ HSON/HSOp 傳送差分            │
 │ HSIN/HSIP 接收差分            │
 │ REFCLK_P/N 100MHz 參考時脈    │
 └──────────────┬───────────────┘
                ▼
 ┌──────────────────────────────┐
 │  PCIe 控制器 + PCIe PHY       │  鏈路訓練/列舉/電源管理/MSI
 │  8b/10b、LFSR 擾碼、差分驅動  │
 ├──────────────────────────────┤
 │  匯流排主控 DMA 引擎            │  直接讀寫主機記憶體描述符環/緩衝
 ├──────────────────────────────┤
 │  晶片內收發緩衝（embedded mem） │  吸收速率差/突發
 ├──────────────────────────────┤
 │  乙太網路 MAC：過濾/CRC/VLAN/   │
 │  LSO/流控                     │
 ├──────────────────────────────┤
 │  10/100 PHY（DSP + AFE）      │  均衡/串擾/回聲消除/CDR
 └──────────────┬───────────────┘
                ▼ MDI 差分（經變壓器）→ RJ45
 ┌──────────────────────────────┐
 │ EEPROM(93C46/56) 或 OTP；GPIO │
 └──────────────────────────────┘
```

### 3.2 PCIe 鏈路工作原理

- **上電鏈路訓練**：PCIe 控制器自動完成鏈路訓練、寬度協商、極性反轉、時脈補償。
- **物理編碼**：資料經 8b/10b 編碼（嵌入時脈、保證 DC 平衡），再用 LFSR 擾碼降低電氣諧振與 EMI。
- **設定空間**：提供 BAR（記憶體對映基址）、電源管理能力、MSI 能力、VPD 等。
- **差分訊號**：低電壓差分（HSON/HSOp、HSIN/HSIP）抗共模干擾，100MHz 參考時脈。

### 3.3 傳送方向（主機 → 網線）

```
協議棧 sk_buff
  ▼ 驅動在 TX ring 取描述符，填緩衝實體位址/長度/offload 位
PCIe 匯流排主控 DMA：晶片主動讀描述符，再 DMA 讀資料緩衝
  ▼
晶片內傳送緩衝 → MAC（前導/CRC，或 VLAN/LSO/校驗和）
  ▼
PHY 編碼調製驅動 → MDI → 變壓器 → RJ45
```

### 3.4 接收方向（網線 → 主機）

```
PHY 接收解碼 → MAC 過濾/CRC
  ▼
晶片內接收緩衝
  ▼ 晶片按 RX ring 找到主機預先 post 的接收緩衝
PCIe 匯流排主控 DMA：把幀寫入主機記憶體，回寫描述符狀態（Own/長度/錯誤）
  ▼ 觸發 MSI/INTx
驅動讀描述符，封裝 sk_buff 上交協議棧
```

### 3.5 為什麼用描述符環

描述符環是一段**主機記憶體中的環形陣列**，每個描述符描述一個資料緩衝（實體位址 + 長度 + 控制位）。晶片與主機透過 `DescOwn` 位交接所有權，無需每個包都做暫存器握手，可批次 post、批次回收，配合 NAPI 降低中斷頻率，是高效能網絡卡的標準設計。

---

## 四、主機介面與暫存器訪問機制

### 4.1 MMIO 直接訪問

驅動在 probe 時把 BAR 對映到核心虛擬位址，之後用 `ioread8/16/32`、`iowrite8/16/32` 直接讀寫暫存器。驅動封裝了宏：

```c
#define RTL_R8(tp, reg)   ioread8((tp)->mmio_addr + (reg))
#define RTL_R16(tp, reg)  ioread16((tp)->mmio_addr + (reg))
#define RTL_R32(tp, reg)  ioread32((tp)->mmio_addr + (reg))
#define RTL_W8(tp, reg, val)  iowrite8((val), (tp)->mmio_addr + (reg))
#define RTL_W16(tp, reg, val) iowrite16((val), (tp)->mmio_addr + (reg))
#define RTL_W32(tp, reg, val) iowrite32((val), (tp)->mmio_addr + (reg))
```

### 4.2 六套 PHY / 私有空間訪問通道

| 通道 | 暫存器 | 訪問方式 | 用途 |
|---|---|---|---|
| MDIO（xmii） | PHYAR/PHYIO，標準 Clause 22 | `rtl8101_mdio_read/write` | 標準 PHY 暫存器 |
| PHYAR | MMIO 0x60 | Flag=0x80000000，reg 移位 16 | 通用 PHY 訪問 |
| PHYIO | MMIO 0xF8 | 同 PHYAR 格式 | PHY IO 訪問 |
| EPHYAR | MMIO 0x80 | 擴充 PHY，reg 移位 16 | 擴充 PHY 暫存器 |
| CSI | CSIAR 0x68 / CSIDR 0x64 | Flag + ByteEn 移位 12，位址掩碼 0xFFF | PCI 設定空間間接 |
| ERI | ERIAR 0x74 / ERIDR 0x70 | 4 位元組對齊，Type 移位 16 | 擴充暫存器（ExGMAC/MSIX/ASF） |
| OCP | OCPAR 0xB4 / OCPDR 0xB0 | GPHY 命令 0x8000F060/0x0000F060 | OCP/GPHY 私有訪問 |

### 4.3 PHYAR 訪問時序

```c
/* 寫 PHY 暫存器：置 Flag + reg<<16 + data */
RTL_W32(tp, PHYAR, PHYAR_Write | (reg << PHYAR_Reg_shift) | (data & PHYAR_Data_Mask));
/* 輪詢 Flag 清零表示完成 */
while (RTL_R32(tp, PHYAR) & PHYAR_Flag) udelay(10);
```

### 4.4 ERI 型別與位元組使能

```c
ERIAR_ExGMAC = 0;   /* 通用擴充 MAC */
ERIAR_MSIX   = 1;   /* MSI-X 表 */
ERIAR_ASF    = 2;   /* ASF 管理 */
/* Type 移位 16，ByteEn 移位 12，位址需 4 位元組對齊 */
```

---

## 五、MMIO 暫存器逐項詳解

> 暫存器空間 256 位元組。下列逐項給出位址、名稱、**[公開]/[私有]/[隱藏]** 屬性、位段與可直接套用的程式碼。屬性含義：[公開] = datasheet 明確記錄；[私有] = 僅驅動/內部使用；[隱藏] = 除錯/測試用途，正常軟體不觸碰。

### G1 MAC 位址與多播過濾

#### `0x00` MAC0　[公開]

- **域**：MAC　**訪問寬度**：dword　**屬性**：公開
- **功能**：硬體 MAC 位址低 4 位元組（IDR0~IDR3）。

**操作舉例**

```c
u32 idr0 = RTL_R32(tp, MAC0);
RTL_W32(tp, MAC0, *(u32 *)(sa->sa_data));
```

#### `0x04` MAC4　[公開]

- **域**：MAC　**訪問寬度**：word　**屬性**：公開
- **功能**：硬體 MAC 位址高 2 位元組（IDR4~IDR5），執行時改 MAC 斷電恢復 EEPROM/OTP 預設。

**操作舉例**

```c
u16 idr4 = RTL_R16(tp, MAC4);
RTL_W16(tp, MAC4, *(u16 *)(sa->sa_data + 4));
```

#### `0x08` MAR0　[公開]

- **域**：MAC　**訪問寬度**：dword　**屬性**：公開
- **功能**：多播過濾表起始，8 位元組（MAR0~MAR7）組成 64 位雜湊點陣圖，CRC 雜湊命中對應位則接收多播。

**操作舉例**

```c
RTL_W32(tp, MAR0, 0xFFFFFFFF);
RTL_W32(tp, MAR0 + 4, 0xFFFFFFFF);
```

### G2 計數器與 LED

#### `0x10` CounterAddrLow　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：Tally 計數器主機實體位址低 32 位，晶片 DMA 持續更新。

**操作舉例**

```c
RTL_W32(tp, CounterAddrLow, (tp->tally_paddr & DMA_BIT_MASK(32)) | CounterReset);
```

#### `0x14` CounterAddrHigh　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：Tally 計數器主機實體位址高 32 位。

**操作舉例**

```c
RTL_W32(tp, CounterAddrHigh, (u64)tp->tally_paddr >> 32);
```

#### `0x18` CustomLED　[私有]

- **域**：MAC　**訪問寬度**：dword　**屬性**：私有
- **功能**：自定義 LED 行為，配合 Config1 的 LEDS 位選擇 LED 模式。

**操作舉例**

```c
u32 led = RTL_R32(tp, CustomLED);
RTL_W32(tp, CustomLED, led | LED_BLINK_SLOW);
```

### G3 描述符環基址

#### `0x20` TxDescStartAddrLow　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：普通優先順序 TX 環（NPQ）物理基址低 32 位，需 256 位元組對齊。

**操作舉例**

```c
RTL_W32(tp, TxDescStartAddrLow, tp->TxDescPhyAddr & DMA_BIT_MASK(32));
```

#### `0x24` TxDescStartAddrHigh　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：普通 TX 環基址高 32 位。

**操作舉例**

```c
RTL_W32(tp, TxDescStartAddrHigh, (u64)tp->TxDescPhyAddr >> 32);
```

#### `0x28` TxHDescStartAddrLow　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：高優先順序 TX 環（HPQ）基址低 32 位，用於管理/優先流量。

**操作舉例**

```c
RTL_W32(tp, TxHDescStartAddrLow, tp->TxHDescPhyAddr & DMA_BIT_MASK(32));
```

#### `0x2C` TxHDescStartAddrHigh　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：高優先順序 TX 環基址高 32 位。

**操作舉例**

```c
RTL_W32(tp, TxHDescStartAddrHigh, (u64)tp->TxHDescPhyAddr >> 32);
```

#### `0xE4` RxDescAddrLow　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：RX 環物理基址低 32 位。

**操作舉例**

```c
RTL_W32(tp, RxDescAddrLow, tp->RxDescPhyAddr & DMA_BIT_MASK(32));
```

#### `0xE8` RxDescAddrHigh　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：RX 環基址高 32 位。

**操作舉例**

```c
RTL_W32(tp, RxDescAddrHigh, (u64)tp->RxDescPhyAddr >> 32);
```

### G4 命令與早期接收狀態

#### `0x36` ERSR　[公開]

- **域**：MAC　**訪問寬度**：byte　**屬性**：公開
- **功能**：早期接收狀態（Early Rx Status），反映接收 FIFO/早期資料狀態。

**操作舉例**

```c
u8 ersr = RTL_R8(tp, ERSR);
```

#### `0x37` ChipCmd　[公開]

- **域**：命令　**訪問寬度**：byte　**屬性**：公開
- **功能**：命令暫存器，控制復位、收發使能、停止。

| 位段 | 值 | 含義 |
|---|---|---|
| StopReq | 0x80 | 停止請求 |
| CmdReset | 0x10 | 軟體復位 |
| CmdRxEnb | 0x08 | 接收使能 |
| CmdTxEnb | 0x04 | 傳送使能 |
| RxBufEmpty | 0x01 | 接收緩衝空 |

**操作舉例**

```c
RTL_W8(tp, ChipCmd, CmdReset);
RTL_W8(tp, ChipCmd, CmdTxEnb | CmdRxEnb);
u8 cmd = RTL_R8(tp, ChipCmd);
```

#### `0x38` TxPoll　[公開]

- **域**：命令　**訪問寬度**：byte　**屬性**：公開
- **功能**：傳送優先順序輪詢，寫 HPQ/NPQ 位通知晶片立即輪詢對應 TX 環。

| 位段 | 值 | 含義 |
|---|---|---|
| HPQ | 0x80 | 輪詢高優先順序佇列 |
| NPQ | 0x40 | 輪詢普通佇列 |
| FSWInt | 0x01 | 強制軟體中斷 |

**操作舉例**

```c
RTL_W8(tp, TxPoll, NPQ);
```

### G5 中斷遮蔽與狀態

#### `0x3C` IntrMask　[公開]

- **域**：中斷　**訪問寬度**：word　**屬性**：公開
- **功能**：中斷遮蔽，1 表示允許對應中斷。

**操作舉例**

```c
RTL_W16(tp, IntrMask, 0);
RTL_W16(tp, IntrMask, RxOK | TxOK | LinkChg | RxFIFOOver);
```

#### `0x3E` IntrStatus　[公開]

- **域**：中斷　**訪問寬度**：word　**屬性**：公開
- **功能**：中斷狀態，寫 1 清對應位。

| 位段 | 值 | 含義 |
|---|---|---|
| SYSErr | 0x8000 | 系統錯誤 |
| PCSTimeout | 0x4000 | PCS 超時 |
| SWInt | 0x0100 | 軟體中斷 |
| TxDescUnavail | 0x0080 | TX 描述符不可用 |
| RxFIFOOver | 0x0040 | RX FIFO 溢位 |
| LinkChg | 0x0020 | 鏈路變化 |
| RxDescUnavail | 0x0010 | RX 描述符不可用 |
| TxErr/TxOK/RxErr/RxOK | 0x0008/4/2/1 | 傳送/接收事件 |

**操作舉例**

```c
u16 status = RTL_R16(tp, IntrStatus);
RTL_W16(tp, IntrStatus, status);
```

### G6 傳送/接收設定與定時器

#### `0x40` TxConfig　[公開]

- **域**：設定　**訪問寬度**：dword　**屬性**：公開
- **功能**：傳送設定，同時承載版本識別欄位。

| 位段 | 名稱 | 含義 |
|---|---|---|
| 31~26（0x7C800000） | 版本組 | 型號識別 |
| 23（位24） | TxInterFrameGapShift | 幀間隔 |
| 17 | TxMACLoopBack | MAC 回路（測試） |
| 10~8（TxDMAShift=8） | TX DMA 突發 | DMA burst 0~7 |
| 22~20（0x00700000） | ICVerID | 矽步進 |

**操作舉例**

```c
u32 txcfg = RTL_R32(tp, TxConfig);
u32 reg = txcfg & 0x7C800000;
RTL_W32(tp, TxConfig, (txcfg & ~(0x7 << TxDMAShift)) | (burst << TxDMAShift));
```

#### `0x44` RxConfig　[公開]

- **域**：設定　**訪問寬度**：dword　**屬性**：公開
- **功能**：接收設定，含 DMA 突發、9356 選擇。

| 位段 | 名稱 | 含義 |
|---|---|---|
| 15 | RxCfg_128_int_en | 128 中斷使能 |
| 8 | RxCfgDMAShift | RX DMA 突發 |
| 6 | RxCfg_9356SEL | 9356 EEPROM 選擇 |

**操作舉例**

```c
RTL_W32(tp, RxConfig, RX_DMA_BURST | RxCfg_128_int_en);
```

#### `0x48` TCTR　[公開]

- **域**：定時器　**訪問寬度**：dword　**屬性**：公開
- **功能**：定時器計數（Timer Counter），配合定時中斷產生週期中斷。

**操作舉例**

```c
u32 tctr = RTL_R32(tp, TCTR);
```

### G7 EEPROM 控制與 Config0~5

#### `0x50` Cfg9346　[公開]

- **域**：EEPROM　**訪問寬度**：byte　**屬性**：公開
- **功能**：9346 EEPROM 控制/狀態，也用於 bit-bang；EEM1/EEM0=位7/6，EECS/EESK/EEDI/EEDO=位3/2/1/0。

**操作舉例**

```c
RTL_W8(tp, Cfg9346, Cfg9346_Unlock);
RTL_W8(tp, Cfg9346, Cfg9346_Lock);
```

#### `0x51` Config0　[公開]

- **域**：設定　**訪問寬度**：byte　**屬性**：公開
- **功能**：基礎設定。

**操作舉例**

```c
u8 cfg0 = RTL_R8(tp, Config0);
```

#### `0x52` Config1　[公開]

- **域**：設定　**訪問寬度**：byte　**屬性**：公開
- **功能**：LEDS1/LEDS0=位7/6、Speed_down=位4、MEMMAP=位3、IOMAP=位2、VPD=位1、PMEnable=位0。

**操作舉例**

```c
RTL_W8(tp, Config1, (RTL_R8(tp, Config1) & ~0xC0) | LED_MODE_1);
```

#### `0x53` Config2　[私有]

- **域**：設定　**訪問寬度**：byte　**屬性**：私有
- **功能**：電源狀態控制。

**操作舉例**

```c
RTL_W8(tp, Config2, RTL_R8(tp, Config2) | PMSTS_En);
```

#### `0x54` Config3　[公開]

- **域**：設定　**訪問寬度**：byte　**屬性**：公開
- **功能**：MagicPacket=位5、LinkUp=位4（WOL 觸發）。

**操作舉例**

```c
RTL_W8(tp, Config3, RTL_R8(tp, Config3) | MagicPacket);
```

#### `0x55` Config4　[公開]

- **域**：設定　**訪問寬度**：byte　**屬性**：公開
- **功能**：LANWake 等喚醒設定。

**操作舉例**

```c
RTL_W8(tp, Config4, RTL_R8(tp, Config4) | LANWake);
```

#### `0x56` Config5　[公開]

- **域**：設定　**訪問寬度**：byte　**屬性**：公開
- **功能**：BWF/MWF/UWF=位6/5/4、ECRCEN=位3、Jumbo_En=位2、LanWake=位1、PMEStatus=位0。

**操作舉例**

```c
RTL_W8(tp, Config5, RTL_R8(tp, Config5) | Jumbo_En);
```

#### `0x57` TDFNR　[私有]

- **域**：設定　**訪問寬度**：byte　**屬性**：私有
- **功能**：傳送描述符/FIFO 控制（Transmit Descriptor/FIFO）。

**操作舉例**

```c
u8 tdfnr = RTL_R8(tp, TDFNR);
```

### G8 定時中斷

#### `0x58` TimeInt0　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：定時中斷 0，寫計數週期，到點產生中斷，用於輪詢鏈路/看門狗/無中斷。

**操作舉例**

```c
RTL_W32(tp, TimeInt0, period);
```

#### `0x5C` TimeInt1　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：定時中斷 1。

**操作舉例**

```c
RTL_W32(tp, TimeInt1, period1);
```

#### `0x8C` TimeInt2　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：定時中斷 2。

**操作舉例**

```c
RTL_W32(tp, TimeInt2, period2);
```

#### `0xF4` TimeInt3　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：定時中斷 3。

**操作舉例**

```c
RTL_W32(tp, TimeInt3, period3);
```

### G9 PHY 訪問與狀態

#### `0x60` PHYAR　[公開]

- **域**：PHY　**訪問寬度**：dword　**屬性**：公開
- **功能**：PHY 訪問，Flag=0x80000000、reg 移位16（掩碼0x1F）、data 掩碼0xFFFF。

**操作舉例**

```c
RTL_W32(tp, PHYAR, PHYAR_Write | (reg << 16) | data);
while (RTL_R32(tp, PHYAR) & 0x80000000) udelay(10);
```

#### `0x6C` PHYstatus　[公開]

- **域**：PHY　**訪問寬度**：byte　**屬性**：公開
- **功能**：PHY 狀態（只讀）。

| 位段 | 值 | 含義 |
|---|---|---|
| PowerSaveStatus | 0x80 | 節能狀態 |
| TxFlowCtrl/RxFlowCtrl | 0x40/0x20 | 流控 |
| _100bps/_10bps | 0x08/0x04 | 100M/十兆 |
| LinkStatus | 0x02 | 鏈路 |
| FullDup | 0x01 | 全雙工 |

**操作舉例**

```c
u8 phy = RTL_R8(tp, PHYstatus);
bool link = phy & LinkStatus;
bool fd = phy & FullDup;
```

#### `0x80` EPHYAR　[公開]

- **域**：PHY　**訪問寬度**：dword　**屬性**：公開
- **功能**：擴充 PHY 訪問，格式同 PHYAR，訪問擴充 PHY 頁。

**操作舉例**

```c
RTL_W32(tp, EPHYAR, 0x80000000 | (reg << 16) | data);
```

#### `0xF8` PHYIO　[公開]

- **域**：PHY　**訪問寬度**：dword　**屬性**：公開
- **功能**：PHY IO 訪問，格式同 PHYAR。

**操作舉例**

```c
RTL_W32(tp, PHYIO, 0x80000000 | (reg << 16) | data);
```

### G10 間接訪問通道

#### `0x64` CSIDR　[私有]

- **域**：設定　**訪問寬度**：dword　**屬性**：私有
- **功能**：PCI 設定空間間接資料。

**操作舉例**

```c
u32 csi = RTL_R32(tp, CSIDR);
```

#### `0x68` CSIAR　[私有]

- **域**：設定　**訪問寬度**：dword　**屬性**：私有
- **功能**：PCI 設定間接位址，Flag=0x80000000、ByteEn 移位12（掩碼0x0F）、位址掩碼0xFFF。

**操作舉例**

```c
RTL_W32(tp, CSIAR, 0x80000000 | (0xF << 12) | (offset & 0xFFF));
```

#### `0x70` ERIDR　[私有]

- **域**：擴充　**訪問寬度**：dword　**屬性**：私有
- **功能**：擴充暫存器間接資料。

**操作舉例**

```c
u32 eri = RTL_R32(tp, ERIDR);
```

#### `0x74` ERIAR　[私有]

- **域**：擴充　**訪問寬度**：dword　**屬性**：私有
- **功能**：擴充暫存器間接位址，位址4位元組對齊，Type（ExGMAC/MSIX/ASF）移位16，ByteEn 移位12。

**操作舉例**

```c
RTL_W32(tp, ERIAR, 0x80000000 | (ERIAR_ExGMAC << 16) | (0xF << 12) | (offset & 0xFFF));
```

### G11 隱藏除錯、電源與 GPIO

#### `0x6D` MACDBG　[隱藏]

- **域**：除錯　**訪問寬度**：byte　**屬性**：隱藏
- **功能**：MAC 除錯，配合 CPlusCmd 的 Macdbgo_oe/Macdbgo_sel 選擇內部除錯訊號引出，用於廠內 bring-up。

**操作舉例**

```c
u8 dbg = RTL_R8(tp, MACDBG);
```

#### `0x6E` GPIO　[私有]

- **域**：GPIO　**訪問寬度**：byte　**屬性**：私有
- **功能**：通用 IO，GPIO_en=位0，可控制外部器件（LAN 禁用、電源使能）。

**操作舉例**

```c
RTL_W8(tp, GPIO, RTL_R8(tp, GPIO) | GPIO_en);
```

#### `0x6F` PMCH　[私有]

- **域**：電源　**訪問寬度**：byte　**屬性**：私有
- **功能**：電源管理通道（Power Management Channel），配合電源模式切換。

**操作舉例**

```c
u8 pmch = RTL_R8(tp, PMCH);
```

#### `0xD1` DBG_reg　[隱藏]

- **域**：除錯　**訪問寬度**：dword　**屬性**：隱藏
- **功能**：內部測試/觀測點。

**操作舉例**

```c
u32 dbg = RTL_R32(tp, DBG_reg);
```

#### `0xD3` MCUCmd_reg　[隱藏]

- **域**：MCU　**訪問寬度**：dword　**屬性**：隱藏
- **功能**：MCU 命令/狀態，Now_is_oob=位7、Txfifo_empty=位5、Rxfifo_empty=位4，用於與晶片內管理/MCU 互動。

**操作舉例**

```c
u32 mcu = RTL_R32(tp, MCUCmd_reg);
```

#### `0xDA` RxMaxSize　[公開]

- **域**：MAC　**訪問寬度**：word　**屬性**：公開
- **功能**：接收最大幀尺寸，配合 MTU/Jumbo 設定。

**操作舉例**

```c
RTL_W16(tp, RxMaxSize, size);
```

### G12 OCP 暫存器

#### `0xB0` OCPDR/MACOCP　[私有]

- **域**：OCP　**訪問寬度**：dword　**屬性**：私有
- **功能**：OCP 資料暫存器，承載 OCP 讀寫資料。

**操作舉例**

```c
u32 val = RTL_R32(tp, OCPDR);
RTL_W32(tp, OCPDR, data);
```

#### `0xB4` OCPAR/SecMAC0　[私有]

- **域**：OCP　**訪問寬度**：dword　**屬性**：私有
- **功能**：OCP 位址暫存器（複用第二 MAC 低字），發起 OCP/GPHY 訪問。GPHY 寫命令 0x8000F060、讀命令 0x0000F060。

**操作舉例**

```c
RTL_W32(tp, OCPAR, 0x8000F060 | (addr << 16));
RTL_W32(tp, OCPDR, data);
```

#### `0xB8` PHYOCP/SecMAC4　[私有]

- **域**：OCP　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY OCP（複用第二 MAC 高字），標準 PHY 基頁 0x0A40。

**操作舉例**

```c
u32 phyocp = RTL_R32(tp, PHYOCP);
RTL_W32(tp, PHYOCP, (gphy_reg << 16) | gphy_data);
```

### G13 命令增強、中斷緩解與 MTPS

#### `0xE0` CPlusCmd　[公開]

- **域**：命令　**訪問寬度**：dword　**屬性**：公開
- **功能**：命令增強，集中控制校驗、VLAN、流控、ASF。

| 位段 | 名稱 | 含義 |
|---|---|---|
| 15 | EnableBist | 內建自測 |
| 14 | Macdbgo_oe | 除錯輸出使能 |
| 13 | Normal_mode | 正常模式 |
| 12~10 | Force_halfdup/rxflow/txflow | 強制半雙工/流控 |
| 9 | Cxpl_dbg_sel | 除錯選擇 |
| 8 | ASF | ASF 使能 |
| 7 | PktCntrDisable | 禁包計數 |
| 6 | RxVlan | RX VLAN 剝離 |
| 5 | RxChkSum | RX 校驗 |
| 4 | PCIDAC | 64 位定址 |
| 4~2 | Macdbgo_sel | 除錯訊號選擇 |

**操作舉例**

```c
RTL_W32(tp, CPlusCmd, RTL_R32(tp, CPlusCmd) | RxChkSum | RxVlan);
```

#### `0xE2` IntrMitigate　[私有]

- **域**：中斷　**訪問寬度**：word　**屬性**：私有
- **功能**：中斷緩解，合併中斷/調節中斷頻率，降低 CPU 佔用。

**操作舉例**

```c
RTL_W16(tp, IntrMitigate, mitigation);
```

#### `0xEC` MTPS　[公開]

- **域**：MAC　**訪問寬度**：byte　**屬性**：公開
- **功能**：最大傳送包大小（Maximum Transmit Packet Size），配合分段/Jumbo。

**操作舉例**

```c
RTL_W8(tp, MTPS, MTPS_JUMBO);
```

---

## 六、DMA 描述符逐位詳解

### 6.1 描述符結構（16 位元組）

```c
struct TxDesc { u32 opts1; u32 opts2; u64 addr; };
struct RxDesc { u32 opts1; u32 opts2; u64 addr; };
```

- `addr`：資料緩衝的 64 位 DMA 實體位址；
- `opts1/opts2`：控制與狀態位。

### 6.2 通用位（所有權與分片）

| 位 | 名稱 | 含義 |
|---|---|---|
| 31 | DescOwn | 1=網絡卡所有，0=主機所有 |
| 30 | RingEnd | 環結尾（迴繞） |
| 29 | FirstFrag | 第一分片 |
| 28 | LastFrag | 最後分片 |

### 6.3 傳送描述符 opts1 位段

| 位 | 名稱 | 含義 |
|---|---|---|
| 27 | LargeSend | TSO 大段傳送 |
| 26 | GiantSendv4 | IPv4 GSO |
| 25 | GiantSendv6 | IPv6 GSO |
| 18 | TxIPCS | IP 校驗和 |
| 17 | TxUDPCS / TxVlanTag | UDP 校驗和 / VLAN 標籤 |
| 16 | TxTCPCS | TCP 校驗和 |
| 16~26 | MSSShift=16，Mask=0x7FF | 11 位 MSS |

### 6.4 傳送描述符 opts2（RTL8102E 風格）

| 位 | 名稱 | 含義 |
|---|---|---|
| 31 | TxUDPCS_C | UDP 校驗 |
| 30 | TxTCPCS_C | TCP 校驗 |
| 29 | TxIPCS_C | IP 校驗 |
| 28 | TxIPV6F_C | IPv6 幀標誌 |

### 6.5 接收描述符 opts1 位段

| 位 | 名稱 | 含義 |
|---|---|---|
| 18 | PID1 | 協議 ID 位1 |
| 17 | PID0 | 協議 ID 位0 |
| 16 | RxIPF / RxVlanTag | IP 校驗失敗 / VLAN 標籤 |
| 15 | RxUDPF | UDP 校驗失敗 |
| 14 | RxTCPF | TCP 校驗失敗 |

協議解碼：UDP=PID1、TCP=PID0、IP=PID1|PID0。

### 6.6 接收錯誤標誌（offset 0 高位）

| 位 | 名稱 | 含義 |
|---|---|---|
| 22 | RxRWT | 看門狗超時 |
| 21 | RxRES | 接收錯誤 |
| 20 | RxRUNT | 過短幀 |
| 19 | RxCRC | CRC 錯誤 |

### 6.7 接收描述符 opts2（RTL8102E 風格）

| 位 | 名稱 | 含義 |
|---|---|---|
| 31 | RxV6F | IPv6 幀 |
| 30 | RxV4F | IPv4 幀 |

### 6.8 描述符填充舉例

```c
/* 傳送：填位址 + 長度 + 校驗 offload，交所有權 */
txd->addr = dma_map_single(...);
txd->opts1 = DescOwn | FirstFrag | LastFrag | (len & 0x1FFF) | TxIPCS;
RTL_W8(tp, TxPoll, NPQ);

/* 接收：post 緩衝並交所有權 */
rxd->addr = rxbuf_dma;
rxd->opts1 = DescOwn | RingEnd;
```

### 6.9 環規模

| 引數 | 值 |
|---|---|
| 預設 TX/RX | 各 256 |
| 最小/最大 | 32 / 1024 |
| 對齊 | 256 位元組 |

---

## 七、PHY 暫存器：標準 MII 與私有頁

### 7.1 標準 Clause 22 暫存器（0x00~0x1F）

PHY 經 MDIO（Clause 22）訪問，位址 0~31。標準暫存器定義：

| 位址 | 名稱 | 功能 |
|---|---|---|
| 0x00 | BMCR | 控制：復位、速率、雙工、AN 使能、斷電 |
| 0x01 | BMSR | 狀態：鏈路、AN 能力、錯誤計數 |
| 0x02 | PHY ID1 | PHY 廠商 ID 高 |
| 0x03 | PHY ID2 | PHY 廠商 ID 低 |
| 0x04 | ANAR | 自動協商通告能力 |
| 0x05 | ANLPAR | 鏈路夥伴能力 |
| 0x06 | ANER | 自動協商擴充 |
| 0x07 | ANNPTR | 下一頁傳送 |
| 0x08 | ANLNPTR | 鏈路夥伴下一頁 |
| 0x09 | 100BASE-TX 控制 | 100M控制 |
| 0x10~0x19 | 私有 | Realtek 私有功能 |
| 0x1F | 頁選擇 | 切換私有頁 |

### 7.2 BMCR 關鍵位

| 位 | 名稱 | 含義 |
|---|---|---|
| 15 | Reset | PHY 復位 |
| 12 | AN Enable | 自動協商使能 |
| 11 | Power Down | 斷電 |
| 8 | Duplex | 全雙工 |
| 13/6 | Speed | 速率選擇 |

### 7.3 私有頁機制（0x1F）

透過寫 0x1F 選擇頁，再訪問同位址暫存器，實現遠超 32 個的私有暫存器空間。驅動中可見：

```c
rtl8101_mdio_write(tp, 0x1F, 0x0001);   /* 切到 page 1 */
gphy_val = rtl8101_mdio_read(tp, 0x1B); /* 讀 page1 的 0x1B */
rtl8101_mdio_write(tp, 0x1F, 0x0000);   /* 回到 page 0 */
```

### 7.4 PHY 操作舉例

```c
/* 重啟自動協商 */
rtl8101_mdio_write(tp, MII_BMCR, BMCR_ANENABLE | BMCR_ANRESTART);
/* 讀鏈路夥伴能力 */
u16 lpa = rtl8101_mdio_read(tp, MII_LPA);
/* 流控：清通告中的 pause 能力 */
u16 anar = rtl8101_mdio_read(tp, MII_ADVERTISE);
rtl8101_mdio_write(tp, MII_ADVERTISE, anar & ~(ADVERTISE_PAUSE_CAP | ADVERTISE_PAUSE_ASYM));
```

### 7.5 PHY 同源關係

- 晶片內100M PHY 與獨立 **RTL8201 100M PHY 同源**，是其晶片內整合版本；
- 無獨立 PHY 型號與外部腳位，MDIO 訪問的是晶片內 PHY 模組。

---

## 八、ERI / OCP 私有與隱藏暫存器位址全表

> 這些位址經間接視窗訪問，datasheet 公開文件大多不記錄，屬於 [私有]/[隱藏] 空間，是驅動設定高階特性與廠內除錯的入口。

### 8.1 ERI 擴充暫存器位址（經 ERIAR/ERIDR）

| 位址 | 屬性 | 驅動用途 |
|---|---|---|
| 0xC0 | 私有 | 設定讀改寫 |
| 0xC7 | 私有 | 模式控制 |
| 0x1B0 | 私有 | 寫 0xED03/0，除錯/通道控制 |
| 0x1D0 | 私有 | 寫 0x4D02/0，功能設定 |
| 0x1DC | 私有 | 寫 0x0060，引數設定 |
| 0x1EA | 私有 | 寫 0xFA/0x00，狀態控制 |
| 0x3F2 | 私有 | 設定讀改寫 |
| 0x3F8 | 私有 | 設定讀改寫 |
| 0x3FC | 私有 | 寫 0，清狀態 |

### 8.2 OCP MAC 位址（經 OCPAR/OCPDR）

| 位址 | 屬性 | 驅動用途 |
|---|---|---|
| 0xD006 | 隱藏 | CFG20 識別（&0xFF00==0x0100） |
| 0xD400 | 私有 | 控制位（UPS 等） |
| 0xD408 | 私有 | 功能開關（讀-改-寫） |
| 0xD40A | 私有 | 關閉 UPS（清位4） |
| 0xE02C/0xE02E | 私有 | 寫 0x1880/0x4880，設定 |
| 0xE052 | 私有 | 讀改寫設定 |
| 0xE0A2 | 私有 | 位0 控制 |
| 0xE63E | 私有 | 關閉 DMA 聚合（清位1~3） |
| 0xE8DE | 私有 | 位14/15 設定 |
| 0xF800+ | 隱藏 | MCU 補丁載入區 |
| 0xFC26~0xFC38 | 私有 | MCU 控制/補丁握手 |

### 8.3 OCP GPHY 命令常量

| 常量 | 值 | 用途 |
|---|---|---|
| GPHY 寫命令 | 0x8000F060 | OCP 寫 GPHY |
| GPHY 讀命令 | 0x0000F060 | OCP 讀 GPHY |
| 標準 PHY 基頁 | 0x0A40 | GPHY 基頁位址 |

### 8.4 訪問舉例

```c
/* OCP 讀-改-寫 */
u16 val = rtl8101_mac_ocp_read(tp, 0xD408);
rtl8101_mac_ocp_write(tp, 0xD408, val & ~BIT_0);
/* ERI 字訪問 */
rtl8101_eri_write(tp, 0x1B0, 2, 0xED03, ERIAR_ExGMAC);
```

---

## 九、硬體卸載（Offload）逐項

### 9.1 驅動宣告的能力總表

| 能力 | 宏 | 執行位置 | 說明 |
|---|---|---|---|
| 接收校驗和 | NETIF_F_RXCSUM | MAC + 接收描述符 | 硬體校驗並標記 |
| IPv4 傳送校驗 | NETIF_F_IP_CSUM | 傳送描述符 + MAC | 硬體計算填充 |
| IPv6 傳送校驗 | NETIF_F_IPV6_CSUM | 傳送描述符 | 部分型號支援 |
| 分散聚合 | NETIF_F_SG | DMA 引擎 | 多物理緩衝零複製 |
| TCP 分段 | NETIF_F_TSO | MAC 分段引擎 | 大段自動拆分 |
| TCPv6 分段 | NETIF_F_TSO6 | MAC 分段引擎 | IPv6 大段 |
| VLAN 傳送/接收 | NETIF_F_HW_VLAN_TX/RX | MAC | 插入/剝離 VLAN |
| 接收全部 | NETIF_F_RXALL | MAC 過濾 | 混雜/診斷 |
| 保留 FCS | NETIF_F_RXFCS | MAC | 保留幀校驗 |
| 高位 DMA | NETIF_F_HIGHDMA | PCI DAC | 64 位定址 |

### 9.2 型號差異

- **CFG 1~3（初代 8101E）**：關閉 IPv6_CSUM，GSO 限制 32K；
- 較新型號：開啟 IPv6_CSUM、TSO6，GSO 提升 64K；
- **Unknown/預設**：不開啟 VLAN 與校驗，保證兜底安全。

### 9.3 校驗與分段機制

- **傳送**：描述符置 TxIPCS/TxTCPCS/TxUDPCS，硬體計算；LSO 給 MSS，硬體自動分段補頭/CRC。
- **接收**：硬體校驗後在描述符給出 RxIPF/RxTCPF/RxUDPF，主機據此跳過軟體校驗或回退。

### 9.4 流控（802.3x）

CPlusCmd 的 Force_txflow/Force_rxflow 與 PHY 自動協商配合，接收緩衝將滿時發 PAUSE 幀，防止丟幀。

---

## 十、自檢、回路與線纜測試

### 10.1 ethtool 自檢（self_test）

驅動透過 ethtool 提供網絡卡自檢，包含暫存器/中斷/回路等測試項，結果以陣列返回。

```bash
ethtool -t eth0          # 離線/線上自檢
ethtool -t eth0 offline
```

### 10.2 回路測試（Loopback）

| 型別 | 機制 | 用途 |
|---|---|---|
| MAC 回路 | TxConfig 的 TxMACLoopBack（位17） | 驗證 MAC 內部資料通路，不經過 PHY |
| PHY 回路 | PHY 暫存器 loopback 位 | 驗證 PHY 編解碼 |
| 自回路診斷 | datasheet 明確支援 | 廠內/維修診斷 |

```c
/* 進入 MAC 回路：置 TxMACLoopBack，發幀應自發自收 */
RTL_W32(tp, TxConfig, RTL_R32(tp, TxConfig) | TxMACLoopBack);
```

### 10.3 線纜診斷說明

RTL8101 為100M家族，本驅動未提供1G/2.5G 家族那樣完整的 RTCT 逐線對 TDR 暫存器介面；線纜物理層診斷主要依靠：
- PHY 狀態暫存器（鏈路、錯誤、錯誤計數）；
- 回路測試定位故障在 MAC 還是 PHY；
- 配合外部線纜測試儀。更高階的 RTCT 線纜測試見 RTL8168/8125 手冊。

---

## 十一、EEPROM / OTP / MCU 補丁

### 11.1 EEPROM 位操作（bit-bang）

經 Cfg9346 的 EECS/EESK/EEDI/EEDO 位模擬時序，時脈速率 3。操作碼（八進位制）：

| 操作 | 碼 | 含義 |
|---|---|---|
| READ | 06 | 讀 |
| WRITE | 05 | 寫 |
| ERASE | 07 | 擦除 |
| EWEN | 19 | 寫使能 |
| EWDS | 16 | 寫禁止 |

```c
/* 讀 EEPROM 一個字（rtltool 也可使用者態讀） */
rtl8101_eeprom_read_sc(tp, &data, addr);
/* 寫前先 EWEN，寫完 EWDS 保護 */
```

### 11.2 OTP 與無 EEPROM

- 無外部 EEPROM 時，晶片從內部 OTP（一次性可程式設計）載入預設設定與 MAC；
- 驅動執行時寫 IDR 可臨時改 MAC，斷電恢復 OTP/EEPROM 預設值。

### 11.3 MCU 補丁（Patch Code）

驅動內建 `mcu_patch_code_8107e_2`、`mcu_patch_code_8107e_3` 兩個補丁陣列，針對 RTL8107E 等型號，在初始化時把補丁寫入 OCP 0xF800 起的補丁區，經 0xFC26~0xFC38 握手載入，修正晶片內管理韌體/PHY 行為。

```c
/* 載入 MCU 補丁：寫 OCP 補丁區並握手 */
rtl8101_write_firmware(...);
```

---

## 十二、電源管理與喚醒

### 12.1 電源模式

支援 PCI 電源管理（PMEnable），PHY 提供 PowerSaveStatus（節能狀態），可在低功耗狀態降低功耗。

### 12.2 區域網喚醒（WOL）

| 喚醒源 | 設定位 |
|---|---|
| Magic Packet | Config3 MagicPacket |
| 鏈路喚醒 | Config3 LinkUp |
| 單播/多播/廣播幀 | Config5 UWF/MWF/BWF |
| LAN 喚醒 | Config5 LanWake |

```c
RTL_W8(tp, Cfg9346, Cfg9346_Unlock);
RTL_W8(tp, Config3, RTL_R8(tp, Config3) | MagicPacket);
RTL_W8(tp, Cfg9346, Cfg9346_Lock);
```

### 12.3 節能特性

驅動支援 ALDPS/綠色節能（OCP 0xD400/0xD40A 控制 UPS），空閒時進入低功耗，有流量時快速喚醒。

---

## 十三、Linux 除錯方法大全

> 本章覆蓋從使用者態暫存器直讀、標準工具、核心動態除錯到抓包/效能的完整手段，是 bring-up 與問題定位的實戰手冊。

### 13.1 rtltool：使用者態直讀暫存器（官方 ioctl 通道）

驅動透過 `SIOCRTLTOOL`（= SIOCDEVPRIVATE+1）ioctl 暴露私有空間讀寫。命令結構：

```c
struct rtltool_cmd {
    u32 cmd;     /* 命令號 */
    u32 offset;  /* 暫存器/PHY/OCP 位址 */
    u32 len;     /* 訪問長度（位元組） */
    u32 data;    /* 讀/寫資料 */
};
```

命令列舉（rtltool.h）：

| 命令 | 作用 |
|---|---|
| RTLTOOL_READ_MAC / WRITE_MAC | MMIO 暫存器（1/2/4 位元組） |
| RTLTOOL_READ_PHY / WRITE_PHY | 晶片內 PHY（MDIO） |
| RTLTOOL_READ_EPHY / WRITE_EPHY | 擴充 PHY |
| RTLTOOL_READ_ERI / WRITE_ERI | ERI 擴充暫存器 |
| RTLTOOL_READ_PCI / WRITE_PCI | PCI 設定空間 |
| RTLTOOL_READ_EEPROM / WRITE_EEPROM | EEPROM |
| RTLTOOL_READ_OOB_MAC / WRITE_OOB_MAC | OOB MAC |
| RTLTOOL_READ_MAC_OCP / WRITE_MAC_OCP | MAC OCP |
| RTLTOOL_DIRECT_READ_PHY_OCP / WRITE_PHY_OCP | PHY OCP |
| RTLTOOL_ENABLE_PCI_DIAG / DISABLE_PCI_DIAG | PCI 診斷開關 |

完整使用者態示例：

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

/* 命令號（與核心 rtltool.h 對應） */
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

> 注意：核心側對 PHY/ERI/OCP 訪問用 `spin_lock_irqsave` 保護，使用者態可安全呼叫；寫操作會影響硬體，務必先確認位址含義。

### 13.2 ethtool 標準工具

```bash
ethtool -i eth0          # 驅動名/版本/韌體/bus-info（PCI 位址）
ethtool eth0             # 鏈路狀態、速率、雙工、自動協商
ethtool -g eth0          # 描述符環（ring）當前/最大
ethtool -G eth0 rx 512 tx 512   # 調整環大小
ethtool -k eth0          # 硬體卸載開關狀態（校驗/TSO/VLAN/gro/gso）
ethtool -K eth0 tso on rx on tx on gso off   # 開關卸載
ethtool -d eth0          # 暫存器 dump
ethtool -e eth0          # EEPROM dump
ethtool -t eth0          # 網絡卡自檢
ethtool --show-eee eth0  # EEE 節能狀態
ethtool -S eth0          # 網絡卡私有統計計數器
ethtool -a eth0          # 流控（pause）狀態
ethtool -c eth0          # 中斷合併（coalesce）
ethtool -C eth0 rx-usecs 50   # 調中斷緩解
ethtool -P eth0          # 永久 MAC 位址
ethtool -p eth0 10       # 定位網絡卡（LED 閃爍）
```

### 13.3 ip / 鏈路與位址

```bash
ip link show eth0                 # 鏈路、MAC、UP/DOWN、offload 標誌
ip -s link show eth0              # 收發包/錯誤/丟棄統計
ip addr show eth0                 # IP 位址
ip -d link show eth0              # 驅動細節
ethtool -i eth0 | grep bus-info   # 得到 PCI 槽位
```

### 13.4 核心日誌與啟動引數

```bash
dmesg | grep -i eth0              # 列舉/版本/鏈路/錯誤
dmesg -w                          # 實時跟蹤鏈路變化與中斷
lspci -vvv -s 02:00.0             # PCI 設定、能力、LnkSta 速率
```

驅動模組引數（以 r8101 為例）：

```bash
modinfo r8101                     # 檢視可用引數
modprobe r8101 debug=1            # 開啟除錯輸出（若支援）
```

### 13.5 動態除錯（Dynamic Debug）

```bash
# 開啟驅動所有 pr_debug/dev_dbg
echo 'module r8101 +p' > /sys/kernel/debug/dynamic_debug/control
# 只開啟某個檔案
echo 'file r8101_n.c +p' > /sys/kernel/debug/dynamic_debug/control
# 關閉
echo 'module r8101 -p' > /sys/kernel/debug/dynamic_debug/control
cat /sys/kernel/debug/dynamic_debug/control | grep r8101
```

### 13.6 ftrace / tracepoint

```bash
cd /sys/kernel/debug/tracing
echo function > current_tracer
echo r8101* > set_ftrace_filter
echo 1 > tracing_on
cat trace_pipe                    # 跟蹤驅動函式呼叫
# 網路事件 tracepoint
echo 1 > events/net/enable
echo 1 > events/net/netif_receive_skb/enable
```

### 13.7 sysfs / procfs

```bash
ls /sys/class/net/eth0/device/    # 裝置模型、驅動連結、資源
cat /sys/class/net/eth0/device/uevent
ls /sys/class/net/eth0/queues/    # 收發佇列
cat /proc/interrupts | grep eth0  # 各中斷在 CPU 上的分佈
cat /proc/net/dev                 # 核心網路統計
```

### 13.8 抓包與丟包定位

```bash
tcpdump -i eth0 -nn -e -vv        # 抓包（-e 含 MAC，-vv 細節）
tcpdump -i eth0 -w cap.pcap       # 存檔後 Wireshark 分析
# 核心丟包點
dropwatch -l kas                  # 監控核心丟棄位置
perf top                          # CPU 熱點（驅動/軟中斷）
perf record -g -a -- sleep 10
```

### 13.9 PHY 層除錯

```bash
# 核心 PHY 子系統（較新核心）
ls /sys/class/mdio_bus/
cat /sys/kernel/debug/mdio/*/phy-*/phy_registers 2>/dev/null
# 用 devmem2 直讀 MMIO（需知道 BAR 對映後的實體位址）
devmem2 0xFxxxxxxx                # 讀暫存器（謹慎）
```

### 13.10 典型問題定位流程

| 現象 | 排查順序 |
|---|---|
| 網絡卡不識別 | lspci → dmesg → 驅動是否載入/版本識別是否 Unknown |
| 鏈路不通 | ethtool eth0 → PHYstatus → PHY 回路 → 線纜/對端 |
| 丟包 | ip -s → ethtool -S → dropwatch → 環大小/中斷 → FIFO 溢位 |
| 效能低 | 卸載是否生效(-k) → 中斷分佈 → 中斷合併 → DMA 突發/流控 |
| 校驗錯誤 | 描述符校驗失敗標誌 → 關硬體校驗(-K)對比 → PHY/線纜 |
| 無法喚醒 | Config3/5 WOL 位 → ethtool 喚醒設定 → PME/電源 |

### 13.11 除錯注意事項

1. 暫存器寫前先 `Cfg9346 Unlock`，寫完 `Lock`；
2. 私有/隱藏位址（ERI/OCP）無公開文件，改動前先讀並備份原值；
3. 回路測試會中斷正常收發，建議在維護視窗執行；
4. rtltool 寫 EEPROM/OTP 風險高，錯誤內容可能導致無法列舉，務必先 dump 備份。

---

## 十四、附錄：速查與參考

### 14.1 關鍵位址速查

| 位址 | 暫存器 | 位址 | 暫存器 |
|---|---|---|---|
| 0x00 | MAC0 | 0x37 | ChipCmd |
| 0x08 | MAR0 | 0x3E | IntrStatus |
| 0x20 | TxDescAddr | 0x40 | TxConfig |
| 0x36 | ERSR | 0x50 | Cfg9346 |
| 0x60 | PHYAR | 0x70 | ERIDR |
| 0x74 | ERIAR | 0x80 | EPHYAR |
| 0xB0 | OCPDR | 0xB4 | OCPAR |
| 0xE0 | CPlusCmd | 0xF8 | PHYIO |

### 14.2 參考資料

- Realtek RTL8101E-GR Datasheet Rev1.1（2006）
- Realtek r8101 官方 Linux 驅動原始碼 r8101_n.c / r8101.h / rtltool.c / rtl_eeprom.h
- Linux 核心文件：Documentation/networking/、dynamic-debug-howto
- 對照閱讀：RTL815x 深度技術手冊（USB 同源架構）、RTL8168/8125 手冊（速率演進）

> 本手冊暫存器/位段/描述符值均以官方驅動原始碼為準，datasheet 佐證；標註為私有/隱藏的內容可能隨矽步進變化，實際除錯請以具體型號的驅動版本為準。
