---
title: 03. Synthesis
nav_order: 4
---
# 03. Synthesis

---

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

<div class="ws-path">
  <strong>工作站檔案位置：</strong><code>~/202612VLSI/RTL/.synopsys_dc.setup</code><br>
  <strong>說明：</strong>基於授權與保密規範，本頁面不公開 Cell Library 路徑與實際檔名設定；本設定檔已預先配置好並放置於工作站專案目錄下的 <code>RTL</code> 資料夾中，上機實作時請直接使用。
</div>

---

#### 2. 撰寫 Chip-Level 包裝檔（`adder_CHIP.v`）
由於設計電路（`adder.v`）跑在較低的 Core 電壓，沒辦法直接承受外部 PCB 板的高電壓擺幅、大負載（Loading）或 ESD 靜電衝擊，也無法直接打線（Wire Bonding）封裝，因此需要建立一層 Chip-Level 包裝檔（`adder_CHIP.v`），在晶片四周（North / West / East / South）包一圈 IO Pad，負責內外部訊號的電壓 Level Shift 與驅動介面。在架構上，`adder_CHIP.v` 主要把三個部分接在一起：設計模組（`adder`）、Tie-High / Tie-Low Cell，以及每根接腳對應的 Input / Output IO Pad。

挑選 IO Pad 時，除了看訊號方向（Input 選輸入型、Output 選輸出型，並依外部 Loading 大小挑選合適的 Driving Strength，例如 4mA 或 8mA）與訊號特性（像是 Clock 或 Reset 這類關鍵訊號，通常會挑內建 Schmitt Trigger 抗雜訊功能的 Input Pad）之外，還必須配合封裝的打線密度，決定使用 **Inlined** 或 **Staggered** 系列的 IO Cell。**Inlined IO Pad** 是把所有 Bonding Pad 排成單一列，結構單純、占用的晶片邊緣寬度較窄，適合 Pin 數較少、晶片面積充裕的設計（本課程範例即採用此類型）；而 **Staggered IO Pad** 則是把 Bonding Pad 做成內外兩排交錯排列，能在同樣的晶片周長內塞進更多腳位，常用在高 Pin Count 的 Pad-Limited 晶片，但 Pad 高度比較深，對封裝廠打線的精度要求也較高。

<div class="ws-path">
  <strong>工作站檔案位置：</strong><code>~/202612VLSI/RTL/adder_CHIP.v</code><br>
  <strong>說明：</strong>包含 IO Pad 例化的 Chip-Level 包裝檔放置於工作站專案目錄下的 <code>RTL</code> 資料夾中，檔名為 <code>adder_CHIP.v</code>（因內含製程相關 IO Cell 命名，實際完整檔案請直接於工作站開啟查閱）。
</div>

---

## 2. 上機實作步驟

<div class="ws-path">
  <strong>Synthesis 執行目錄：</strong><code>~/202612VLSI/dc/</code><br>
  <strong>說明：</strong>本章節所需的環境設定檔（<code>.synopsys_dc.setup</code>）、執行腳本（<code>rundc</code>）與合成控制腳本（<code>dc.tcl</code>）皆已預先配置於 <code>dc</code> 資料夾中；RTL 設計檔（<code>adder.v</code>、<code>adder_CHIP.v</code>）則直接由 <code>../RTL/</code> 目錄讀取。
</div>

### 步驟一：於 dc 資料夾開啟終端機並載入 EDA 環境

請切換至 `~/202612VLSI/dc` 目錄，開啟 C Shell（`csh`）並透過 `menu` 選擇載入 **Design Compiler**：

```bash
csh
menu
```

### 步驟二：執行邏輯合成（`source rundc`）

載入 Design Compiler 環境後，確認目錄內已包含隱藏檔 `.synopsys_dc.setup` 與 `rundc`（可用 `ls -la` 檢視），接著直接執行 `source rundc` 啟動自動化邏輯合成：

```bash
source rundc
```

