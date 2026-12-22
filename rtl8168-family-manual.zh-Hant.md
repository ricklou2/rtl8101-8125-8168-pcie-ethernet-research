> [English](rtl8168-family-manual.en.md) · [简体中文](rtl8168-family-manual.md) · [**繁體中文**](rtl8168-family-manual.zh-Hant.md)

# RTL8168 家族深度技術手冊：PCI Express 1G乙太網路控制器（增強版）

> 本手冊聚焦 Realtek **RTL8168 家族**（PCI Express 介面的 10/100/1000M 三速整合乙太網路控制器），以 RTL815x USB 深度手冊為對標，逐項展開暫存器（公開/私有/隱藏）、描述符位段、韌體位元組碼、RSS 多佇列、CDT 線纜診斷、自檢回路、硬體卸載與 **Linux 除錯方法**。
> 依據：Realtek **RTL8111B/8168B Registers Datasheet Rev1.0**（75 頁，逐位暫存器）、官方 Linux 驅動 **r8168 v8.057.00** 原始碼（r8168_n.c / r8168.h / r8168_firmware.c / r8168_rss.c / rtltool.c）。

## 目錄

1. 家族定位與總覽
2. 型號列舉與字尾區別（37 CFG + 版本識別）
3. 通訊原理與資料通路
4. 主機介面與暫存器訪問機制
5. MMIO 暫存器逐項詳解（G1~G14）
6. DMA 描述符逐位詳解
7. PHY 暫存器：標準 MII 與私有頁
8. ERI / OCP 私有與隱藏暫存器
9. 韌體位元組碼直譯器（主機執行）
10. RSS 多佇列與中斷
11. 硬體卸載逐項
12. 自檢、回路與 CDT 線纜診斷
13. EEPROM / eFuse / 電源 / WOL
14. 光纖與 Clause 45
15. Linux 除錯方法大全

---

## 一、家族定位與總覽

### 1.1 單晶片整合了什麼

RTL8168 家族是 Realtek 出貨量最大的**1G板載網絡卡**單晶片，一顆晶晶片內整合：

- 符合 IEEE 802.3 的**三速 MAC**（10/100/1000）；
- **PCI Express 匯流排控制器 + PCIe PHY**（早期 PCIe 1.1，後期 2.x）；
- 晶片內**1G PHY**（與獨立 RTL8211 同源）；
- DMA 引擎、收發 FIFO、描述符 ring 控制器；
- 可選外部 EEPROM（9346/93C46）或內部 **eFuse/OTP**；
- 後期型號整合管理微處理器（執行韌體位元組碼）、RSS、DASH、PTP 等。

### 1.2 速率軸上的位置

| 家族 | 速率 | 描述符 | 佇列 |
|---|---|---|---|
| RTL8101 | 100M | 16B | 單佇列 |
| **RTL8168** | **1G** | 16B/32B | 2TX/4RX |
| RTL8125 | 2.5G | 32B | 多佇列 |

### 1.3 與 USB 家族的同源關係

RTL8168 與 RTL815x 共享同一套 MAC/PHY/描述符設計語言，差異僅在主機側：USB 家族用 USB 端點 + 批次傳輸，PCIe 家族用 MMIO 暫存器 + 匯流排主控 DMA。間接訪問通道（PHYAR/ERIAR/OCPAR）的位段編碼幾乎一致。

---

## 二、型號列舉與字尾區別

### 2.1 PCI Device ID

| Device ID | 說明 |
|---|---|
| 0x8168 | 主流1G |
| 0x8161 | 變體 |
| 0x2502 / 0x2600 | 後期/移動 |
| 0x4300 | D-Link 客製 |

同一 PCI ID 下，靠 `rtl_chip_info[]` 的 **37 個 CFG_METHOD** 與版本暫存器區分具體市場型號。

### 2.2 完整型號表（37 CFG）

| CFG | 市場型號 | 韌體 | Jumbo |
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

### 2.3 字尾含義

- **無字尾（B/C/D/E/F/G/H）**：基礎步進，每代改進製程、功耗、PHY、卸載；
- **P（CP/DP/EP/FP/CP）**：增強/修訂步進（Plus），通常修 bug、改進電氣；
- **VL（E-VL）**：特定板卡/低價變體；
- **U（GU）**：封裝/功耗或市場細分版本；
- **M（8168M）**：後期移動/低功耗衍生；
- **8411/8411B**：衍生型號編號，獨立於 8168 命名但同驅動管理。

### 2.4 版本識別機制（rtl8168_get_mac_version）

讀 `TxConfig(0x40)`：版本組 = val & `0x7C800000`，ICVerID = val & `0x00700000`。版本組決定大系列，ICVerID 決定步進。

| 版本組 | 對應 CFG |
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

CFG 35/36 需再讀 OCP `0xD006`：`&0xFF00==0x0100`→35，`==0x0300`→36。無法識別的步進置 `HwIcVerUnknown`，按保守預設處理。

### 2.5 eFuse 版本隨型號演進

| eFuse 版本 | 適用 |
|---|---|
| NOT_SUPPORT | B/C/CP（CFG1~8） |
| V1 | D/DP（CFG9~13） |
| V2 | E（CFG14~15） |
| V3 | E-VL 及以後（CFG16+） |

---

## 三、通訊原理與資料通路

### 3.1 傳送路徑（TX）

1. 驅動在主機記憶體構造 skb，對映為 DMA 位址，填入 TX 描述符（含 offload 位、MSS、VLAN）；
2. 寫 `TxPoll`（NPQ/HPQ）或門鈴，通知網絡卡；
3. 網絡卡 PCIe 匯流排主控經 DMA 讀描述符與資料到 TX FIFO；
4. MAC 加幀頭/補 padding/計算 CRC（或執行 TSO 分段），經 PHY 序列化到網線；
5. 完成後清描述符 DescOwn，觸發 TX 中斷，驅動回收。

### 3.2 接收路徑（RX）

1. 驅動預先 post 一批 RX 描述符（指向空 skb 緩衝）並置 DescOwn；
2. PHY 收模擬訊號→解碼→MAC 校驗位址/過濾；
3. 資料入 RX FIFO，網絡卡經 DMA 寫入主機緩衝；
4. 寫回描述符狀態（協議、校驗結果、VLAN、錯誤），清 DescOwn；
5. 觸發 RX 中斷/NAPI，驅動取幀上送協議棧並補 post 新緩衝。

### 3.3 流控與 FIFO

