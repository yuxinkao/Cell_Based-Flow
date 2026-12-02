---
title: 04. DFT
nav_order: 5
---
# 04. DFT

---

**使用工具：** Design Compiler (DFT Compiler)

---

## 1. 步驟目的與觀念說明

### 1.1 什麼是可測性設計（Design for Testability, DFT）？

晶片在晶圓廠完成製造後，可能因製程微影偏差、金屬短路或斷路等物理瑕疵導致功能異常。**可測性設計（DFT）** 的目的，就是在設計階段預先植入測試輔助電路，讓晶片下線製作完成後，能透過自動測試機台（如 **Advantest V93000**）快速篩檢出製造瑕疵。進入 DFT 流程前，會使用額外包含測試腳位（`SI`、`SE`、`SO`）的 **Chip-Level 檔案（`adder_CHIP.v`）** 包裝設計模組（`adder.v`），並由 `dft.tcl` 統一驅動整個流程——讀入邏輯合成後的 Netlist、設定 Scan 用的 Clock 與 Reset 條件、將一般 Flip-Flop 替換為可測試的 Scan Flip-Flop 並串接成 **Scan Chain**，最後輸出加入 Scan Chain 的 Netlist 與測試協定檔（`.spf`）。

### 1.2 Scan Chain（掃描鏈）運作原理

在標準數位設計中，內部的 Flip-Flop 層層相連，外部腳位無法直接控制或觀察深層暫存器的狀態。**Scan Chain** 透過將電路中的一般 D Flip-Flop 替換為 **Scan Flip-Flop**，並將所有 Flip-Flop 串接成一條或多條，讓測試機台能直接從 `SI` 灌入 Pattern 做測試（**可控制性，Controllability**），並從 `SO` 讀出內部運算結果（**可觀察性，Observability**）：

<div style="text-align: center; margin: 24px 0;">
<svg width="100%" height="210" viewBox="0 0 760 210" xmlns="http://www.w3.org/2000/svg" style="max-width: 760px; font-family: sans-serif;">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#475569"/>
    </marker>
    <marker id="arrow-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#2563eb"/>
    </marker>
  </defs>

  <!-- Background -->
  <rect x="4" y="4" width="752" height="202" rx="10" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>

  <!-- SI Input -->
  <text x="20" y="65" font-size="13" font-weight="bold" fill="#2563eb">SI (Scan In)</text>
  <line x1="95" y1="60" x2="145" y2="60" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow-blue)"/>

  <!-- Normal Data 1 -->
  <text x="68" y="102" font-size="12" fill="#475569">Data_1</text>
  <line x1="112" y1="98" x2="145" y2="98" stroke="#475569" stroke-width="1.8" marker-end="url(#arrow)"/>

  <!-- MUX 1 -->
  <polygon points="150,45 182,58 182,102 150,115" fill="#e0f2fe" stroke="#0284c7" stroke-width="1.8"/>
  <text x="157" y="68" font-size="10" font-weight="bold" fill="#0369a1">1</text>
  <text x="157" y="102" font-size="10" font-weight="bold" fill="#0369a1">0</text>
  <line x1="182" y1="80" x2="212" y2="80" stroke="#475569" stroke-width="1.8" marker-end="url(#arrow)"/>

  <!-- DFF 1 -->
  <rect x="217" y="45" width="76" height="80" rx="6" fill="#ffffff" stroke="#334155" stroke-width="2"/>
  <text x="226" y="84" font-size="12" font-weight="bold" fill="#0f172a">D</text>
  <text x="275" y="84" font-size="12" font-weight="bold" fill="#0f172a">Q</text>
  <polyline points="245,125 255,113 265,125" fill="none" stroke="#334155" stroke-width="1.8"/>
  <text x="234" y="36" font-size="12" font-weight="bold" fill="#334155">SDFF 1</text>

  <!-- Comb Logic -->
  <rect x="330" y="55" width="96" height="50" rx="8" fill="#fef3c7" stroke="#d97706" stroke-width="1.8"/>
  <text x="346" y="77" font-size="11" font-weight="bold" fill="#92400e">Combinational</text>
  <text x="362" y="93" font-size="11" font-weight="bold" fill="#92400e">Logic</text>

  <!-- Q1 to Comb & MUX2 SI -->
  <line x1="293" y1="80" x2="325" y2="80" stroke="#475569" stroke-width="1.8" marker-end="url(#arrow)"/>
  <circle cx="308" cy="80" r="3.5" fill="#2563eb"/>
  <polyline points="308,80 308,30 442,30 442,60 462,60" fill="none" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow-blue)"/>

  <!-- Comb to MUX2 Data -->
  <line x1="426" y1="80" x2="462" y2="98" stroke="#475569" stroke-width="1.8" marker-end="url(#arrow)"/>

  <!-- MUX 2 -->
  <polygon points="467,45 499,58 499,102 467,115" fill="#e0f2fe" stroke="#0284c7" stroke-width="1.8"/>
  <text x="474" y="68" font-size="10" font-weight="bold" fill="#0369a1">1</text>
  <text x="474" y="102" font-size="10" font-weight="bold" fill="#0369a1">0</text>
  <line x1="499" y1="80" x2="529" y2="80" stroke="#475569" stroke-width="1.8" marker-end="url(#arrow)"/>

  <!-- DFF 2 -->
  <rect x="534" y="45" width="76" height="80" rx="6" fill="#ffffff" stroke="#334155" stroke-width="2"/>
  <text x="543" y="84" font-size="12" font-weight="bold" fill="#0f172a">D</text>
  <text x="592" y="84" font-size="12" font-weight="bold" fill="#0f172a">Q</text>
  <polyline points="562,125 572,113 582,125" fill="none" stroke="#334155" stroke-width="1.8"/>
  <text x="551" y="36" font-size="12" font-weight="bold" fill="#334155">SDFF 2</text>

  <!-- SO Output -->
  <line x1="610" y1="80" x2="655" y2="80" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow-blue)"/>
  <text x="662" y="84" font-size="13" font-weight="bold" fill="#2563eb">SO (Scan Out)</text>

  <!-- SE Control Line -->
  <text x="20" y="156" font-size="13" font-weight="bold" fill="#dc2626">SE (Scan Enable)</text>
  <polyline points="135,152 166,152 166,113" fill="none" stroke="#dc2626" stroke-width="1.8" marker-end="url(#arrow)"/>
  <polyline points="166,152 483,152 483,113" fill="none" stroke="#dc2626" stroke-width="1.8" marker-end="url(#arrow)"/>

  <!-- CLK Control Line -->
  <text x="20" y="186" font-size="13" font-weight="bold" fill="#334155">CLK (Scan Clock)</text>
  <polyline points="135,182 255,182 255,130" fill="none" stroke="#334155" stroke-width="1.8" marker-end="url(#arrow)"/>
  <polyline points="255,182 572,182 572,130" fill="none" stroke="#334155" stroke-width="1.8" marker-end="url(#arrow)"/>
