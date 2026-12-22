> [English](rtl8125-family-manual.en.md) · [简体中文](rtl8125-family-manual.md) · [**繁體中文**](rtl8125-family-manual.zh-Hant.md)

# RTL8125 家族深度技術手冊：PCI Express 2.5G 多速率乙太網路控制器（增強版）

> 本手冊聚焦 Realtek **RTL8125 家族**（PCIe 介面的 10/100/1000/2500M 四速整合乙太網路控制器），以 RTL815x USB 深度手冊為對標，逐項展開暫存器（公開/私有/隱藏、V1/V2/V4 多版本）、描述符位段、PTP 精確時間、韌體位元組碼、RSS 多佇列、CDT 線纜診斷、DASH、硬體卸載與 **Linux 除錯方法**。
> 依據：**RTL8125B/BS/BI Datasheet Rev1.6**、**RTL8125BG/BGS Datasheet**、官方 Linux 驅動 **r8125 v9.018.00** 原始碼（r8125_n.c / r8125.h / r8125_firmware / r8125_rss / r8125_ptp / r8125_dash / rtltool.c）。

## 目錄

1. 家族定位與總覽
2. 型號列舉與字尾區別（17 CFG）
3. 通訊原理與 2.5G PHY 編碼
4. 主機介面與暫存器訪問機制
5. MMIO 暫存器逐項詳解（V1/V2/V4）
6. DMA 描述符逐位詳解（V3/V4）
7. PHY 暫存器與私有頁
8. ERI / OCP 私有與隱藏暫存器
9. 韌體位元組碼直譯器
10. PTP 精確時間協議
11. RSS 多佇列與中斷
12. 硬體卸載逐項
13. 自檢、回路與 CDT 線纜診斷
14. EEPROM / eFuse / 電源 / WOL / DASH
15. 光纖與 Clause 45
16. Linux 除錯方法大全

---

## 一、家族定位與總覽

### 1.1 單晶片整合

RTL8125 是 Realtek 主流 **2.5G 板載/獨立網絡卡**單晶片，48-QFN 封裝，整合：

- 四速 MAC（10/100/1000/2500）；
- **PCIe 2.1 控制器 + PHY**（1-Lane，2.5/5Gbps）；
- 晶片內多速率 PHY（2.5G 用 PAM16+LDPC，1G用 4D-PAM5）；
- DMA 引擎、FIFO、描述符 ring；
- 管理微處理器（執行韌體）、PTP 硬體、RSS、DASH、雙 VLAN、協議卸載；
- 25MHz 晶振時脈；eFuse/可選 EEPROM。

### 1.2 速率軸定位

| 家族 | 速率 | PCIe | 描述符 | RX 佇列 |
|---|---|---|---|---|
| RTL8101 | 100M | 1.x | 16B | 1 |
| RTL8168 | 1G | 1.x/2.x | 16/32B | 4 |
| **RTL8125** | **2.5G** | **2.1** | **32B/16B** | **最多16** |

### 1.3 同源關係

MAC/描述符/間接通道與 RTL8168、RTL815x 一脈相承；晶片內 PHY 與獨立 **RTL8221 2.5G PHY 同源**。

---

## 二、型號列舉與字尾區別

### 2.1 PCI Device ID

| ID | 說明 |
|---|---|
| 0x8125 | 標準 2.5G |
| 0x8162 | 把 2.5G 型號列舉為1G相容型號 |

### 2.2 完整型號表（CFG2~17）

| CFG | 型號 | 韌體 |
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

### 2.3 字尾含義

- **A/B/D**：基礎步進，逐代改進 PHY、功耗、卸載；
- **P（BP/CP）**：增強修訂步進；
- **K（8125K、8168KB/KD、9151A）**：衍生/市場細分編號；
- **8168KB/KD**：以 8168 命名的相容/降速衍生；
- **BS**：內建交換式穩壓器（Buck）版本；
- **BI**：工業級（Industrial），更寬溫/可靠；
- **BG/BGS**：B 步進的封裝/穩壓器細分。

### 2.4 版本識別

同樣讀 TxConfig 的版本組與 ICVerID，結合 OCP/eFuse 區分；無法識別置 Unknown 走保守路徑。0x8162 列舉下驅動按1G能力執行，保證舊平臺相容。

---

## 三、通訊原理與 2.5G PHY 編碼

### 3.1 傳送/接收資料通路

與 RTL8168 相同的描述符 + 匯流排主控 DMA + FIFO + MAC 架構，區別在 PHY 編碼與更寬的 FIFO/佇列。

### 3.2 2.5G 物理編碼（關鍵）

- **2.5G**：4 對雙絞線、每對 **PAM16**（16 電平脈衝幅度調製，格雷碼對映降低誤碼），符號率約 **200MBaud**，配合 **LDPC** 前向糾錯，在 CAT5e 上實現 2.5Gbps；
- **1G**：沿用 **4D-PAM5**（5 電平、4 維聯合編碼）；
- 100M/10M：傳統 PAM3/MLT-3 等。

### 3.3 流控與 FIFO

802.3x PAUSE + 更大 FIFO，突發流量不丟幀；PHYstatus 給出速率/雙工/流控。

---

## 四、主機介面與暫存器訪問機制

### 4.1 PCIe 2.1 與 MMIO

PCIe 2.1 單 Lane（2.5/5Gbps），BAR 對映後 MMIO 訪問，支援 8/16/32 位。

### 4.2 多版本暫存器體系

