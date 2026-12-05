---
title: 06. Physical Verification
nav_order: 7
---

# 06. Physical Verification（DRC & LVS）

## 1. 驗證目的

完成 APR 佈局與繞線後，產出的 **GDSII 版圖（`CHIP_lab.gds`）** 僅是一堆幾何多邊形資料。在交付晶圓代工廠製造（Tape-out）之前，必須使用 **Calibre** 進行兩大驗證，確保晶片「做得出來」且「電路功能與設計一致」：

* **DRC（Design Rule Check，設計規則檢查）：** 檢查版圖中的金屬線寬（Width）、線距（Spacing） 與密度等尺寸，是否符合晶圓代工廠製程規範，確保良率與可製造性。
* **LVS（Layout Versus Schematic，佈局與電路圖比對）：** 從 GDSII 版圖中萃取出實際的 Layout Netlist，並與 Source SPICE Netlist 進行比對，確認元件數量、尺寸與腳位連接關係（包含 `VCC` / `GND` 電源與訊號線）完全一致，無短路（Short）或斷路（Open）。

### 1.1 Physical Verification 執行流程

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
<div style="color: #475569; font-size: 11px;">Layout 與電路一致性比對</div>
</div>
</div>

---

## 2. 階段一：環境與檔案準備

在啟動 Calibre 前，請先確認 `05. Layout` 階段輸出的檔案已齊備，並切換至 `202612VLSI/DRC/` 資料夾：

* **Layout 檔案：** `CHIP_lab.gds`（由 ICC `write_stream` 匯出之最終 gds，需包含 Bonding Pad 與頂層紅色 Pin Text Label）。
* **佈局後 Netlist：** `CHIP_pr.v`（由 ICC `write_verilog -pg` 匯出，必須保留 `VCC` / `GND` 電源與接地腳位定義，且不包含無邏輯功能的 Filler 元件）。
* **製程驗證規則檔（Rule File）：** 對應製程（U18 1P6M）的 DRC Rule File、LVS Rule File 以及標準元件庫與 I/O Pad 的 SPICE 子電路檔（`.spi` / `.cdl`）。

> **上機提醒**：執行驗證前，請確認相關腳本與 `rundrc` 內的路徑已修改為自己的工作站帳號名稱（預設為學號）。

---

## 3. 階段二：Calibre DRC（設計規則檢查）

### 3.1 執行方式

進入 `DRC` 工作目錄後，先在終端機切換至 C shell，接著執行 `rundrc` 腳本，待終端機顯示環境選單（Menu）時輸入 **`23`** 以載入（`source`）Calibre 驗證環境並啟動 DRC 檢查：

```csh
csh
source rundrc
# 待終端機顯示環境選單（Menu）時，輸入 23 載入 Calibre 環境
```

### 3.2 結果確認與除錯重點

* **檢查總結報告（`*.drc.summary`）與 RVE 視窗：** 執行完畢後會自動開啟 **Calibre RVE（Results Viewing Environment）** 視窗，或可開啟目錄下的 `*.drc.summary` 檢視各規則的錯誤統計數量。
* **可容許的基礎密度違規（Waivable Density Errors）：** 在本次教學範例中，由於晶片設計規模較小，且未額外填入虛設金屬（Dummy Metal / Diffusion Fill），因此執行 Base Rule 時左側清單會出現數項與**最小圖層密度（Minimum Density）**或**注意事項（Notice）**相關的紅色 `×` 違規，這在未加 Dummy Fill 的教學版圖中屬於**可容許（Waivable）的正常現象**；除此之外，其餘幾何線寬（Width）、線距（Spacing）與通孔覆蓋（Enclosure）規則皆須為 `0`。
* **RVE 錯誤定位與排除：** 若出現非密度類的實體幾何違規，可在 RVE 左側清單雙擊該錯誤項目，系統會自動縮放版圖視窗並高亮標示違規座標，此時需回到 ICC 調整繞線或 Bonding Pad 對齊位置後重新匯出 GDSII 驗證。