* **`rundc` 執行機制說明：**
  * **`dc_shell-t -no_gui`：** 以純文字介面的 Tcl 模式（Batch Mode）啟動 Design Compiler，不開啟圖形視窗以加快執行速度。
  * **`-f .../script/dc.tcl`：** 自動讀取 `script` 資料夾內的 `dc.tcl` 依序執行。
  * **`| tee -i .../log/dc.log`：** 將終端機輸出的所有執行訊息同步寫入 `log` 資料夾下的 `dc.log` 中，方便合成完成後檢視 `Error` 與 `Warning`。
 
> **上機提醒：** 執行 `source rundc` 前，須先開啟 `rundc`、 `script` 資料夾內的 `.synopsys_dc.setup` 以及 `dc.tcl` 檔案，將路徑中含有 `Erica` 的部分皆改為自己的工作站帳號名稱（預設為個人學號）並存檔。

### 步驟三：檢視 Log 與合成報告（Report）

合成完成並回到終端機提示字元後，請依序確認執行紀錄與時序報告：

1. **檢查執行 Log 是否有 Error：** 以 vim 開啟 `log/dc.log`（輸入 `/Error` 進行關鍵字搜尋），確認合成過程中沒有出現找不到 `.db` 檔案、語法錯誤或模組未連接（Unresolved Reference）等 `Error` 訊息。
2. **先檢視 `violation.rpt` ：** 在看細部時序前，先開啟 `violation.rpt` 快速掃描整體設計是否違反 DRC（如 `max_transition`、`max_fanout`、`max_capacitance`）限制；若該報告內容為空或無違規項目，代表全晶片已初步通過各項限制。
3. **開啟 Timing Report 確認 Slack：** 接著檢視時序報告，確認 Critical Path 的結果顯示為 **`slack (MET)`**（無 `VIOLATED`）。在 Logic Synthesis 階段，主要以確認 **Setup Time（Max Delay）** 通過為優先；至於 **Hold Time（Min Delay）** 若有違規，實務上通常會留到後端 **APR（Layout）** 階段建完 Clock Tree（CTS）後再一併修復。

> **上機提醒：** 由於 Logic Synthesis 階段尚未進行實際的元件擺放（Placement）與金屬繞線（Routing），目前的 Net Delay 僅是透過 Wire Load Model 統計推估的近似值，因此 DC 報出的 Timing 只能作為**初步估計參考**；晶片正式 Tape-out 前的時序簽核（Sign-off），仍須以 APR 完成並萃取出實際寄生電阻電容（RC）後的 **STA（Static Timing Analysis）** 報告為準。

## 3. `dc.tcl` 合成指令說明

`dc.tcl` 負責控制整個 Logic Synthesis 的讀檔、環境設定、Timing Constraints 與最佳化流程，以下依腳本實際執行順序說明各區塊指令：

1. **環境路徑設定與讀入 RTL：**
   * `source .../script/.synopsys_dc.setup`：設定工作站檔案搜尋路徑（`search_path`）以及 Core 與 IO Pad 元件庫（`.db`）的對應路徑變數。
   * `read_file -format verilog`：依序讀入電路 `adder.v` 與 Chip-Level 包裝檔 `adder_CHIP.v`。
   * `current_design [get_designs adder_CHIP]` / `link`：指定 `adder_CHIP` 為 Top Module，並依路徑設定將所有子模組與 Standard Cell Library 正式連結起來。

2. **設定操作條件與外部環境：**
   * `set_operating_conditions`：同時指定 **Worst-Case（Max Library）** 與 **Best-Case（Min Library）** Corner，讓工具能一併檢查 Setup Time 與 Hold Time。
   * `set_driving_cell` / `set_load`：指定外部 Input Pin 的推動能力（Drive Strength）與 Output Pin 的電容 Loading，模擬晶片接上外部電路板的邊界條件。