RTL8125 暫存器隨硬體演進分 **V1（傳統）/V2（中斷/緩解）/V4（eFuse 新一代）**，驅動按 `HwCurrIsrVer` 選擇對應暫存器組與描述符格式。

### 4.3 六類私有通道

PHYAR/PHYIO/EPHYAR/CSI/ERI/OCP，位段編碼與 RTL8168 一致（PHY Flag 0x80000000、reg 移位16、data 掩碼0xFFFF；OCP GPHY 寫/讀 0x8000F060/0x0000F060、基頁0x0A40）。

---

## 五、MMIO 暫存器逐項詳解

> 標註 [公開]/[私有]/[隱藏] 及版本（V1/V2/V4）。

### G1 MAC 位址與多播

#### `0x00` MAC0　[公開]

- **域**：MAC　**訪問寬度**：dword　**屬性**：公開
- **功能**：硬體 MAC 位址低 4 位元組（IDR0~IDR3），當前生效的單播 MAC，可讀寫。

**操作舉例**

```c
/* 讀 MAC0（dword） */
u32 idr0 = RTL_R32(tp, MAC0);
/* 寫 MAC0（執行時改 MAC，斷電恢復 eFuse/EEPROM 預設） */
RTL_W32(tp, MAC0, *(u32 *)(sa->sa_data));
```

#### `0x04` MAC4　[公開]

- **域**：MAC　**訪問寬度**：word　**屬性**：公開
- **功能**：硬體 MAC 位址高 2 位元組（IDR4~IDR5）。

**操作舉例**

```c
/* 讀 MAC4（word） */
u16 idr4 = RTL_R16(tp, MAC4);
/* 寫 MAC4 */
RTL_W16(tp, MAC4, *(u16 *)(sa->sa_data + 4));
```

#### `0x08` MAR0　[公開]

- **域**：MAC　**訪問寬度**：dword　**屬性**：公開
- **功能**：多播過濾表起始，8 位元組（MAR0~MAR7）組成 64 位雜湊點陣圖，CRC 雜湊命中對應位則接收多播。

**操作舉例**

```c
/* 讀多播表低 32 位 */
u32 mar0 = RTL_R32(tp, MAR0);
/* 全 1 = 接收所有多播（讀-改-寫思路：直接寫兩字） */
RTL_W32(tp, MAR0, 0xFFFFFFFF);
RTL_W32(tp, MAR0 + 4, 0xFFFFFFFF);
```

### G2 計數器與 LED

#### `0x10` CounterAddrLow　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：Tally 計數器主機記憶體實體位址低 32 位，晶片 DMA 持續把統計值寫入該位址。

**操作舉例**

```c
/* 讀計數器位址低位 */
u32 cal = RTL_R32(tp, CounterAddrLow);
/* 寫計數器位址並復位（CounterReset=位0） */
RTL_W32(tp, CounterAddrLow, (tp->tally_paddr & DMA_BIT_MASK(32)) | CounterReset);
```

#### `0x14` CounterAddrHigh　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：Tally 計數器主機實體位址高 32 位（64 位定址）。

**操作舉例**

```c
u32 cah = RTL_R32(tp, CounterAddrHigh);
RTL_W32(tp, CounterAddrHigh, (u64)tp->tally_paddr >> 32);
```

#### `0x18` CustomLED　[私有]

- **域**：MAC　**訪問寬度**：dword　**屬性**：私有
- **功能**：自定義 LED 行為；另有 LEDSEL_1/2/3（0x84/0x86/0x96）多組 LED 選擇。

**操作舉例**

```c
u32 led = RTL_R32(tp, CustomLED);
RTL_W32(tp, CustomLED, led | LED_BLINK_SLOW);
```

### G3 描述符環基址

#### `0x20` TxDescStartAddrLow　[公開]

- **域**：DMA　**訪問寬度**：dword　**屬性**：公開
- **功能**：普通優先順序 TX 描述符環（NPQ）物理基址低 32 位，需 256 位元組對齊。

**操作舉例**