<!-- 階段二：Calibre RVE 檢查結果示意卡片 -->
<div class="icc-preview-card">
<div class="icc-preview-header">
介面與結果示意：Calibre RVE 檢視 <code>BaseRule.db</code> 驗證結果畫面
</div>
<div class="icc-preview-body">
<div class="icc-bar">
<strong>1. 頂部工具列與資料庫狀態：</strong><br>
視窗標題顯示目前載入的驗證結果資料庫（<code>BaseRule.db</code>），工具列可切換篩選條件（<code>Filter: Show All</code>），檢視所有檢查項目的通過（綠色勾勾）與違規（紅色叉叉）狀態。
</div>
<div class="icc-layout-stage">
<div style="display:grid; grid-template-columns: 215px minmax(0, 1fr); gap: 12px; width: 100%; align-items: stretch; box-sizing: border-box;">
<div style="min-width: 0; overflow: hidden; border: 1px solid #c9bba6; border-radius: 6px; background-color: #ffffff; display: flex; flex-direction: column;">
<div style="display: grid; grid-template-columns: 1fr 44px; background-color: #e3d8c6; border-bottom: 1px solid #c9bba6; padding: 5px 8px; font-weight: 700; font-size: 11.5px; color: #4a3b2c;">
<span>Check / Cell</span>
<span style="text-align: right;">Results</span>
</div>
<div style="font-family: Consolas, Monaco, monospace; font-size: 11px; color: #2b231a; display: flex; flex-direction: column;">
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px; background-color: #2563eb; color: #ffffff;">
<span>✖ Check DENSITY_OD</span><span style="text-align: right;">1</span>
</div>
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px; border-bottom: 1px solid #f1ece1;">
<span><i style="color:#dc2626; font-style:normal;">✖</i> Check NOTICE_RULE</span><span style="text-align: right;">1</span>
</div>
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px; background-color: #faf7f2; border-bottom: 1px solid #f1ece1;">
<span><i style="color:#dc2626; font-style:normal;">✖</i> Check DENSITY_PO</span><span style="text-align: right;">1</span>
</div>
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px; border-bottom: 1px solid #f1ece1;">
<span><i style="color:#dc2626; font-style:normal;">✖</i> Check DENSITY_M1</span><span style="text-align: right;">1</span>
</div>
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px; background-color: #faf7f2; border-bottom: 1px solid #f1ece1;">
<span><i style="color:#dc2626; font-style:normal;">✖</i> Check DENSITY_M2</span><span style="text-align: right;">1</span>
</div>
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px; border-bottom: 1px solid #f1ece1;">
<span><i style="color:#dc2626; font-style:normal;">✖</i> Check DENSITY_M3</span><span style="text-align: right;">1</span>
</div>
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px; background-color: #faf7f2; border-bottom: 1px solid #f1ece1;">
<span><i style="color:#dc2626; font-style:normal;">✖</i> Check DENSITY_M4</span><span style="text-align: right;">1</span>
</div>
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px; border-bottom: 1px solid #f1ece1;">
<span><i style="color:#dc2626; font-style:normal;">✖</i> Check DENSITY_M5</span><span style="text-align: right;">1</span>
</div>
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px; background-color: #faf7f2; border-bottom: 1px solid #f1ece1;">
<span><i style="color:#dc2626; font-style:normal;">✖</i> Check DENSITY_M6</span><span style="text-align: right;">1</span>
</div>
<div style="display: grid; grid-template-columns: 1fr 32px; padding: 4px 8px;">
<span><i style="color:#16a34a; font-style:normal;">✔</i> Check DENSITY_INFO</span><span style="text-align: right;">0</span>
</div>
</div>
</div>
<div style="min-width: 0; overflow: hidden; display: flex; flex-direction: column; gap: 8px;">
<div style="flex: 2; min-height: 135px; background-color: #ffffff; border: 1px solid #c9bba6; border-radius: 6px; padding: 10px 12px; font-family: Consolas, Monaco, monospace; font-size: 12px; color: #3d3124; display: flex; flex-direction: column; justify-content: space-between;">
<div><span style="color: #dc2626; font-weight: bold;">1</span> <span style="color: #7c6f64;">(Selected Violation Instance)</span></div>
<div style="align-self: center; text-align: center; color: #8c7b6b; font-family: 'Noto Sans TC', sans-serif; font-size: 12.5px;">
違規座標與實體幾何清單區<br>
<span style="font-size: 11.5px;">（雙擊左側錯誤項目可展開座標並於 Layout 視窗高亮定位）</span>
</div>
<div style="height: 10px;"></div>
</div>
<div style="flex: 1; min-height: 75px; background-color: #ffffff; border: 1px solid #c9bba6; border-radius: 6px; padding: 10px 12px; font-family: Consolas, Monaco, monospace; font-size: 11.5px; line-height: 1.55; color: #3d3124;">
<div style="color: #1d4ed8; font-weight: bold;">Rule File Pathname: &lt;Process_DRC_Rule_File&gt;</div>
<div>Minimum layer density requirement over chip evaluation window.</div>
<div style="color: #7c4d25;">（說明：此類錯誤僅為未填 Dummy Fill 導致之基礎密度不足提示，教學實作可忽略）</div>
</div>
</div>
</div>
<div class="icc-stage-notes">
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#dc2626; border:1px solid #991b1b;"></span>
<div>
<strong>2. 左側 Check / Cell 違規清單（可容許的密度錯誤）：</strong><br>
清單中顯示的紅色 <code>×</code> 皆集中於各層（OD、Poly、Metal 1 ~ Metal 6）的<strong>最小面積密度檢查</strong>與 Notice 提示。因教學電路面積小且未執行 Dummy Metal 填充，屬於<strong>可容許（Waivable）的違規</strong>，不影響電路功能與基礎幾何驗證。
</div>
</div>
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#2563eb; border:1px solid #1e40af;"></span>
<div>
<strong>3. 右側座標檢視與底部規則說明區：</strong><br>
選取任一規則後，右上方視窗會列出具體違規編號，右下方則會顯示該條規則的說明文字；若出現非密度類的實體短路或間距錯誤，可雙擊座標編號直接跳轉至版圖位置進行修正。
</div>
</div>
</div>
</div>
<div class="icc-bar icc-bar-bottom">
<strong>4. 階段完成確認：</strong><br>
確認左側 RVE 清單中<strong>僅剩上述可容許的密度與 Notice 提示</strong>，且無任何線寬（Width）、線距（Spacing）或接腳標籤（Label）幾何錯誤後，即可關閉 RVE 視窗並進入下一階段 <strong>LVS 驗證</strong>。
</div>
</div>
</div>

