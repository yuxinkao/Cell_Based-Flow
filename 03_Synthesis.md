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
  【網站管理員待辦提醒】CBDK 內目前沒有製程因此 Script 的 Path，dc.tcl & .synopsys_dc.setup 內的 script 皆未修，上課前待修正！
</div>

## 1. 步驟目的與觀念說明

### 1.1 什麼是邏輯合成（Logic Synthesis）？

在數位 ASIC 設計中，邏輯合成是銜接前端演算法行為描述（RTL）與後端實體繞線（APR）的樞紐。進入合成前，需要先在核心模組（`adder.v`）外層包一層 **Chip-Level 檔案（`adder_CHIP.v`）** 連接實體 **IO Pad**；實作時僅需透過合成主腳本 **`dc.tcl`** 統一驅動整個流程——由 `dc.tcl` 內部依序引入環境設定檔（`.synopsys_dc.setup` 載入 Core、IO 標準元件庫）、讀入 RTL 設計檔（`adder.v` 與 `adder_CHIP.v`），並套用操作環境、設計規則與時序限制條件，最終透過 Design Compiler 轉譯並最佳化為包含 IO Pad 的 **Gate-Level Netlist（`adder_CHIP_syn.v`）** 及後端所需檔案。

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 50}, 'themeVariables': { 'fontSize': '15px', 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'clusterBkg': '#f3ebe0', 'clusterBorder': '#cbbba0', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    subgraph Script ["執行主腳本（dc.tcl 內部依序載入）"]
        direction TB
        S1["<b>1. source .synopsys_dc.setup</b><br>載入 Core、IO 標準元件庫（target / link .db）"]
        S2["<b>2. analyze / elaborate / read</b><br>讀入 RTL 設計（adder.v + adder_CHIP.v）"]
        S3["<b>3. Constraints 設定</b><br>操作環境、DRC、Clock 與 I/O 限制條件"]
        S1 --> S2 --> S3
    end

    DC["<b>Design Compiler</b><br>──────────────<br>1. Translation (GTECH)<br>2. Logic Optimization<br>3. Technology Mapping"]

    subgraph Outputs ["輸出檔案（Outputs）"]
        direction TB
        D["<b>Gate-Level Netlist</b><br>adder_CHIP_syn.v"]
        E["<b>時序延遲檔</b><br>adder_CHIP_syn.sdf"]
        F["<b>時序限制檔與資料庫</b><br>adder_CHIP_syn.sdc / .ddc"]
        G["<b>驗證分析報告</b><br>violation、timing_max / min、area、power (.rpt)"]
    end

    Script --> DC
    DC --> D
    DC --> E
    DC --> F
    DC --> G
```

### 1.2 Design Compiler 運作機制

#### 1. DC 階段在做什麼？（Translation → Optimization → Mapping）
Design Compiler 接收可合成的 RTL Code，在指定的環境與 Constraints 下，依序透過以下三個階段將 RTL 轉換為 Gate-Level Netlist：
1. **Translation：** 先將 Verilog RTL 語法轉譯為工具內部的通用布林邏輯（Generic Boolean / GTECH，與製程無關的理想 Generic Netlist）。
2. **Logic & Architecture Optimization：** 依據設定的 Timing、Area 與 Power 條件，自動合併化簡多餘的邏輯電路，並透過 **DesignWare Library** 挑選最適合的運算單元，在滿足速度的前提下把面積與功耗壓到最低。
3. **Technology Mapping：** 將最佳化後的 GTECH 邏輯，一對一 Map 成 `target_library` 中實際存在的 Standard Cell，正式產出具備 Standard Cell Library 估計延遲與 Cell 面積的 Gate-Level Netlist（各 Standard Cell 的詳細時序與延遲數據可參考對應之 Datasheet）。

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'curve': 'stepAfter', 'useMaxWidth': true, 'nodeSpacing': 28, 'rankSpacing': 34}, 'themeVariables': { 'fontSize': '14px', 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#f3ebe0', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart TD
    RTL(["<b>RTL Code</b><br>可合成 Verilog"]) --> T["<b>Step 1：Translation</b><br>轉為 GTECH Generic Netlist"]
    T --> O["<b>Step 2：Logic and Architecture Optimization</b><br>邏輯化簡與運算電路最佳化"]
    O --> M["<span style='display:inline-block; min-width:340px;'><b>Step 3：Technology Mapping</b><br>一對一 Map 成實體 Standard Cell</span>"]
    M --> GATE(["<b>Gate-Level Netlist</b><br>含初步估計延遲與 Cell 面積"])

    OPT_REF["<b>DesignWare Library</b>：Synopsys 運算 IP（加法器、乘法器等）<br><b>Design Constraints</b>：Timing / Area / Power"] -.-> O
    MAP_REF["<b>target_library (.db)</b>：Mapping Standard Cell<br><b>link_library (.db)</b>：參考 BC Cell Library"] -.-> M
```

#### 2. 什麼是 Mapping？為什麼需要 DesignWare Library？
- **Technology Mapping：** 前端的 `always`、`if-else` 或布林運算在尚未指定 Standard Cell Library 之前，僅是抽象的邏輯功能（GTECH）。Mapping 就是讓工具根據設定的 Timing 與 Area Constraints，從 Standard Cell Library 中挑選驅動能力（Driving Strength）與延遲最匹配的 Standard Cell 來兜出完整電路。
- **為什麼需要 DesignWare Library（`dw_foundation.sldb`）：** 當 RTL 中出現加法（`+`）、減法（`-`）、乘法（`*`）或比較器（`>`）等運算時，若只靠工具從零開始用基本邏輯閘拼湊，效能往往不理想。DesignWare Library 內建了多種預先設計好、針對不同速度與面積需求最佳化的運算 IP 架構（例如加法器可自動切換成面積較小的 Ripple-Carry Adder，或速度較快的 Carry-Lookahead / Brent-Kung Adder），讓 DC 在 Logic & Architecture Optimization 階段能依據 Clock 週期動態挑選最適合的運算架構。

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true, 'nodeSpacing': 24, 'rankSpacing': 42}, 'themeVariables': { 'fontSize': '14px', 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#f3ebe0', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    RTL(["<b>RTL 運算語法</b><br>assign sum = a + b"]) --> DW("<b>DesignWare Library</b><br>依 Clock Period 條件挑選")

    DW -->|"Timing 寬鬆<br>（追求最小面積）"| RCA["<b>Ripple-Carry Adder (RCA)</b><br>Area 最小 / Delay 較長"]
    DW -->|"Timing 嚴格<br>（追求最高速度）"| CLA["<b>Carry-Lookahead / Brent-Kung</b><br>Delay 最短 / Area 較大"]

    RCA --> MAP["<b>Technology Mapping</b><br>Map 成對應 Driving Strength 的 Standard Cell"]
    CLA --> MAP
```

#### 3. 什麼是 Setup Time 與 Hold Time？
Flip-Flop 在 Clock Edge 取樣資料時，需要一段充放電穩定時間，因此 Data 訊號（`D` 端）必須在 Clock Edge 前後維持一段穩定的取樣視窗（Sampling Window）：

- **Setup Time：** Clock Edge 到達**之前**，Data 必須提前抵達並保持穩定的最短時間。若 Combinational Logic Delay 太長導致 Data 太晚到，就會發生 **Setup Violation**，造成取樣到錯誤的舊值或進入 **Metastability**（不穩定狀態）。
- **Hold Time：** Clock Edge 到達**之後**，Data 必須繼續維持不變的最短時間。若下一筆新資料跑得太快（路徑太短），在 Flip-Flop 還沒把當前資料鎖穩前就把 `D` 端覆蓋掉，就會發生 **Hold Violation**。

<div style="margin: 1.2rem 0; text-align: center;">
  <svg viewBox="0 0 740 265" style="max-width: 100%; height: auto; background: #fffdf9; border: 1px solid #cbbba0; border-radius: 6px;" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <marker id="arrow-both" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="#a66a3c"/>
      </marker>
    </defs>

    <!-- ================= 左側：Flip-Flop 符號 ================= -->
    <g transform="translate(25, 55)">
      <!-- D 輸入線 -->
      <line x1="0" y1="35" x2="35" y2="35" stroke="#6e5a4f" stroke-width="2"/>
      <text x="8" y="28" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2c2520">D</text>

      <!-- CLK 輸入線 -->
      <line x1="0" y1="115" x2="35" y2="115" stroke="#6e5a4f" stroke-width="2"/>
      <text x="2" y="108" font-family="sans-serif" font-size="13" font-weight="bold" fill="#2c2520">CLK</text>

      <!-- FF 本體方框 -->
      <rect x="35" y="10" width="95" height="130" rx="4" fill="#f3ebe0" stroke="#a66a3c" stroke-width="2"/>
      <text x="82.5" y="72" text-anchor="middle" font-family="sans-serif" font-size="16" font-weight="bold" fill="#2c2520">Flip-Flop</text>
      <text x="82.5" y="92" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#6e5a4f">(DFF)</text>

      <!-- Clock Edge 三角形 -->
      <polyline points="35,106 49,115 35,124" fill="none" stroke="#a66a3c" stroke-width="2"/>

      <!-- Q 輸出線 -->
      <line x1="130" y1="35" x2="165" y2="35" stroke="#6e5a4f" stroke-width="2"/>
      <text x="142" y="28" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2c2520">Q</text>
    </g>

    <!-- 中間分隔線 -->
    <line x1="215" y1="20" x2="215" y2="245" stroke="#e2d6c3" stroke-width="1.5" stroke-dasharray="4,4"/>

    <!-- ================= 右側：CLK、D、Q 標準單線方波 ================= -->
    <g transform="translate(235, 18)">
      <!-- Sampling Window 背景底色區間 (Setup + Hold) -->
      <!-- Setup 區間: x = 180 ~ 255 (寬 75) -->
      <rect x="180" y="12" width="75" height="190" fill="#f5e6d3" opacity="0.8"/>
      <!-- Hold 區間: x = 255 ~ 320 (寬 65) -->
      <rect x="255" y="12" width="65" height="190" fill="#edd6bc" opacity="0.8"/>

      <!-- 1. CLK 波形：標準 50% Duty Cycle 等寬週期方波 -->
      <text x="12" y="48" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2c2520">CLK</text>
      <polyline points="45,62 65,62 65,26 160,26 160,62 255,62 255,26 350,26 350,62 445,62 445,26 475,26"
                fill="none" stroke="#2c2520" stroke-width="2.2"/>
      <!-- 取樣 Rising Edge 向上箭頭 -->
      <polygon points="255,39 250,49 260,49" fill="#a66a3c"/>

      <!-- 2. D 波形：單一條訊號線 (0 -> 1 -> 0) -->
      <text x="18" y="114" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2c2520">D</text>
      <polyline points="45,128 172,128 180,92 320,92 328,128 475,128"
                fill="none" stroke="#2f5d62" stroke-width="2.4"/>
      <text x="250" y="84" text-anchor="middle" font-family="sans-serif" font-size="11.5" font-weight="bold" fill="#2f5d62">D 維持穩定 (Logic 1)</text>

      <!-- 3. Q 波形：對齊 CLK Rising Edge (x=255) 觸發變為 1 -->
      <text x="18" y="178" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2c2520">Q</text>
      <polyline points="45,192 255,192 255,156 475,156"
                fill="none" stroke="#6e5a4f" stroke-width="2.2"/>
      <text x="365" y="148" text-anchor="middle" font-family="sans-serif" font-size="11.5" fill="#6e5a4f">CLK 正緣後鎖入新值</text>

      <!-- 三條關鍵垂直基準虛線 -->
      <line x1="180" y1="12" x2="180" y2="222" stroke="#a66a3c" stroke-width="1.5" stroke-dasharray="4,3"/>
      <line x1="255" y1="12" x2="255" y2="222" stroke="#a66a3c" stroke-width="2" stroke-dasharray="5,3"/>
      <line x1="320" y1="12" x2="320" y2="222" stroke="#a66a3c" stroke-width="1.5" stroke-dasharray="4,3"/>

      <!-- 底部 Setup Time 與 Hold Time 雙向箭頭標註 -->
      <line x1="185" y1="212" x2="250" y2="212" stroke="#a66a3c" stroke-width="1.8" marker-start="url(#arrow-both)" marker-end="url(#arrow-both)"/>
      <text x="217.5" y="232" text-anchor="middle" font-family="sans-serif" font-size="13" font-weight="bold" fill="#a66a3c">Setup Time</text>

      <line x1="260" y1="212" x2="315" y2="212" stroke="#a66a3c" stroke-width="1.8" marker-start="url(#arrow-both)" marker-end="url(#arrow-both)"/>
      <text x="287.5" y="232" text-anchor="middle" font-family="sans-serif" font-size="13" font-weight="bold" fill="#a66a3c">Hold Time</text>
    </g>
  </svg>
</div>

**為什麼必須在合成階段檢查？**
Setup Time 決定了電路能跑到的**最高工作頻率**（Clock Period 下限），而 Hold Time 則關乎資料傳輸的正確性，一旦發生 Hold Violation，即便把 Clock 頻率降得再慢也無法解決，必須靠 Tool 自動安插 Buffer（Delay Cell）來拉長資料路徑，否則晶片下線後可能發生功能失效。

#### 4. 什麼是 PVT？
**PVT（Process, Voltage, Temperature）** 是影響電晶體開關速度的三大物理變因：**製程偏移（Process：Slow / Typical / Fast）**、**操作電壓（Voltage）** 與 **環境溫度（Temperature）**。實際晶片出廠後不可能永遠處於理想的 `Typical`（常溫、標準電壓）狀態，因此必須針對兩個極端邊界進行把關：

| 操作條件 Corner | PVT 物理特性 | 訊號傳遞速度 | 時序檢查用途 |
| :--- | :--- | :--- | :--- |
| **Worst-Case（WC / MAX）** | **S**low 製程、低電壓、高溫度 | **最慢**（Cell Delay 最長） | **檢查 Setup Time（`timing_max.rpt`）：** 模擬最慢情境，確保資料仍能在下一個 Clock 緣到達前穩定送達，避免 Setup Violation。 |
| **Best-Case（BC / MIN）** | **F**ast 製程、高電壓、低溫度 | **最快**（Cell Delay 最短） | **檢查 Hold Time（`timing_min.rpt`）：** 模擬最快情境，確保新資料不會過早衝過邏輯閘覆蓋前一拍資料，避免 Hold Violation。 |

#### 5. 在進行 APR 繞線之前，DC 是怎麼估計時序的？
在 Logic Synthesis 階段，元件還沒擺放到晶片上、也還沒有真實的金屬繞線長度，Design Compiler 透過以下兩個資訊來源來估算延遲，並計算 **Timing Slack**：

1. **Cell Delay：** 依據設定的 **WC / BC 操作條件**，去查詢 Standard Cell Library（`.db`）內建的二維查找表（Lookup Table），由「輸入訊號轉態時間（Input Transition）」與「輸出端總電容負載（Output Load）」查出每個 Standard Cell 的延遲時間。
2. **Net Delay：** 透過 **`wire_load_model`（Wire Load Model, WLM）**，依據訊號的 Fanout（扇出數）與設計面積大小，推估金屬繞線的寄生電阻與電容（RC）並換算成連線延遲。

**Standard Cell（`.db`）二維 Delay 查找表（Lookup Table）示意**  
以一顆 2-Input AND 邏輯閘為例，Tool 會根據前級推過來的 Input Transition 與後級接上的 Output Load 查出對應的 Cell Delay：

| Input Transition \ Output Load | `0.002 pF`（輕負載） | `0.020 pF`（中負載） | `0.065 pF`（重負載） |
| :--- | :---: | :---: | :---: |
| **`0.05 ns`（訊號轉態快）** | `0.104 ns` | `0.154 ns` | `0.258 ns` |
| **`0.20 ns`（訊號轉態中）** | `0.138 ns` | `0.192 ns` | `0.305 ns` |
| **`0.50 ns`（訊號轉態慢）** | `0.185 ns` | `0.246 ns` | `0.372 ns` |

**觀察重點：**
* 當後級接的閘數越多（**Output Load 變大**）或前級推力不夠（**Input Transition 變慢**），查出來的 Cell Delay 就會大幅增加。
* 同一個邏輯閘通常還會提供不同驅動強度（Driving Strength）的版本，當某條路徑出現 Setup Violation 時，DC 就會自動把原本的 Cell 換成驅動能力更強、延遲更小的版本來縮短時間。

<div style="background:#fdf3f2; border:1.5px solid #d9534f; border-left:5px solid #d9534f; border-radius:6px; padding:12px 16px; margin:16px 0; color:#8b2622; font-weight:bold;">
  當前做到這裡！
</div>
---

### 1.2 前置準備：確認環境設定檔（`.synopsys_dc.setup`）與撰寫 `adder_CHIP.v`

在執行 Design Compiler 進行邏輯合成前，需先完成以下兩項檔案準備：

1. 確認環境與 Standard Cell Library 設定檔（`.synopsys_dc.setup`）

`dc.tcl` 執行時會先透過 `source .synopsys_dc.setup` 載入 Standard Cell Library 路徑與環境變數：

* `search_path`：指定 Standard Cell Library（Core 與 IO Pad 的 `.db` 檔）與 DesignWare Library 所在的搜尋路徑。
* `target_library`：指定合成進行 Technology Mapping 時所需的目標元件庫（包含 **Worst-Case（WC）** 的 Core 與 IO Pad `.db` 檔）。
* `link_library`：指定 Link 與時序分析時所需的所有參考元件庫（放入 `$target_library`、DesignWare Library，以及額外加入用於 Hold Time 分析的 **Best-Case（BC）** `.db` 檔）。
* `symbol_library` / `synthetic_library`：指定電路圖符號庫（`generic.sdb`）與運算單元 Mapping 所使用的 DesignWare Library（`dw_foundation.sldb`）。

在設定元件庫時，`target_library` 僅放入 **Worst-Case（Slow）** 元件庫，是因為合成階段主要依據最嚴苛的慢速操作條件進行 Technology Mapping，確保挑出的 Standard Cell 驅動強度（Driving Strength）足以滿足 **Setup Time** 限制；而 `link_library` 則需額外納入 **Best-Case（Fast）** 元件庫，以便在搭配 `set_min_library` 指令進行 **Hold Time** 檢查時，提供最快條件下的延遲數據來判斷資料訊號是否跑太快。由於這份 BC 元件庫僅用於時序比對參考，不會被工具拿來做 Logic Mapping，因此只需放在 `link_library` 中即可。

{: .note }
> **工作站檔案位置：** `~/202612VLSI/RTL/.synopsys_dc.setup`  
> **說明：** 基於授權與保密規範，本頁面不公開 Cell Library 路徑與實際檔名設定；本設定檔已預先配置好並放置於工作站專案目錄下的 `RTL` 資料夾中，上機實作時請直接使用。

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

`dc.tcl` 腳本的標準執行流程依序涵蓋以下七個階段：

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart TD
    S1["<b>Step 1：Specify Libraries（載入環境與元件庫）</b><br>執行 source .synopsys_dc.setup 載入 Core 與 IO Pad 元件庫"] --> S2["<b>Step 2：Read Design（讀入設計）</b><br>analyze + elaborate 讀入 adder.v 與 adder_CHIP.v，設頂層為 adder_CHIP"]
    S2 --> S3["<b>Step 3：Define Design Environment（定義操作環境）</b><br>設定 PVT 操作條件、Driving Cell、Load 與 Wire Load Model"]
    S3 --> S4["<b>Step 4：Set Design Constraints（設定設計限制條件）</b><br>設定 DRC、Clock 七大法則、I/O Delay、Area 目標、IO Pad 保護與 check_timing"]
    S4 --> S5["<b>Step 5：Synthesize & Optimize（合成與最佳化）</b><br>整理命名規則並執行 compile -boundary_optimization"]
    S5 --> S6["<b>Step 6：Analyze & Resolve Problems（分析報告與除錯）</b><br>審查 timing_max / timing_min、violation、area 與 power 報告"]
    S6 --> S7["<b>Step 7：Save Design Database（匯出設計檔案）</b><br>匯出 CHIP Gate Netlist (.v)、SDF (.sdf)、SDC (.sdc)、DDC (.ddc)"]
```

1. **Specify Libraries（載入環境與標準元件庫）：** 在 `dc.tcl` 開頭執行 `source .synopsys_dc.setup`，自動載入 Core 與 IO Pad 的 `target_library`、`link_library`、`symbol_library` 與 `synthetic_library`。
2. **Read Design（讀入設計）：** 透過 `analyze -format verilog` 同時讀入 **`adder.v` 與 `adder_CHIP.v`**，再使用 `elaborate adder_CHIP` 建立設計階層並以 `current_design` 指定頂層模組。
3. **Define Design Environment（定義操作環境）：** 模擬晶片在真實世界的運作邊界：
   - **PVT 操作條件（`set_operating_conditions`）：** 同時指定 **Worst-Case（`WCCOM` / Max Library）** 用於 Setup Time 檢查，以及 **Best-Case（`BCCOM` / Min Library）** 用於 Hold Time 檢查。
   - **驅動與負載模型：** 設定外部輸入腳位的驅動能力（`set_driving_cell`）、輸出腳位的扇出與電容負載（`set_fanout_load`、`set_load`），以及線負載模型（`set_wire_load_model` 與 `set_wire_load_mode enclosed`）。
4. **Set Design Constraints（設定設計限制條件）：** 包含設計規則限制（`set_max_transition`、`set_max_fanout`）、網表防護（`uniquify`、`set_fix_multiple_port_nets`）、**IO Pad 保護（`set_dont_touch`）**、時脈與非同步重置約束、I/O Delay 與面積目標（`set_max_area 0`），最後執行 `check_design` 與 `check_timing` 檢查。
5. **Synthesize & Optimize（合成與最佳化）：** 透過 `define_name_rules` 與 `change_names` 規範 Cell 與 Net 命名規則避免特殊字元，接著執行 `compile -boundary_optimization`（或 `compile_ultra`）進行邏輯重組與跨階層邊界最佳化。
6. **Analyze & Resolve Problems（分析報告與除錯）：** 合成完成後，分別匯出並審查 **Setup 時序（`timing_max.rpt`）**、**Hold 時序（`timing_min.rpt`）**、**違規彙整（`violation.rpt`）**、面積（`area.rpt`）與功耗（`power.rpt`）。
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
2. **Uncertainty & Skew：** 時脈不確定度，分別設定 Setup 與 Hold 的不確定裕度（`set_clock_uncertainty -setup` / `-hold`）。
3. **Latency：** 時脈延遲，可區分上升沿與下降沿延遲（`set_clock_latency -rise` / `-fall`）。
4. **Transition：** 轉態時間（`set_clock_transition`）與設計最大轉態限制（`set_max_transition`）。
5. **Ideal Network 與非同步重置處理：** 使用 `set_ideal_network [get_ports {clk arst_n}]` 與 `set_dont_touch_network [get_clocks clk]` 避免工具在 CTS 前誤插 Buffer，並對非同步重置訊號設定 `set_false_path -from [get_ports arst_n]`。
6. **IO Pad 保護（Dont Touch）：** 使用 `set_dont_touch [get_cells U_PAD_*]` 禁止工具最佳化或拆改已手動接好的 IO Pad 元件。
7. **Netlist Hygiene（後端繞線防護）：**
   - `set_fix_multiple_port_nets -all -buffer_constants`：拆解 `assign` 與接死電位，避免 Feedthrough。
   - `uniquify`：為多重呼叫的子模組建立獨立命名，防止限制條件衝突。
   - `define_name_rules` + `change_names`：規範 Cell 與 Net 命名規則（包含匯流排格式 `{% raw %}{%s[%d]}{% endraw %}`），確保與後端 APR 工具相容。

---

### 1.5 關鍵合成 Script 範例（`dc.tcl` 通用示意版）

{% raw %}
```tcl
# 0. 載入環境與標準元件庫設定
source .synopsys_dc.setup

# 1. 同時讀入 Core 與 CHIP 設計，並將頂層設為 adder_CHIP
analyze -format verilog {"./adder.v" "./adder_CHIP.v"}
elaborate adder_CHIP
current_design [get_designs adder_CHIP]

# 2. 定義操作環境（以通用命名示意）
set_operating_conditions -min_library fast_core_lib -min BCCOM \
                         -max_library slow_core_lib -max WCCOM
set_driving_cell -library io_lib -lib_cell PAD_IN -pin O [all_inputs]
set_fanout_load 1 [all_outputs]
set_load [expr {2 * [load_of "io_lib/PAD_OUT/I"]}] [all_outputs]
set_wire_load_model -name "WLM_SMALL" -library io_lib
set_wire_load_mode enclosed

# 3. 設計規則限制（DRC）與網表防護
set_max_transition 2.5 [current_design]
set_max_fanout 10 [current_design]
set high_fanout_net_threshold 0
uniquify
set_fix_multiple_port_nets -all -buffer_constants
set_dont_touch [get_cells U_PAD_*]

# 4. 時脈、非同步重置、I/O Delay 與面積限制
create_clock -period 10.0 [get_ports clk] -waveform {0 5}
set_clock_latency     1.2 -rise [all_clocks]
set_clock_latency     0.9 -fall [all_clocks]
set_clock_uncertainty -setup 0.65 [all_clocks]
set_clock_uncertainty -hold  0.45 [all_clocks]
set_clock_transition  0.20 [all_clocks]
set_ideal_network     [get_ports clk]
set_dont_touch_network [get_clocks clk]

set_ideal_network     [get_ports arst_n]
set_false_path -from  [get_ports arst_n]

set_input_delay  3.0 -clock clk [remove_from_collection [all_inputs] {clk arst_n}]
set_output_delay 2.5 -clock clk [all_outputs]
set_max_area 0

# 5. 檢查設計與時序限制
check_design
check_timing

# 6. 規範命名規則並執行合成
set bus_inference_style {%s[%d]}
set bus_naming_style    {%s[%d]}
set hdlout_internal_busses true
define_name_rules name_rule -allowed {a-z A-Z 0-9 _} -max_length 255 -type cell
define_name_rules name_rule -allowed {a-z A-Z 0-9 _[]} -max_length 255 -type net
define_name_rules name_rule -map {{"\\*cell\\*" "cell"}}
define_name_rules name_rule -case_insensitive
change_names -hierarchy -rules name_rule

compile -boundary_optimization

# 7. 匯出 CHIP 交付檔案與分析報告
write -format verilog -hierarchy -output "./adder_CHIP_syn.v"
write -format ddc     -hierarchy -output "./adder_CHIP_syn.ddc"
write_sdc -version 2.2 "./adder_CHIP_syn.sdc"
write_sdf -version 2.1 "./adder_CHIP_syn.sdf"

report_constraint -all_violators > "./violation.rpt"
report_area                      > "./area.rpt"
report_power                     > "./power.rpt"
report_qor                       > "./qor.rpt"
report_timing                    > "./timing_max.rpt"
report_timing -delay_type min    > "./timing_min.rpt"

exit
```
{% endraw %}

---

## 2. 上機實作步驟

<div class="ws-path">
  <strong>Synthesis 執行目錄：</strong><code>~/202612VLSI/SYN/</code><br>
  <strong>說明：</strong>請於 <code>SYN</code> 資料夾內開啟終端機，確認已備妥 <code>adder_CHIP.v</code>、<code>.synopsys_dc.setup</code> 與 <code>dc.tcl</code>，並於載入 <code>Design Compiler</code> 環境後執行合成。
</div>

### 步驟一：於 SYN 資料夾開啟終端機並載入 EDA 環境

請切換至 `~/202612VLSI/SYN` 目錄，開啟 C Shell（`csh`）並透過 `menu` 選擇載入 **Design Compiler**：

```bash
csh
menu
```

### 步驟二：確認 CHIP 頂層檔、環境設定檔與合成主腳本

在執行合成前，請先確認資料夾內已備妥以下檔案：
- `adder_CHIP.v`：已將核心電路 `adder` 與外部 IO Pad（Input / Output Pad 與 Tie Cell）完成連接的 Chip-Level 頂層檔案。
- `.synopsys_dc.setup`：環境與元件庫設定檔，定義 `search_path` 以及 Core、IO Pad 的 `target_library` 與 `link_library`（由 `dc.tcl` 自動載入）。
- `dc.tcl`：合成主腳本，透過 `source .synopsys_dc.setup` 載入環境後，讀入 `adder.v` 與 `adder_CHIP.v`、設定操作環境、DRC 與時脈限制條件、執行 `compile -boundary_optimization` 並輸出報告與交付檔案。

### 步驟三：執行 Design Compiler 進行邏輯合成

```bash
# 方式 A：執行 dc.tcl 進行合成並將過程存成 log
dc_shell -f dc.tcl | tee syn.log

# 方式 B：開啟 Design Vision 圖形化介面操作
design_vision
```

### 步驟四：檢視合成報告與確認產出檔案

合成完成後，請檢查終端機或產出的報告檔（`.rpt` / `.log`），確認以下指標皆正常：
1. **Timing Report（`timing_max.rpt` / `timing_min.rpt`）：** 確認 Setup（Max）與 Hold（Min）Critical Path 的 `slack (MET)` 皆為正值（無 `VIOLATED`）。
2. **Violation & Area Report（`violation.rpt` / `area.rpt`）：** 確認無 DRC 或時序違規，且 `Total cell area` 正常輸出。
3. **輸出檔案檢查：** 確認目錄下已成功產生包含 IO Pad 的 `adder_CHIP_syn.v`、`adder_CHIP_syn.sdf`、`adder_CHIP_syn.sdc` 與 `adder_CHIP_syn.ddc`。

---

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/04_Post_Sim.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：04. Post-Synthesis Simulation  ➔
  </a>
</div>