```c
u32 tdl = RTL_R32(tp, TxDescStartAddrLow);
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
- **功能**：RX 描述符環物理基址低 32 位。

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

### G4 Flash、中斷設定、命令

#### `0x30` FLASH　[私有]

- **域**：韌體　**訪問寬度**：dword　**屬性**：私有
- **功能**：Flash/韌體介面，配合韌體載入與狀態查詢。

**操作舉例**

```c
u32 flash = RTL_R32(tp, FLASH);
```

#### `0x34` INT_CFG0_8125　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：中斷設定 0，多向量/中斷模式選擇。

**操作舉例**

```c
u32 ic0 = RTL_R32(tp, INT_CFG0_8125);
RTL_W32(tp, INT_CFG0_8125, ic0 | MSIX_AUTO_CLEAR);
```

#### `0x7A` INT_CFG1_8125　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：中斷設定 1，補充中斷腳位/向量行為。

**操作舉例**

```c
RTL_W32(tp, INT_CFG1_8125, RTL_R32(tp, INT_CFG1_8125) & ~INT_PIN_SEL);
```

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

| 位段 | 值 |
|---|---|
| StopReq | 0x80 |
| CmdReset | 0x10 |
| CmdRxEnb | 0x08 |
| CmdTxEnb | 0x04 |
| RxBufEmpty | 0x01 |

**操作舉例**

```c
/* 軟復位 */
RTL_W8(tp, ChipCmd, CmdReset);
/* 使能收發（讀-改-寫思路：直接寫組合位） */
RTL_W8(tp, ChipCmd, CmdTxEnb | CmdRxEnb);
u8 cmd = RTL_R8(tp, ChipCmd);
```

#### `0x38` TxPoll　[公開]

- **域**：命令　**訪問寬度**：byte　**屬性**：公開
- **功能**：傳送輪詢，寫 HPQ/NPQ 位通知網絡卡立即輪詢對應 TX 環；另有 TPPOLL_8125=0x90。

| 位段 | 值 |
|---|---|
| HPQ | 0x80 |
| NPQ | 0x40 |
| FSWInt | 0x01 |

**操作舉例**

```c
RTL_W8(tp, TxPoll, NPQ);   /* 通知網絡卡有新 TX 描述符 */
```

### G5 中斷（主 + 多組 V2）

#### `0x3C` IntrMask　[公開]

- **域**：中斷　**訪問寬度**：word　**屬性**：公開
- **功能**：中斷遮蔽，1 表示允許對應中斷。

**操作舉例**

```c
RTL_W16(tp, IntrMask, 0);    /* 初始化遮蔽全部 */
RTL_W16(tp, IntrMask, RxOK | TxOK | LinkChg | RxFIFOOver);
```

#### `0x3E` IntrStatus　[公開]

- **域**：中斷　**訪問寬度**：word　**屬性**：公開
- **功能**：中斷狀態，寫 1 清對應位。

| 位段 | 值 | 位段 | 值 |
|---|---|---|---|
| SYSErr | 0x8000 | RxFIFOOver | 0x0040 |
| PCSTimeout | 0x4000 | LinkChg | 0x0020 |
| SWInt | 0x0100 | RxDescUnavail | 0x0010 |
| TxDescUnavail | 0x0080 | TxErr/TxOK/RxErr/RxOK | 0x0008/4/2/1 |

**操作舉例**

```c
u16 status = RTL_R16(tp, IntrStatus);
RTL_W16(tp, IntrStatus, status);   /* 寫 1 清中斷 */
```

#### 多組 V2 中斷（0x800~0x80A）　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：IMR0~3（0x800/804/808）與 ISR0~3（0x802/806/80A），按佇列/功能分組。

**操作舉例**

```c
u32 isr1 = RTL_R32(tp, 0x802);
RTL_W32(tp, 0x802, isr1);
```

#### V2 原子中斷（0x0D00~0x0D18）　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：用 set/clear 暫存器避免讀-改-寫競爭，適合多佇列併發。

| 位址 | 作用 |
|---|---|
| 0x0D00 / 0x0D0C | IMR 清/置（V2） |
| 0x0D04 | ISR（V2） |
| 0x0D08 / 0x0D0A | TDU/RDU 狀態 |
| 0x0D10 / 0x0D18 | IMR L2 清/置（V4） |
| 0x0D14 | ISR L2（V4） |

**操作舉例**

```c
/* 原子置位（無需先讀，避免多 CPU 競爭） */
RTL_W32(tp, 0x0D0C, RxOK_MSK);
RTL_W32(tp, 0x0D00, RxFIFOOver_MSK);   /* 清遮蔽 */
```

### G6 設定與定時器

#### `0x40` TxConfig　[公開]

- **域**：設定　**訪問寬度**：dword　**屬性**：公開
- **功能**：傳送設定，承載版本識別（版本組 0x7C800000、ICVerID 0x00700000）、DMA 突發（位8~10）、回路（位17）；V2 見 TxConfigV2=0x60B0。

**操作舉例**

```c
u32 tcr = RTL_R32(tp, TxConfig);
u32 group = tcr & 0x7C800000;
/* 設定 DMA 突發（讀-改-寫） */
RTL_W32(tp, TxConfig, (tcr & ~(0x7 << 8)) | (burst << 8));
```

#### `0x44` RxConfig　[公開]

- **域**：設定　**訪問寬度**：dword　**屬性**：公開
- **功能**：接收設定，RX DMA 突發、128 中斷、9356 選擇。

**操作舉例**

```c
u32 rcr = RTL_R32(tp, RxConfig);
RTL_W32(tp, RxConfig, RX_DMA_BURST | RxCfg_128_int_en);
```

#### `0x48` TCTR　[公開]

- **域**：定時器　**訪問寬度**：dword　**屬性**：公開
- **功能**：定時器計數；多組 TCTR0~3（0x48/4C/88/1C）。

**操作舉例**

```c
u32 tctr = RTL_R32(tp, TCTR);
```

### G7 EEPROM、Config0~5

#### `0x50` Cfg9346　[公開]

- **域**：EEPROM　**訪問寬度**：byte　**屬性**：公開
- **功能**：EEPROM 控制/狀態，也用於 bit-bang；Unlock=0xC0/Lock=0。

**操作舉例**

```c
RTL_W8(tp, Cfg9346, Cfg9346_Unlock);   /* 解鎖才能寫 Config */
RTL_W8(tp, Cfg9346, Cfg9346_Lock);
```

#### `0x51` Config0　[公開]

- **域**：設定　**訪問寬度**：byte　**屬性**：公開
- **功能**：基礎設定（電源/能力相關）。

**操作舉例**

```c
u8 cfg0 = RTL_R8(tp, Config0);
```

#### `0x52` Config1　[公開]

- **域**：設定　**訪問寬度**：byte　**屬性**：公開
- **功能**：LED 模式（LEDS1/LEDS0 位7/6）、Speed_down、MEMMAP、IOMAP、VPD、PMEnable。

**操作舉例**

```c
u8 cfg1 = RTL_R8(tp, Config1);
RTL_W8(tp, Config1, (cfg1 & ~0xC0) | LED_MODE_1);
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
- **功能**：BWF/MWF/UWF（位6/5/4）、ECRCEN、Jumbo_En、LanWake、PMEStatus。