接收將滿時，MAC 經 PHY 發 PAUSE 幀（802.3x），對端暫停傳送，避免 FIFO 溢位丟幀；PHYstatus 給出 TxFlowCtrl/RxFlowCtrl 協商結果。

---

## 四、主機介面與暫存器訪問機制

### 4.1 PCIe BAR 與 MMIO

網絡卡在 PCIe 設定空間宣告一個 Memory BAR，驅動 ioremap 後透過 MMIO 直接讀寫暫存器。訪問寬度 8/16/32 位，暫存器空間約 256 位元組。

```c
#define RTL_R8(reg)   readb(tp->mmio + (reg))
#define RTL_R16(reg)  readw(tp->mmio + (reg))
#define RTL_R32(reg)  readl(tp->mmio + (reg))
#define RTL_W8(reg,v) writeb((v), tp->mmio + (reg))
```

### 4.2 六類私有訪問通道

| 通道 | 暫存器 | 訪問物件 |
|---|---|---|
| PHYAR | 0x60 | 晶片內 PHY（MDIO，reg 0~31） |
| PHYIO | 0xF8 | PHY IO |
| EPHYAR | 0x80 | 擴充 PHY（reg 0~63） |
| CSI | 0x64/0x68 | PCI 設定空間間接 |
| ERI | 0x70/0x74 | 擴充暫存器（ExGMAC/MSIX/ASF） |
| OCP | 0xB0/0xB4 | MAC OCP / GPHY OCP |

### 4.3 PHY 訪問通用格式

Flag=0x80000000（忙/寫），reg 移位 16（PHYAR 掩碼 0x1F，EPHYAR 掩碼 0x3F），data 掩碼 0xFFFF。

```c
static void mdio_write(struct rtl8168_private *tp, u8 reg, u16 data)
{
    RTL_W32(tp, PHYAR, 0x80000000 | (reg << 16) | data);
    while (RTL_R32(tp, PHYAR) & 0x80000000) udelay(10);
}
```

### 4.4 ERI 與 OCP-GPHY

- ERI：Type（ExGMAC=0/MSIX=1/ASF=2）移位 16，ByteEn 移位 12，位址 4 位元組對齊；
- OCP GPHY：寫命令 0x8000F060、讀命令 0x0000F060，標準 PHY 基頁 0x0A40。

---

## 五、MMIO 暫存器逐項詳解

> 標註 [公開]/[私有]/[隱藏]。[公開] = datasheet 記錄；[私有] = 驅動內部；[隱藏] = 除錯/測試。

### G1 MAC 位址與多播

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
- **功能**：硬體 MAC 位址高 2 位元組（IDR4~IDR5）。

**操作舉例**

```c
u16 idr4 = RTL_R16(tp, MAC4);
RTL_W16(tp, MAC4, *(u16 *)(sa->sa_data + 4));
```

#### `0x08` MAR0　[公開]

