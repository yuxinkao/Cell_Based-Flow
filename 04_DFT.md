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

晶片在晶圓廠完成製造後，可能因製程微影偏差、金屬短路或斷路等物理瑕疵導致功能異常。**可測性設計（DFT）** 的目的，就是在設計階段預先植入測試輔助電路，讓晶片下線製作完成後，能透過自動測試機台（如 **Advantest V93000**）快速篩檢出製造瑕疵。進入 DFT 流程前，會使用額外包含測試腳位（`SI`、`SE`、`SO`）的 **Chip-Level 檔案（`adder_CHIP.v`）** 包裝設計模組（`adder.v`），並由 `dft.tcl` 統一驅動整個流程——讀入邏輯合成後的 Netlist、設定 Scan 用的 Clock 與 Reset 條件、將一般 Flip-Flop 替換為可測試的 Scan Flip-Flop 並串接成 **Scan Chain**，最後輸出加入 Scan Chain 的 Netlist 與其他相關輸出檔。

### 1.2 Scan Chain 運作原理

在標準數位設計中，內部的 Flip-Flop 層層相連，外部腳位無法直接控制或觀察深層暫存器的狀態。**Scan Chain** 透過將電路中的一般 D Flip-Flop 替換為 **Scan Flip-Flop**，並將所有 Flip-Flop 串接成一條或多條，讓測試機台能直接從 `SI` 灌入 Pattern 做測試（**可控制性，Controllability**），並從 `SO` 讀出內部運算結果（**可觀察性，Observability**）：

