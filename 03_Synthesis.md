---
title: 03. Synthesis
nav_order: 4
---
**預計講解時長：** 15 分鐘  
**預計實作時長：** 10 分鐘  
**使用工具：** Design Compiler  

---

## 1. 步驟目的與觀念說明

### 1.1 什麼是邏輯合成（Logic Synthesis）？

邏輯合成是指將以硬體描述語言撰寫的 **可合成 RTL 程式碼（Verilog）**，結合 **標準元件庫（Standard Cell Library）**、**操作環境設定（Design Environment）** 與 **設計限制條件（Design Constraints）**，透過合成工具進行轉譯、邏輯最佳化與技術映射（Technology Mapping），最終產出實際邏輯閘連接的 **Gate-Level Netlist**。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    subgraph Inputs ["輸入檔案（Inputs）"]
        direction TB
        A["RTL 程式碼<br><b>adder.v</b>"]
        B["標準元件庫<br><b>target / link .db</b>"]
        C["設計限制條件與環境<br><b>constraints.sdc</b>"]
    end

    DC["<b>Design Compiler</b><br>1. Translation (GTECH)<br>2. Logic Optimization<br>3. Technology Mapping"]

    subgraph Outputs ["輸出檔案（Outputs）"]
        direction TB
        D["Gate-Level Netlist<br><b>adder_syn.v</b>"]
        E["時序延遲檔<br><b>adder_syn.sdf</b>"]
        F["限制條件與模型<br><b>.sdc / .ddc</b>"]
        G["驗證報告<br><b>timing / area / power .rpt</b>"]
    end

    Inputs --> DC
    DC --> Outputs
```

---

### 1.2 靜態時序分析（STA）與四大路徑定義

在設定限制條件前，工具必須透過 **靜態時序分析（Static Timing Analysis, STA）** 確認電路是否滿足時序規格。Design Compiler 會將整個電路拆解為獨立的時序路徑（Timing Paths）：

* **起點（Startpoint）：** 晶片輸入埠（Input Ports）或暫存器時脈腳位（Clock Pins of Flip-Flops）。
* **終點（Endpoint）：** 晶片輸出埠（Output Ports）或暫存器資料輸入腳位（Data Pins of Flip-Flops）。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    IN(["Input Port<br><i>[Startpoint]</i>"]) 
    OUT(["Output Port<br><i>[Endpoint]</i>"])
    
    subgraph Core ["晶片核心暫存器"]
        FF1["FF1<br>CLK: <i>Startpoint</i><br>D: <i>Endpoint</i>"]
        FF2["FF2<br>CLK: <i>Startpoint</i><br>D: <i>Endpoint</i>"]
    end

    IN -->|"Path 1: In-to-Reg<br>(set_input_delay)"| FF1
    FF1 -->|"Path 2: Reg-to-Reg<br>(create_clock)"| FF2
    FF2 -->|"Path 3: Reg-to-Out<br>(set_output_delay)"| OUT
    IN -.->|"Path 4: In-to-Out<br>(Combinational Path)"| OUT
```

---

### 1.3 邏輯合成七大標準流程（Synthesis Flow）

Design Compiler 的標準執行流程依序涵蓋以下七個階段：

1. **Step 1：指定標準元件庫（Specify Libraries）**  
   設定 `.synopsys_dc.setup`，載入合成所需的邏輯庫：
   * `target_library`：工具進行 Technology Mapping 時映射的目標標準元件庫（`.db`）。
   * `link_library`：設計中所參照的所有模組（包含記憶體、巨集元件、DesignWare 基礎庫與 `*` 記憶體中設計）。
   * `synthetic_library`：指定高階運算子（如加法器、乘法器）所使用的 DesignWare 庫（如 `dw_foundation.sldb`）。

2. **Step 2：讀入設計（Read Design）**  
   * 使用 `analyze` 與 `elaborate`（或 `read_file -format verilog`）讀入通過 Lint 檢查的 RTL 檔案。
   * 執行 `current_design <TOP_MODULE>` 指定頂層模組，並執行 `link` 確認所有內部參照邏輯元件皆已正確連結。

3. **Step 3：定義操作環境（Define Design Environment）**  
   預設環境過於理想化，必須模擬晶片在真實世界的運作邊界：
   * **PVT 操作條件（`set_operating_conditions`）：**
     * **Worst-Case（Max Delay）：** 低電壓、高溫度，用於檢查 Setup Time。
     * **Best-Case（Min Delay）：** 高電壓、低溫度，用於檢查 Hold Time。
   * **驅動與負載模型：**
     * **輸入端驅動能力（`set_driving_cell`）：** 指定外部推動訊號的邏輯閘類型。
     * **輸出端負載電容（`set_load`）：** 指定驅動外部負載的大小。
     * **線負載模型（`set_wire_load_model`）：** APR 佈線前預估連線 RC 延遲。

