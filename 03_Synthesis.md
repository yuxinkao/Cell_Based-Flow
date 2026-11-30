---
title: 03. Synthesis
nav_order: 4
---
# 03. Synthesis

---

**預計講解時長：** 15 分鐘  
**預計實作時長：** 10 分鐘  
**使用工具：** Design Compiler  

---

## 1. 步驟目的與觀念說明

### 1.1 什麼是邏輯合成（Logic Synthesis）？

在數位 ASIC 設計中，邏輯合成是銜接前端演算法行為描述（RTL）與後端實體繞線（APR）的樞紐。它將以硬體描述語言撰寫的 **可合成 RTL 程式碼（Verilog）**，結合晶圓代工廠提供的 **標準元件庫（Standard Cell Library）**、**操作環境設定（Design Environment）** 與 **設計限制條件（Design Constraints）**，透過合成工具進行轉譯（Translation）、邏輯最佳化（Logic Optimization）與技術映射（Technology Mapping），最終產出實際邏輯閘連接的 **Gate-Level Netlist**。

| 設計階段（Phase） | 生活化類比（蓋 4 樓透天厝） | 數位 IC 設計實踐 | 對應產出與驗證 |
| :--- | :--- | :--- | :--- |
| **SPEC 規格定義** | 規劃 5 間房、3 間衛浴、1 廳、1 廚房 | 定義加法器、暫存器位元數與運作頻率 | 系統架構規格書 |
| **RTL 程式碼編寫** | 繪製建築格局與空間動線草圖 | 以 Verilog 描述硬體行為邏輯 | 可合成的 `.v` 原始碼 |
| **Pre-sim 前模擬** | 確認廚房能正常開伙煮飯 | 驗證加法器功能與波型是否正確 | RTL 功能模擬（VCS / Verdi） |
| **Lint 靜態檢查** | 審查建築藍圖是否違反消防或結構法規 | 檢查非預期 Latch、位元寬度不匹配等風險 | Lint 檢查報告（SpyGlass） |
| **Synthesis 邏輯合成** | 到家具賣場挑選現成標準家具拼出房間 | 透過 Standard Cell Library 將 RTL 映射為邏輯閘 | Gate-Level Netlist（`*_syn.v`） |
| **Placement 擺放** | 決定客廳在幾樓、衛浴與臥室的確切位置 | 決定標準元件在晶片矽片上的實體擺位 | 佈局資料庫（Floorplan / Place） |
| **Routing 繞線** | 決定水電、瓦斯管線與網路線的走線路徑 | 決定金屬層（Metal Layers）邏輯閘間的實體連線 | 實體連線網表（Route） |
| **Post-sim 後模擬** | 拿著施工圖確認實際管線延遲與功能 | 帶入時序延遲檔（SDF），驗證真實功能與時序 | 後模擬時序分析 |
| **Tape-out 下線** | 將零失誤設計圖交給營造廠施工 | 將 GDSII 檔案交給晶圓代工廠（Foundry）製造 | 晶圓製造（Fabrication） |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    subgraph Inputs ["輸入檔案（Inputs）"]
        direction TB
        A["RTL 程式碼<br><b>adder.v</b>"]
        B["標準元件庫<br><b>target / link .db</b>"]
        C["設計限制條件與環境<br><b>Constraints / SDC</b>"]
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

### 1.2 邏輯合成標準七大流程（Synthesis Flow）

Design Compiler 的標準執行流程依序涵蓋以下七個階段：

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart TD
    S1["<b>Step 1：Specify Libraries（指定標準元件庫）</b><br>設定 target / link / synthetic library"] --> S2["<b>Step 2：Read Design（讀入設計）</b><br>analyze + elaborate 或 read_file，執行 link 驗證"]
    S2 --> S3["<b>Step 3：Define Design Environment（定義操作環境）</b><br>設定 PVT 操作條件、Driving Cell、Load 與 Wire Load Model"]
    S3 --> S4["<b>Step 4：Set Design Constraints（設定設計限制條件）</b><br>設定 Clock 七大法則、I/O Delay、Area 目標與 check_timing"]
    S4 --> S5["<b>Step 5：Synthesize & Optimize（合成與最佳化）</b><br>執行 compile_ultra / compile 與邊界最佳化"]
    S5 --> S6["<b>Step 6：Analyze & Resolve Problems（分析報告與除錯）</b><br>審查 report_timing (WNS/TNS)、report_area、report_power"]
    S6 --> S7["<b>Step 7：Save Design Database（匯出設計檔案）</b><br>匯出 Gate Netlist (.v)、SDF (.sdf)、SDC (.sdc)、DDC (.ddc)"]