- **域**：MAC　**訪問寬度**：dword　**屬性**：公開
- **功能**：多播過濾 8 位元組（64 位雜湊），全 1 收所有多播。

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
RTL_W32(tp, CounterAddrLow, (paddr & DMA_BIT_MASK(32)) | CounterReset);
```

#### `0x14` CounterAddrHigh　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：Tally 計數器主機實體位址高 32 位。

**操作舉例**

```c
RTL_W32(tp, CounterAddrHigh, (u64)paddr >> 32);
```

#### `0x18` CustomLED　[私有]

- **域**：MAC　**訪問寬度**：dword　**屬性**：私有
- **功能**：自定義 LED 行為。

**操作舉例**

```c
u32 led = RTL_R32(tp, CustomLED);
RTL_W32(tp, CustomLED, led | LED_BLINK_SLOW);
```

### G3 描述符環基址

#### `0x20` TxHDescStartAddrLow（HPQ）　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：高優先順序 TX 環基址低 32 位。早期 B 版本 HPQ/NPQ 位址順序與後期相反，驅動條件編譯區分。

**操作舉例**

```c
RTL_W32(tp, TxHDescStartAddrLow, hphy & DMA_BIT_MASK(32));
```

#### `0x24` TxHDescStartAddrHigh（HPQ）　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：高優先順序 TX 環基址高 32 位。

**操作舉例**

```c
RTL_W32(tp, TxHDescStartAddrHigh, (u64)hphy >> 32);
```

#### `0x28` TxDescStartAddrLow（NPQ）　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：普通 TX 環基址低 32 位。

**操作舉例**

```c
RTL_W32(tp, TxDescStartAddrLow, phy & DMA_BIT_MASK(32));
```

#### `0x2C` TxDescStartAddrHigh（NPQ）　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：普通 TX 環基址高 32 位。

**操作舉例**

```c
RTL_W32(tp, TxDescStartAddrHigh, (u64)phy >> 32);
```

#### `0xE4` RxDescAddrLow　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：RX 環基址低 32 位（64 位）。

**操作舉例**

```c
RTL_W32(tp, RxDescAddrLow, rphy & DMA_BIT_MASK(32));
```

#### `0xE8` RxDescAddrHigh　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：RX 環基址高 32 位。

**操作舉例**

```c
RTL_W32(tp, RxDescAddrHigh, (u64)rphy >> 32);
```

### G4 Flash、命令與早期接收

#### `0x30` FLASH　[私有]

- **域**：韌體　**訪問寬度**：dword　**屬性**：私有
- **功能**：Flash/韌體相關介面，配合韌體載入。

**操作舉例**

```c
u32 flash = RTL_R32(tp, FLASH);
```

#### `0x36` ERSR　[公開]

- **域**：MAC　**訪問寬度**：byte　**屬性**：公開
- **功能**：早期接收狀態（Early Rx Status）。

**操作舉例**

```c
u8 ersr = RTL_R8(tp, ERSR);
```

#### `0x37` ChipCmd　[公開]

- **域**：命令　**訪問寬度**：byte　**屬性**：公開
- **功能**：命令暫存器，控制復位、收發使能、停止。

| 位段 | 值 | 含義 |
|---|---|---|
| StopReq | 0x80 | 停止 |
| CmdReset | 0x10 | 軟復位 |
| CmdRxEnb | 0x08 | 收使能 |
| CmdTxEnb | 0x04 | 發使能 |
| RxBufEmpty | 0x01 | 緩衝空 |

**操作舉例**

```c
RTL_W8(tp, ChipCmd, CmdReset);
RTL_W8(tp, ChipCmd, CmdTxEnb | CmdRxEnb);
```

#### `0x38` TxPoll　[公開]

- **域**：命令　**訪問寬度**：byte　**屬性**：公開
- **功能**：傳送輪詢，通知網絡卡立即輪詢對應環。

| 位段 | 值 | 含義 |
|---|---|---|
| HPQ | 0x80 | 輪詢高優先順序 |
| NPQ | 0x40 | 輪詢普通 |
| FSWInt | 0x01 | 強制軟中斷 |

**操作舉例**

```c
RTL_W8(tp, TxPoll, NPQ);
```

### G5 中斷（主 + 多佇列）

#### `0x3C` IntrMask　[公開]

- **域**：中斷　**訪問寬度**：word　**屬性**：公開
- **功能**：中斷遮蔽，1 表示允許。

**操作舉例**

```c
RTL_W16(tp, IntrMask, RxOK | TxOK | LinkChg | RxFIFOOver);
```

#### `0x3E` IntrStatus　[公開]

- **域**：中斷　**訪問寬度**：word　**屬性**：公開
- **功能**：中斷狀態，寫 1 清。

| 位段 | 值 | 位段 | 值 |
|---|---|---|---|
| SYSErr | 0x8000 | RxFIFOOver | 0x0040 |
| PCSTimeout | 0x4000 | LinkChg | 0x0020 |
| SWInt | 0x0100 | RxDescUnavail | 0x0010 |
| TxDescUnavail | 0x0080 | TxErr/TxOK/RxErr/RxOK | 0x0008/4/2/1 |

**操作舉例**

```c
u16 st = RTL_R16(tp, IntrStatus);
RTL_W16(tp, IntrStatus, st);
```

#### `0x84` IntrMask1　[私有]

- **域**：中斷　**訪問寬度**：byte　**屬性**：私有
- **功能**：多佇列附加中斷遮蔽 1。

**操作舉例**

```c
RTL_W8(tp, IntrMask1, im1);
```

#### `0x85` IntrMask2　[私有]

- **域**：中斷　**訪問寬度**：byte　**屬性**：私有
- **功能**：多佇列附加中斷遮蔽 2。

**操作舉例**

```c
RTL_W8(tp, IntrMask2, im2);
```

#### `0x86` IntrStatus1　[私有]

- **域**：中斷　**訪問寬度**：byte　**屬性**：私有
- **功能**：多佇列附加中斷狀態 1，配合 RSS 分發。

**操作舉例**

```c
u8 is1 = RTL_R8(tp, IntrStatus1);
```

#### `0x87` IntrStatus2　[私有]

- **域**：中斷　**訪問寬度**：byte　**屬性**：私有
- **功能**：多佇列附加中斷狀態 2。

**操作舉例**

```c
u8 is2 = RTL_R8(tp, IntrStatus2);
```

#### `0xC0` IntrMask3　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：第三組中斷遮蔽（佇列/功能事件）。

**操作舉例**

```c
RTL_W32(tp, IntrMask3, im3);
```

#### `0xC1` IntrStatus3　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：第三組中斷狀態。

**操作舉例**

```c
u32 is3 = RTL_R32(tp, IntrStatus3);
```

### G6 設定與定時器

#### `0x40` TxConfig　[公開]

- **域**：設定　**訪問寬度**：dword　**屬性**：公開
- **功能**：承載版本組（0x7C800000）、ICVerID（0x00700000）、TX DMA 突發（位8~10）、回路（位17）。

**操作舉例**

```c
u32 tcr = RTL_R32(tp, TxConfig);
u32 group = tcr & 0x7C800000;
RTL_W32(tp, TxConfig, (tcr & ~(0x7 << 8)) | (burst << 8));
```

#### `0x44` RxConfig　[公開]

- **域**：設定　**訪問寬度**：dword　**屬性**：公開
- **功能**：RX DMA 突發、128 中斷、9356 選擇。

**操作舉例**

```c
RTL_W32(tp, RxConfig, RX_DMA_BURST | RxCfg_128_int_en);
```

#### `0x48` TCTR　[公開]

- **域**：定時器　**訪問寬度**：dword　**屬性**：公開
- **功能**：定時器計數。

**操作舉例**

```c
u32 tctr = RTL_R32(tp, TCTR);
```

### G7 EEPROM、Config0~5

#### `0x50` Cfg9346　[公開]

- **域**：EEPROM　**訪問寬度**：byte　**屬性**：公開
- **功能**：EEPROM 控制/狀態，Unlock=0xC0/Lock=0；EECS=位3/EESK=位2/EEDI=位1/EEDO=位0。

**操作舉例**

```c
RTL_W8(tp, Cfg9346, 0xC0);
RTL_W8(tp, Cfg9346, 0);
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
- **功能**：LEDS（位7/6）、MEMMAP、IOMAP、VPD、PMEnable。

**操作舉例**

```c
RTL_W8(tp, Config1, (RTL_R8(tp, Config1) & ~0xC0) | LED_MODE_1);
```

#### `0x53` Config2　[公開]

- **域**：設定　**訪問寬度**：byte　**屬性**：公開
- **功能**：PMSTS_En 等電源狀態控制。

**操作舉例**

```c
RTL_W8(tp, Config2, RTL_R8(tp, Config2) | PMSTS_En);
```

#### `0x54` Config3　[公開]

- **域**：設定　**訪問寬度**：byte　**屬性**：公開
- **功能**：MagicPacket、LinkUp（WOL 觸發）。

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
- **功能**：BWF/MWF/UWF、ECRCEN、Jumbo、LanWake、PMEStatus。

**操作舉例**

```c
RTL_W8(tp, Config5, RTL_R8(tp, Config5) | Jumbo_En);
```

#### `0x57` TDFNR　[私有]

- **域**：設定　**訪問寬度**：byte　**屬性**：私有
- **功能**：傳送 FIFO/描述符控制。

**操作舉例**

```c
u8 tdfnr = RTL_R8(tp, TDFNR);
```

### G8 定時中斷

#### `0x58` TimeInt0　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：週期定時中斷 0，用於輪詢鏈路、看門狗、無中斷模式。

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
- **功能**：PHY 訪問，Flag=0x80000000，reg 移位16（掩碼0x1F），data 掩碼0xFFFF。

**操作舉例**

```c
RTL_W32(tp, PHYAR, 0x80000000 | (reg << 16) | data);
while (RTL_R32(tp, PHYAR) & 0x80000000) udelay(10);
```

#### `0x6C` PHYstatus　[公開]

- **域**：PHY　**訪問寬度**：byte　**屬性**：公開
- **功能**：PHY 狀態（只讀）。