**操作舉例**

```c
u8 cfg5 = RTL_R8(tp, Config5);
RTL_W8(tp, Config5, cfg5 | Jumbo_En);
```

#### `0x57` TDFNR　[私有]

- **域**：設定　**訪問寬度**：byte　**屬性**：私有
- **功能**：TX FIFO/描述符控制。

**操作舉例**

```c
u8 tdfnr = RTL_R8(tp, TDFNR);
```

### G8 定時中斷

#### `0x58` TimeInt0　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：定時中斷 0，寫計數週期，到點產生定時中斷（輪詢鏈路/看門狗）。

**操作舉例**

```c
RTL_W32(tp, TimeInt0, period);
u32 t0 = RTL_R32(tp, TimeInt0);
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
- **功能**：定時中斷 3（與 FuncEventMask 同位址空間複用，依版本區分）。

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
| PowerSaveStatus | 0x80 | 節能狀態 |
| TxFlowCtrl/RxFlowCtrl | 0x40/0x20 | 流控 |
| _2500bps | 0x10 | 2.5G（依型號） |
| _100bps/_10bps | 0x08/0x04 | 100M/十兆 |
| LinkStatus | 0x02 | 鏈路 |
| FullDup | 0x01 | 全雙工 |

**操作舉例**

```c
u8 ps = RTL_R8(tp, PHYstatus);
bool link = ps & LinkStatus;
bool fd = ps & FullDup;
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
- **功能**：擴充 PHY 訪問，reg 掩碼0x3F（64 暫存器）。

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
- **功能**：PCI 設定空間間接資料。

**操作舉例**

```c
u32 csi = RTL_R32(tp, CSIDR);
```

#### `0x68` CSIAR　[私有]

- **域**：設定　**訪問寬度**：dword　**屬性**：私有
- **功能**：PCI 設定間接位址，ByteEn 移位12、位址掩碼0xFFF。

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
- **功能**：擴充暫存器間接位址，Type 移位16、ByteEn 移位12、位址4位元組對齊。

**操作舉例**

```c
RTL_W32(tp, ERIAR, 0x80000000 | (ExGMAC << 16) | (0xF << 12) | (offset & 0xFFF));
```

### G11 中斷緩解 V2（0x0A00~0x0A0A）

#### `0x0A00` INT_MITI_V2_0_RX　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：佇列0 接收中斷緩解/合併。

**操作舉例**

```c
RTL_W32(tp, 0x0A00, rx_mitigation);
```

#### `0x0A02` INT_MITI_V2_0_TX　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：佇列0 傳送中斷緩解。

**操作舉例**

```c
RTL_W32(tp, 0x0A02, tx_mitigation);
```

#### `0x0A08` INT_MITI_V2_1_RX　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：佇列1 接收中斷緩解。

**操作舉例**

```c
RTL_W32(tp, 0x0A08, rx_mit1);
```

#### `0x0A0A` INT_MITI_V2_1_TX　[私有]

- **域**：中斷　**訪問寬度**：dword　**屬性**：私有
- **功能**：佇列1 傳送中斷緩解。高吞吐降中斷，低延遲快響應。

**操作舉例**

```c
RTL_W32(tp, 0x0A0A, tx_mit1);
```

### G12 尾指標、關閉指標與 RISC

#### `0x0D30~0x0D3C` SW_TAIL_PTR/HW_CLO_PTR（8125BP）　[私有]

- **域**：DMA　**訪問寬度**：word　**屬性**：私有
- **功能**：軟體尾指標（驅動寫的佇列尾）與硬體關閉指標（硬體處理位置），驅動據此判斷環佔用與回收。

**操作舉例**

```c
RTL_W16(tp, 0x0D30, tail);
u16 clos = RTL_R16(tp, 0x0D32);
```

#### `0x2800` SW_TAIL_PTR0　[私有]

- **域**：DMA　**訪問寬度**：word　**屬性**：私有
- **功能**：主佇列軟體尾指標。

**操作舉例**

```c
RTL_W16(tp, 0x2800, tp->cur_tx);
```

#### `0x2802` HW_CLO_PTR0　[私有]

- **域**：DMA　**訪問寬度**：word　**屬性**：私有
- **功能**：主佇列硬體關閉指標，反映硬體已消費到哪。

**操作舉例**

```c
u16 hwclo = RTL_R16(tp, 0x2802);
```

#### `0x0D20` RISC_IMR（8125BP）　[私有]

- **域**：管理　**訪問寬度**：dword　**屬性**：私有
- **功能**：RISC/管理處理器中斷遮蔽。

**操作舉例**

```c
RTL_W32(tp, 0x0D20, risc_mask);
```

#### `0x0D22` RISC_ISR（8125BP）　[私有]

- **域**：管理　**訪問寬度**：dword　**屬性**：私有
- **功能**：RISC/管理處理器中斷狀態。

**操作舉例**

```c
u32 risc_isr = RTL_R32(tp, 0x0D22);
```

### G13 隱藏除錯、電源、MCU 與 eFuse

#### `0x6D` MACDBG　[隱藏]

- **域**：除錯　**訪問寬度**：byte　**屬性**：隱藏
- **功能**：MAC 內部除錯觀測，配合 CPlusCmd 除錯選擇。

**操作舉例**

```c
u8 mdbg = RTL_R8(tp, MACDBG);
```

#### `0x6E` GPIO　[私有]