<div style="margin: 16px 0; padding: 16px; background: #ffffff; border: 1px solid #d8d2c5; border-radius: 8px; overflow-x: auto;">
  <svg viewBox="0 0 760 235" width="100%" style="max-width: 760px; display: block; margin: 0 auto; font-family: sans-serif;">
    <defs>
      <marker id="arrow-blk" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#334155"/>
      </marker>
    </defs>
    <text x="380" y="22" text-anchor="middle" font-size="13" font-weight="700" fill="#1e293b">晶片邊界環境模型：set_driving_cell 與 set_load 示意圖</text>
    <rect x="20" y="45" width="215" height="165" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.5" stroke-dasharray="5,3"/>
    <text x="127" y="68" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1d4ed8">外部前級電路 (Off-Chip)</text>
    <text x="127" y="85" text-anchor="middle" font-size="11.5" font-weight="600" fill="#2563eb">set_driving_cell</text>
    <polygon points="75,105 75,155 125,130" fill="#ffffff" stroke="#1d4ed8" stroke-width="2"/>
    <line x1="45" y1="130" x2="75" y2="130" stroke="#1d4ed8" stroke-width="2"/>
    <line x1="125" y1="130" x2="265" y2="130" stroke="#334155" stroke-width="2" marker-end="url(#arrow-blk)"/>
    <text x="127" y="175" text-anchor="middle" font-size="11" fill="#1e40af">虛擬 Driving Cell</text>
    <text x="127" y="191" text-anchor="middle" font-size="10.5" fill="#475569">提供真實推動能力與 Transition</text>
    <rect x="268" y="45" width="224" height="165" rx="8" fill="#f8fafc" stroke="#334155" stroke-width="2"/>
    <text x="380" y="70" text-anchor="middle" font-size="13.5" font-weight="700" fill="#0f172a">Current Design</text>
    <text x="380" y="88" text-anchor="middle" font-size="12" font-weight="600" fill="#475569">(adder_CHIP)</text>
    <rect x="262" y="122" width="12" height="16" fill="#1d4ed8"/>
    <text x="282" y="134" font-size="11" font-weight="600" fill="#1e293b">Input Port</text>
    <rect x="486" y="122" width="12" height="16" fill="#047857"/>
    <text x="415" y="134" font-size="11" font-weight="600" fill="#1e293b">Output Port</text>
    <rect x="330" y="148" width="100" height="44" rx="4" fill="#e2e8f0" stroke="#64748b" stroke-width="1.2"/>
    <text x="380" y="174" text-anchor="middle" font-size="11.5" font-weight="600" fill="#334155">Core Logic</text>
    <rect x="525" y="45" width="215" height="165" rx="8" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.5" stroke-dasharray="5,3"/>
    <text x="632" y="68" text-anchor="middle" font-size="12.5" font-weight="700" fill="#047857">外部後級負載 (Off-Chip)</text>
    <text x="632" y="85" text-anchor="middle" font-size="11.5" font-weight="600" fill="#059669">set_load</text>
    <line x1="498" y1="130" x2="615" y2="130" stroke="#334155" stroke-width="2"/>
    <line x1="615" y1="130" x2="615" y2="145" stroke="#047857" stroke-width="2"/>
    <line x1="598" y1="145" x2="632" y2="145" stroke="#047857" stroke-width="2.5"/>
    <line x1="598" y1="153" x2="632" y2="153" stroke="#047857" stroke-width="2.5"/>
    <line x1="615" y1="153" x2="615" y2="167" stroke="#047857" stroke-width="2"/>
    <line x1="603" y1="167" x2="627" y2="167" stroke="#047857" stroke-width="2"/>
    <line x1="608" y1="172" x2="622" y2="172" stroke="#047857" stroke-width="1.5"/>
    <line x1="612" y1="177" x2="618" y2="177" stroke="#047857" stroke-width="1.2"/>
    <text x="652" y="153" font-size="12" font-weight="700" fill="#047857">C_load</text>
    <text x="632" y="195" text-anchor="middle" font-size="10.5" fill="#475569">模擬 PCB 走線與下一級輸入電容</text>
  </svg>
</div>

