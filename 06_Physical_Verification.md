---
title: 06. Physical Verification
nav_order: 7
---

# 06. Physical Verification（實體驗證：DRC & LVS）

## 1. 步驟目的與實體驗證總覽

完成 APR 佈局與繞線後，產出的 **GDSII 版圖（`CHIP_lab.gds`）** 僅是一堆幾何多邊形資料。在交付晶圓代工廠製造（Tape-out）之前，必須使用 **Siemens Calibre** 進行兩大核心實體驗證（Sign-off），確保晶片「做得出來」且「電路功能與設計一致」：

* **DRC（Design Rule Check，設計規則檢查）：** 檢查版圖中的金屬線寬（Width）、線距（Spacing）、通孔覆蓋（Enclosure）與密度等幾何尺寸，是否符合晶圓代工廠製程規範（如 U18 1P6M 製程規則），確保良率與可製造性。
* **LVS（Layout Versus Schematic，佈局與電路圖比對）：** 從 GDSII 版圖中萃取出實際的電晶體與連線網表（Layout Netlist），與邏輯電路網表（Source SPICE Netlist）進行比對，確認元件數量、尺寸與腳位連接關係（包含 `VCC` / `GND` 電源與訊號線）完全一致，無短路（Short）或斷路（Open）。

### 1.1 Physical Verification 標準執行流程

完整的實體驗證流程依序分為以下四個階段（詳細操作與指令將於後方章節逐一拆解）：

<div style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 8px; margin: 20px 0; padding: 16px; background: #f8fafc; border: 1px solid #cbd5e1; border-radius: 10px;">
<div style="background: #eff6ff; border: 1.5px solid #2563eb; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 115px;">
<div style="font-weight: bold; color: #1e40af; font-size: 13px;">1. 環境與檔案準備</div>
<div style="color: #475569; font-size: 11px;">確認 GDS 與 Netlist</div>
</div>
<div style="color: #64748b; font-weight: bold;">→</div>
<div style="background: #eff6ff; border: 1.5px solid #2563eb; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 115px;">
<div style="font-weight: bold; color: #1e40af; font-size: 13px;">2. Calibre DRC</div>
<div style="color: #475569; font-size: 11px;">幾何設計規則檢查</div>
</div>
<div style="color: #64748b; font-weight: bold;">→</div>
<div style="background: #eff6ff; border: 1.5px solid #2563eb; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 115px;">
<div style="font-weight: bold; color: #1e40af; font-size: 13px;">3. Netlist 轉換</div>
<div style="color: #475569; font-size: 11px;">v2lvs 轉 SPICE</div>
</div>
<div style="color: #64748b; font-weight: bold;">→</div>
<div style="background: #eff6ff; border: 1.5px solid #2563eb; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 115px;">
<div style="font-weight: bold; color: #1e40af; font-size: 13px;">4. Calibre LVS</div>
<div style="color: #475569; font-size: 11px;">版圖與電路一致性比對</div>
</div>
</div>

---

## 2. 階段一：環境與檔案準備

在啟動驗證工具前，請先確認前級 `05. Layout` 階段輸出的檔案已齊備，並切換至實體驗證工作目錄（例如 `202612VLSI/PV/` 或指定驗證資料夾）：

* **版圖檔案：** `CHIP_lab.gds`（由 ICC `write_stream` 匯出之最終版圖，需包含 Bonding Pad 與頂層紅色 Pin Text Label）。
* **佈局後網表：** `CHIP_pr.v`（由 ICC `write_verilog -pg` 匯出，必須保留 `VCC` / `GND` 電源與接地腳位定義，且不包含無邏輯功能的 Filler 元件）。
* **製程驗證規則檔（Rule File）：** 確認工作目錄內已連結對應製程（U18 1P6M）的 DRC Rule File、LVS Rule File 以及標準元件庫與 I/O Pad 的 SPICE 子電路檔（`.spi` / `.cdl`）。

> **上機提醒**：執行驗證前，請確認相關腳本與 Rule File 內的路徑已修改為自己的工作站帳號名稱（預設為學號），避免讀取到他人的舊版檔案。

---

## 3. 階段二：Calibre DRC（設計規則檢查）

### 3.1 執行方式

進入 DRC 工作目錄後，可透過指令模式（Batch Mode）執行或開啟 Calibre Interactive GUI 介面檢視結果：

```csh
calibre -drc -hier -hyper drc.rule | tee drc.log
```

若需開啟圖形介面（Calibre RVE）定位違規座標，請在啟動後載入 `CHIP_lab.gds` 與 DRC 結果資料庫（`*.drc.results`）：

```csh
calibre -gui &
```

### 3.2 結果確認與除錯重點