| 位段 | 值 | 含義 |
|---|---|---|
| PowerSaveStatus | 0x80 | 節能 |
| TxFlowCtrl/RxFlowCtrl | 0x40/0x20 | 流控 |
| _1000bpsF | 0x10 | 1G全雙工 |
| _100bps/_10bps | 0x08/0x04 | 100M/十兆 |
| LinkStatus | 0x02 | 鏈路 |
| FullDup | 0x01 | 全雙工 |

**操作舉例**

```c
u8 ps = RTL_R8(tp, PHYstatus);
bool giga = ps & _1000bpsF;
```

#### `0x7C` EPHY_RXER_NUM　[私有]

- **域**：PHY　**訪問寬度**：dword　**屬性**：私有
- **功能**：擴充 PHY 接收錯誤計數。

**操作舉例**

```c
u32 rxer = RTL_R32(tp, EPHY_RXER_NUM);
```

#### `0x80` EPHYAR　[公開]

- **域**：PHY　**訪問寬度**：dword　**屬性**：公開
- **功能**：擴充 PHY，reg 掩碼0x3F（64 暫存器）。

**操作舉例**

```c
RTL_W32(tp, EPHYAR, 0x80000000 | (ereg << 16) | edata);
```

#### `0xF8` PHYIO　[公開]

- **域**：PHY　**訪問寬度**：dword　**屬性**：公開
- **功能**：PHY IO 訪問。

**操作舉例**

```c
RTL_W32(tp, PHYIO, 0x80000000 | (reg << 16) | data);
```

### G10 間接通道

#### `0x64` CSIDR　[私有]

- **域**：設定　**訪問寬度**：dword　**屬性**：私有
- **功能**：PCI 設定間接資料。

**操作舉例**

```c
u32 csi = RTL_R32(tp, CSIDR);
```

#### `0x68` CSIAR　[私有]

- **域**：設定　**訪問寬度**：dword　**屬性**：私有
- **功能**：PCI 設定間接位址，ByteEn 移位12，位址掩碼0xFFF。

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
- **功能**：擴充暫存器間接位址，Type 移位16，ByteEn 移位12，位址4位元組對齊。

**操作舉例**

```c
RTL_W32(tp, ERIAR, 0x80000000 | (ExGMAC << 16) | (0xF << 12) | (offset & 0xFFF));
```

### G11 RSS 間接表

#### `0x90` Rss_indir_tbl / RSS_KEY_8168　[私有]

- **域**：RSS　**訪問寬度**：byte　**屬性**：私有
- **功能**：RSS 間接重定向表，決定雜湊結果到接收佇列的對映；同區域也承載 RSS key。

**操作舉例**

```c
RTL_W8(tp, Rss_indir_tbl + i, queue_mask);
```

#### `0xB8` RSS_CTRL　[私有]

- **域**：RSS　**訪問寬度**：dword　**屬性**：私有
- **功能**：RSS 控制（使能/雜湊型別）。

**操作舉例**

```c
RTL_W32(tp, RSS_CTRL, RSS_ENABLE | RSS_HASH_IPV4_TCP);
```

#### `0xC0` Q_NUM_CTRL　[私有]

- **域**：RSS　**訪問寬度**：dword　**屬性**：私有
- **功能**：佇列數量控制（與 IntrMask3 同位址，依版本複用）。

**操作舉例**

```c
RTL_W32(tp, Q_NUM_CTRL, (nq - 1) << 8);
```

### G12 隱藏除錯、電源、MCU 與 eFuse

#### `0x6D` MACDBG　[隱藏]

- **域**：除錯　**訪問寬度**：byte　**屬性**：隱藏
- **功能**：MAC 除錯，配合 CPlusCmd 的 Macdbgo_oe/Macdbgo_sel 引出內部訊號。

**操作舉例**

```c
u8 mdbg = RTL_R8(tp, MACDBG);
```

#### `0x6E` GPIO　[私有]

- **域**：GPIO　**訪問寬度**：byte　**屬性**：私有
- **功能**：通用 IO（GPIO_en=位0），控制外部器件。

**操作舉例**

```c
RTL_W8(tp, GPIO, RTL_R8(tp, GPIO) | GPIO_OUT);
```

#### `0x6F` PMCH　[私有]

- **域**：電源　**訪問寬度**：byte　**屬性**：私有
- **功能**：電源管理通道。

**操作舉例**

```c
u8 pmch = RTL_R8(tp, PMCH);
```

#### `0xD1` DBG_reg　[隱藏]

- **域**：除錯　**訪問寬度**：dword　**屬性**：隱藏
- **功能**：內部除錯觀測點。

**操作舉例**

```c
u32 dbg = RTL_R32(tp, DBG_reg);
```

#### `0xD2` TwiCmdReg　[私有]

- **域**：兩線　**訪問寬度**：dword　**屬性**：私有
- **功能**：兩線（TWI/I2C 風格）命令暫存器，與外部/內部從裝置通訊。

**操作舉例**

```c
RTL_W32(tp, TwiCmdReg, twi_cmd);
```

#### `0xD3` MCUCmd_reg　[隱藏]

- **域**：MCU　**訪問寬度**：dword　**屬性**：隱藏
- **功能**：MCU 命令/狀態：Now_is_oob=位7、Txfifo_empty=位5、Rxfifo_empty=位4。

**操作舉例**

```c
u32 mcu = RTL_R32(tp, MCUCmd_reg);
```

#### `0xDA` RxMaxSize　[公開]

- **域**：MAC　**訪問寬度**：word　**屬性**：公開
- **功能**：最大接收幀尺寸。

**操作舉例**

```c
RTL_W16(tp, RxMaxSize, 9000);
```

#### `0xDC` EFUSEAR　[私有]

- **域**：eFuse　**訪問寬度**：dword　**屬性**：私有
- **功能**：eFuse 訪問，命令/就緒隨 eFuse 版本（V1/V2/V3），位址掩碼0x3FF，資料掩碼0xFF，失敗返回0xFF。

**操作舉例**

```c
RTL_W32(tp, EFUSEAR, EFUSE_CMD_READ | (efuse_addr & 0x3FF));
u8 val = RTL_R32(tp, EFUSEAR) & 0xFF;
```

### G13 OCP

#### `0xB0` OCPDR/MACOCP　[私有]

- **域**：OCP　**訪問寬度**：dword　**屬性**：私有
- **功能**：OCP 資料；Reg 掩碼0xFF，Data 掩碼0xFFFF。

**操作舉例**