- **域**：GPIO　**訪問寬度**：byte　**屬性**：私有
- **功能**：通用 IO 控制。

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
- **功能**：內部除錯觀測。

**操作舉例**

```c
u32 dbg = RTL_R32(tp, DBG_reg);
```

#### `0xD2` TwiCmdReg　[私有]

- **域**：兩線　**訪問寬度**：dword　**屬性**：私有
- **功能**：兩線（TWI）命令介面。

**操作舉例**

```c
RTL_W32(tp, TwiCmdReg, twi_cmd);
```

#### `0xD3` MCUCmd_reg　[隱藏]

- **域**：MCU　**訪問寬度**：dword　**屬性**：隱藏
- **功能**：MCU 命令/狀態（Now_is_oob=位7、Txfifo_empty=位5、Rxfifo_empty=位4）。

**操作舉例**

```c
u32 mcu = RTL_R32(tp, MCUCmd_reg);
```

#### `0xDA` RxMaxSize　[公開]

- **域**：MAC　**訪問寬度**：word　**屬性**：公開
- **功能**：最大接收幀大小。

**操作舉例**

```c
RTL_W16(tp, RxMaxSize, 9000);
```

#### `0xDC` EFUSEAR　[私有]

- **域**：eFuse　**訪問寬度**：dword　**屬性**：私有
- **功能**：eFuse 訪問，支援 V1/V2/V3 命令，位址掩碼0x3FF、資料掩碼0xFF。

**操作舉例**

```c
RTL_W32(tp, EFUSEAR, EFUSE_CMD_READ | (addr & 0x3FF));
u8 val = RTL_R32(tp, EFUSEAR) & 0xFF;
```

### G14 OCP、命令增強、雙 VLAN 與功能事件

#### `0xB0` OCPDR　[私有]

- **域**：OCP　**訪問寬度**：dword　**屬性**：私有
- **功能**：OCP 資料暫存器。

**操作舉例**

```c
RTL_W32(tp, OCPDR, val);
u32 od = RTL_R32(tp, OCPDR);
```

#### `0xB4` OCPAR　[私有]

- **域**：OCP　**訪問寬度**：dword　**屬性**：私有
- **功能**：OCP 位址暫存器（複用第二 MAC0）。

**操作舉例**

```c
RTL_W32(tp, OCPAR, 0x80000000 | ocp_addr);
```

#### `0xB8` PHYOCP　[私有]

- **域**：OCP　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY OCP（複用第二 MAC4）。

**操作舉例**

```c
RTL_W32(tp, PHYOCP, phy_ocp_val);
```

#### `0xE0` CPlusCmd　[公開]

- **域**：命令　**訪問寬度**：dword　**屬性**：公開
- **功能**：命令增強，Bist、除錯、強制半雙工/流控、ASF、包計數、VLAN、校驗、PCIDAC。

**操作舉例**

```c
u32 cpc = RTL_R32(tp, CPlusCmd);
RTL_W32(tp, CPlusCmd, cpc | RxChkSum | RxVlan);
```

#### `0xE2` IntrMitigate　[私有]

- **域**：中斷　**訪問寬度**：word　**屬性**：私有
- **功能**：中斷緩解。

**操作舉例**

```c
RTL_W16(tp, IntrMitigate, miti);
```

#### `0xEC` MTPS　[公開]

- **域**：MAC　**訪問寬度**：byte　**屬性**：公開
- **功能**：最大傳送包大小（Max TX Packet Size）。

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
- **功能**：包處理/電源開關。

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
- **功能**：功能預置狀態；光纖 in-band 控制 IBCR0。

**操作舉例**

```c
RTL_W8(tp, 0xF8, preset);
RTL_W32(tp, CMAC_IBCR0, ibcr);
```

#### `0xFC` FuncForceEvent / IBCR2　[私有]

- **域**：功能事件/in-band　**訪問寬度**：byte/dword　**屬性**：私有
- **功能**：強制功能事件；光纖 IBCR2。

**操作舉例**

```c
RTL_W8(tp, 0xFC, force_evt);
```

#### `0xFA/0xFB` IBIMR0/IBISR　[私有]

- **域**：in-band　**訪問寬度**：dword　**屬性**：私有
- **功能**：in-band 中斷遮蔽與狀態（光纖）。

**操作舉例**

```c
RTL_W32(tp, 0xFA, ibim);
u32 ibis = RTL_R32(tp, 0xFB);
```

#### `0x1000` DOUBLE_VLAN_CONFIG　[私有]

- **域**：MAC　**訪問寬度**：dword　**屬性**：私有
- **功能**：雙 VLAN（802.1ad QinQ）設定。

**操作舉例**

```c
RTL_W32(tp, DOUBLE_VLAN_CONFIG, qinq_en);
```

#### `0x203E` TX_NEW_CTRL　[私有]

- **域**：MAC　**訪問寬度**：dword　**屬性**：私有
- **功能**：新傳送控制。

**操作舉例**

```c
RTL_W32(tp, TX_NEW_CTRL, tx_new);
```

---

## 六、DMA 描述符逐位詳解

### 6.1 描述符結構

```c
struct TxDesc { u32 opts1; u32 opts2; u64 addr; u32 rsv[4]; };   /* 32B */
struct RxDesc { u32 opts1; u32 opts2; u64 addr; };              /* 16B */
struct RxDescV3 { ... RSSResult/HeaderLen/TimeStamp/opts ... }; /* 32B */
struct RxDescV4 { RSSInfo/RSSResult; opts2/opts1; };            /* 16B */
```