4. **Step 4：設定設計限制條件（Set Design Constraints）**  
   驅動合成工具最佳化的邊界條件：
   * **時脈規格（Clock Specifications）：**
     * 時脈週期與波形：`create_clock -period <val> -waveform {0 <half>} [get_ports clk]`
     * 時脈不確定度：`set_clock_uncertainty <skew+jitter> [get_clocks clk]`
     * 時脈延遲：`set_clock_latency <delay> [get_clocks clk]`
     * 轉態時間：`set_input_transition` 與 `set_clock_transition`
     * 理想網路設定：`set_ideal_network [get_ports {clk arst_n}]`（避免 CTS 前插入多餘 Buffer）
   * **I/O 延遲設定：** `set_input_delay` 與 `set_output_delay`。
   * **面積限制：** `set_max_area 0`（驅動工具盡可能在符合 Timing 前提下微縮面積）。
   * **合規檢查：** 執行 `check_timing` 確認沒有未設定限制條件的路徑（Unconstrained Paths）。

5. **Step 5：合成與最佳化（Synthesize & Optimize）**  
   * 執行 `compile` 或 `compile_ultra` 進行邏輯重組與元件映射。
   * **邊界最佳化（Boundary Optimization）：** 自動將子模組介面的反相器推動（Inverter Pushing）、未連接接腳（Unconnected Ports）與固定電位（Constants）進行跨階層精簡。
   * **Effort 調整：** 可依需求指定 `-map_effort` 與 `-area_effort`（`low` / `medium` / `high`）。

6. **Step 6：分析報告與除錯（Analyze & Resolve Problems）**  
   驗證合成結果是否符合規格（Meet Spec）：
   * `report_timing`：檢查 WNS（Worst Negative Slack）與 TNS（Total Negative Slack）是否 $\ge 0$。
   * `report_area`：檢視組合邏輯、暫存器與巨集元件的面積總和。
   * `report_power`：分析靜態漏電（Leakage Power）與動態功耗（Dynamic Power）。
   * `report_qor`：整體檢視 Quality of Results 摘要。

7. **Step 7：匯出設計資料庫（Save Design Database）**  
   產生供後續 Post-Sim 及實體佈局（APR, 如 IC Compiler）使用的交付檔案：
   * **Gate-Level Netlist：** `write -format verilog -hierarchy -output "adder_syn.v"`
   * **時序延遲標準檔：** `write_sdf -version 2.1 adder_syn.sdf`
   * **設計限制條件檔：** `write_sdc adder_syn.sdc`
   * **DC 資料庫二進位檔：** `write -format ddc -hierarchy -output "adder_syn.ddc"`

---

### 1.4 關鍵合成 Script 範例（通用示意版）

```tcl
# 1. 讀入設計與連結
read_file -format verilog {./adder.v}
current_design adder
link

# 2. 定義操作環境（以通用命名示意）
set_operating_conditions -max WCCOM -max_library slow_lib \
                         -min BCCOM -min_library fast_lib
set_driving_cell -lib_cell BUF_X2 -pin Z [all_inputs]
set_load 0.05 [all_outputs]

# 3. 定義時脈與 I/O 限制條件
create_clock -period 10.0 -name CLK [get_ports clk]
set_clock_uncertainty 0.2 [get_clocks CLK]
set_clock_latency 1.0 [get_clocks CLK]
set_input_delay -max 3.0 -clock CLK [remove_from_collection [all_inputs] [get_ports clk]]
set_output_delay -max 2.5 -clock CLK [all_outputs]
set_ideal_network [get_ports {clk arst_n}]

# 4. 檢查與合成
check_timing
compile_ultra

# 5. 輸出報告與交付檔案
report_timing > timing.rpt
report_area   > area.rpt
write_sdc adder_syn.sdc
write -format verilog -hierarchy -output adder_syn.v
write_sdf -version 2.1 adder_syn.sdf
write -format ddc -hierarchy -output adder_syn.ddc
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
* `.synopsys_dc.setup`：定義元件庫搜尋路徑（`search_path`）、目標元件庫（`target_library`）與連結元件庫（`link_library`）。
* `syn.tcl`（或課程指定之 Tcl Script）：包含讀檔、環境與時脈限制條件設定、執行合成（`compile_ultra`）及輸出報告指令。

### 步驟三：執行 Design Compiler 進行邏輯合成

```bash
# 方式 A：透過 Tcl Script 執行合成並將過程存成 log
dc_shell -f syn.tcl | tee syn.log

# 方式 B：開啟 Design Vision 圖形化介面操作
design_vision
```

### 步驟四：檢視合成報告與確認產出檔案

合成完成後，請檢查終端機或產出的報告檔（`.log` / `.rpt`），確認以下三項指標皆正常：
1. **Timing Report（`timing.rpt` / `timing.log`）：** 確認 Critical Path 的 `slack (MET)` 為正值（無 `VIOLATED`）。
2. **Area Report（`area.rpt` / `area.log`）：** 確認 `Total cell area` 與 Combinational / Noncombinational 面積數值正常輸出。
3. **輸出檔案檢查：** 確認目錄下已成功產生 `adder_syn.v`、`adder_syn.sdf`、`adder_syn.sdc` 與 `adder_syn.ddc`。

---

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/04_DFT.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：04. DFT  ➔
  </a>
</div>