```c
u32 od = RTL_R32(tp, OCPDR);
RTL_W32(tp, OCPDR, val);
```

#### `0xB4` OCPAR/SecMAC0　[私有]

- **域**：OCP　**訪問寬度**：dword　**屬性**：私有
- **功能**：OCP 位址（複用第二 MAC 低字）；GPHY 寫 0x8000F060、讀 0x0000F060。

**操作舉例**

```c
RTL_W32(tp, OCPAR, 0x8000F060);
```

#### `0xB8` PHYOCP/SecMAC4　[私有]

- **域**：OCP　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY OCP（複用第二 MAC 高字）；基頁 0x0A40。

**操作舉例**

```c
RTL_W32(tp, PHYOCP, (gphy_reg << 16) | gphy_data);
```

### G14 命令增強、功能事件與中斷緩解

#### `0xE0` CPlusCmd　[公開]

- **域**：命令　**訪問寬度**：dword　**屬性**：公開
- **功能**：命令增強，Bist、除錯、強制半雙工/流控、ASF、包計數、VLAN、校驗、PCIDAC。

| 位段 | 名稱 | 含義 |
|---|---|---|
| 15 | EnableBist | 內建自測 |
| 14 | Macdbgo_oe | 除錯輸出使能 |
| 13 | Normal_mode | 正常模式 |
| 12~10 | Force_halfdup/rxflow/txflow | 強制半雙工/流控 |
| 8 | ASF | ASF |
| 7 | PktCntrDisable | 禁包計數 |
| 6 | RxVlan | VLAN 剝離 |
| 5 | RxChkSum | RX 校驗 |
| 4 | PCIDAC | 64 位定址 |
| 4~2 | Macdbgo_sel | 除錯選擇 |

**操作舉例**

```c
RTL_W32(tp, CPlusCmd, RTL_R32(tp, CPlusCmd) | RxChkSum | RxVlan);
```

#### `0xE2` IntrMitigate　[私有]

- **域**：中斷　**訪問寬度**：word　**屬性**：私有
- **功能**：中斷緩解，合併中斷降低 CPU 佔用。

**操作舉例**

```c
RTL_W16(tp, IntrMitigate, miti);
```

#### `0xEC` MTPS　[公開]

- **域**：MAC　**訪問寬度**：byte　**屬性**：公開
- **功能**：最大傳送包大小。

**操作舉例**

```c
RTL_W8(tp, MTPS, MTPS_JUMBO);
```

#### `0xF0` FuncEvent　[私有]

- **域**：功能事件　**訪問寬度**：dword　**屬性**：私有
- **功能**：功能事件狀態。

**操作舉例**

```c
u32 fe = RTL_R32(tp, FuncEvent);
```

#### `0xF2` PPSW　[私有]

- **域**：功能事件　**訪問寬度**：dword　**屬性**：私有
- **功能**：包處理/電源開關控制。

**操作舉例**

```c
RTL_W32(tp, PPSW, ppsw_val);
```

#### `0xF4` FuncEventMask　[私有]

- **域**：功能事件　**訪問寬度**：dword　**屬性**：私有
- **功能**：功能事件遮蔽。

**操作舉例**

```c
RTL_W32(tp, FuncEventMask, fe_mask);
```

#### `0xF8` FuncPresetState / CMAC_IBCR0　[私有]

- **域**：功能事件/in-band　**訪問寬度**：byte/dword　**屬性**：私有
- **功能**：功能預置狀態；CMAC in-band 控制 IBCR0（光纖 SerDes 管理）。

**操作舉例**

```c
RTL_W8(tp, 0xF8, preset);
RTL_W32(tp, CMAC_IBCR0, ibcr);
```

#### `0xFC` FuncForceEvent / IBCR2　[私有]

- **域**：功能事件/in-band　**訪問寬度**：byte/dword　**屬性**：私有
- **功能**：強制功能事件；CMAC IBCR2。

**操作舉例**

```c
RTL_W8(tp, 0xFC, force_evt);
```

#### `0xFA/0xFB` CMAC_IBIMR0/IBISR0　[私有]

- **域**：in-band　**訪問寬度**：dword　**屬性**：私有
- **功能**：CMAC in-band 中斷遮蔽/狀態，主要用於光纖。

**操作舉例**

```c
RTL_W32(tp, 0xFA, ibim);
u32 ibis = RTL_R32(tp, 0xFB);
```

---

## 六、DMA 描述符逐位詳解

### 6.1 描述符結構

```c
struct TxDesc { u32 opts1; u32 opts2; u64 addr; };            /* 16B */
struct RxDesc { u32 opts1; u32 opts2; u64 addr; };            /* 16B */
struct RxDescV2 { u32 opts1; u32 opts2; u64 addr;
                  u32 rsvd1; u32 RSSResult; u64 rsvd2; };     /* 32B */
```

### 6.2 通用位

| 位 | 名稱 | 含義 |
|---|---|---|
| 31 | DescOwn | 1=網絡卡所有 |
| 30 | RingEnd | 環結尾 |
| 29 | FirstFrag | 首分片 |
| 28 | LastFrag | 末分片 |

### 6.3 傳送 opts1

| 位 | 名稱 | 含義 |
|---|---|---|
| 27 | LargeSend | TSO |
| 26 | GiantSendv4 | GSOv4 |
| 25 | GiantSendv6 | GSOv6 |
| 18 | TxIPCS | IP 校驗 |
| 17 | TxUDPCS / TxVlanTag | UDP 校驗 / VLAN |
| 16 | TxTCPCS / LargeSend_DP | TCP 校驗 / TSO |
| 16~26 | MSS（移位16，掩碼0x7FF） | 11 位 MSS |

### 6.4 傳送 opts2（C/CP 風格）

| 位 | 名稱 |
|---|---|
| 31/30/29/28 | TxUDPCS_C / TxTCPCS_C / TxIPCS_C / TxIPV6F_C |

### 6.5 接收 opts1

| 位 | 名稱 | 含義 |
|---|---|---|
| 18 | PID1 | 協議位1（UDP） |
| 17 | PID0 | 協議位0（TCP） |
| 16 | RxIPF / RxVlanTag | IP 失敗 / VLAN |
| 15 | RxUDPF | UDP 失敗 |
| 14 | RxTCPF | TCP 失敗 |

協議：UDP=PID1、TCP=PID0、IP=PID1|PID0。

### 6.6 接收 opts2（C/CP 風格）

RxV6F=位31、RxV4F=位30。

### 6.7 RxDescV2 與 RSSResult