</svg>
</div>

* **新增之三組測試腳位（Test Pins）：**
  * **`SI`（Scan Data In）：** 測試向量（Test Pattern）序列移入的輸入端。
  * **`SE`（Scan Enable）：** 模式切換訊號。當 `SE = 1` 時進入 **Shift Mode**，資料沿著藍色路徑由 `SI` 依序移入各級正反器；當 `SE = 0` 時切回 **Capture Mode**，接收組合邏輯的運算結果並於下一個時脈正緣擷取。
  * **`SO`（Scan Data Out）：** 擷取結果序列移出並供機台比對的輸出端。

---

## 2. 上機實作步驟

### 2.1 工作目錄結構

<div class="ws-path">
~/202612VLSI/DFT/<br>
├── rundft &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# 啟動 DFT Compiler 之執行腳本<br>
├── script/<br>
│ &nbsp;&nbsp;└── dft.tcl &nbsp;&nbsp;&nbsp;# DFT Scan Chain 設定與插入控制腳本<br>
├── log/ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# 存放工具執行紀錄 (dft.log)<br>
├── report/ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# 存放 DFT DRC 檢查、Scan DEF 與測試協定檔 (.spf)<br>
└── output/ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# 存放插入 Scan Chain 後之網表 (*_scan.v) 與延遲檔 (.sdf)
</div>

### 2.2 執行指令與結果確認

1. **切換至 DFT 工作目錄並確認檔案結構：**

```csh
cd ~/202612VLSI/DFT
ls -la
```

確認 `rundft` 與 `script/dft.tcl` 已存在，且 `log/`、`report/`、`output/` 三個輸出資料夾皆已建立。

2. **執行 DFT Scan Chain 插入流程：**

```csh
source rundft
```

該腳本會以無圖形介面模式啟動 Design Compiler（`dc_shell-t -no_gui`）讀取 `script/dft.tcl`，並將完整執行過程同步輸出至 `log/dft.log`。

3. **檢查執行紀錄與輸出檔案：**
   * **確認 DRC 零違規：** 開啟 `report/dft_drc_pre` 與 `report/dft_drc`，確認顯示 `Test Design rule checking did not find violations`，確保時脈、非同步重置與掃描腳位皆受控。
   * **確認 Scan Cell 替換成功：** 檢視 `output/adder_chip_scan.v`，確認內部暫存器已由一般 DFF 替換為具備 `.SI` 與 `.SE` 腳位的 Scan Flip-Flop，且首尾已正確串接至 `SI` 與 `SO`。
   * **確認交付檔案齊全：** 確認 `output/` 與 `report/` 中已順利產出後續 Gate-Level 模擬、ATPG 與 APR 所需的網表（`.v`）、延遲檔（`.sdf`）、時序限制檔（`.sdc`）、掃描鏈順序檔（`.def`）與測試協定檔（`.spf`）。

---

## 3. `dft.tcl` 核心指令解析

> **上機提醒：** 本範例提供的 `dft.tcl` 著重於展示單一掃描鏈（Single Scan Chain）的標準建置與檔案輸出流程。由於腳本中未額外設定外部 `set_input_delay` 與 `set_output_delay`，執行過程中出現 `UID-401` 或 `no_input_delay` 等 Warning 皆屬正常現象；實際晶片下線時，仍須依據封裝腳位上限與測試機台規格調整多條 Scan Chain 數量與相關時序限制。