### 6.2 通用位

DescOwn=位31、RingEnd=位30、FirstFrag=位29、LastFrag=位28。

### 6.3 傳送 opts1

LargeSend=位27、GiantSendv4=位26、GiantSendv6=位25、TxIPCS=位18、TxUDPCS=位17、TxTCPCS=位16；MSS 移位16、掩碼0x7FF。

### 6.4 RxDescV3 雙字佈局（關鍵）

| 雙字 | 內容 |
|---|---|
| DDWord1 | 保留 |
| DDWord2 | RSSResult、HeaderBufferLen、HeaderInfo |
| DDWord3 | addr 或 TimeStampLow/High |
| DDWord4 | opts2/opts1（普通）或 PTP 時間戳高 |

V3 同時承載 RSS 雜湊、協議頭資訊、硬體時間戳（PTP），是 2.5G 主力格式。

### 6.5 RxDescV4 緊湊佈局

DDWord1 為 addr 或 RSSInfo/RSSResult，DDWord2 為 opts2/opts1，僅 16 位元組，節省記憶體；eFuse 新一代型號預設 V4。

### 6.6 描述符型別

普通（NORMAL）、下一頁（NEXT）、PTP 三類，驅動按幀型別解析。

### 6.7 環規模

| 引數 | 值 |
|---|---|
| 預設 TX/RX | 1024 |
| 最小 | 256（8125A 等） |
| 最大 RX 佇列 | 16（V3），8125A 限 4 |
| MSI-X | 8125B/D 最多 32 向量 |

---

## 七、PHY 暫存器與私有頁

### 7.1 標準 Clause 22

BMCR/BMSR、PHY ID1/2、ANAR/ANLPAR/ANER、1G控制/狀態，頁選擇 0x1F。

### 7.2 私有頁與多速率設定

寫 0x1F 選頁後訪問 0x10~0x19，設定 2.5G PAM16/LDPC、1G PAM5、MDI 交叉、TPS、FIFO 等。驅動大量用 0x13/0x14/0x15/0x19 成對訪問。

### 7.3 同源關係

晶片內 PHY 與獨立 **RTL8221 2.5G PHY 同源**；光纖型號外接 RTL8221D（見第十五章）。

---

## 八、ERI / OCP 私有與隱藏暫存器

### 8.1 OCP MAC 位址（經 OCPAR/OCPDR）

| 位址 | 屬性 | 用途 |
|---|---|---|
| 0xC0A6/0xC0AA | 私有 | FIFO NF/NE 閾值 |
| 0xC0B6/0xC0BC | 私有 | 功能使能/寫 0xFF |
| 0xCDD0~0xCDF2 | 私有 | 成組 PHY/DMA 設定 |
| 0xD018/0xD116 | 私有 | 間接選暫存器/寫資料 |
| 0xD42C | 私有 | 狀態位（位8） |
| 0xD440/0xD442 | 私有 | TPS/MDI 反向 |
| 0xD460/0xD4C0 | 私有 | 模式設定 |
| 0xDC04 | 私有 | 功能狀態（位13） |
| 0xE032/0xE040/0xE080/0xE09A/0xE0C6 | 私有 | 讀-改-寫開關 |
| 0xE8DE | 私有 | 位14 設定 |
| 0xFC26/0xFC48 | 隱藏 | 補丁基址/使能 |

### 8.2 ERI 通道

經 ERIAR/ERIDR 訪問 ExGMAC/MSIX/ASF 擴充空間，位段編碼同 RTL8168。

### 8.3 GPHY OCP 常量

寫/讀 0x8000F060/0x0000F060，基頁 0x0A40。

---

## 九、韌體位元組碼直譯器

### 9.1 主機執行模型

與 RTL8168 相同，`.fw` 是主機驅動解釋執行的 PHY 設定位元組碼（opcode 在字高 4 位），非晶片內 CPU 韌體。韌體頭 fw_info 含 magic、version、fw_start、fw_len、chksum（整檔案累加和為 0）。

### 9.2 指令集（14 個，與 r8168 一致）

PHY_READ(0x0)、DATA_OR(0x1)、DATA_AND(0x2)、BJMPN(0x3)、MDIO_CHG(0x4)、CLEAR_READCOUNT(0x7)、WRITE(0x8)、READCOUNT_EQ_SKIP(0x9)、COMP_EQ/NEQ_SKIPN(0xA/B)、WRITE_PREVIOUS(0xC)、SKIPN(0xD)、DELAY_MS(0xE)。

### 9.3 設計意義

新矽步進只更新 .fw；支援條件/迴圈/延時，表達複雜校準；韌體放 `/lib/firmware/rtl_nic/`，經 request_firmware 載入。

---

## 十、PTP 精確時間協議

### 10.1 支援標準

- **IEEE 1588 PTP v1/v2**；
- **802.1AS**（時間敏感網路 gPTP）；
- 配合 SyncE（同步乙太網路）。

### 10.2 PTP 暫存器組（0xE400~0xE44E）

| 位址 | 暫存器 | 作用 |
|---|---|---|
| 0xE400 | PTP_CTL | 控制/使能 |
| 0xE402/0xE404 | PTP_INER/INSR | 中斷遮蔽/狀態 |
| 0xE406 | PTP_SYNCE_CTL | SyncE 控制 |
| 0xE408 | PTP_GEN_CFG | 通用設定 |
| 0xE410~0xE41A | CLK/NS/S 設定 | 時脈/納秒/秒調整 |
| 0xE420~0xE42C | TAI 設定/時間戳 | TAI 時脈 |
| 0xE430~0xE44E | TRX 時間戳 | 收發時間戳狀態/值 |