```

1. **Specify Libraries（指定標準元件庫）：** 透過 `.synopsys_dc.setup` 載入 `target_library`（進行 Technology Mapping 時映射的目標 `.db`）、`link_library`（設計中參照的所有模組與 `*` 記憶體中設計）以及 `synthetic_library`（高階運算子使用的 DesignWare 庫，如 `dw_foundation.sldb`）。
2. **Read Design（讀入設計）：** 使用 `analyze` 與 `elaborate`（或 `read_file -format verilog`）讀入通過 Lint 檢查的 RTL 檔案，指定 `current_design` 並執行 `link` 確認模組連結無誤。
3. **Define Design Environment（定義操作環境）：** 預設條件過於理想化，必須模擬晶片在真實世界的運作邊界：
  - **PVT 操作條件（`set_operating_conditions`）：** 設定 **Worst-Case（MAX）**（低電壓、高溫度，訊號最慢，用於檢查 Setup Time）與 **Best-Case（MIN）**（高電壓、低溫度，訊號最快，用於檢查 Hold Time）。
  - **驅動與負載模型：** 包含輸入端驅動能力（`set_driving_cell`）、輸出端電容負載（`set_load`）與 APR 佈線前預估連線 RC 延遲的線負載模型（`set_wire_load_model`）。
4. **Set Design Constraints（設定設計限制條件）：** 定義時脈規格（Clock 七大法則）、I/O 延遲與面積目標（`set_max_area 0`），並執行 `check_timing` 確認無未受限制的開迴路路徑（Unconstrained Paths）。
5. **Synthesize & Optimize（合成與最佳化）：** 執行 `compile` 或 `compile_ultra` 進行邏輯重組與元件映射，並透過 **邊界最佳化（Boundary Optimization）** 跨越模組階層消除冗餘邏輯（包含常數傳遞 Constant Propagation、相同／相反訊號合併、反相器推移 Inverter Pushing 與懸空接腳修剪）。
6. **Analyze & Resolve Problems（分析報告與除錯）：** 合成結束後（達成所有條件 Meet Spec、無法再繼續優化，或手動中斷），檢視 `report_timing`（確認 **WNS** 與 **TNS** 皆 $\ge 0$）、`report_area` 與 `report_power`。
7. **Save Design Database（匯出設計檔案）：** 匯出供後續 Post-Sim 與實體佈局（APR，如 IC Compiler）使用的交付檔案（`*_syn.v`、`*_syn.sdf`、`*_syn.sdc`、`*_syn.ddc`）。

---

### 1.3 靜態時序分析（STA）與 Clock 七大法則

#### STA 四大時序路徑與 I/O Delay 概念
在設定限制條件前，工具會透過 **靜態時序分析（Static Timing Analysis, STA）** 將電路拆解為四種獨立的時序路徑：
- **起點（Startpoint）：** 晶片輸入埠（Input Ports）或暫存器時脈腳位（Clock Pins of Flip-Flops）。
- **終點（Endpoint）：** 晶片輸出埠（Output Ports）或暫存器資料輸入腳位（Data Pins of Flip-Flops）。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    IN(["Input Port<br><i>[Startpoint]</i>"])
    OUT(["Output Port<br><i>[Endpoint]</i>"])
    
    subgraph Design ["核心電路"]
        FF1["FF1<br>CLK: <i>Startpoint</i><br>D: <i>Endpoint</i>"]
        FF2["FF2<br>CLK: <i>Startpoint</i><br>D: <i>Endpoint</i>"]
    end

    IN -->|"Path 1: In-to-Reg<br><b>(set_input_delay)</b>"| FF1
    FF1 -->|"Path 2: Reg-to-Reg<br><b>(create_clock)</b>"| FF2
    FF2 -->|"Path 3: Reg-to-Out<br><b>(set_output_delay)</b>"| OUT
    IN -.->|"Path 4: In-to-Out<br><b>(純組合邏輯路徑)</b>"| OUT
```

外部與內部晶片共同瓜分一個 Clock Cycle，因此需透過 I/O Delay 保留外部電路消耗的時間餘裕：
- $\text{Clock Cycle} \ge \text{DFF}_{\text{clk-Q}} + T_{\text{comb}} + \text{DFF}_{\text{setup}}$
- **Input Delay（`set_input_delay`）：** 前級外部晶片已消耗的時間（$\text{DFF}_{\text{clk-Q}} + T_{\text{ext\_in}}$）。
- **Output Delay（`set_output_delay`）：** 後級外部晶片所需的建立時間（$T_{\text{ext\_out}} + \text{DFF}_{\text{setup}}$）。