```tcl
set_app_var company "E112, NCUE"
set_app_var designer "Your_Name"

set TOP_MODULE adder_DFT_CHIP

# 環境設定
set_app_var search_path     ". <製程庫搜尋路徑> $search_path"
set_app_var target_library  "<Core_Worst.db> <IO_Worst.db>"
set_app_var link_library    "* $target_library dw_foundation.sldb <Core_Best.db> <IO_Best.db>"

# 讀取合成後之 Gate-Level Netlist
read_verilog -netlist ../dc/output/<合成後網表檔名>.v
current_design $TOP_MODULE

link

create_clock -name clk -period 10 -waveform {0 5} [get_ports clk]

set_ideal_network [get_ports clk]
set_dont_touch_network [get_ports clk]

set_ideal_network [get_ports arst_n]
set_dont_touch_network [get_ports arst_n]

set MAX_LOAD 80
set_load $MAX_LOAD [all_outputs]

set_scan_configuration -style multiplexed_flip_flop

set_dft_signal -view existing_dft -type ScanClock -timing {4.5 5.5} -port clk
set_dft_signal -view existing_dft -type Reset -active_state 0 -port arst_n
set_scan_state test_ready
set_dft_signal -view spec -type ScanDataIn -port SI
set_dft_signal -view spec -type ScanDataOut -port SO
set_dft_signal -view spec -type ScanEnable -port SE
set_scan_configuration -chain_count 1
set_scan_path chain1 -scan_data_in SI -scan_data_out SO
set_scan_configuration -clock_mixing no_mix

create_test_protocol

dft_drc > ./report/dft_drc_pre

compile -scan

preview_dft
insert_dft

dft_drc > ./report/dft_drc

write -format verilog -hierarchy -output "./output/adder_chip_scan.v"
write_sdf -version 2.1 -context verilog -load_delay net ./output/adder_chip_scan.sdf
write_sdc -version 2.1 ./report/adder_chip_scan.sdc
write_scan_def -output ./report/adder_chip_scan.def
write_test_protocol -output ./report/adder_chip_scan.spf

exit
```

### 關鍵指令逐段說明

* **掃描正反器架構（`set_scan_configuration -style multiplexed_flip_flop`）：**
  指定採用業界最通用的 MUX-D 型 Scan Flip-Flop（在原 DFF 資料輸入端前加入 2 對 1 多工器，由 `SE` 切換資料來源）。
* **宣告既有時脈與重置訊號（`-view existing_dft`）：**
  * `ScanClock`：將 `clk` 宣告為掃描時脈，`-timing {4.5 5.5}` 設定為符合 Return-to-Zero（RTZ）規範的測試脈衝（於 `10 ns` 週期內的 `4.5 ns` 升緣觸發、`5.5 ns` 降緣歸零；起始時間不可設為 `0`）。
  * `Reset`：宣告 `arst_n` 為低態有效（`-active_state 0`）的非同步重置腳位，確保在測試移位期間重置訊號維持非致能狀態，不會誤清正反器數值。
* **設定設計狀態（`set_scan_state test_ready`）：**
  告知工具目前讀入的網表已完成邏輯合成、尚未包含掃描鏈，後續執行 `compile -scan` 時需將一般 DFF 替換為 Scan Cell。
* **宣告新增之測試腳位與路徑（`-view spec`）：**
  分別定義 `SI`（`ScanDataIn`）、`SO`（`ScanDataOut`）與 `SE`（`ScanEnable`）的腳位角色；設定全晶片串成 `1` 條掃描鏈（`-chain_count 1`），並加上 `-clock_mixing no_mix` 禁止不同時脈域的正反器混串在同一條鏈上，避免 Clock Skew 導致移位錯誤。
* **設計規則檢查與掃描鏈插入（`dft_drc`、`compile -scan`、`insert_dft`）：**
  先透過 `create_test_protocol` 與 `dft_drc` 驗證電路是否符合可測性規範；接著執行 `compile -scan` 將一般正反器映射為 Scan Flip-Flop，最後由 `preview_dft` 與 `insert_dft` 完成所有 Scan Cell 的首尾串接。
* **後端與測試交付檔案輸出：**
  * `adder_chip_scan.v` / `.sdf`：插入掃描鏈後的 Gate-Level Netlist 與標準延遲檔，供 Post-DFT Gate-Level Simulation 與後續 APR 佈局繞線使用。
  * `adder_chip_scan.def`：記錄 Scan Chain 元件串接順序的 SCANDEF 檔，供後端 APR 工具進行 **Scan Chain Reordering** 以縮短繞線長度。
  * `adder_chip_scan.spf`：STIL 格式的測試協定檔，可直接匯入 ATPG 工具（如 TetraMAX）自動產生高涵蓋率的測試向量（Test Patterns）。

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/05_Layout.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：05. Layout  ➔
  </a>
</div>