V2 描述符 32 位元組，多出的 `RSSResult` 記錄硬體計算的 RSS 雜湊型別與值，驅動據此（或直接由硬體佇列）分發到對應 CPU 核心。

### 6.8 環規模

| 引數 | 值 |
|---|---|
| 預設 TX/RX | 1024 |
| 範圍 | 32~1024 |
| 對齊 | 256 位元組 |
| 最大 RX 佇列 | 4 |

---

## 七、PHY 暫存器：標準 MII 與私有頁

### 7.1 標準 Clause 22（0x00~0x1F）

| 位址 | 名稱 | 功能 |
|---|---|---|
| 0x00 | BMCR | 復位、速率、雙工、AN、斷電 |
| 0x01 | BMSR | 鏈路、能力、錯誤 |
| 0x02/0x03 | PHY ID1/2 | 廠商 ID |
| 0x04 | ANAR | 通告能力 |
| 0x05 | ANLPAR | 夥伴能力 |
| 0x06 | ANER | 協商擴充 |
| 0x09 | 1000BASE-T 控制 | 1G控制 |
| 0x0A | 1000BASE-T 狀態 | 1G狀態 |
| 0x1F | 頁選擇 | 切私有頁 |

### 7.2 私有頁機制

寫 0x1F 選頁（如 0x0A43、0x0A40 等），再訪問 0x10~0x19 等暫存器，實現龐大私有空間。驅動中大量使用 0x13/0x14/0x15/0x19 成對設定（如寫 0x13 選暫存器、0x14 寫資料）。

```c
rtl8168_mdio_write(tp, 0x1f, 0x0a43);
rtl8168_mdio_write(tp, 0x13, 0x8169);
rtl8168_mdio_write(tp, 0x14, 0x18c1);
```

### 7.3 同源關係

晶片內1G PHY 與獨立 **RTL8211 1G PHY 同源**，是其整合版本；光纖型號外接 RTL8211FS（見第十四章）。

---

## 八、ERI / OCP 私有與隱藏暫存器

### 8.1 ERI 位址（經 ERIAR/ERIDR）

| 位址 | 屬性 | 用途 |
|---|---|---|
| 0xC0 | 私有 | 設定/清 0 |
| 0xB8/0xD4/0xDC | 私有 | 讀-改-寫設定 |
| 0xE8 | 私有 | 命令 |
| 0x1B0/0x1D0 | 隱藏 | 通道/功能控制 |
| 0x1AE | 私有 | 狀態位（位13） |
| 0x1BC | 私有 | 寫 0x11 |
| 0x1EA | 私有 | 讀改寫 |
| 0x2F8/0x2FC | 私有 | 設定/狀態 |
| 0x3F8/0x3FC | 私有 | 除錯/清狀態 |
| 0x5F0 | 私有 | 寫 0x4F00/0x4000 |

### 8.2 OCP MAC 位址（經 OCPAR/OCPDR）

| 位址 | 屬性 | 用途 |
|---|---|---|
| 0xD006 | 隱藏 | 版本二次確認 |
| 0xC140/0xC142 | 私有 | 寫 0xFFFF |
| 0xD3C0/0xD3C2 | 私有 | 設定 |
| 0xD420 | 私有 | 讀改寫 |
| 0xDC04/0xDC20 | 私有 | 功能狀態/開關 |
| 0xE052 | 私有 | 讀改寫 |
| 0xE098 | 私有 | 寫 0x0AA2/0xC302 |
| 0xEA80 | 私有 | 清 0 |
| 0xFC26/0xFC38 | 隱藏 | 補丁基址/使能 |

### 8.3 GPHY OCP 常量

| 常量 | 值 |
|---|---|
| GPHY 寫/讀 | 0x8000F060 / 0x0000F060 |
| 基頁 | 0x0A40 |

---

## 九、韌體位元組碼直譯器（主機執行）

### 9.1 關鍵概念：韌體不是在網絡卡 CPU 上跑

RTL8168 的 `.fw` 檔案（rtl8168d/e/f/g/h...fw）是一段 **PHY 設定位元組碼**，由**主機驅動裡的直譯器逐條執行**，最終翻譯成一系列 MDIO 讀寫，而不是下載到網絡卡內部 CPU 執行。這與真正的網絡卡韌體（在晶片內 MCU 執行）不同，需特別注意。

### 9.2 韌體頭 fw_info

```c
struct fw_info {
    u32 magic;                 /* 魔數校驗 */
    char version[32];          /* 版本字串 */
    __le32 fw_start;           /* 位元組碼起始偏移 */
    __le32 fw_len;             /* 位元組碼長度 */
    u8 chksum;                 /* 整檔案累加和應為 0 */
} __packed;
```

驅動載入時校驗 magic、長度、校驗和，失敗則拒絕使用。

### 9.3 指令集（14 個 opcode）

每條指令編碼在一個字的高 4 位（opcode = action >> 28），其餘為引數。

| Opcode | 名稱 | 作用 |
|---|---|---|
| 0x0 | PHY_READ | 讀 PHY 暫存器 |
| 0x1 | PHY_DATA_OR | 讀出值按位或 |
| 0x2 | PHY_DATA_AND | 讀出值按位與 |
| 0x3 | PHY_BJMPN | 條件非零跳轉（迴圈） |
| 0x4 | PHY_MDIO_CHG | 切換 MDIO/目標 |
| 0x7 | PHY_CLEAR_READCOUNT | 清讀計數 |
| 0x8 | PHY_WRITE | 寫 PHY |
| 0x9 | PHY_READCOUNT_EQ_SKIP | 讀計數相等則跳過 |
| 0xA | PHY_COMP_EQ_SKIPN | 比較相等跳過 N 條 |
| 0xB | PHY_COMP_NEQ_SKIPN | 比較不等跳過 N 條 |
| 0xC | PHY_WRITE_PREVIOUS | 寫前一次讀出的值 |
| 0xD | PHY_SKIPN | 無條件跳 N 條 |
| 0xE | PHY_DELAY_MS | 延時毫秒 |

### 9.4 執行模型

```c
while (pc < fw_len) {
    action = code[pc++];
    switch (action >> 28) {
    case PHY_READ:   reg = mdio_read(action & 0x1f); break;
    case PHY_WRITE:  mdio_write(action & 0x1f, val); break;
    case PHY_DELAY_MS: msleep(action & 0xffff); break;
    case PHY_BJMPN:  if (cond) pc = target; break;
    /* ...其餘 opcode 處理讀改寫/跳轉/計數 */
    }
}
```