#### 時脈設定「Clock 七大法則」與後端網表防護（Netlist Hygiene）
在尚未進行 CTS（時脈樹合成）之前，時脈網路在 Design Compiler 內屬於虛擬理想狀態，實務上需依序設定七項關鍵參數，並加入後端防護指令避免 IC Compiler 繞線時發生解析錯誤：

1. **Period & Waveform：** 時脈週期與高低電位波形（`create_clock -period 10.0 -waveform {0 5} [get_ports clk]`）。
2. **Uncertainty & Skew：** 時脈不確定度，涵蓋 Jitter 抖動與不同暫存器間的 Clock Skew 時差（`set_clock_uncertainty`）。
3. **Latency：** 時脈延遲，包含 Source Latency 與 Network Latency（`set_clock_latency`）。
4. **Transition：** 轉態時間，分為輸入訊號轉態（`set_input_transition`）與時脈斜率（`set_clock_transition`）。
5. **Ideal Network 保護：** 使用 `set_ideal_network [get_ports {clk arst_n}]` 保護時脈與重置訊號，避免工具在 CTS 前誤插大量暫時性 Buffer。
6. **Netlist Hygiene（後端繞線防護）：**
  - `set_fix_multiple_port_nets -all -buffer_constants [get_designs *]`：拆解 `assign` 與接死電位，避免 Feedthrough。
  - `uniquify`：為多重呼叫的子模組建立獨立命名，防止限制條件衝突。
  - `change_names -hierarchy -rule verilog`：統一匯流排命名格式（`{% raw %}{%s[%d]}{% endraw %}`），確保與後端工具相容。

---

### 1.4 關鍵合成 Script 範例（通用示意版）

{% raw %}
```tcl
# 1. 讀入設計與連結
read_file -format verilog "./adder.v"
current_design adder
link

# 2. 定義操作環境（以通用命名示意）
set_operating_conditions -max WCCOM -max_library slow_lib \
                         -min BCCOM -min_library fast_lib
set_driving_cell -lib_cell BUF_X2 -pin Z [all_inputs]
set_load 0.05 [all_outputs]
set_wire_load_model -name "WLM_SMALL"

# 3. 設定時脈（Clock 七大法則）與 I/O 限制條件
create_clock -period 10.0 -name CLK [get_ports clk] -waveform {0 5}
set_clock_uncertainty 0.2 [get_clocks CLK]
set_clock_latency     1.0 [get_clocks CLK]
set_input_transition  0.5 [all_inputs]
set_clock_transition  0.1 [get_clocks CLK]
set_ideal_network     [get_ports {clk arst_n}]

set_input_delay  -max 3.0 -clock CLK [remove_from_collection [all_inputs] [get_ports clk]]
set_output_delay -max 2.5 -clock CLK [all_outputs]
set_max_area 0

# 4. 後端網表防護與執行合成
set_fix_multiple_port_nets -all -buffer_constants [get_designs *]
uniquify
check_timing
compile_ultra

# 5. 規範命名並匯出交付檔案
set bus_inference_style {%s[%d]}
change_names -hierarchy -rule verilog

write -format verilog -hierarchy -output "./adder_syn.v"
write_sdc "./adder_syn.sdc"
write_sdf -version 2.1 "./adder_syn.sdf"
write -format ddc -hierarchy -output "./adder_syn.ddc"

# 6. 匯出關鍵分析報告
report_timing > ./timing.rpt
report_area   > ./area.rpt
report_power  > ./power.rpt
report_qor    > ./qor.rpt
```
{% endraw %}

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

### 步驟三：執行 Design Compiler 進行邏輯合成

```bash
# 方式 A：透過 Tcl Script 執行合成並將過程存成 log
dc_shell -f syn.tcl | tee syn.log

# 方式 B：開啟 Design Vision 圖形化介面操作
design_vision
```

### 步驟四：檢視合成報告與確認產出檔案

合成完成後，請檢查終端機或產出的報告檔（`.rpt` / `.log`），確認以下三項指標皆正常：
1. **Timing Report（`timing.rpt` / `timing.log`）：** 確認 Critical Path 的 **WNS** 與 **TNS** 皆 $\ge 0$，`slack (MET)` 為正值（無 `VIOLATED`）。
2. **Area Report（`area.rpt` / `area.log`）：** 確認 `Total cell area` 與 Combinational / Noncombinational 面積數值正常輸出。
3. **輸出檔案檢查：** 確認目錄下已成功產生 `adder_syn.v`、`adder_syn.sdf`、`adder_syn.sdc` 與 `adder_syn.ddc`。

---

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/04_Post_Sim.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：04. Post-Synthesis Simulation  ➔
  </a>
</div>
