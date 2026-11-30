---
title: 03. Synthesis
nav_order: 4
---
**預計講解時長：** 15 分鐘  
**預計實作時長：** 10 分鐘  
**使用工具：** Design Compiler  

---

## 1. 步驟目的與觀念說明

### 什麼是邏輯合成（Logic Synthesis）？
邏輯合成是將前端撰寫的 **可合成 RTL 程式碼（Verilog）**，結合 **標準元件庫（Standard Cell Library）**、**操作環境設定（Design Environment）** 與 **設計限制條件（Design Constraints）**，透過 Design Compiler 轉譯、最佳化並映射（Mapping）為實際邏輯閘連接的 **Gate-Level Netlist**。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    subgraph Inputs ["輸入檔案（Inputs）"]
        A["RTL 程式碼<br><b>adder.v</b>"]
        B["標準元件庫<br><b>UMC 0.18 µm .db</b>"]
        C["環境與時序限制條件<br><b>Constraints / SDC</b>"]
    end

    DC["<b>Design Compiler</b><br>1. Translation<br>2. Logic Optimization<br>3. Technology Mapping"]

    subgraph Outputs ["輸出檔案（Outputs）"]
        D["Gate-Level Netlist<br><b>adder_syn.v</b>"]
        E["時序延遲檔<br><b>adder_syn.sdf</b>"]
        F["面積／時序／功耗報告<br><b>.log / .rpt</b>"]
    end

    A --> DC
    B --> DC
    C --> DC
    DC --> D
    DC --> E
    DC --> F
```

---

### 邏輯合成七大標準流程（Synthesis Flow）
在進入上機操作前，先理解 Design Compiler 內部執行的七個標準階段：

1. **Specify Libraries（指定標準元件庫）：** 設定 `.synopsys_dc.setup`，載入 UMC 0.18 µm Standard Cell Library（包含 Worst-Case、Best-Case 與 DesignWare 元件庫）。
2. **Read Design（讀入設計）：** 透過 `analyze` 與 `elaborate`（或 `read_file`）讀入通過 Lint 檢查的 RTL 檔案，並執行 `link` 確認模組與 Cell Library 連結無誤。
3. **Define Design Environment（定義操作環境）：** 設定晶片實際運作的 PVT（Process, Voltage, Temperature）條件、輸入端驅動能力（`set_driving_cell`）、輸出端負載（`set_load`）與線負載模型（`set_wire_load_model`）。
4. **Set Design Constraints（設定設計限制條件）：** 定義時脈規格（`create_clock`、Clock Uncertainty／Latency／Transition）、輸入與輸出延遲（`set_input_delay`、`set_output_delay`）及面積目標（`set_max_area 0`），並執行 `check_timing` 確認沒有未設定限制條件的路徑（Unconstrained Path）。
5. **Synthesize & Optimize（合成與最佳化）：** 執行 `compile` 或 `compile_ultra`，將通用邏輯閘（GTECH）映射為 Standard Cell Library 中的實際邏輯閘（如 `AND`、`FA1S`、`DFF` 等）並進行 Timing 與 Area 最佳化。
6. **Analyze & Resolve Problems（分析報告與除錯）：** 檢視 `report_timing`（確認 Setup / Hold Slack 皆為正值）、`report_area` 與 `report_power`，確認是否符合設計規格（Meet Spec）。
7. **Save Design Database（匯出設計檔案）：** 匯出供後續 Post-Sim 與 APR（IC Compiler）使用的關鍵檔案，包含：
   - Gate-Level Netlist（`*_syn.v`）
   - 時序延遲檔（`*_syn.sdf`）
   - 設計限制條件檔（`*_syn.sdc`）
   - Design Compiler 資料庫（`*_syn.ddc`）

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    IN(["Input Port<br><b>set_input_delay</b>"]) -->|"Path 1: Input to Reg"| FF1["Flip-Flop 1"]
    FF1 -->|"Path 2: Reg to Reg"| FF2["Flip-Flop 2"]
    FF2 -->|"Path 3: Reg to Output"| OUT(["Output Port<br><b>set_output_delay</b>"])
    IN -.->|"Path 4: Input to Output (Combinational)"| OUT
```

---

## 2. 上機實作步驟

<div class="ws-path">
  <strong>Synthesis 執行目錄：</strong><code>~/202612VLSI/SYN/</code><br>
  <strong>說明：</strong>請於 <code>SYN</code> 資料夾內開啟終端機，載入 <code>Design Compiler</code> 環境後，執行合成 Script 或啟動工具。
</div>

### 步驟一：於 SYN 資料夾開啟終端機並載入 EDA 環境

請切換至 `~/202612VLSI/SYN` 目錄，開啟 C Shell（`csh`）並透過 `menu` 選擇載入 **Design Compiler**：

```bash
csh
menu
```

### 步驟二：確認環境設定檔與合成 Script（`.synopsys_dc.setup` / `syn.tcl`）

在執行合成前，請先確認資料夾內已備妥以下檔案：
- `.synopsys_dc.setup`：定義元件庫搜尋路徑（`search_path`）、目標元件庫（`target_library`）與連結元件庫（`link_library`）。
- `syn.tcl`（或課程指定之 Tcl Script）：包含讀檔、環境與時脈限制條件設定、執行合成（`compile_ultra`）及輸出報告指令。

> **[自行截圖區 1]：** 建議自行截取工作站上的 `.synopsys_dc.setup` 或 `list_lib` 畫面（請遮蔽個人帳號與完整伺服器絕對路徑）。

### 步驟三：執行 Design Compiler 進行邏輯合成

```bash
# 方式 A：透過 Tcl Script 執行合成並將過程存成 log
dc_shell -f syn.tcl | tee syn.log

# 方式 B：開啟 Design Vision 圖形化介面操作
design_vision
```

> **[自行截圖區 2]：** 建議自行截取以 `adder.v` 合成後的 Design Vision 電路圖（Gate-Level Schematic）畫面。

### 步驟四：檢視合成報告與確認產出檔案

合成完成後，請檢查終端機或產出的報告檔（`.log` / `.rpt`），確認以下三項指標皆正常：
1. **Timing Report（`timing.log`）：** 確認 Critical Path 的 `slack (MET)` 為正值（無 `VIOLATED`）。
2. **Area Report（`area.log`）：** 確認 `Total cell area` 與 Combinational / Noncombinational 面積數值正常輸出。
3. **輸出檔案檢查：** 確認目錄下已成功產生 `adder_syn.v`、`adder_syn.sdf`、`adder_syn.sdc` 與 `adder_syn.ddc`。

> **[自行截圖區 3]：** 建議自行截取 `adder` 的 `timing.log`（標註 `slack (MET)`）與 `area.log`（標註 `Total cell area`）畫面。

---

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/04_DFT.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：04. DFT  ➔
  </a>
</div>