### 10.3 時間戳機制

- 接收/傳送時硬體在描述符（RxDescV3/V4）或 PTP 暫存器記錄納秒/秒時間戳；
- 驅動註冊 `ptp_clock_info`，經 PTP 硬體時脈（phc）介面暴露 `/dev/ptpN`；
- 傳送時間戳非同步返回，驅動統計 `tx_hwtstamp_timeouts`、`tx_hwtstamp_skipped`；
- `hwtstamp_config` 設定哪些幀打時間戳（all/ptp v1/v2 event）。

### 10.4 使用者態

```bash
phc2sys -s eth0 -c CLOCK_REALTIME   # PHC 同步系統時脈
ptp4l -i eth0 -m -H                 # 執行 PTP（硬體時間戳）
ethtool -T eth0                     # 檢視時間戳能力
testptp -d /dev/ptp0 -g             # 讀 PHC 時間
```

---

## 十一、RSS 多佇列與中斷

### 11.1 佇列能力

| 型號 | 最大 RX 佇列 | MSI-X |
|---|---|---|
| RTL8125A | 4 | 較少 |
| 8125B/D | 16 | 最多 32 |

### 11.2 RSS 暫存器（獨立於 MMIO 低 256 空間）

| 位址 | 作用 |
|---|---|
| 0x4500 RSS_CTRL | 使能/雜湊型別 |
| 0x4600 RSS_KEY | 雜湊金鑰 |
| 0x4700 RSS_INDIRECTION_TBL | 間接表 |
| 0x4800 Q_NUM_CTRL | 佇列數（寫 ilog2） |

硬體 Toeplitz 雜湊四元組→查間接表→目標佇列，結果在描述符 RSSResult。

### 11.3 中斷與 NAPI

MSI-X 每佇列獨立向量綁不同 CPU；NAPI 輪詢 + 每佇列中斷緩解（0x0A00~0x0A0A），高吞吐低 CPU。

---

## 十二、硬體卸載逐項

### 12.1 能力總表

| 能力 | 說明 |
|---|---|
| RX/TX 校驗和（IPv4/IPv6/TCP/UDP） | 描述符位 |
| TSO/TSO6、GSOv4/v6 | 分段引擎 + MSS |
| SG、64 位 DMA | DMA/PCIDAC |
| 單/雙 VLAN（802.1ad） | DOUBLE_VLAN_CONFIG=0x1000 |
| SCTP 校驗 | 描述符/引擎 |
| PTP 時間戳 | 見第十章 |
| 協議卸載（ARP/NS） | 管理處理器應答 |
| VMQ、DASH、ECMA-393、RealWoW | 虛擬化/管理/遠端喚醒 |
| RXFCS/RXALL | 診斷/混雜 |

### 12.2 雙 VLAN（802.1ad）

支援 QinQ 雙層 VLAN 插入/剝離，DOUBLE_VLAN_CONFIG 設定，服務提供商巢狀 VLAN 場景。

### 12.3 協議卸載

管理處理器可代答 ARP 請求、IPv6 NS（鄰居請求），主機休眠時仍維持網路可達，配合 RealWoW/DASH。

---

## 十三、自檢、回路與 CDT 線纜診斷

### 13.1 ethtool 自檢

```bash
ethtool -t eth0
```

### 13.2 回路

- MAC 回路：TxConfig 回路位，自發自收驗證 MAC；
- PHY 回路：PHY 暫存器 loopback，驗證編解碼；
- 支援多速率回路（2.5G/1G/100M）。

### 13.3 CDT 線纜診斷（TDR）

經 procfs `/proc/net/r8125/<iface>/cdt`（及 cdt_poe）暴露，需先開 testmode（rtk_adv/testmode），PHY 不能斷電。

4 個線對（1-2、3-6、4-5、7-8），每對輸出：

| 欄位 | 含義 |
|---|---|
| length | 長度（米），上限 110，超出按 110；無法測為 none |
| status | normal/short/open/mismatch |
| pp | 故障點距離（米），normal 為 none |

PoE 模式用於供電場景判定。測試期間 netif_testing 暫停流量。

---

## 十四、EEPROM / eFuse / 電源 / WOL / DASH

### 14.1 EEPROM 與 eFuse

可選 EEPROM（Cfg9346 位操作）或 eFuse（EFUSEAR，V1/V2/V3），存 MAC/設定；ethtool -e/-E 讀寫。

### 14.2 EEE

OCP 0x6048 設 TX LPI 定時器，自動協商通告 EEE；ethtool --show-eee/--set-eee。

### 14.3 WOL

MagicPacket/LinkUp/單播多播廣播喚醒，ethtool -s wol；RealWoW 支援遠端喚醒維持。

### 14.4 DASH 帶外管理

DASH（DMTF 桌面/移動架構）經管理處理器實現帶外管理：主機關機時仍可遠端查詢、管理、喚醒；驅動與韌體經專用緩衝（RECV_FROM_FW/SEND_TO_FW，所有權位 BIT_15）通訊，配合 CMAC 復位/請求標誌。

---

## 十五、光纖與 Clause 45

RTL8125D 等可經 SerDes 外接 **RTL8221D 2.5G 光纖 PHY**（SFP），Clause 45 管理（MMD 裝置號），CMAC in-band 暫存器監測光模組；電口用晶片內 PHY + Clause 22。

---

## 十六、Linux 除錯方法大全

### 16.1 rtltool 使用者態直讀

