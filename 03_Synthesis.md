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

<div style="background:#fdf3f2; border:1.5px solid #d9534f; border-left:5px solid #d9534f; border-radius:6px; padding:12px 16px; margin:16px 0; color:#8b2622; font-weight:bold;">
  ⚠️ 【網站管理員待辦提醒】CBDK 內目前沒有製程因此 Script 的 Path，dc.tcl & synopsys_dc.setup 內的 script 皆未修，上課前待修正！
</div>

## 1. 步驟目的與觀念說明

### 1.1 什麼是邏輯合成（Logic Synthesis）？

在數位 ASIC 設計中，邏輯合成是銜接前端演算法行為描述（RTL）與後端實體繞線（APR）的樞紐。在進入合成前，我們會先在原本的核心模組（`adder.v`）外層包一層 **Chip-Level 頂層檔案（`adder_CHIP.v`）**，將核心電路與實體 **IO Pad（Input / Output Pad）** 連接起來；接著將 `adder.v` 與 `adder_CHIP.v` 一同讀入 Design Compiler，結合 **標準元件庫（Core & IO Standard Cell Library）**、**操作環境設定（Design Environment）** 與 **設計限制條件（Design Constraints）**，進行轉譯、邏輯最佳化與技術映射（Technology Mapping），最終產出包含 IO Pad 的完整 **Gate-Level Netlist（`adder_CHIP_syn.v`）**。

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 22, 'rankSpacing': 55}, 'themeVariables': { 'fontSize': '15px', 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    subgraph Inputs ["輸入檔案（Inputs）"]
        direction TB
        A["<b>RTL 程式碼（含 IO Pad）</b><br>adder.v + adder_CHIP.v"]
        B["<b>環境設定檔</b><br>.synopsys_dc.setup"]
        C["<b>標準元件庫（Core、IO）</b><br>target / link (.db)"]
        D["<b>設計限制條件</b><br>Constraints (.sdc / dc.tcl)"]
    end

    DC["<b>Design Compiler</b><br>──────────────<br>1. Translation (GTECH)<br>2. Logic Optimization<br>3. Technology Mapping"]

    subgraph Outputs ["輸出檔案（Outputs）"]
        direction TB
        E["<b>Gate-Level Netlist</b><br>adder_CHIP_syn.v"]
        F["<b>時序延遲檔</b><br>adder_CHIP_syn.sdf"]
        G["<b>限制條件與資料庫</b><br>.sdc / .ddc"]
        H["<b>驗證分析報告</b><br>timing / area / power (.rpt)"]
    end

    A --> DC
    B --> DC
    C --> DC
    D --> DC
    DC --> E
    DC --> F
    DC --> G
    DC --> H
```

---

### 1.2 前置準備：確認環境設定檔（`.synopsys_dc.setup`）與撰寫 `adder_CHIP.v`

在執行 Design Compiler 進行邏輯合成前，需先完成以下兩項檔案準備：

#### 1. 確認環境與標準元件庫設定檔（`.synopsys_dc.setup`）
Design Compiler 啟動或透過 `dc.tcl` 執行 `source .synopsys_dc.setup` 時，會載入製程庫路徑與環境變數：
* **`search_path`：** 指定標準元件庫（Core 與 IO Pad 的 `.db` 檔）與 DesignWare 庫所在的搜尋目錄。
* **`target_library`：** 指定合成進行 Technology Mapping 時映射的目標標準元件庫（需同時包含 Core 與 IO Pad 元件庫）。
* **`link_library`：** 指定連結階段（`link`）所需的所有參考元件庫（開頭須加上 `*` 代表優先搜尋已載入記憶體中的設計，接著放入 `$target_library` 與 DesignWare 基礎庫）。
* **`synthetic_library`：** 指定高階運算子映射所使用的 DesignWare 元件庫（`dw_foundation.sldb`）。

> **上機提醒：** 基於製程授權與保密規範，本頁面不公開製程庫路徑設定；上機實作時請直接使用課程工作目錄中已預先配置好的 `.synopsys_dc.setup` 檔案（無須手動修改路徑）。

---

#### 2. 撰寫 Chip-Level 包裝檔（`adder_CHIP.v`）
實體晶片必須透過晶片四周（North / West / East / South）的 **IO Pad** 與外部電路板溝通，因此需建立 `adder_CHIP.v`，在其中實例化核心電路（`adder`）、高低電位綁定元件以及輸入／輸出 Pad（以下以通用命名示意架構）：

```verilog
// Chip-Level 包裝架構示意（通用命名，實際 IO Cell 名稱與腳位請依課程範本填寫）
module adder_CHIP (
    input        clk,
    input        arst_n,
    input  [3:0] a,
    input  [3:0] b,
    output [4:0] sum
);
    // 連接 IO Pad 與 Core 之間的內部訊號線
    wire i_clk, i_arst_n;
    wire [3:0] i_a, i_b;
    wire [4:0] i_sum;
    wire logic0, logic1;

    // 1. 實例化核心電路（Core）
    adder U_CORE (
        .clk    (i_clk),
        .arst_n (i_arst_n),
        .a      (i_a),
        .b      (i_b),
        .sum    (i_sum)
    );

    // 2. 固定電位元件（供 IO Pad 控制腳位綁定高低電位）
    TIE_LO U_TIE0 (.O(logic0));
    TIE_HI U_TIE1 (.O(logic1));

    // 3. 實例化 Input Pads（外部腳位 -> 內部核心）
    PAD_IN U_PAD_CLK    (.O(i_clk),    .I(clk)    /* , ... 控制腳位依課程範本連接 */);
    PAD_IN U_PAD_ARST_N (.O(i_arst_n), .I(arst_n) /* , ... 控制腳位依課程範本連接 */);
    // ... 其餘 a[3:0]、b[3:0] Input Pads 依序連接 ...

    // 4. 實例化 Output Pads（內部核心 -> 外部腳位）
    PAD_OUT U_PAD_SUM_0 (.O(sum[0]), .I(i_sum[0]) /* , ... 控制腳位依課程範本連接 */);
    // ... 其餘 sum[4:1] Output Pads 依序連接 ...

endmodule
```

> **注意事項：** 上述 `TIE_LO`、`TIE_HI`、`PAD_IN`、`PAD_OUT` 為教學通用示意命名；上機實作時請依據課程提供的 `adder_CHIP.v` 範本或製程廠 IO Pad 規格，填入對應的實際 Cell 名稱與驅動控制腳位。

---

### 1.3 邏輯合成標準七大流程（Synthesis Flow）

Design Compiler 的標準執行流程依序涵蓋以下七個階段：

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart TD
    S1["<b>Step 1：Specify Libraries（指定標準元件庫）</b><br>載入 Core 與 IO Pad 的 target / link / synthetic library"] --> S2["<b>Step 2：Read Design（讀入設計）</b><br>讀入 adder.v 與 adder_CHIP.v，設 current_design 為 CHIP 並 link"]
    S2 --> S3["<b>Step 3：Define Design Environment（定義操作環境）</b><br>設定 PVT 操作條件、Driving Cell、Load 與 Wire Load Model"]
    S3 --> S4["<b>Step 4：Set Design Constraints（設定設計限制條件）</b><br>設定 Clock 七大法則、I/O Delay、Area 目標、IO Pad 保護與 check_timing"]
    S4 --> S5["<b>Step 5：Synthesize & Optimize（合成與最佳化）</b><br>執行 compile_ultra / compile 與邊界最佳化"]
    S5 --> S6["<b>Step 6：Analyze & Resolve Problems（分析報告與除錯）</b><br>審查 report_timing (WNS/TNS)、report_area、report_power"]
    S6 --> S7["<b>Step 7：Save Design Database（匯出設計檔案）</b><br>匯出 CHIP Gate Netlist (.v)、SDF (.sdf)、SDC (.sdc)、DDC (.ddc)"]
```

1. **Specify Libraries（指定標準元件庫）：** 透過 `.synopsys_dc.setup` 同時載入 **Core** 與 **IO Pad** 的 `target_library`（進行 Technology Mapping 時映射的目標 `.db`）、`link_library`（設計中參照的所有模組與 `*` 記憶體中設計）以及 `synthetic_library`（如 `dw_foundation.sldb`）。
2. **Read Design（讀入設計）：** 使用 `analyze` 與 `elaborate`（或 `read_file -format verilog`）同時讀入 **`adder.v` 與 `adder_CHIP.v`**，將頂層模組設為 `current_design adder_CHIP`，並執行 `link` 確認核心電路與 IO Pad 皆已正確連結。
3. **Define Design Environment（定義操作環境）：** 預設條件過於理想化，必須模擬晶片在真實世界的運作邊界：
   - **PVT 操作條件（`set_operating_conditions`）：** 設定 **Worst-Case（MAX）**（低電壓、高溫度，訊號最慢，用於檢查 Setup Time）與 **Best-Case（MIN）**（高電壓、低溫度，訊號最快，用於檢查 Hold Time）。
   - **驅動與負載模型：** 指定輸入端的驅動元件（`set_driving_cell`）、輸出端看到的電容負載（`set_load`）與 APR 佈線前預估連線 RC 延遲的線負載模型（`set_wire_load_model`）。
4. **Set Design Constraints（設定設計限制條件）：** 定義時脈規格（Clock 七大法則）、I/O 延遲與面積目標（`set_max_area 0`），並**對所有 IO Pad 設定 `set_dont_touch`** 防止工具更動外部接腳元件，最後執行 `check_timing` 確認無未受限制的路徑（Unconstrained Paths）。
5. **Synthesize & Optimize（合成與最佳化）：** 執行 `compile` 或 `compile_ultra` 進行邏輯重組與元件映射，並透過 **邊界最佳化（Boundary Optimization）** 跨越模組階層消除冗餘邏輯（包含常數傳遞、相同／相反訊號合併、反相器推移 Inverter Pushing 與懸空接腳修剪）。
6. **Analyze & Resolve Problems（分析報告與除錯）：** 合成結束後，檢視 `report_timing`（確認 **WNS** 與 **TNS** 皆 $\ge 0$）、`report_area` 與 `report_power`。
7. **Save Design Database（匯出設計檔案）：** 匯出供後續 Post-Sim 與實體佈局（APR，如 IC Compiler）使用的交付檔案（`adder_CHIP_syn.v`、`adder_CHIP_syn.sdf`、`adder_CHIP_syn.sdc`、`adder_CHIP_syn.ddc`）。

---

### 1.4 靜態時序分析（STA）與 Clock 七大法則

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
在尚未進行 CTS（時脈樹合成）之前，時脈網路在 Design Compiler 內屬於虛擬理想狀態，實務上需依序設定七項關鍵參數，並加入 IO Pad 保護與後端防護指令：

1. **Period & Waveform：** 時脈週期與高低電位波形（`create_clock -period 10.0 -waveform {0 5} [get_ports clk]`）。
2. **Uncertainty & Skew：** 時脈不確定度，涵蓋 Jitter 抖動與不同暫存器間的 Clock Skew 時差（`set_clock_uncertainty`）。
3. **Latency：** 時脈延遲，包含 Source Latency 與 Network Latency（`set_clock_latency`）。
4. **Transition：** 轉態時間，分為輸入訊號轉態（`set_input_transition`）與時脈斜率（`set_clock_transition`）。
5. **Ideal Network 保護：** 使用 `set_ideal_network [get_ports {clk arst_n}]` 保護時脈與重置訊號，避免工具在 CTS 前誤插大量暫時性 Buffer。
6. **IO Pad 保護（Dont Touch）：** 使用 `set_dont_touch [get_cells U_PAD_*]` 禁止工具最佳化或拆改已手動接好的 IO Pad 元件。
7. **Netlist Hygiene（後端繞線防護）：**
   - `set_fix_multiple_port_nets -all -buffer_constants [get_designs *]`：拆解 `assign` 與接死電位，避免 Feedthrough。
   - `uniquify`：為多重呼叫的子模組建立獨立命名，防止限制條件衝突。
   - `change_names -hierarchy -rule verilog`：統一匯流排命名格式（`{% raw %}{%s[%d]}{% endraw %}`），確保與後端工具相容。

---

### 1.5 關鍵合成 Script 範例（含 IO Pad 通用示意版）

{% raw %}
```tcl
# 1. 同時讀入 Core 與 CHIP 設計，並將頂層設為 adder_CHIP
read_file -format verilog {"./adder.v" "./adder_CHIP.v"}
current_design adder_CHIP
link

# 2. 定義操作環境（以通用命名示意）
set_operating_conditions -max WCCOM -max_library slow_core_lib \
                         -min BCCOM -min_library fast_core_lib
set_driving_cell -library io_lib -lib_cell XMD -pin {O} [all_inputs]
set_load [load_of "io_lib/YA2GSD/I"] [all_outputs]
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

# 4. 保護 IO Pad、後端網表防護與執行合成
set_dont_touch [get_cells U_PAD_*]
set_fix_multiple_port_nets -all -buffer_constants [get_designs *]
uniquify
check_timing
compile_ultra

# 5. 規範命名並匯出 CHIP 交付檔案
set bus_inference_style {%s[%d]}
change_names -hierarchy -rule verilog

write -format verilog -hierarchy -output "./adder_CHIP_syn.v"
write_sdc "./adder_CHIP_syn.sdc"
write_sdf -version 2.1 "./adder_CHIP_syn.sdf"
write -format ddc -hierarchy -output "./adder_CHIP_syn.ddc"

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
  <strong>說明：</strong>請於 <code>SYN</code> 資料夾內開啟終端機，確認已備妥 <code>adder_CHIP.v</code> 與合成 Script，並於載入 <code>Design Compiler</code> 環境後執行合成。
</div>

### 步驟一：於 SYN 資料夾開啟終端機並載入 EDA 環境

請切換至 `~/202612VLSI/SYN` 目錄，開啟 C Shell（`csh`）並透過 `menu` 選擇載入 **Design Compiler**：

```bash
csh
menu
```

### 步驟二：確認 CHIP 頂層檔、環境設定檔與合成 Script

在執行合成前，請先確認資料夾內已備妥以下檔案：
- `adder_CHIP.v`：已將核心電路 `adder` 與外部 IO Pad（`XMD`、`YA2GSD`、`TIE0`、`TIE1`）完成連接的 Chip-Level 頂層檔案。
- `.synopsys_dc.setup`：定義元件庫搜尋路徑（`search_path`），並同時載入 **Core** 與 **IO Pad** 的 `target_library` 與 `link_library`。
- `dc.tcl`（或課程指定之 Tcl Script）：讀入 `adder.v` 與 `adder_CHIP.v`、設定限制條件與 `set_dont_touch`、執行合成（`compile_ultra`）及輸出報告。

### 步驟三：執行 Design Compiler 進行邏輯合成

```bash
# 方式 A：透過 Tcl Script 執行合成並將過程存成 log
dc_shell -f dc.tcl | tee syn.log

# 方式 B：開啟 Design Vision 圖形化介面操作
design_vision
```

### 步驟四：檢視合成報告與確認產出檔案

合成完成後，請檢查終端機或產出的報告檔（`.rpt` / `.log`），確認以下三項指標皆正常：
1. **Timing Report（`timing.rpt` / `timing.log`）：** 確認 Critical Path 的 **WNS** 與 **TNS** 皆 $\ge 0$，`slack (MET)` 為正值（無 `VIOLATED`）。
2. **Area Report（`area.rpt` / `area.log`）：** 確認 `Total cell area` 與 Combinational / Noncombinational 面積數值正常輸出。
3. **輸出檔案檢查：** 確認目錄下已成功產生包含 IO Pad 的 `adder_CHIP_syn.v`、`adder_CHIP_syn.sdf`、`adder_CHIP_syn.sdc` 與 `adder_CHIP_syn.ddc`。

---

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/04_Post_Sim.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：04. Post-Synthesis Simulation  ➔
  </a>
</div>