* **檢查總結報告（`*.drc.summary`）：** 檢視檔案最下方的 `TOTAL DRC Results Generated` 統計數值，確認各項規則皆為 `0`（無違法項目）。
* **RVE 錯誤定位：** 若有 DRC 違規，可在 Calibre RVE 視窗中雙擊錯誤項目，版圖視窗會自動縮放並高亮標示違規位置（例如金屬間距不足、Via 數量不足或 Label 層級錯誤）。
* **排除建議：** 輕微的局部繞線違規可回到 ICC 進行微調；若大量違規則需檢查 `05_route.tcl` 的繞線規則或 `06_finish.tcl` 的 Bonding Pad 對齊座標。

{: .warning }
> **關於本教學驗證環境的適用範圍聲明**
> * **教學目的：** 本網頁內容僅聚焦於實體驗證（Physical Verification / DRC）的入門觀念與基本除錯流程，協助了解如何檢視幾何佈局違規（如 Width、Spacing、Enclosure 等基礎規則）。
> * **環境限制：** 受限於 **TSRI 工作站規範，目前伺服器環境內僅開放驗證到 Base Rule**，其檢查項目並不完整，**無法直接滿足實際晶片下線（Tape-out）的最終簽核（Sign-off）標準**。
> * **進階調整：** 實際執行晶片下線時，必須依據製程廠的最終下線規範，完整執行並通過全部 **9 條 DRC Rule**（涵蓋 Base Rule、Antenna Rule、Metal/Poly Density 等進階檢查），同時查閱對應的 **Design Rule Manual（DRM）** 與 **Calibre Rule Deck 說明**進行完整驗證與修正。

---

## 4. 階段三：Netlist 轉換（`v2lvs` 轉 SPICE 格式）

由於 Calibre LVS 比對的是 SPICE 電晶體級網表，因此必須先使用 `v2lvs` 工具，將 ICC 輸出的 Verilog 網表（`CHIP_pr.v`）轉換為 SPICE 格式（`CHIP_pr.spi`），並同時引入標準元件庫與 I/O Pad 的底層電路定義：

```csh
v2lvs -v CHIP_pr.v \
      -l std_cell.v \
      -l io_pad.v \
      -s std_cell.spi \
      -s io_pad.spi \
      -o CHIP_pr.spi \
      -s1 VCC \
      -s0 GND
```

* **指令參數說明：**
  * `-v`：輸入 ICC 輸出的佈局後 Verilog 網表（`CHIP_pr.v`）。
  * `-l`：載入標準元件與 I/O Pad 的 Verilog 行為宣告檔，供 `v2lvs` 解析模組腳位順序。
  * `-s`：引入標準元件與 I/O Pad 的 SPICE 實體子電路檔（`.spi`），建立底層電晶體連接資訊。
  * `-o`：指定輸出的 Top-level SPICE 網表檔名（`CHIP_pr.spi`）。
  * `-s1` / `-s0`：指定全晶片預設的電源（`VCC`）與接地（`GND`）全域網路名稱。

---

## 5. 階段四：Calibre LVS（佈局與電路圖比對）

### 5.1 執行方式（Phantom-view LVS）

在數位 Cell-Based 設計流程中，標準元件與 I/O Pad 內部已完成驗證，因此通常採用 **Phantom-view LVS**（僅比對元件外框接腳與頂層繞線連接關係，不深入展開標準元件內部電晶體）：

```csh
calibre -lvs -hier -spice layout.spi lvs.rule | tee lvs.log
```

*(亦可透過 `calibre -gui &` 選擇 **LVS** 模式，在 Inputs 分頁分別指定 Layout 的 `CHIP_lab.gds` 與 Netlist 的 `CHIP_pr.spi`，確認 Top Cell 名稱皆為 `adder_CHIP` 後點擊 `Run LVS`。)*

### 5.2 結果確認與除錯重點

* **通過標準（Smiley Face）：** 開啟 LVS 報告（`*.lvs.report`），若在報告開頭看到經典笑臉圖示與 **`CORRECT`** 字樣，代表版圖與電路網表的 Port、Instance 與 Net 100% 吻合。
* **常見 LVS 錯誤排查：**
  * **Incorrect Ports（接腳不符）：** 通常是 `06_finish.tcl` 打在 Bonding Pad 上的紅色 Pin Text Label 名稱拼錯、大小寫不符或漏打。
  * **Short（電源或訊號短路）：** 常見於 `VCC` 與 `GND` 電源環相撞，或不同訊號線重疊；可透過 Calibre RVE 的 Short Isolation 功能追蹤短路路徑。
  * **Open（斷路）：** 某條訊號線或電源軌未確實連接到目標 Pin（例如忘記執行 `preroute_standard_cells` 或 `derive_pg_connection`）。

> **上機提醒**：完成 DRC（0 Error）與 LVS（`CORRECT`）驗證後，請務必關閉所有 Calibre 與 RVE 視窗，並回到終端機輸入 `exit` 離開，以釋放工作站記憶體與軟體授權。

---

<div class="page-end-nav">
  <span class="page-end-text">恭喜你，課程結束囉~</span>
  <a href="{{ '/' | relative_url }}" class="next-chapter-btn">
    回到首頁  →
  </a>
</div>