3. **設定 Design Rule 與 Netlist Protection：**
   * `set_max_capacitance` / `set_max_transition` / `set_max_fanout`：限制訊號最大負載電容、最大 Transition Time 與最大 Fanout 數。
   * `set high_fanout_net_threshold 0`：防止工具在合成階段對高 Fanout Net 隨意插入 Buffer。
   * `uniquify` / `set_fix_multiple_port_nets -all -buffer_constants`：替重複例化（Instantiate）的子模組建立獨立命名，並自動插入 Buffer 隔離多重連接腳位或常數 Net。
   * `set_dont_touch`：鎖定 `adder_CHIP` 內的 IO Pad 與 Tie Cell，避免在最佳化過程中被工具替換或誤刪。

4. **設定 Timing 與 Area Constraints：**
   * `create_clock -period 10 [get_ports clk] -waveform {0 5}`：定義週期為 `10 ns`（`100 MHz`）、Duty Cycle 50% 的系統時脈。
   * `set_clock_uncertainty` / `set_clock_latency` / `set_clock_transition`：設定 Clock Uncertainty（`0.1 ns`）、Clock Latency（`0.5 ns`）與 Transition（`0.1 ns`）。
   * `set_dont_touch_network` / `set_ideal_network`：將 `clk` 與非同步重置訊號 `arst_n` 設為理想網路，把實際的 Clock Tree 繞線留到後端 APR 階段再建立。
   * `set_fix_hold` / `set_max_area 0`：指示工具在最佳化時兼顧 Hold Time 修復，並在滿足 Timing 的前提下盡量將 Area 壓到最小。
   * `check_timing`：在正式 Compile 前檢查是否有遺漏的 Timing 設定。

<div style="margin: 16px 0; padding: 16px; background: #ffffff; border: 1px solid #d8d2c5; border-radius: 8px; overflow-x: auto;">
  <svg viewBox="0 0 760 275" width="100%" style="max-width: 760px; display: block; margin: 0 auto; font-family: sans-serif;">
    <defs>
      <marker id="arrow-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#1d4ed8"/>
      </marker>
      <marker id="arrow-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#b91c1c"/>
      </marker>
      <marker id="arrow-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="#047857"/>
      </marker>
    </defs>
    <line x1="155" y1="30" x2="155" y2="255" stroke="#94a3b8" stroke-width="1.2" stroke-dasharray="4,4"/>
    <line x1="235" y1="80" x2="235" y2="255" stroke="#1d4ed8" stroke-width="1.2" stroke-dasharray="4,4"/>
    <line x1="215" y1="100" x2="215" y2="165" stroke="#047857" stroke-width="1.2" stroke-dasharray="3,3"/>
    <line x1="255" y1="100" x2="255" y2="165" stroke="#047857" stroke-width="1.2" stroke-dasharray="3,3"/>
    <rect x="200" y="185" width="70" height="55" fill="#fee2e2" opacity="0.65" rx="3"/>
    <line x1="200" y1="180" x2="200" y2="255" stroke="#b91c1c" stroke-width="1.2" stroke-dasharray="3,3"/>
    <line x1="270" y1="180" x2="270" y2="255" stroke="#b91c1c" stroke-width="1.2" stroke-dasharray="3,3"/>
    <text x="15" y="55" font-size="13" font-weight="700" fill="#1e293b">Ideal Clock</text>
    <text x="15" y="71" font-size="11" fill="#64748b">(Clock Source)</text>
    <polyline points="125,68 155,68 155,35 375,35 375,68 595,68 595,35 735,35" fill="none" stroke="#475569" stroke-width="2.2"/>
    <line x1="157" y1="85" x2="233" y2="85" stroke="#1d4ed8" stroke-width="1.6" marker-start="url(#arrow-blue)" marker-end="url(#arrow-blue)"/>
    <rect x="280" y="73" width="295" height="22" fill="#eff6ff" stroke="#bfdbfe" rx="4"/>
    <text x="288" y="88" font-size="12" font-weight="600" fill="#1d4ed8">1. Clock Latency (0.5 ns)：訊號到達 FF 的傳遞延遲</text>
    <line x1="235" y1="85" x2="280" y2="85" stroke="#1d4ed8" stroke-width="1" stroke-dasharray="2,2"/>
    <text x="15" y="125" font-size="13" font-weight="700" fill="#1e293b">Actual Clock</text>
    <text x="15" y="141" font-size="11" fill="#64748b">(到達 FF Clock Pin)</text>
    <polyline points="125,138 215,138 255,105 435,105 475,138 655,138 695,105 735,105" fill="none" stroke="#0f172a" stroke-width="2.4"/>
    <circle cx="235" cy="121.5" r="3.5" fill="#1d4ed8"/>
    <line x1="215" y1="158" x2="255" y2="158" stroke="#047857" stroke-width="1.6" marker-start="url(#arrow-green)" marker-end="url(#arrow-green)"/>
    <rect x="280" y="146" width="320" height="22" fill="#ecfdf5" stroke="#a7f3d0" rx="4"/>
    <text x="288" y="161" font-size="12" font-weight="600" fill="#047857">2. Clock Transition (0.1 ns)：0→1 電位爬升斜率時間</text>
    <line x1="255" y1="158" x2="280" y2="158" stroke="#047857" stroke-width="1" stroke-dasharray="2,2"/>
    <text x="15" y="208" font-size="13" font-weight="700" fill="#1e293b">Uncertainty</text>
    <text x="15" y="224" font-size="11" fill="#64748b">(Skew + Jitter 誤差)</text>
    <polyline points="135,225 180,225 220,192 405,192" fill="none" stroke="#dc2626" stroke-width="1.5" stroke-dasharray="4,3"/>
    <polyline points="135,225 250,225 290,192 465,192" fill="none" stroke="#dc2626" stroke-width="1.5" stroke-dasharray="4,3"/>
    <line x1="200" y1="248" x2="270" y2="248" stroke="#b91c1c" stroke-width="1.6" marker-start="url(#arrow-red)" marker-end="url(#arrow-red)"/>
    <rect x="280" y="236" width="395" height="22" fill="#fef2f2" stroke="#fecaca" rx="4"/>
    <text x="288" y="251" font-size="12" font-weight="600" fill="#b91c1c">3. Clock Uncertainty (0.1 ns)：預留給 Skew / Jitter 的 Margin</text>
  </svg>