<style>
  .icc-preview-card {
    border: 1.5px solid #4a3b2c;
    border-radius: 10px;
    background-color: #fbf8f1;
    overflow: hidden;
    margin: 20px 0;
    font-family: "Noto Sans TC", "Microsoft JhengHei", sans-serif;
    color: #3d3124;
    box-shadow: 0 2px 6px rgba(74, 59, 44, 0.06);
  }
  .icc-preview-header {
    background-color: #4a3b2c;
    color: #ffffff;
    padding: 12px 18px;
    font-size: 15px;
    font-weight: 600;
    letter-spacing: 0.5px;
  }
  .icc-preview-header code {
    background-color: rgba(255, 255, 255, 0.16);
    color: #f7e7ce;
    padding: 2px 6px;
    border-radius: 4px;
    font-family: Consolas, Monaco, monospace;
    font-size: 13.5px;
  }
  .icc-preview-body {
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .icc-bar {
    background-color: #f2ece1;
    border: 1px solid #dfd5c5;
    border-radius: 6px;
    padding: 10px 14px;
    font-size: 14px;
    line-height: 1.65;
  }
  .icc-bar-bottom {
    border-color: #8c6239;
    background-color: #f7f1e6;
  }
  .icc-preview-body code {
    background-color: #ebe2d3;
    color: #7c4d25;
    padding: 1px 5px;
    border-radius: 4px;
    font-family: Consolas, Monaco, monospace;
    font-size: 13px;
  }
  .icc-layout-stage {
    border: 1.5px dashed #b8a894;
    border-radius: 8px;
    background-color: #fcfaf5;
    padding: 14px;
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  .icc-stage-notes {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 12px;
    font-size: 14px;
    line-height: 1.65;
  }
  .icc-note-item {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    background-color: #f5efe4;
    padding: 10px 12px;
    border-radius: 6px;
    border: 1px solid #e3d8c6;
  }
  .icc-dot {
    width: 12px;
    height: 12px;
    border-radius: 3px;
    margin-top: 5px;
    flex-shrink: 0;
  }
</style>

{: .warning }
> **關於本教學驗證環境的適用範圍**
> * **教學目的：** 本網頁內容僅針對於 Physical Verification / DRC 的入門觀念，協助了解如何檢視幾何佈局違規。
> * **環境限制：** 受限於 **TSRI 工作站規範，目前伺服器環境內僅開放驗證到 Base Rule**，其檢查項目並不完整，**無法直接滿足實際晶片下線（Tape-out）的最終簽核（Sign-off）標準**。
> * **進階調整：** 實際執行晶片下線時，必須依據製程廠的最終下線規範，完整執行並通過全部 **9 條 DRC Rule**（涵蓋 Base Rule、Antenna Rule、Metal/Poly Density 等進階檢查）進行完整驗證與修正。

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