### 9.5 設計意義

- 用可更新的位元組碼描述 PHY 初始化序列，**新矽步進只需更新 .fw 而不必改驅動邏輯**；
- 支援條件判斷、迴圈、延時，可表達"讀-判斷-改-寫"的複雜校準流程；
- 韌體檔案放在 `/lib/firmware/`，經 `request_firmware()` 獲取；缺失時驅動用內建預設表或報錯。

---

## 十、RSS 多佇列與中斷

### 10.1 佇列拓撲

- 最多 **2 個 TX 佇列、4 個 RX 佇列**（R8168_MAX_RX_QUEUES=4）；
- 佇列數量暫存器 Q_NUM_CTRL_8168=0xC0，寫 `ilog2(佇列數)` 設定；
- 每佇列獨立描述符環與 NAPI 上下文。

### 10.2 RSS 硬體組成

| 元件 | 位址 | 作用 |
|---|---|---|
| RSS Key | 0x90 | 40 位元組雜湊金鑰 |
| 間接表 | 0x90 起 | 雜湊→佇列對映 |
| RSS 控制 | 0xB8 | 使能/雜湊型別（Toeplitz） |

硬體對入幀四元組（或二元組）做 Toeplitz 雜湊，查間接表得到目標佇列，把幀寫入對應 RX 環並在 RxDescV2 的 RSSResult 給出雜湊值。

### 10.3 中斷方式

| 方式 | 說明 |
|---|---|
| 傳統 INTx | 單中斷，相容舊平臺 |
| MSI | 單向量、記憶體寫、無共享 |
| MSI-X | 最多 4 向量，每佇列一個，綁不同 CPU |

MSI-X 下各 RX 佇列中斷可綁到不同 CPU（/proc/interrupts 檢視），實現收包並行，避免單核瓶頸。

### 10.4 NAPI 與中斷緩解

中斷觸發後 NAPI 輪詢批次收包，配合 IntrMitigate/中斷合併（coalesce）在高吞吐時減少中斷次數，兼顧吞吐與 CPU。

---

## 十一、硬體卸載逐項

### 11.1 能力總表

| 能力 | 執行位置 | 描述符/暫存器 |
|---|---|---|
| RX 校驗和 | MAC | RxIPF/RxTCPF/RxUDPF |
| TX IPv4/IPv6 校驗 | MAC | TxIPCS/TxTCPCS/TxUDPCS |
| TSO / TSO6 | 分段引擎 | LargeSend/GiantSendv4/v6 + MSS |
| 分散聚合 SG | DMA | 多描述符分片 |
| VLAN TX/RX | MAC | TxVlanTag/RxVlan |
| 64 位 DMA | PCI DAC | PCIDAC |
| RXFCS/RXALL | MAC | 診斷/混雜 |

### 11.2 型號差異

- 早期 B 版本能力較弱（部分 offload 受限）；
- 後期型號普遍支援 IPv6 校驗、TSO6、完整 VLAN；
- 能力隨 CFG 動態宣告，Unknown 走最小集，保證穩定。

### 11.3 流控 802.3x

CPlusCmd 強制位 + PHY 自動協商 pause，配合 FIFO 防丟幀。

---

## 十二、自檢、回路與 CDT 線纜診斷

### 12.1 ethtool 自檢

```bash
ethtool -t eth0          # 觸發驅動註冊的自檢項
```

### 12.2 MAC 回路測試（rtl8168_mac_loopback_test）

驅動構造 60 位元組幀（載荷為遞增的 0x5A 模式，型別 0x0800），置 TxConfig 回路位使幀自發自收，再 `memcmp` 比對收發資料，驗證 MAC 內部資料通路。

```c
RTL_W32(tp, TxConfig, (RTL_R32(tp, TxConfig) & ~0x00060000) | 0x00020000);
txd->opts1 = cpu_to_le32(DescOwn | FirstFrag | LastFrag | len);
rtl8168_doorbell(tx_ring);
/* 等待 rxd 所有權迴歸，比對 rx_len 與 memcmp 結果 */
```

### 12.3 CDT 線纜診斷（Cable Diagnostic Test）

CDT 基於 TDR（時域反射）原理，對 4 個雙絞線對逐對測量。驅動透過 procfs 節點 `/proc/net/r8168/<iface>/cdt`（及 `cdt_poe`）暴露。

**前置條件**：
1. 僅 CFG30 等支援的型號（其他返回 EOPNOTSUPP）；
2. 必須先開 testmode：`/sys/class/net/<iface>/rtk_adv/testmode`；
3. PHY 不能處於斷電（BMCR PDOWN）。

**4 個線對**：1-2、3-6、4-5、7-8。

**每對輸出**：

| 欄位 | 含義 |
|---|---|
| length | 線纜長度（米），無法測得為 none |
| status | normal / short / open / mismatch / unknown |
| pp | 故障點距離（米），normal 時為 none |

狀態含義：

| 狀態 | 含義 |
|---|---|
| normal | 正常 |
| short | 短路 |
| open | 開路 |
| mismatch | 線對失配/異常 |
| unknown | 無法判定 |

**PoE 模式**（cdt_poe）：在供電場景下用不同判定邏輯檢測，避免誤判。

### 12.4 測試期間狀態

進入診斷時 `netif_testing_on`，正常流量暫停；結束後 `netif_testing_off` 恢復。

---

## 十三、EEPROM / eFuse / 電源 / WOL

### 13.1 EEPROM 位操作

經 Cfg9346 位模擬 93C46 時序，存放 MAC、設定；支援 ethtool `-e` 讀、`-E` 寫。

### 13.2 eFuse（V1/V2/V3）

無外部 EEPROM 時用晶片內 eFuse 存 MAC/設定，經 EFUSEAR(0xDC) 訪問。三代 eFuse 讀寫命令與就緒標誌不同，驅動按型號選擇，位址 10 位（0x3FF）、資料 8 位。

### 13.3 EEE 節能乙太網路

- 模組引數 `eee_enable` 控制（預設依編譯選項）；
- 鏈路空閒時進入 LPI（低功耗空閒），經 OCP `0xE048` 設 TX LPI 定時器；
- 透過自動協商通告 EEE 能力（PHY 0x10 等）；
- `ethtool --show-eee` / `--set-eee` 檢視與開關。

### 13.4 WOL

Config3 MagicPacket/LinkUp、Config5 UWF/MWF/BWF/LanWake 設定喚醒幀；`ethtool -s eth0 wol g` 使能 magic 喚醒。