</div>

5. **命名規則轉換與編譯最佳化（Naming Rule & Compile）：**
   * `define_name_rules` / `change_names -hierarchy -rules name_rule`：規範匯出 Netlist 的 Cell 與 Net 命名格式（僅允許英數字、底線與匯流排括號，並限制長度與大小寫），避免後端 APR 或 Post-Sim 工具讀檔報錯。
   * `compile -boundary_optimization`：正式將 RTL 邏輯 Mapping 成 Standard Cell，並進行跨階層邊界最佳化。

6. **匯出交付檔案與 Report（Write Output & Report）：**
   * `write -format verilog` / `write -format ddc` / `write_sdc` / `write_sdf`：依序於 `output/` 資料夾產出 Gate-Level Netlist（`chip_syn.v`）、資料庫檔（`chip_syn.ddc`）、時序約束檔（`chip_syn.sdc`）與延遲檔（`chip_syn.sdf`）。
   * `report_constraint` / `report_area` / `report_timing` / `report_power` / `report_qor`：於 `report/` 資料夾輸出 violation 總表（`violation.rpt`）、面積（`area.rpt`）、Setup / Hold 時序（`timing_max.log`、`timing_min.log`）、功耗（`power.log`）與設計摘要（`CHIP_syn.qor`）。

> **上機提醒：** 本範例提供的 `dc.tcl` 著重於展示 Logic Synthesis 的標準執行流程（讀檔、環境設定、基本 Timing Constraints 與輸出檔案），方便同學快速跑完合成流程。實際進行晶片下線時，仍須依據電路規格與外部介面時序完整補齊各項 Constraints。

---

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/04_DFT.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：04. DFT  ➔
  </a>
</div>