<div style="text-align: center; margin: 24px 0;">
<svg width="100%" height="495" viewBox="0 0 760 495" xmlns="http://www.w3.org/2000/svg" style="max-width: 760px; font-family: sans-serif;">
  <defs>
    <marker id="arrow-gray" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#94a3b8"/>
    </marker>
    <marker id="arrow-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#2563eb"/>
    </marker>
    <marker id="arrow-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#059669"/>
    </marker>
    <marker id="arrow-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#dc2626"/>
    </marker>
    <marker id="arrow-dark" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#334155"/>
    </marker>
  </defs>

  <!-- ==================== 1. SHIFT MODE (SE = 1) ==================== -->
  <rect x="4" y="4" width="752" height="234" rx="10" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5"/>
  <rect x="18" y="14" width="250" height="24" rx="5" fill="#2563eb"/>
  <text x="28" y="30" font-size="12.5" font-weight="bold" fill="#ffffff">1. Shift Mode（SE = 1）：串接移位路徑</text>
  <text x="280" y="30" font-size="12" fill="#1e40af">SEL 選擇 TD 腳位，測試向量由 SI 依序移入，或將結果由 SO 移出</text>

  <!-- SFF 1 (Shift) -->
  <text x="218" y="54" font-size="12.5" font-weight="bold" fill="#1e3a8a">SFF 1</text>
  <rect x="195" y="60" width="84" height="102" rx="4" fill="#ffffff" stroke="#2563eb" stroke-width="2"/>
  <text x="203" y="79" font-size="11.5" fill="#94a3b8">D</text>
  <text x="203" y="102" font-size="12" font-weight="bold" fill="#2563eb">TD</text>
  <text x="203" y="125" font-size="11.5" font-weight="bold" fill="#dc2626">SEL</text>
  <polyline points="195,141 204,147 195,153" fill="none" stroke="#334155" stroke-width="1.8"/>
  <text x="207" y="152" font-size="11.5" font-weight="bold" fill="#334155">CK</text>
  <text x="228" y="155" font-size="11" fill="#64748b">RB</text>
  <circle cx="237" cy="166.5" r="4" fill="#ffffff" stroke="#64748b" stroke-width="1.5"/>
  <text x="260" y="81" font-size="12" font-weight="bold" fill="#2563eb">Q</text>

  <!-- Inactive Data_1 -> D -->
  <text x="112" y="79" font-size="11.5" fill="#94a3b8">Data_1</text>
  <line x1="154" y1="75" x2="190" y2="75" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrow-gray)"/>

  <!-- Active SI -> TD -->
  <text x="22" y="102" font-size="13" font-weight="bold" fill="#2563eb">SI (Scan In)</text>
  <line x1="98" y1="98" x2="190" y2="98" stroke="#2563eb" stroke-width="2.5" marker-end="url(#arrow-blue)"/>

  <!-- Inactive Comb Logic -->
  <rect x="335" y="56" width="98" height="42" rx="8" fill="#f1f5f9" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4,3"/>
  <text x="351" y="74" font-size="11" fill="#94a3b8">Combinational</text>
  <text x="368" y="89" font-size="11" fill="#94a3b8">Logic</text>

  <!-- Q1 -> Comb (Inactive) & SFF2 TD (Active) -->
  <line x1="279" y1="77" x2="330" y2="77" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrow-gray)"/>
  <circle cx="305" cy="77" r="4" fill="#2563eb"/>
  <polyline points="305,77 305,112 452,112 452,98 475,98" fill="none" stroke="#2563eb" stroke-width="2.5" marker-end="url(#arrow-blue)"/>

  <!-- SFF 2 (Shift) -->
  <text x="503" y="54" font-size="12.5" font-weight="bold" fill="#1e3a8a">SFF 2</text>
  <rect x="480" y="60" width="84" height="102" rx="4" fill="#ffffff" stroke="#2563eb" stroke-width="2"/>
  <text x="488" y="79" font-size="11.5" fill="#94a3b8">D</text>
  <text x="488" y="102" font-size="12" font-weight="bold" fill="#2563eb">TD</text>
  <text x="488" y="125" font-size="11.5" font-weight="bold" fill="#dc2626">SEL</text>
  <polyline points="480,141 489,147 480,153" fill="none" stroke="#334155" stroke-width="1.8"/>
  <text x="492" y="152" font-size="11.5" font-weight="bold" fill="#334155">CK</text>
  <text x="513" y="155" font-size="11" fill="#64748b">RB</text>
  <circle cx="522" cy="166.5" r="4" fill="#ffffff" stroke="#64748b" stroke-width="1.5"/>
  <text x="545" y="81" font-size="12" font-weight="bold" fill="#2563eb">Q</text>

  <!-- Comb -> SFF2 D (Inactive) -->
  <line x1="433" y1="75" x2="475" y2="75" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrow-gray)"/>

  <!-- Active Q2 -> SO -->
  <line x1="564" y1="77" x2="625" y2="77" stroke="#2563eb" stroke-width="2.5" marker-end="url(#arrow-blue)"/>
  <text x="633" y="81" font-size="13" font-weight="bold" fill="#2563eb">SO (Scan Out)</text>

  <!-- SE = 1 Control Line -->
  <text x="22" y="196" font-size="12.5" font-weight="bold" fill="#dc2626">SE = 1 (Shift)</text>
  <polyline points="118,192 172,192 172,121 190,121" fill="none" stroke="#dc2626" stroke-width="1.8" marker-end="url(#arrow-red)"/>
  <circle cx="172" cy="192" r="3" fill="#dc2626"/>
  <polyline points="172,192 460,192 460,121 475,121" fill="none" stroke="#dc2626" stroke-width="1.8" marker-end="url(#arrow-red)"/>

  <!-- CLK Control Line -->
  <text x="22" y="220" font-size="12.5" font-weight="bold" fill="#334155">CLK (Pulse)</text>
  <polyline points="118,216 158,216 158,147 190,147" fill="none" stroke="#334155" stroke-width="1.8" marker-end="url(#arrow-dark)"/>
  <circle cx="158" cy="216" r="3" fill="#334155"/>
  <polyline points="158,216 446,216 446,147 475,147" fill="none" stroke="#334155" stroke-width="1.8" marker-end="url(#arrow-dark)"/>


  <!-- ==================== 2. CAPTURE MODE (SE = 0) ==================== -->
  <rect x="4" y="254" width="752" height="234" rx="10" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.5"/>
  <rect x="18" y="264" width="275" height="24" rx="5" fill="#059669"/>
  <text x="28" y="280" font-size="12.5" font-weight="bold" fill="#ffffff">2. Capture Mode（SE = 0）：正常邏輯擷取</text>
  <text x="305" y="280" font-size="12" fill="#065f46">SEL 切回 D 腳位，打 1 個 Clock 擷取組合邏輯運算結果</text>

  <!-- SFF 1 (Capture) -->
  <text x="218" y="304" font-size="12.5" font-weight="bold" fill="#064e3b">SFF 1</text>
  <rect x="195" y="310" width="84" height="102" rx="4" fill="#ffffff" stroke="#059669" stroke-width="2"/>
  <text x="203" y="329" font-size="12" font-weight="bold" fill="#059669">D</text>
  <text x="203" y="352" font-size="11.5" fill="#94a3b8">TD</text>
  <text x="203" y="375" font-size="11.5" font-weight="bold" fill="#059669">SEL</text>
  <polyline points="195,391 204,397 195,403" fill="none" stroke="#334155" stroke-width="1.8"/>
  <text x="207" y="402" font-size="11.5" font-weight="bold" fill="#334155">CK</text>
  <text x="228" y="405" font-size="11" fill="#64748b">RB</text>
  <circle cx="237" cy="416.5" r="4" fill="#ffffff" stroke="#64748b" stroke-width="1.5"/>
  <text x="260" y="331" font-size="12" font-weight="bold" fill="#059669">Q</text>

  <!-- Active Data_1 -> D -->
  <text x="108" y="329" font-size="12" font-weight="bold" fill="#059669">Data_1</text>
  <line x1="154" y1="325" x2="190" y2="325" stroke="#059669" stroke-width="2.5" marker-end="url(#arrow-green)"/>

  <!-- Inactive SI -> TD -->
  <text x="22" y="352" font-size="12" fill="#94a3b8">SI (Scan In)</text>
  <line x1="98" y1="348" x2="190" y2="348" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrow-gray)"/>

  <!-- Active Comb Logic -->
  <rect x="335" y="306" width="98" height="42" rx="8" fill="#fef3c7" stroke="#d97706" stroke-width="2"/>
  <text x="351" y="324" font-size="11" font-weight="bold" fill="#92400e">Combinational</text>
  <text x="368" y="339" font-size="11" font-weight="bold" fill="#92400e">Logic</text>

  <!-- Q1 -> Comb (Active) & SFF2 TD (Inactive) -->
  <line x1="279" y1="327" x2="330" y2="327" stroke="#059669" stroke-width="2.5" marker-end="url(#arrow-green)"/>
  <polyline points="305,327 305,362 452,362 452,348 475,348" fill="none" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrow-gray)"/>

  <!-- SFF 2 (Capture) -->
  <text x="503" y="304" font-size="12.5" font-weight="bold" fill="#064e3b">SFF 2</text>
  <rect x="480" y="310" width="84" height="102" rx="4" fill="#ffffff" stroke="#059669" stroke-width="2"/>
  <text x="488" y="329" font-size="12" font-weight="bold" fill="#059669">D</text>
  <text x="488" y="352" font-size="11.5" fill="#94a3b8">TD</text>
  <text x="488" y="375" font-size="11.5" font-weight="bold" fill="#059669">SEL</text>
  <polyline points="480,391 489,397 480,403" fill="none" stroke="#334155" stroke-width="1.8"/>
  <text x="492" y="402" font-size="11.5" font-weight="bold" fill="#334155">CK</text>
  <text x="513" y="405" font-size="11" fill="#64748b">RB</text>
  <circle cx="522" cy="416.5" r="4" fill="#ffffff" stroke="#64748b" stroke-width="1.5"/>
  <text x="545" y="331" font-size="12" font-weight="bold" fill="#059669">Q</text>

  <!-- Active Comb -> SFF2 D -->
  <line x1="433" y1="325" x2="475" y2="325" stroke="#059669" stroke-width="2.5" marker-end="url(#arrow-green)"/>

  <!-- Q2 -> SO (Inactive during capture) -->
  <line x1="564" y1="327" x2="625" y2="327" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4,3" marker-end="url(#arrow-gray)"/>
  <text x="633" y="331" font-size="12" fill="#94a3b8">SO (Scan Out)</text>

  <!-- SE = 0 Control Line -->
  <text x="22" y="446" font-size="12.5" font-weight="bold" fill="#059669">SE = 0 (Capture)</text>
  <polyline points="132,442 172,442 172,371 190,371" fill="none" stroke="#059669" stroke-width="1.8" marker-end="url(#arrow-green)"/>
  <circle cx="172" cy="442" r="3" fill="#059669"/>
  <polyline points="172,442 460,442 460,371 475,371" fill="none" stroke="#059669" stroke-width="1.8" marker-end="url(#arrow-green)"/>

  <!-- CLK Control Line -->
  <text x="22" y="470" font-size="12.5" font-weight="bold" fill="#334155">CLK (1 Cycle)</text>
  <polyline points="132,466 158,466 158,397 190,397" fill="none" stroke="#334155" stroke-width="1.8" marker-end="url(#arrow-dark)"/>
  <circle cx="158" cy="466" r="3" fill="#334155"/>
  <polyline points="158,466 446,466 446,397 475,397" fill="none" stroke="#334155" stroke-width="1.8" marker-end="url(#arrow-dark)"/>
</svg>
</div>

* **新增之三組測試腳位（Test Pins）：**
  * **`SI`（Scan Data In）：** 測試 Pattern 序列移入的輸入端。
  * **`SE`（Scan Enable）：** 模式切換訊號，控制 Scan FF 內部 `SEL` 腳位在 **Shift Mode（`SE = 1`）** 與 **Capture Mode（`SE = 0`）** 之間切換。
  * **`SO`（Scan Data Out）：** 擷取結果序列移出並供測試機台比對的輸出端。

* **完整測試運作三步驟（Shift-In → Capture → Shift-Out）：**
  1. **Shift-In（`SE = 1`）：** `SEL` 選擇 `TD` 輸入端，機台由 `SI` 連續打入 N 個 Clock，將測試 Pattern 依序移入所有 Scan FF 中。
  2. **Capture（`SE = 0`）：** `SEL` 切回正常資料端 `D`，打 **1 個 Clock** 讓資料跑過組合邏輯電路，並將運算結果存進各級 Scan FF 中。
  3. **Shift-Out（`SE = 1`）：** 再次將 `SE` 切回 `1`，連續打入 N 個 Clock，將擷取結果由 `SO` 依序移出並與預期值比對（同時可流水線式移入下一組測試 Pattern）。

---

## 2. 上機實作步驟

<div class="ws-path">
<strong>DFT 執行目錄：</strong> <code>~/202612VLSI/DFT/</code><br>
<strong>說明：</strong> 本章節所需的執行腳本（<code>rundft</code>）與測試插入控制腳本（<code>dft.tcl</code>）皆已預先配置於 <code>DFT</code> 資料夾中；邏輯合成後的 Netlist 檔（<code>chip_syn.v</code>）則直接由 <code>../dc/output/</code> 目錄讀取。
</div>

### 步驟一：於 DFT 資料夾開啟終端機並載入 EDA 環境
請切換至 `~/202612VLSI/DFT` 目錄，開啟 C Shell（`csh`）並透過 `menu` 選擇載入 Design Compiler：

```csh
csh
menu
```

### 步驟二：執行 Scan Chain 插入（`source rundft`）
載入 Design Compiler 環境後，確認目錄內已包含 `rundft`（可用 `ls -la` 檢視），接著直接執行 `source rundft` 啟動自動化 Scan Chain 插入流程：

```csh
source rundft
```

* `rundft` 執行機制說明：
  * `dc_shell-t -no_gui`：以純文字介面的 Tcl 模式（Batch Mode）啟動 Design Compiler，不開啟圖形視窗以加快執行速度。
  * `-f .../script/dft.tcl`：自動讀取 `script` 資料夾內的 `dft.tcl` 依序執行。
  * `| tee -i .../log/dft.log`：將終端機輸出的所有執行訊息同步寫入 `log` 資料夾下的 `dft.log` 中，方便執行完成後檢視 `Error` 與 `Warning`。

> **上機提醒：** 執行 `source rundft` 前，須先開啟 `rundft`、 `script` 資料夾內的 `dft.tcl` 檔案，將路徑中含有 `Erica` 的部分皆改為自己的工作站帳號名稱（預設為個人學號）並存檔。

### 步驟三：檢查執行紀錄（`log/dft.log`）
執行完成後，請開啟 `log/dft.log` 確認以下項目，確保 Scan Chain 插入成功且無錯誤發生：
* **確認無 `Error` 訊息：** 搜尋並檢查檔內是否有 `Error`，確認掃描用的 Clock、Reset 與測試腳位皆正常受控。
* **確認檔案順利輸出：** 確認日誌末尾有正常執行 `write`、`write_sdf`、`write_sdc`、`write_scan_def` 與 `write_test_protocol` 並無報錯中斷。

---

## 3. `dft.tcl` 測試指令說明

`dft.tcl` 負責控制整個 DFT 流程的讀檔、時脈與環境設定、Scan Chain 宣告、DRC 檢查、Scan Chain 插入與檔案輸出，以下依腳本實際執行順序說明各區塊指令：

1. **環境路徑設定與讀入合成後 Netlist：**
   * `target_library / link_library`：指定 Worst-Case（Max Library）與 Best-Case（Min Library）的 Core 與 IO Pad `.db` 檔。
   * `read_verilog -netlist`：讀入邏輯合成後的 Gate-Level Netlist（`.v`）。
   * `current_design` / `link`：指定 `adder_CHIP` 為 Top Module，並將所有 Sub-module 與 Cell Library 連結（Link）起來。

2. **設定 Clock、Ideal Network 與外部 Loading：**
   * `create_clock`：定義 Clock `clk` 的週期為 `10 ns`（Duty Cycle 50%），作為後續 Shift 與 Capture 操作的 Timing 基準。
   * `set_ideal_network` / `set_dont_touch_network`：將 `clk` 與 Reset 訊號 `arst_n` 設為 Ideal Network 並鎖定（Don't Touch），避免工具在插入 Scan Chain 的過程中動到 Clock 或 Reset 路徑上的 Buffer 結構。
   * `set_load`：設定所有 Output Pin 的外部電容 Loading（`MAX_LOAD = 80`），模擬晶片接上外部電路板的邊界條件。

3. **Scan Chain 架構與測試腳位宣告：**
   * `set_scan_configuration -style multiplexed_flip_flop`：指定 Scan Flip-Flop（類似於在原本的 D Flip-Flop 輸入端前加上 MUX，由 `SE` 切換資料來源）。
   * `set_dft_signal -view existing_dft`：宣告電路中既有的控制訊號——將 `clk` 設為 `ScanClock`（`-timing {4.5 5.5}` 設定於 `4.5 ns` Rising Edge 觸發、`5.5 ns` 降回 `0`）；將 `arst_n` 設為 Active-Low（`-active_state 0`）的 `Reset`，確保 Shift 期間 Reset 訊號維持在非觸發狀態（維持 `1`）。
   * `set_scan_state test_ready`：告訴工具目前讀入的 Netlist 已完成邏輯合成、尚未接上 Scan Chain，後續需由工具自動替換一般 Flip-Flop。
   * `set_dft_signal -view spec`：宣告新增的三組測試腳位，分別將 `SI` 設為 `ScanDataIn`、`SO` 設為 `ScanDataOut`、`SE` 設為 `ScanEnable`。
   * `set_scan_configuration` / `set_scan_path`：設定全晶片串成 `1` 條 Scan Chain（`-chain_count 1`），指定 `chain1` 由 `SI` 進、`SO` 出。

4. **建立 Test Protocol、DRC 檢查與插入 Scan Chain：**
   * `create_test_protocol` / `dft_drc`：依據前述腳位宣告建立 Test Protocol，並在插入 Scan Chain 前先跑一次 DFT DRC（輸出至 `dft_drc_pre`），確認 `clk` 與 `arst_n` 皆正常受控、沒有違規（Violation）。
   * `compile -scan`：執行 Scan-Aware 編譯，將電路中的一般 D Flip-Flop 替換為具備 `TD` 與 `SEL` 腳位的 Scan FF。
   * `preview_dft` / `insert_dft`：先預覽 Scan Chain 的串接順序與結構，確認無誤後正式將所有 Scan FF 首尾串接成完整的 Scan Chain，並再次執行 `dft_drc` 驗證插入後的電路沒有任何 DRC 違規。

5. **輸出 Scan Netlist 與後端／測試相關檔案：**
   * `write -format verilog` / `write_sdf`：輸出加入 Scan Chain 後的 Gate-Level Netlist（`adder_chip_scan.v`）與延遲資訊檔（`adder_chip_scan.sdf`），供 Post-DFT Gate-Level Simulation 與後續 APR 使用。
   * `write_sdc`：匯出更新後的時序限制檔（`.sdc`），提供後端 APR 階段做 Timing Analysis。
   * `write_scan_def`：匯出記錄 Scan Chain 元件連接順序的 SCANDEF 檔（`.def`）。
   * `write_test_protocol`：匯出 STIL 格式的測試設定檔（`.spf`），可直接匯入 ATPG 工具自動產生高涵蓋率的測試 Pattern 供機台測試使用。

{: .warning }
> **關於本教學腳本的適用範圍**
> * **教學目的：** 本網頁內容僅聚焦於可測試性設計（DFT）的入門觀念與基本流程串接，**核心目標在於讓大家理解 Scan In（SI）、Scan Out（SO）與 Scan Enable（SE）等訊號的個別功用與運作原理**。
> * **實作差異：** 範例中的測試架構與腳本設定經過高度簡化，**無法直接滿足實際晶片下線（Tape-out）的測試品質與簽核（Sign-off）要求**。
> * **進階調整：** 實際執行設計專案時，請依據 Chip 架構與測試機台規範，自行查閱相關資料，針對 **Fault Coverage**、**Scan Chain 串接規則**  與 DRC 檢查等項目，對 Tcl Script 進行客製化新增與修改。

## 4. 後續銜接：ATPG 產生測試 Pattern 與機台驗證

> **課程範圍提醒：** 本次教學實作僅進行至 DFT Scan Chain 插入為止，以下 ATPG 產 Pattern 與上機台驗證屬於後續測試流程概念補充，本次課程不會實際操作。

完成 DFT Scan Chain 插入並取得含掃描鏈的 Gate-Level Netlist（`adder_chip_scan.v`）與測試設定檔（`.spf`）後，下一步會進入 **ATPG（Automatic Test Pattern Generation）** 階段：

* **透過 Synopsys TetraMAX 產生 Pattern：** 將 Scan Netlist、Cell Library（`.v`）與 `.spf` 檔匯入 **TetraMAX**，針對 Stuck-at Fault（或 Transition Fault）模型自動運算並產生高錯誤涵蓋率（Fault Coverage）的測試向量，輸出成標準 **STIL（`.stil`）** 格式。
* **轉檔並送入 Advantest V93000 測試：** 晶片下線封裝完成後，將 TetraMAX 產出的 STIL Pattern 透過機台轉換工具轉為 V93000 可讀取的測試檔，即可在 **Advantest V93000** 機台上執行 `SI` 灌入與 `SO` 波形比對，快速篩檢出晶片內部的製程瑕疵。

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/05_Layout.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：05. Layout  ➔
  </a>
</div>