經 SIOCRTLTOOL（SIOCDEVPRIVATE+1）暴露 MAC/PHY/EPHY/ERI/PCI/EEPROM/OOB/MAC-OCP/PHY-OCP 讀寫與 PCI 診斷，命令集與 r8101/8168 一致。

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

### 16.2 ethtool 全量（含 PTP/時間戳）

```bash
ethtool -i eth0                  # 驅動/韌體/bus
ethtool -g/-G eth0               # 環
ethtool -k/-K eth0               # 卸載（含雙VLAN/SCTP）
ethtool -d eth0                  # 暫存器
ethtool -e/-E eth0               # EEPROM/eFuse
ethtool -t eth0                  # 自檢
ethtool -S eth0                  # 統計（含 hwtstamp 超時/跳過）
ethtool -T eth0                  # 時間戳/PTP 能力
ethtool -x/-X eth0               # RSS 間接表/調整
ethtool -l/-L eth0               # 佇列
ethtool --show-eee/--set-eee eth0 # EEE
ethtool -a/-c/-C eth0            # 流控/中斷合併
ethtool -p eth0                  # 定位
```

### 16.3 PTP/PHC 除錯

```bash
ls /dev/ptp*
phc2sys -s eth0 -c CLOCK_REALTIME -m
ptp4l -i eth0 -m -H
testptp -d /dev/ptp0 -g          # 讀 PHC
testptp -d /dev/ptp0 -p 1000000000   # 週期輸出
```

### 16.4 procfs / sysfs（CDT/testmode/DASH）

```bash
ls /proc/net/r8125/<iface>/
cat /proc/net/r8125/<iface>/cdt        # 線纜診斷
echo 1 > /sys/class/net/eth0/rtk_adv/testmode
ls /sys/class/net/eth0/queues/
```

### 16.5 韌體與多佇列

```bash
dmesg | grep -i firmware
ls /lib/firmware/rtl_nic/rtl8125*
cat /proc/interrupts | grep eth0       # 32 MSI-X 向量分佈
echo <mask> > /proc/irq/<irq>/smp_affinity
```

### 16.6 日誌與 PCI

```bash
dmesg -w | grep -i eth0
lspci -vvv -s $(ethtool -i eth0 | awk '/bus-info/{print $2}')
modinfo r8125
```

### 16.7 動態除錯與 ftrace

```bash
echo 'module r8125 +p' > /sys/kernel/debug/dynamic_debug/control
cd /sys/kernel/debug/tracing
echo function > current_tracer
echo rtl8125* > set_ftrace_filter
echo 1 > tracing_on; cat trace_pipe
```

### 16.8 抓包/丟包/效能

```bash
tcpdump -i eth0 -nn -e -w cap.pcap
dropwatch -l kas
perf top
ip -s link show eth0
cat /proc/net/dev
```

### 16.9 典型問題定位

| 現象 | 排查 |
|---|---|
| 2.5G 協商失敗 | PHY 私有頁、PAM16/LDPC、對端能力、CAT5e 以上線纜 |
| 降為1G | Device ID 0x8162、自動協商、韌體、驅動版本 |
| PTP 異常 | ethtool -T、hwtstamp 設定、tx 時間戳超時統計、PHC |
| 多佇列不併行 | MSI-X、RSS(-x)、中斷親和、佇列數 |
| DASH 不通 | 韌體、DASH 緩衝所有權、CMAC 復位 |
| 丟包 | FIFO、環、dropwatch、中斷緩解、CDT 線纜 |
| EEE 卡頓 | 關 EEE、LPI 定時器 |

### 16.10 注意事項

1. CDT 需 testmode 且中斷流量；
2. 寫 eFuse/EEPROM 前備份，錯誤可致無法列舉；
3. V1/V2/V4 暫存器與描述符隨型號不同，先確認 HwCurrIsrVer；
4. PTP 時間戳分普通/PTP 描述符，解析需按型別；
5. 韌體位元組碼由主機解釋，可對照 opcode 單步除錯 PHY 初始化。

---

## 十七、附錄：速查與參考

### 17.1 關鍵位址

| 位址 | 暫存器 | 位址 | 暫存器 |
|---|---|---|---|
| 0x00 | MAC0 | 0x37 | ChipCmd |
| 0x10 | CounterAddr | 0x40 | TxConfig |
| 0x30 | FLASH | 0x60 | PHYAR |
| 0x70 | ERI | 0x80 | EPHYAR |
| 0xB0 | OCPDR | 0xDC | EFUSEAR |
| 0xE0 | CPlusCmd | 0x1000 | DOUBLE_VLAN |
| 0x4500 | RSS_CTRL | 0x4600 | RSS_KEY |
| 0x4700 | RSS 間接表 | 0x4800 | Q_NUM_CTRL |
| 0x6048 | EEE LPI | 0x60B0 | TxConfigV2 |
| 0xE400~0xE44E | PTP 組 | — | — |

### 17.2 參考

- RTL8125B/BS/BI Datasheet Rev1.6、RTL8125BG/BGS Datasheet
- r8125 v9.018.00 原始碼：r8125_n.c / r8125.h / firmware / rss / ptp / dash / rtltool
- 對照：RTL8101（100M）、RTL8168（1G）、RTL815x USB 深度手冊、RTL8221/8221D
- Linux：linuxptp（ptp4l/phc2sys）、ethtool、Documentation/networking/

> 暫存器/位段/描述符以官方驅動原始碼為準，datasheet 佐證；私有/隱藏內容可能隨矽步進變化，以具體型號驅動版本為準。