---

## 十四、光纖與 Clause 45

### 14.1 光纖型號

部分 RTL8168H 等透過 SerDes 外接 **RTL8211FS** 光纖 PHY（SFP/光模組），管理協議採用 **Clause 45**（MDIO 幀帶裝置號 MMD，區別於 Clause 22 的 5 位暫存器位址）。

### 14.2 in-band 管理

CMAC_IBCR/IBIMR/IBISR 暫存器組處理 in-band 控制與中斷，實現對光模組/SerDes 的狀態監測與事件上報。

### 14.3 電口/光口差異

| 維度 | 電口（銅纜） | 光口 |
|---|---|---|
| PHY | 晶片內/RTL8211 | 外接 RTL8211FS |
| MDIO | Clause 22 | Clause 45 |
| 介質 | 雙絞線 | 光纖/SFP |
| 協商 | 802.3 AN | SerDes/光模組協商 |

---

## 十五、Linux 除錯方法大全

### 15.1 rtltool 使用者態直讀

驅動經 `SIOCRTLTOOL`（SIOCDEVPRIVATE+1）暴露 MAC/PHY/EPHY/ERI/PCI/EEPROM/OOB/MAC-OCP/PHY-OCP 讀寫與 PCI 診斷開關，命令集與 r8101 完全一致。

```c
struct rtltool_cmd { unsigned cmd, offset, len, data; };
/* 命令號：READ_MAC=0, WRITE_MAC=1, READ_PHY=2 ... 見 rtltool.h */
```

完整使用者態程式（與 RTL8101 章節相同，改命令號即可）：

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
ethtool -i eth0              # 驅動/韌體/bus-info
ethtool -g/-G eth0           # 環大小/調整
ethtool -k/-K eth0           # 卸載狀態/開關
ethtool -d eth0              # 暫存器 dump
ethtool -e/-E eth0           # EEPROM 讀/寫
ethtool -t eth0              # 自檢
ethtool -S eth0              # 私有統計
ethtool --show-eee/--set-eee eth0   # EEE
ethtool -a/-c/-C eth0        # 流控/中斷合併/調整
ethtool -l/-L eth0           # 佇列數/調整
ethtool -x eth0              # RSS 間接表/雜湊
ethtool -X eth0 equal 4      # RSS 均勻分到 4 佇列
ethtool -p eth0 10           # 定位
```

### 15.3 驅動 procfs / sysfs（r8168 特色）

```bash
ls /proc/net/r8168/<iface>/
cat /proc/net/r8168/<iface>/cdt        # 線纜診斷（需先開 testmode）
cat /proc/net/r8168/<iface>/cdt_poe    # PoE 線纜診斷
ls /sys/class/net/eth0/rtk_adv/
echo 1 > /sys/class/net/eth0/rtk_adv/testmode   # 進高階測試模式
```

### 15.4 韌體載入排查

```bash
dmesg | grep -i firmware        # 韌體是否找到/校驗失敗
ls -l /lib/firmware/rtl_nic/    # .fw 是否就位
# 缺失時用 linux-firmware 包補齊，或檢查 fw_info 校驗和
```

### 15.5 多佇列與中斷

```bash
cat /proc/interrupts | grep eth0      # 各 MSI-X 向量分佈
# 把佇列中斷綁到指定 CPU
echo 08 > /proc/irq/<irq>/smp_affinity
ls /sys/class/net/eth0/queues/
```

### 15.6 核心日誌與 PCI

```bash
dmesg -w | grep -i eth0
lspci -vvv -s $(ethtool -i eth0 | awk '/bus-info/{print $2}')
modinfo r8168                 # 模組引數（eee_enable 等）
```

### 15.7 動態除錯與 ftrace

```bash
echo 'module r8168 +p' > /sys/kernel/debug/dynamic_debug/control
cd /sys/kernel/debug/tracing
echo function > current_tracer
echo rtl8168* > set_ftrace_filter
echo 1 > tracing_on; cat trace_pipe
```

### 15.8 抓包與丟包/效能

```bash
tcpdump -i eth0 -nn -e -w cap.pcap
dropwatch -l kas
perf top
perf record -g -a -- sleep 10
cat /proc/net/dev
ip -s link show eth0
```

### 15.9 典型問題定位

| 現象 | 排查 |
|---|---|
| 識別為 Unknown | 版本組/ICVerID、HwIcVerUnknown、驅動版本過舊 |
| 鏈路問題 | PHYstatus、回路、CDT、PHY 斷電狀態 |
| 丟包 | -S 統計、FIFO 溢位、dropwatch、環/中斷 |
| 多佇列不併行 | MSI-X 是否生效、RSS 設定(-x)、中斷親和 |
| 韌體報錯 | dmesg、.fw 完整性/校驗和、linux-firmware |
| EEE 引發卡頓 | --set-eee off、LPI 定時器 |
| 光口異常 | Clause 45、CMAC in-band、光模組狀態 |

### 15.10 注意事項

1. CDT 需先開 testmode 且會中斷流量；
2. 寫 eFuse/EEPROM 前先 dump 備份，錯誤可致無法列舉；
3. 私有/隱藏位址隨步進變化，改前讀備份；
4. 韌體位元組碼由主機解釋，除錯 PHY 初始化可直接對照 opcode 單步理解。

---

## 十六、附錄：速查與參考

### 16.1 關鍵位址

| 位址 | 暫存器 | 位址 | 暫存器 |
|---|---|---|---|
| 0x00 | MAC0 | 0x37 | ChipCmd |
| 0x10 | CounterAddr | 0x3E | IntrStatus |
| 0x30 | FLASH | 0x40 | TxConfig |
| 0x50 | Cfg9346 | 0x60 | PHYAR |
| 0x70 | ERI | 0x80 | EPHYAR |
| 0x90 | RSS Key/間接表 | 0xB0 | OCPDR |
| 0xDC | EFUSEAR | 0xE0 | CPlusCmd |
| 0xF8 | PHYIO | — | — |

### 16.2 參考

- Realtek RTL8111B/8168B Registers Datasheet Rev1.0
- r8168 v8.057.00 原始碼：r8168_n.c / r8168.h / r8168_firmware.c / r8168_rss.c / rtltool.c
- 對照：RTL8101（100M）、RTL8125（2.5G）、RTL815x USB 深度手冊、RTL8211/8211FS

> 暫存器/位段/描述符以官方驅動原始碼為準，datasheet 佐證；私有/隱藏內容可能隨矽步進變化，以具體型號驅動版本為準。