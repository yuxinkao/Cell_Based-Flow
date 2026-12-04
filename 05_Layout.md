---
title: 05. Layout
nav_order: 6
---
# 05. Layout（APR）

## 1. 步驟目的與 APR 流程總覽

**APR（Auto Place and Route，自動擺放與繞線）** 是數位 IC 設計中將邏輯電路轉換為實體幾何圖形的關鍵階段。本階段使用 **Synopsys IC Compiler（ICC）**，讀入前級 DFT 產出的 Gate-Level Netlist（`.v`）、時序限制檔（`.sdc`）與 SCANDEF（`.def`），在滿足 **Timing（時序）**、**Power（功耗）** 與 **Area（面積）** 的條件下，完成晶片內部元件擺放與金屬層繞線，最終輸出可供製造的 **GDSII** 版圖檔案。

### 1.1 APR 六大標準執行階段

完整的 Chip-Level APR 流程依序分為以下六個階段（詳細指令操作將於後方章節逐一拆解）：

<div style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 8px; margin: 20px 0; padding: 16px; background: #f8fafc; border: 1px solid #cbd5e1; border-radius: 10px;">
  <div style="background: #eff6ff; border: 1.5px solid #2563eb; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 105px;">
    <div style="font-weight: bold; color: #1e40af; font-size: 13px;">1. Design Setup</div>
    <div style="color: #475569; font-size: 11px;">建置環境與讀檔</div>
  </div>
  <div style="color: #64748b; font-weight: bold;">➔</div>
  <div style="background: #eff6ff; border: 1.5px solid #2563eb; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 105px;">
    <div style="font-weight: bold; color: #1e40af; font-size: 13px;">2. Floorplan</div>
    <div style="color: #475569; font-size: 11px;">IO 與 Power Plan</div>
  </div>
  <div style="color: #64748b; font-weight: bold;">➔</div>
  <div style="background: #eff6ff; border: 1.5px solid #2563eb; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 105px;">
    <div style="font-weight: bold; color: #1e40af; font-size: 13px;">3. Placement</div>
    <div style="color: #475569; font-size: 11px;">元件擺放</div>
  </div>
  <div style="color: #64748b; font-weight: bold;">➔</div>
  <div style="background: #eff6ff; border: 1.5px solid #2563eb; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 105px;">
    <div style="font-weight: bold; color: #1e40af; font-size: 13px;">4. CTS</div>
    <div style="color: #475569; font-size: 11px;">長 Clock Tree</div>
  </div>
  <div style="color: #64748b; font-weight: bold;">➔</div>
  <div style="background: #eff6ff; border: 1.5px solid #2563eb; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 105px;">
    <div style="font-weight: bold; color: #1e40af; font-size: 13px;">5. Routing</div>
    <div style="color: #475569; font-size: 11px;">訊號繞線與優化</div>
  </div>
  <div style="color: #64748b; font-weight: bold;">➔</div>
  <div style="background: #ecfdf5; border: 1.5px solid #059669; border-radius: 6px; padding: 8px 12px; text-align: center; min-width: 105px;">
    <div style="font-weight: bold; color: #065f46; font-size: 13px;">6. DFM &amp; Out</div>
    <div style="color: #475569; font-size: 11px;">補 Filler 與輸出</div>
  </div>
</div>

1. **Design Setup：** 建立 Milkyway Library 並掛載製程檔、TLU+ 與 Cell Library，吃進 DFT 後的 Netlist 與 `.sdc` 完成 Link。
2. **Floorplan & Power Plan：** 設定 Core 面積與長寬比、擺放四周 **IO Pad**，並鋪設 **Power Ring** 與 **Power Strap** 建立 Power Net。
3. **Placement：** 將 Standard Cell 擺放至 Core 內的 Row 上。
4. **CTS（Clock Tree Synthesis）：** 建立平衡的 Clock Tree ，並開始修正 Hold Time Violation。
5. **Routing：** 完成所有 Signal Net 的 Metal 實體繞線。
6. **DFM & Stream Out：** 填入 **Filler Cell**、加上 **Bond Pad**，最後輸出交付 Foundry 的 **GDSII** 檔與 Post-Layout Netlist / `.sdf`。

> **上機提醒：** 執行 `source runICC` 前，須先開啟 `runICC` 與 `script` 資料夾內的相關腳本及設定檔（包含 `01_Design_setup.tcl`、`02_Design_planning.tcl`、`create_phy_cell.tcl`、`io.tdf`、`03_Placement.tcl`、`add_tie.tcl`、`04_cts.tcl`、`05_route.tcl`、`06_dfm.tcl` 與 `07_output.tcl`），將路徑中含有 `Erica` 的部分皆改為自己的工作站帳號名稱（預設為個人學號）並存檔。

## 2. 上機實作與各階段指令說明

<div class="ws-path">
<strong>APR 執行目錄：</strong> <code>~/202612VLSI/ICC/</code><br>
<strong>說明：</strong> 本章節所需的腳本（<code>runICC</code>）與各階段 Tcl <code>01_Design_setup.tcl</code> ~ <code>07_output.tcl</code>、<code>io.tdf</code> 等皆已預先配置於 <code>ICC</code> 資料夾中；輸入之 Gate-Level Netlist 與 <code>.sdc</code> 則直接由 <code>../DFT/</code> 對應目錄讀取。
</div>

{: .warning }
> **關於本教學腳本的適用範圍**
> * **教學目的：** 本網頁內容僅聚焦於 Physical Design 的入門觀念與基本流程（包含基礎 Floorplan、Placement、CTS 與 Routing 示範）。
> * **實作差異：** 範例中的參數設定經過高度簡化，**無法直接滿足實際晶片下線（Tape-out）的 PPA 與簽核（Sign-off）要求**。
> * **進階調整：** 實際執行設計專案時，請依據 Chip 規模、時脈架構與製程規範，自行查閱相關資料，對 Tcl Script 進行客製化新增與修改。

### 前置動作：開啟終端機並啟動 ICC GUI
#### 步驟一：於 ICC 資料夾開啟終端機並載入 EDA 環境
請切換至 `~/202612VLSI/ICC` 目錄，開啟 C Shell（`csh`）並透過 `menu` 選擇載入 **Synopsys IC Compiler（ICC）**：

```csh
csh
menu
```

#### 步驟二：啟動 ICC 圖形介面（`source runICC`）
載入 IC Compiler 環境後，確認目錄內已包含 `runICC`（可用 `ls -la` 檢視），接著執行 `source runICC` 開啟 ICC GUI 視窗：

```csh
source runICC
```

* `runICC` 說明：
  * `icc_shell -gui`：啟動 IC Compiler 並開啟圖形介面（GUI），方便在每個 APR 階段即時觀察 Layout 變化。
  * `| tee -i .../log/icc.log`：將終端機輸出的所有執行訊息同步寫入 `log` 資料夾下的 `icc.log` 中，方便後續檢視 `Error` 與 `Warning`。

<div style="border: 1px solid #d6cfc2; border-radius: 8px; padding: 10px; background-color: #faf7f0; margin: 16px 0;">
  <div style="border: 1px solid #e2dbd0; border-radius: 6px; overflow: hidden; background-color: #ffffff;">
    
    <!-- 標題列 -->
    <div style="background-color: #564a3e; color: #ffffff; padding: 10px 16px; font-weight: bold; font-size: 0.95em;">
      介面示意：IC Compiler（ICC）初始主視窗
    </div>

    <div style="padding: 14px; display: flex; flex-direction: column; gap: 10px;">
      
      <!-- 頂部功能選單列 -->
      <div style="background-color: #f3efe6; border: 1px solid #dfd8ca; border-radius: 5px; padding: 8px 12px; color: #564a3e; font-size: 0.88em; font-weight: 600;">
        頂部選單與工具列（Menu Bar / Tool Bar）：File、Edit、View、Design、Floorplan、Route...
      </div>

      <!-- 中央版圖顯示區 -->
      <div style="border: 1px dashed #b8aea0; border-radius: 5px; padding: 36px 16px; text-align: center; background-color: #fcfbf8; color: #7a7062; font-size: 0.92em;">
        <strong>Layout View</strong><br>
        <span style="font-size: 0.88em;">（執行各階段 Tcl 腳本後，會在此處即時顯示 IO Pad、Core、Standard Cell 與金屬繞線分佈）</span>
      </div>

      <!-- 下方 Log 訊息輸出區 -->
      <div style="border: 1px solid #dfd8ca; border-radius: 5px; padding: 10px 14px; background-color: #f8f6f1; color: #5c5346; font-size: 0.88em;">
        <strong>執行訊息輸出區（Log / History）：</strong><br>
        即時顯示執行進度、<code>Information</code>、<code>Warning</code> 與 <code>Error</code> 訊息
      </div>

      <!-- 最下方指令輸入列 -->
      <div style="border: 1.5px solid #8c5a2b; border-radius: 5px; padding: 10px 14px; background-color: #fffaf5; color: #7a3e0e; font-size: 0.9em;">
        <strong>底部指令輸入列（<code>icc_shell</code>）：</strong>
        於此處（或原終端機）依序輸入 <code>source ./script/01_Design_setup.tcl</code> 等各階段 Tcl
      </div>

    </div>
  </div>
</div>

進入 `icc_shell` 並開啟圖形介面後，請依序在終端機（或 GUI 下方的指令列）逐一 `source` 各階段腳本，每完成一步確認無 `Error` 且版圖顯示正常後，再進行下一個階段：

---

### 階段一：`01_Design_setup.tcl`（環境建置與讀檔）

1. **執行指令：**
   ```tcl
   source ./script/01_Design_setup.tcl
   ```
2. **指令說明：**
   * `create_mw_lib`：建立並開啟名為 `adder_CHIP` 的 **Milkyway Library**，同時掛載製程 Tech File（`.tf`）以及 Core、IO Pad 與 Bond Pad 的 FRAM View Reference Library。
   * `import_designs`：吃進 DFT 階段產出的 Scan Netlist（`adder_chip_scan.v`），指定 Top Module 為 `adder_CHIP` 並建立初始 `adder_CHIP.CEL`。
   * `set_tlu_plus_files`：掛載 **TLU+** RC 參數檔（`-max_tluplus`）與 Layer Mapping 檔（`-tech2itf_map`），供後續計算真實繞線 RC Delay。
   * `read_sdc`：讀入 DFT 後的 Timing Constraint（`adder_chip_scan.sdc`），設定 Clock 與 Timing 條件。
   * `save_mw_cel`：將完成環境建置的 Design 存為 `adder_CHIP.CEL;1`，並另存一份名為 `design_setup` 的備份（`-as "design_setup"`），方便後續若步驟有誤時可直接開這份重跑。
3. **結果確認：** 確認 Terminal 無 `Error`、GUI 視窗成功載入 Design（且 Milkyway 目錄下已產生 `design_setup` CEL），即可進入下一階段。

<!-- 階段一：01_Design_setup.tcl 結果示意卡片（去識別化＋完整版面結構） -->
<div class="icc-preview-card">
  <div class="icc-preview-header">
    介面與結果示意：執行 <code>01_Design_setup.tcl</code> 後之初始視窗（<code>adder_CHIP.CEL;1</code>）
  </div>

  <div class="icc-preview-body">
    <!-- 頂部工具列與標題確認 -->
    <div class="icc-bar">
      <strong>1. 頂部標題列與選單：</strong><br>
      確認視窗標題已顯示 <code>adder_CHIP.CEL;1</code> 與 <code>Lib:adder_CHIP</code>；上方選單提供 <code>File</code>、<code>Edit</code>、<code>View</code>、<code>Floorplan</code>、<code>Placement</code>、<code>Route</code> 等各階段功能。
    </div>

    <!-- 中間雙欄主畫面模擬（左側面板 + 右側 Layout View） -->
    <div class="icc-layout-stage">
      <div class="icc-window-mockup">
        
        <!-- 左側控制與對象管理區 -->
        <div class="icc-left-sidebar">
          <div class="icc-panel-box">
            <div class="icc-panel-title">Overview</div>
            <div class="icc-overview-mini">
              <div class="icc-mini-outline">
                <div class="icc-mini-cells"></div>
              </div>
            </div>
          </div>

          <div class="icc-panel-box icc-panel-grow">
            <div class="icc-panel-tabs">
              <span class="active">Objects</span>
              <span>Layers</span>
              <span>Settings</span>
            </div>
            <div class="icc-panel-table">
              <div class="icc-table-head">
                <span>Object Type</span>
                <span>Vis.</span>
                <span>Sel.</span>
              </div>
              <div class="icc-table-row"><span>Die Area</span><span>☐</span><span>☐</span></div>
              <div class="icc-table-row"><span>Core Area</span><span>☑</span><span>☐</span></div>
              <div class="icc-table-row"><span>Port</span><span>☑</span><span>☑</span></div>
              <div class="icc-table-row"><span>Cell</span><span>☑</span><span>☑</span></div>
              <div class="icc-table-row"><span>Pin</span><span>☐</span><span>☑</span></div>
              <div class="icc-table-row"><span>Site Row</span><span>☐</span><span>☑</span></div>
            </div>
          </div>
        </div>

        <!-- 右側 Layout View 畫布 -->
        <div class="icc-right-canvas">
          <svg viewBox="0 0 260 310" class="icc-chip-svg" aria-label="ICC 初始匯入抽象示意圖">
            <!-- 抽象晶片邊界框 -->
            <rect x="40" y="14" width="180" height="282" fill="none" stroke="#00e5e5" stroke-width="1.5" />

            <!-- 抽象通用邏輯階層標籤（無任何 PDK 資訊） -->
            <g fill="#00ffff" font-family="monospace" font-weight="bold" font-size="12" text-anchor="middle">
              <text x="130" y="68">TOP_MODULE</text>
              <text x="130" y="84" opacity="0.8">CORE_LOGIC</text>
            </g>

            <g fill="#00ffff" font-family="monospace" font-weight="bold" font-size="12" text-anchor="middle">
              <text x="130" y="248">IO_PAD_GROUP</text>
            </g>

            <!-- 左下角原點 (0,0) 未擺放元件示意 -->
            <g stroke="#d870e8" stroke-width="1.2" fill="rgba(216, 112, 232, 0.15)">
              <rect x="43" y="280" width="8" height="13" />
              <rect x="52" y="280" width="8" height="13" />
              <rect x="61" y="280" width="8" height="13" />
              <rect x="70" y="280" width="14" height="13" />
            </g>
            <!-- 原點座標標記 -->
            <text x="43" y="274" fill="#a8a8a8" font-family="monospace" font-size="9">(0, 0)</text>
          </svg>
        </div>

      </div>

      <!-- 下方雙欄版面說明 -->
      <div class="icc-stage-notes">
        <div class="icc-note-item">
          <span class="icc-dot brown"></span>
          <div>
            <strong>2. 左側控制與對象管理區（Objects / Layers / Settings）：</strong><br>
            上方為全晶片縮圖導覽；下方可切換分頁，勾選 <code>Objects</code>（如 <code>Cell</code>、<code>Port</code>、<code>Core Area</code>）與 <code>Layers</code>（各層金屬與 Via）的可見度（<code>Vis.</code>）與可選取性（<code>Sel.</code>），方便在後續繞線後單獨檢視特定圖層。
          </div>
        </div>
        <div class="icc-note-item">
          <span class="icc-dot cyan"></span>
          <div>
            <strong>3. 右側 Layout View（顯示區域）：</strong><br>
            出現外框與模組名稱，代表 Netlist 與 Milkyway Library 已成功連結。因尚未執行 Floorplan 與位置規劃，所有 Standard Cell 與 I/O Pad 預設重疊在<strong>左下角原點 <code>(0, 0)</code></strong>，屬於完全正常的初始狀態。
          </div>
        </div>
      </div>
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
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .icc-window-mockup {
    display: flex;
    justify-content: center;
    align-items: stretch;
    gap: 12px;
    flex-wrap: wrap;
    max-width: 560px;
    margin: 0 auto;
    width: 100%;
  }

  /* 左側控制面板模擬 */
  .icc-left-sidebar {
    width: 195px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    flex-shrink: 0;
  }

  .icc-panel-box {
    border: 1px solid #c9bba6;
    border-radius: 6px;
    background-color: #f4efe6;
    overflow: hidden;
    font-size: 12px;
  }

  .icc-panel-grow {
    flex: 1;
    display: flex;
    flex-direction: column;
  }

  .icc-panel-title {
    background-color: #e3d8c6;
    padding: 4px 8px;
    font-weight: 600;
    color: #4a3b2c;
    text-align: center;
    border-bottom: 1px solid #c9bba6;
  }

  .icc-overview-mini {
    background-color: #0a0a0a;
    height: 76px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .icc-mini-outline {
    width: 36px;
    height: 60px;
    border: 1px solid #00e5e5;
    position: relative;
  }

  .icc-mini-cells {
    position: absolute;
    bottom: 1px;
    left: 1px;
    width: 10px;
    height: 4px;
    border: 1px solid #d870e8;
  }

  .icc-panel-tabs {
    display: flex;
    background-color: #e3d8c6;
    border-bottom: 1px solid #c9bba6;
  }

  .icc-panel-tabs span {
    flex: 1;
    text-align: center;
    padding: 4px 2px;
    font-size: 11px;
    color: #6b5844;
    border-right: 1px solid #c9bba6;
  }

  .icc-panel-tabs span:last-child {
    border-right: none;
  }

  .icc-panel-tabs span.active {
    background-color: #fbf8f1;
    color: #3d3124;
    font-weight: 700;
  }

  .icc-panel-table {
    padding: 4px 6px;
    display: flex;
    flex-direction: column;
    gap: 3px;
    font-family: Consolas, Monaco, monospace;
    font-size: 11px;
  }

  .icc-table-head,
  .icc-table-row {
    display: grid;
    grid-template-columns: 1fr 28px 28px;
    align-items: center;
    padding: 2px 4px;
    border-bottom: 1px solid #e6dccb;
  }

  .icc-table-head {
    font-weight: 700;
    color: #4a3b2c;
    background-color: #ebe2d3;
    border-radius: 3px;
  }

  .icc-table-row span:nth-child(2),
  .icc-table-row span:nth-child(3),
  .icc-table-head span:nth-child(2),
  .icc-table-head span:nth-child(3) {
    text-align: center;
  }

  /* 右側畫布模擬 */
  .icc-right-canvas {
    flex: 1;
    min-width: 240px;
    display: flex;
    justify-content: center;
  }

  .icc-chip-svg {
    width: 100%;
    max-width: 280px;
    height: 295px;
    background-color: #050505;
    border-radius: 6px;
    border: 1px solid #333;
  }

  /* 說明區塊 */
  .icc-stage-notes {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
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

  .icc-dot.brown {
    background-color: #8c6239;
    border: 1px solid #4a3b2c;
  }

  .icc-dot.cyan {
    background-color: #00d8d8;
    border: 1px solid #008b8b;
  }
</style>

---

### 階段二：`02_Design_planning.tcl`（Floorplan 與 Power Plan）

1. **執行指令：**
   ```tcl
   source ./script/02_Design_planning.tcl
   ```
2. **指令說明：**
   * `source create_phy_cell.tcl` / `read_pin_pad_physical_constraints`：建立 Corner Pad 與 Power/Ground Pad 實體元件，並依據 `io.tdf` 設定的順序與間距固定四周 **IO Pad** 位置。
   * `create_floorplan` / `insert_pad_filler`：定義 Core 區域與四邊 IO Pad 之間的邊界距離（`io2core`），並於 IO Pad 之間填入 **IO Filler**，確保 Pad Ring 電源軌連續導通。
   * `create_fp_placement`：先執行初步的虛擬元件擺放（Virtual Placement），供後續 Power Network Synthesis（PNS）估算全晶片功耗與電流分佈。
   * `derive_pg_connection`：建立邏輯上的電源與接地連接關係，將所有 Cell 的 `VCC` / `GND` Pin 綁定至對應的 Power / Ground Net。
   * `set_fp_rail_constraints` / `synthesize_fp_rail` / `commit_fp_rail`：設定 **Power Ring** 與 **Power Strap** 的 Metal Layer（Metal 2 / Metal 3）、線寬與間距限制，由工具自動合成電源網路並寫入。
   * `preroute_instances` / `preroute_standard_cells`：自動將四周 IO Pad 的電源接腳與每列 Standard Cell Row 的 `VCC` / `GND` Followpin 連接至 Power Ring，完成 Power Net 連接。
   * `analyze_fp_rail` / `save_mw_cel`：執行靜態 IR Drop 電源完整性分析，並將完成 Floorplan 與 Power Plan 的 Design 存為 `adder_CHIP.CEL;1` 及備份檔 `design_planning`。
3. **結果確認：** 觀察 GUI 畫面，確認四周 IO Pad 與 Corner Pad 排列整齊、Core 位於中央，且 `VCC` / `GND` Power Ring 與橫跨 Core 的 Power Strap 皆已連接完成，Terminal 無 `Error` 訊息即可進入下一階段。

<!-- 階段二：02_Floorplan.tcl 電源網合成與 IR Drop 分析示意卡片 -->
<div class="icc-preview-card">
  <div class="icc-preview-header">
    介面與結果示意：執行 <code>02_Floorplan.tcl</code> 後之 Power Ring 與 IR Drop 分析畫面
  </div>

  <div class="icc-preview-body">
    <!-- 頂部功能確認 -->
    <div class="icc-bar">
      <strong>1. 頂部工具列：</strong><br>
      執行 <code>synthesize_fp_rail -analyze_power</code> 後，工具會自動切換至 IR drop 分析畫面，可在右側面板切換檢視 <code>VCC</code> 或 <code>GND</code> 的靜態電壓降分佈。
    </div>

    <!-- 中間三欄主畫面模擬（以 inline-style 鎖定三欄網格，避免全域 CSS 覆蓋導致重疊） -->
    <div class="icc-layout-stage">
      <div style="display:grid; grid-template-columns: 175px minmax(0, 1fr) 175px; gap: 12px; width: 100%; align-items: stretch; box-sizing: border-box;">
        
        <!-- 左側控制與對象管理區 -->
        <div style="min-width: 0; overflow: hidden; display: flex; flex-direction: column; gap: 8px;">
          <div class="icc-panel-box">
            <div class="icc-panel-title">Overview</div>
            <div class="icc-overview-mini">
              <div class="icc-mini-floorplan">
                <div class="icc-mini-ring"></div>
              </div>
            </div>
          </div>

          <div class="icc-panel-box icc-panel-grow">
            <div class="icc-panel-tabs">
              <span class="active">Objects</span>
              <span>Layers</span>
              <span>Settings</span>
            </div>
            <div class="icc-panel-table">
              <div class="icc-table-head">
                <span>Object Type</span>
                <span>Vis.</span>
                <span>Sel.</span>
              </div>
              <div class="icc-table-row"><span>Die Area</span><span>☐</span><span>☐</span></div>
              <div class="icc-table-row"><span>Core Area</span><span>☑</span><span>☐</span></div>
              <div class="icc-table-row"><span>Port</span><span>☑</span><span>☑</span></div>
              <div class="icc-table-row"><span>Cell</span><span>☑</span><span>☑</span></div>
              <div class="icc-table-row"><span>Pin Shape</span><span>☑</span><span>☑</span></div>
              <div class="icc-table-row"><span>Power Plan</span><span>☑</span><span>☑</span></div>
            </div>
          </div>
        </div>

        <!-- 中央 Layout View 畫布（IR Drop 熱力圖模擬） -->
        <div style="min-width: 0; overflow: hidden; background-color: #050505; border-radius: 6px; border: 1px solid #333; display: flex; align-items: center; justify-content: center;">
          <svg viewBox="0 0 310 300" style="display: block; width: 100%; max-width: 100%; min-width: 0; height: auto;" aria-label="ICC Floorplan 與 IR Drop 抽象示意圖">
            <!-- 四周 I/O Pad Ring 抽象外框 -->
            <rect x="8" y="8" width="294" height="284" fill="none" stroke="#334444" stroke-width="1" />
            
            <!-- 四個角落 Corner 示意 -->
            <g fill="#0c1c1c" stroke="#1f5c5c" stroke-width="1" font-family="monospace" font-size="8" text-anchor="middle">
              <rect x="12" y="12" width="44" height="44" />
              <text x="34" y="37" fill="#2d8a8a" stroke="none">CORNER</text>
              <rect x="254" y="12" width="44" height="44" />
              <text x="276" y="37" fill="#2d8a8a" stroke="none">CORNER</text>
              <rect x="12" y="244" width="44" height="44" />
              <text x="34" y="269" fill="#2d8a8a" stroke="none">CORNER</text>
              <rect x="254" y="244" width="44" height="44" />
              <text x="276" y="269" fill="#2d8a8a" stroke="none">CORNER</text>
            </g>

            <!-- 四邊 I/O Pad 抽象區塊 -->
            <g fill="#0c1a1a" stroke="#1d5252" stroke-width="1" font-family="monospace" font-size="7.5" text-anchor="middle">
              <!-- 左側 Pad（含 CORE_VCC） -->
              <rect x="12" y="62" width="44" height="36" />
              <text x="34" y="83" fill="#2c7a7a" stroke="none">IO_PAD</text>
              <rect x="12" y="104" width="44" height="36" stroke="#389898" />
              <text x="34" y="125" fill="#4ecdc4" stroke="none">CORE_VCC</text>
              <rect x="12" y="146" width="44" height="36" />
              <text x="34" y="167" fill="#2c7a7a" stroke="none">IO_VCC</text>
              <rect x="12" y="188" width="44" height="36" />
              <text x="34" y="209" fill="#2c7a7a" stroke="none">IO_PAD</text>

              <!-- 右側 Pad（含 CORE_GND） -->
              <rect x="254" y="62" width="44" height="36" />
              <text x="276" y="83" fill="#2c7a7a" stroke="none">IO_PAD</text>
              <rect x="254" y="104" width="44" height="36" stroke="#389898" />
              <text x="276" y="125" fill="#4ecdc4" stroke="none">CORE_GND</text>
              <rect x="254" y="146" width="44" height="36" />
              <text x="276" y="167" fill="#2c7a7a" stroke="none">IO_GND</text>
              <rect x="254" y="188" width="44" height="36" />
              <text x="276" y="209" fill="#2c7a7a" stroke="none">IO_PAD</text>

              <!-- 上方 Pad（含頂部 CORE_VCC） -->
              <rect x="70" y="12" width="46" height="44" />
              <text x="93" y="37" fill="#2c7a7a" stroke="none">IO_PAD</text>
              <rect x="132" y="12" width="46" height="44" stroke="#389898" />
              <text x="155" y="37" fill="#4ecdc4" stroke="none">CORE_VCC</text>
              <rect x="194" y="12" width="46" height="44" />
              <text x="217" y="37" fill="#2c7a7a" stroke="none">IO_PAD</text>

              <!-- 下方 Pad（含底部 CORE_GND） -->
              <rect x="70" y="244" width="46" height="44" />
              <text x="93" y="269" fill="#2c7a7a" stroke="none">IO_PAD</text>
              <rect x="132" y="244" width="46" height="44" stroke="#389898" />
              <text x="155" y="269" fill="#4ecdc4" stroke="none">CORE_GND</text>
              <rect x="194" y="244" width="46" height="44" />
              <text x="217" y="269" fill="#2c7a7a" stroke="none">IO_PAD</text>
            </g>

            <!-- Power Pad 連向 Power Ring 的供電幹道（低壓降紫粉色） -->
            <rect x="56" y="112" width="22" height="20" fill="#d946ef" opacity="0.85" />
            <rect x="145" y="56" width="20" height="22" fill="#d946ef" opacity="0.85" />

            <!-- Core 外圍 Power Ring（由左上供電點往右下呈紫粉 -> 藍 -> 青漸層） -->
            <defs>
              <linearGradient id="irRingGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#e879f9" />
                <stop offset="55%" stop-color="#6366f1" />
                <stop offset="100%" stop-color="#0284c7" />
              </linearGradient>
            </defs>
            <rect x="76" y="76" width="158" height="148" fill="none" stroke="url(#irRingGrad)" stroke-width="6" />
            <rect x="84" y="84" width="142" height="132" fill="none" stroke="url(#irRingGrad)" stroke-width="3" opacity="0.8" />

            <!-- 垂直 Power Strap -->
            <line x1="122" y1="76" x2="122" y2="224" stroke="#9333ea" stroke-width="4" />
            <line x1="188" y1="76" x2="188" y2="224" stroke="#3b82f6" stroke-width="4" />

            <!-- 水平 Power Strap 與 Standard Cell Metal 1 Rails -->
            <line x1="76" y1="124" x2="234" y2="124" stroke="#a855f7" stroke-width="4" />
            <line x1="76" y1="176" x2="234" y2="176" stroke="#0ea5e9" stroke-width="4" />

            <!-- Core 內部細水平電源軌（藍綠色代表極低壓降） -->
            <g stroke="#06b6d4" stroke-width="1" opacity="0.75">
              <line x1="87" y1="96" x2="223" y2="96" />
              <line x1="87" y1="108" x2="223" y2="108" />
              <line x1="87" y1="138" x2="223" y2="138" />
              <line x1="87" y1="150" x2="223" y2="150" />
              <line x1="87" y1="162" x2="223" y2="162" />
              <line x1="87" y1="190" x2="223" y2="190" />
              <line x1="87" y1="204" x2="223" y2="204" />
            </g>
          </svg>
        </div>

        <!-- 右側 PNA Voltage Drop 分析面板 -->
        <div style="min-width: 0; overflow: hidden; display: flex; flex-direction: column; gap: 8px;">
          <div class="icc-panel-box icc-panel-grow">
            <div class="icc-panel-title">PNA Voltage Drop</div>
            <div class="icc-pna-controls">
              <div class="icc-pna-row"><span>Net:</span><span class="icc-pna-val">VCC</span></div>
              <div class="icc-pna-row"><span>From:</span><span class="icc-pna-val">0.0000 V</span></div>
              <div class="icc-pna-row"><span>To:</span><span class="icc-pna-val">&lt; 0.180 V</span></div>
            </div>
            <div class="icc-pna-legend">
              <div class="icc-legend-item">
                <span class="icc-swatch" style="background:#ef4444;"></span>
                <span class="icc-volt">高壓降區</span>
                <div class="icc-bar-track"><div class="icc-bar-fill" style="width:8%;background:#ef4444;"></div></div>
              </div>
              <div class="icc-legend-item">
                <span class="icc-swatch" style="background:#eab308;"></span>
                <span class="icc-volt">中壓降區</span>
                <div class="icc-bar-track"><div class="icc-bar-fill" style="width:15%;background:#eab308;"></div></div>
              </div>
              <div class="icc-legend-item">
                <span class="icc-swatch" style="background:#22c55e;"></span>
                <span class="icc-volt">低壓降區</span>
                <div class="icc-bar-track"><div class="icc-bar-fill" style="width:28%;background:#22c55e;"></div></div>
              </div>
              <div class="icc-legend-item">
                <span class="icc-swatch" style="background:#06b6d4;"></span>
                <span class="icc-volt">極低壓降</span>
                <div class="icc-bar-track"><div class="icc-bar-fill" style="width:65%;background:#06b6d4;"></div></div>
              </div>
              <div class="icc-legend-item">
                <span class="icc-swatch" style="background:#1d4ed8;"></span>
                <span class="icc-volt">接近 0 V</span>
                <div class="icc-bar-track"><div class="icc-bar-fill" style="width:92%;background:#1d4ed8;"></div></div>
              </div>
            </div>
            <div class="icc-pna-footer">
              <div>Real pads: <strong>已連接</strong></div>
              <div>Virtual pads: <strong>0</strong></div>
            </div>
          </div>
        </div>

      </div>

      <!-- 下方雙欄重點說明 -->
      <div class="icc-stage-notes">
        <div class="icc-note-item">
          <span class="icc-dot purple"></span>
          <div>
            <strong>2. Power Ring 與 Power Strap 結構（中央畫布）：</strong><br>
            四周 I/O Pad 已依 <code>io.tdf</code> 整齊排列，且 Core Power Pad（<code>CORE_VCC</code> / <code>CORE_GND</code>）已延伸出粗金屬幹道連接至 Core 四周的環狀電源環（Power Ring）與縱橫電源線（Power Strap），Core 內部也鋪滿水平標準元件電源軌。
          </div>
        </div>
        <div class="icc-note-item">
          <span class="icc-dot blue"></span>
          <div>
            <strong>3. 右側 PNA Voltage Drop（IR Drop 分佈檢視）：</strong><br>
            顯示當前電源網（<code>VCC</code>）的靜態電壓降分佈。長條圖絕大多數集中在底部<strong>藍色與青色區間（壓降極小)</strong> 。
          </div>
        </div>
      </div>
    </div>

    <!-- 底部完成確認 -->
    <div class="icc-bar icc-bar-bottom">
      <strong>4. 階段完成確認：</strong><br>
      確認四周 Power Ring 閉合、所有 Power Pad 皆已接通且最大 IR Drop <strong>小於供應電壓（1.8 V）的 10%（即小於 180 mV / 0.18 V）</strong>後，即可儲存此階段成果並進入 <strong>Placement（元件擺放）</strong> 階段。  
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

  .icc-panel-box {
    border: 1px solid #c9bba6;
    border-radius: 6px;
    background-color: #f4efe6;
    overflow: hidden;
    font-size: 12px;
  }

  .icc-panel-grow {
    flex: 1;
    display: flex;
    flex-direction: column;
  }

  .icc-panel-title {
    background-color: #e3d8c6;
    padding: 5px 6px;
    font-weight: 700;
    color: #4a3b2c;
    text-align: center;
    border-bottom: 1px solid #c9bba6;
    font-size: 11.5px;
  }

  .icc-overview-mini {
    background-color: #0a0a0a;
    height: 68px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .icc-mini-floorplan {
    width: 46px;
    height: 46px;
    border: 1px solid #2d8a8a;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .icc-mini-ring {
    width: 24px;
    height: 24px;
    border: 1.5px solid #d946ef;
  }

  .icc-panel-tabs {
    display: flex;
    background-color: #e3d8c6;
    border-bottom: 1px solid #c9bba6;
  }

  .icc-panel-tabs span {
    flex: 1;
    text-align: center;
    padding: 4px 1px;
    font-size: 10.5px;
    color: #6b5844;
    border-right: 1px solid #c9bba6;
  }

  .icc-panel-tabs span:last-child {
    border-right: none;
  }

  .icc-panel-tabs span.active {
    background-color: #fbf8f1;
    color: #3d3124;
    font-weight: 700;
  }

  .icc-panel-table {
    padding: 4px 5px;
    display: flex;
    flex-direction: column;
    gap: 2px;
    font-family: Consolas, Monaco, monospace;
    font-size: 10.5px;
  }

  .icc-table-head,
  .icc-table-row {
    display: grid;
    grid-template-columns: 1fr 24px 24px;
    align-items: center;
    padding: 2px 2px;
    border-bottom: 1px solid #e6dccb;
  }

  .icc-table-head {
    font-weight: 700;
    color: #4a3b2c;
    background-color: #ebe2d3;
    border-radius: 3px;
  }

  .icc-table-row span:nth-child(2),
  .icc-table-row span:nth-child(3),
  .icc-table-head span:nth-child(2),
  .icc-table-head span:nth-child(3) {
    text-align: center;
  }

  .icc-pna-controls {
    padding: 6px 7px;
    border-bottom: 1px solid #dfd5c5;
    display: flex;
    flex-direction: column;
    gap: 4px;
    font-size: 11px;
  }

  .icc-pna-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .icc-pna-val {
    background-color: #fbf8f1;
    border: 1px solid #c9bba6;
    padding: 1px 5px;
    border-radius: 3px;
    font-family: Consolas, Monaco, monospace;
    font-size: 10px;
  }

  .icc-pna-legend {
    padding: 7px;
    display: flex;
    flex-direction: column;
    gap: 6px;
    flex: 1;
    justify-content: center;
  }

  .icc-legend-item {
    display: flex;
    align-items: center;
    gap: 4px;
    font-size: 10px;
  }

  .icc-swatch {
    width: 9px;
    height: 9px;
    border-radius: 2px;
    flex-shrink: 0;
  }

  .icc-volt {
    width: 42px;
    color: #4a3b2c;
    flex-shrink: 0;
  }

  .icc-bar-track {
    flex: 1;
    height: 7px;
    background-color: #e6dccb;
    border-radius: 2px;
    overflow: hidden;
  }

  .icc-bar-fill {
    height: 100%;
  }

  .icc-pna-footer {
    background-color: #ebe2d3;
    border-top: 1px solid #c9bba6;
    padding: 5px 7px;
    font-size: 10.5px;
    display: flex;
    flex-direction: column;
    gap: 2px;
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

  .icc-dot.purple {
    background-color: #d946ef;
    border: 1px solid #86198f;
  }

  .icc-dot.blue {
    background-color: #0284c7;
    border: 1px solid #075985;
  }
</style>

---

### 階段三：`03_Placement.tcl`（標準元件擺放與 Tie Cell 插入）

1. **執行指令：**
   ```tcl
   source ./script/03_Placement.tcl
   ```
2. **指令說明：**
   * `read_sdc` / `read_def`：讀入 DFT 後的 `adder_chip_scan.sdc`與 `adder_chip_scan.def`，讓工具取得 Scan Chain 的連接資訊以便後續重排。
   * `set_zero_interconnect_delay_mode` / `check_physical_design`：在正式擺放元件前，先以零繞線延遲（Zero-Interconnect）模式確認初始 Timing 與 Constraint，並執行 `pre_place_opt` 實體設計檢查，確認 Floorplan 與 Power Plan 沒有遺漏或異常。
   * `source add_tie.tcl`：在電路中需要固定接高電位（`1'b1`）或低電位（`1'b0`）的輸入端旁插入 **Tie-High / Tie-Low Cell**，避免 Gate 端直接連接電源軌造成 ESD 損壞。
   * `place_opt -optimize_dft`：執行自動化元件擺放，將所有 Standard Cell 對齊至 Core 內的 Row 上。
   * `derive_pg_connection`：為剛才新插入的 Tie Cell 重新綁定 `VCC` 與 `GND` 電源連接關係。
   * `report_timing` / `report_power` / `save_mw_cel`：輸出 Placement 後的時序與功耗報告，並將進度存為 `adder_CHIP.CEL;1` 及備份檔 `placement`。
3. **結果確認：** 觀察 GUI 中 Core 區域已填滿緊密排列的 Standard Cell，且 Terminal 無 `Error`、`timing.rpt_after` 無異常 Violation，即可進入下一階段。

<!-- 階段三：03_Placement.tcl 標準元件擺放與 Tie Cell 插入示意卡片 -->
<div class="icc-preview-card">
<div class="icc-preview-header">
介面與結果示意：執行 <code>03_Placement.tcl</code> 後之標準元件擺放畫面
</div>
<div class="icc-preview-body">
<div class="icc-bar">
<strong>1. 階段狀態確認（非 IR Drop 地圖模式）：</strong><br>
執行 <code>place_opt</code> 與 <code>add_tie_cell</code> 後，將畫面切回一般物理版圖檢視（非 IR drop 壓降分析），可在左側切換至 <code>Layers</code> 分頁控制各層金屬與通孔（Via）顯示。
</div>
<div class="icc-layout-stage">
<div style="display:grid; grid-template-columns: 185px minmax(0, 1fr); gap: 14px; width: 100%; align-items: stretch; box-sizing: border-box;">
<div style="min-width: 0; overflow: hidden; display: flex; flex-direction: column; gap: 8px;">
<div class="icc-panel-box">
<div class="icc-panel-title">Overview</div>
<div class="icc-overview-mini">
<div class="icc-mini-floorplan">
<div class="icc-mini-ring" style="border-color:#2d8a8a;"></div>
</div>
</div>
</div>
<div class="icc-panel-box icc-panel-grow">
<div class="icc-panel-tabs">
<span>Objects</span>
<span class="active">Layers</span>
<span>Settings</span>
</div>
<div class="icc-panel-table">
<div class="icc-table-head" style="grid-template-columns: 1fr 22px 22px;">
<span>Layer</span>
<span>Vis</span>
<span>Clr</span>
</div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal1</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#38bdf8;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>via</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#c084fc;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal2</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#facc15;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>via2</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#f87171;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal3</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#ef4444;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal4</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#4ade80;"></i></span></div>
</div>
</div>
</div>
<div style="min-width: 0; overflow: hidden; background-color: #050505; border-radius: 6px; border: 1px solid #333; display: flex; align-items: center; justify-content: center;">
<svg viewBox="0 0 340 300" style="display: block; width: 100%; max-width: 100%; min-width: 0; height: auto;" aria-label="ICC Placement 標準元件擺放抽象示意圖">
<rect x="8" y="8" width="324" height="284" fill="none" stroke="#06b6d4" stroke-width="1" />
<g fill="#071919" stroke="#06b6d4" stroke-width="1" font-family="monospace" font-size="8" text-anchor="middle">
<rect x="12" y="12" width="46" height="44" />
<text x="35" y="37" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="282" y="12" width="46" height="44" />
<text x="305" y="37" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="12" y="244" width="46" height="44" />
<text x="35" y="269" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="282" y="244" width="46" height="44" />
<text x="305" y="269" fill="#22d3ee" stroke="none">CORNER</text>
</g>
<g fill="#071919" stroke="#06b6d4" stroke-width="1" font-family="monospace" font-size="7.5" text-anchor="middle">
<rect x="12" y="62" width="46" height="36" />
<text x="35" y="83" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="12" y="104" width="46" height="36" stroke="#38bdf8" />
<text x="35" y="125" fill="#7dd3fc" stroke="none">CORE_VCC</text>
<rect x="12" y="146" width="46" height="36" />
<text x="35" y="167" fill="#22d3ee" stroke="none">IO_VCC</text>
<rect x="12" y="188" width="46" height="36" />
<text x="35" y="209" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="282" y="62" width="46" height="36" />
<text x="305" y="83" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="282" y="104" width="46" height="36" stroke="#38bdf8" />
<text x="305" y="125" fill="#7dd3fc" stroke="none">CORE_GND</text>
<rect x="282" y="146" width="46" height="36" />
<text x="305" y="167" fill="#22d3ee" stroke="none">IO_GND</text>
<rect x="282" y="188" width="46" height="36" />
<text x="305" y="209" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="74" y="12" width="52" height="44" />
<text x="100" y="37" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="144" y="12" width="52" height="44" stroke="#38bdf8" />
<text x="170" y="37" fill="#7dd3fc" stroke="none">CORE_VCC</text>
<rect x="214" y="12" width="52" height="44" />
<text x="240" y="37" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="74" y="244" width="52" height="44" />
<text x="100" y="269" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="144" y="244" width="52" height="44" stroke="#38bdf8" />
<text x="170" y="269" fill="#7dd3fc" stroke="none">CORE_GND</text>
<rect x="214" y="244" width="52" height="44" />
<text x="240" y="269" fill="#22d3ee" stroke="none">IO_PAD</text>
</g>
<rect x="76" y="74" width="188" height="152" fill="none" stroke="#ef4444" stroke-width="5" />
<rect x="83" y="81" width="174" height="138" fill="none" stroke="#facc15" stroke-width="3" />
<line x1="170" y1="74" x2="170" y2="226" stroke="#facc15" stroke-width="4" />
<line x1="76" y1="150" x2="264" y2="150" stroke="#ef4444" stroke-width="4" />
<g fill="#164e63" stroke="#bae6fd" stroke-width="1" stroke-dasharray="2,1">
<rect x="58" y="112" width="26" height="20" />
<rect x="160" y="56" width="20" height="26" />
<rect x="256" y="112" width="26" height="20" />
<rect x="160" y="218" width="20" height="26" />
</g>
<g stroke="#06b6d4" stroke-width="0.9" opacity="0.7">
<line x1="88" y1="94" x2="252" y2="94" />
<line x1="88" y1="106" x2="252" y2="106" />
<line x1="88" y1="118" x2="252" y2="118" />
<line x1="88" y1="130" x2="252" y2="130" />
<line x1="88" y1="142" x2="252" y2="142" />
<line x1="88" y1="160" x2="252" y2="160" />
<line x1="88" y1="172" x2="252" y2="172" />
<line x1="88" y1="184" x2="252" y2="184" />
<line x1="88" y1="196" x2="252" y2="196" />
<line x1="88" y1="208" x2="252" y2="208" />
</g>
<g fill="#2e1065" stroke="#e879f9" stroke-width="1">
<rect x="112" y="91" width="12" height="6" />
<rect x="142" y="103" width="16" height="6" />
<rect x="196" y="103" width="10" height="6" />
<rect x="128" y="115" width="14" height="6" />
<rect x="182" y="127" width="18" height="6" />
<rect x="218" y="127" width="12" height="6" />
<rect x="104" y="139" width="15" height="6" />
<rect x="150" y="139" width="12" height="6" />
<rect x="122" y="157" width="16" height="6" />
<rect x="188" y="157" width="14" height="6" />
<rect x="136" y="169" width="12" height="6" />
<rect x="206" y="169" width="16" height="6" />
<rect x="116" y="181" width="14" height="6" />
<rect x="176" y="193" width="18" height="6" />
<rect x="146" y="205" width="14" height="6" />
</g>
</svg>
</div>
</div>
<div class="icc-stage-notes">
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#e879f9; border:1px solid #86198f;"></span>
<div>
<strong>2. Core 內 Standard Cell 擺放（紫紅框元件）：</strong><br>
原先集中於左下角的標準元件已均勻對齊至 Core 內部的水平標準元件列（Site Row）上，且尚未出現訊號金屬繞線。
</div>
</div>
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#ef4444; border:1px solid #991b1b;"></span>
<div>
<strong>3. 紅黃電源環（Metal 2 / Metal 3）與接點 Via 陣列：</strong><br>
切換回一般圖層檢視後，可清楚辨識水平 <code>metal3</code>（紅色）與垂直 <code>metal2</code>（黃色）交織的 Power Ring 與十字 Power Strap，以及四組 Core Power Pad 接上電源環處的 Via 連接陣列。
</div>
</div>
</div>
</div>
<div class="icc-bar icc-bar-bottom">
<strong>4. 階段完成確認：</strong><br>
確認所有標準元件皆整齊落於 Core 區域內（無重疊或超出邊界），即可進入下一階段 <strong>CTS（時脈樹合成）</strong>。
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
  .icc-panel-box {
    border: 1px solid #c9bba6;
    border-radius: 6px;
    background-color: #f4efe6;
    overflow: hidden;
    font-size: 12px;
  }
  .icc-panel-grow {
    flex: 1;
    display: flex;
    flex-direction: column;
  }
  .icc-panel-title {
    background-color: #e3d8c6;
    padding: 5px 6px;
    font-weight: 700;
    color: #4a3b2c;
    text-align: center;
    border-bottom: 1px solid #c9bba6;
    font-size: 11.5px;
  }
  .icc-overview-mini {
    background-color: #0a0a0a;
    height: 68px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .icc-mini-floorplan {
    width: 46px;
    height: 46px;
    border: 1px solid #2d8a8a;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .icc-mini-ring {
    width: 24px;
    height: 24px;
    border: 1.5px solid #d946ef;
  }
  .icc-panel-tabs {
    display: flex;
    background-color: #e3d8c6;
    border-bottom: 1px solid #c9bba6;
  }
  .icc-panel-tabs span {
    flex: 1;
    text-align: center;
    padding: 4px 1px;
    font-size: 10.5px;
    color: #6b5844;
    border-right: 1px solid #c9bba6;
  }
  .icc-panel-tabs span:last-child {
    border-right: none;
  }
  .icc-panel-tabs span.active {
    background-color: #fbf8f1;
    color: #3d3124;
    font-weight: 700;
  }
  .icc-panel-table {
    padding: 4px 5px;
    display: flex;
    flex-direction: column;
    gap: 2px;
    font-family: Consolas, Monaco, monospace;
    font-size: 10.5px;
  }
  .icc-table-head,
  .icc-table-row {
    display: grid;
    grid-template-columns: 1fr 24px 24px;
    align-items: center;
    padding: 2px 2px;
    border-bottom: 1px solid #e6dccb;
  }
  .icc-table-head {
    font-weight: 700;
    color: #4a3b2c;
    background-color: #ebe2d3;
    border-radius: 3px;
  }
  .icc-table-row span:nth-child(2),
  .icc-table-row span:nth-child(3),
  .icc-table-head span:nth-child(2),
  .icc-table-head span:nth-child(3) {
    text-align: center;
  }
  .icc-lyr-swatch {
    display: inline-block;
    width: 10px;
    height: 10px;
    border-radius: 2px;
    border: 1px solid #555;
    vertical-align: middle;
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

---

### 階段四：`04_cts.tcl`（Clock Tree Synthesis 時脈樹合成）

1. **執行指令：**
   ```tcl
   source ./script/04_cts.tcl
   ```
2. **指令說明：**
   * `check_physical_design -stage pre_clock_opt` / `report_constraint` / `report_timing`：在長 Clock Tree 前先執行 `pre_clock_opt` 實體設計檢查，並輸出 `constraint.rpt_beforects`、`timing.rpt_beforects`。
   * `set_fix_hold [all_clocks]`：設定工具在後續 CTS 最佳化階段必須針對所有 Clock Domain 檢查並修補 **Hold Time Violation**。
   * `clock_opt -optimize_dft -fix_hold_all_clocks -no_clock_route`：從 Clock Root 出發自動長出平衡的 Clock Tree 結構（CTS），將原本理想的 Ideal Clock 切換為真實傳播延遲（Propagated Clock），同步修補 Setup / Hold Timing 違規並最佳化 Scan Chain 繞線。
   * `report_timing`（`timing.rpt_aftercts`）：輸出更新真實 Clock Latency 與 Skew 後的時序報告，供比對 CTS 前後的 Timing 收斂情形。
   * `derive_pg_connection` / `save_mw_cel`：為 CTS 過程中新插入的 Clock Buffer / Delay Buffer 綁定 `VCC` 與 `GND` 電源連接關係，並將進度存為 `adder_CHIP.CEL;1` 及備份檔 `cts`。
3. **結果確認：** 比對 `timing.rpt_beforects` 與 `timing.rpt_aftercts`，確認 **Clock Skew** 收斂在規範內、Setup / Hold Timing 皆無異常，且 Terminal 無 `Error` 訊息即可進入下一階段。

<!-- 階段四：04_CTS.tcl 時脈樹合成與優化示意卡片 -->
<div class="icc-preview-card">
<div class="icc-preview-header">
介面與結果示意：執行 <code>04_CTS.tcl</code> 後之 CTS 合成畫面
</div>
<div class="icc-preview-body">
<div class="icc-bar">
<strong>1. 階段狀態與階層檢視（Level 0）：</strong><br>
執行 <code>clock_opt</code> 完成 Clock Tree 合成與 Hold Time 修正後，Layout 外觀與 Placement 階段相近；若需進一步檢視細部時脈繞線結構，可將左側介面調整顯示。
</div>
<div class="icc-layout-stage">
<div style="display:grid; grid-template-columns: 185px minmax(0, 1fr); gap: 14px; width: 100%; align-items: stretch; box-sizing: border-box;">
<div style="min-width: 0; overflow: hidden; display: flex; flex-direction: column; gap: 8px;">
<div class="icc-panel-box">
<div class="icc-panel-title">Overview</div>
<div class="icc-overview-mini">
<div class="icc-mini-floorplan">
<div class="icc-mini-ring" style="border-color:#2d8a8a;"></div>
</div>
</div>
</div>
<div class="icc-panel-box icc-panel-grow">
<div class="icc-panel-tabs">
<span>Objects</span>
<span class="active">Layers</span>
<span>Settings</span>
</div>
<div class="icc-panel-table">
<div class="icc-table-head" style="grid-template-columns: 1fr 22px 22px;">
<span>Layer</span>
<span>Vis</span>
<span>Clr</span>
</div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal1</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#38bdf8;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>via</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#c084fc;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal2</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#facc15;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>via2</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#f87171;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal3</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#ef4444;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal4</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#4ade80;"></i></span></div>
</div>
</div>
</div>
<div style="min-width: 0; overflow: hidden; background-color: #050505; border-radius: 6px; border: 1px solid #333; display: flex; align-items: center; justify-content: center;">
<svg viewBox="0 0 340 300" style="display: block; width: 100%; max-width: 100%; min-width: 0; height: auto;" aria-label="ICC CTS 時脈樹合成抽象示意圖">
<rect x="8" y="8" width="324" height="284" fill="none" stroke="#06b6d4" stroke-width="1" />
<g fill="#071919" stroke="#06b6d4" stroke-width="1" font-family="monospace" font-size="8" text-anchor="middle">
<rect x="12" y="12" width="46" height="44" />
<text x="35" y="37" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="282" y="12" width="46" height="44" />
<text x="305" y="37" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="12" y="244" width="46" height="44" />
<text x="35" y="269" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="282" y="244" width="46" height="44" />
<text x="305" y="269" fill="#22d3ee" stroke="none">CORNER</text>
</g>
<g fill="#071919" stroke="#06b6d4" stroke-width="1" font-family="monospace" font-size="7.5" text-anchor="middle">
<rect x="12" y="62" width="46" height="36" />
<text x="35" y="83" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="12" y="104" width="46" height="36" stroke="#38bdf8" />
<text x="35" y="125" fill="#7dd3fc" stroke="none">CORE_VCC</text>
<rect x="12" y="146" width="46" height="36" />
<text x="35" y="167" fill="#22d3ee" stroke="none">IO_VCC</text>
<rect x="12" y="188" width="46" height="36" />
<text x="35" y="209" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="282" y="62" width="46" height="36" />
<text x="305" y="83" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="282" y="104" width="46" height="36" stroke="#38bdf8" />
<text x="305" y="125" fill="#7dd3fc" stroke="none">CORE_GND</text>
<rect x="282" y="146" width="46" height="36" />
<text x="305" y="167" fill="#22d3ee" stroke="none">IO_GND</text>
<rect x="282" y="188" width="46" height="36" />
<text x="305" y="209" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="74" y="12" width="52" height="44" stroke="#38bdf8" />
<text x="100" y="37" fill="#7dd3fc" stroke="none">CLK_PAD</text>
<rect x="144" y="12" width="52" height="44" stroke="#38bdf8" />
<text x="170" y="37" fill="#7dd3fc" stroke="none">CORE_VCC</text>
<rect x="214" y="12" width="52" height="44" />
<text x="240" y="37" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="74" y="244" width="52" height="44" />
<text x="100" y="269" fill="#22d3ee" stroke="none">IO_PAD</text>
<rect x="144" y="244" width="52" height="44" stroke="#38bdf8" />
<text x="170" y="269" fill="#7dd3fc" stroke="none">CORE_GND</text>
<rect x="214" y="244" width="52" height="44" />
<text x="240" y="269" fill="#22d3ee" stroke="none">IO_PAD</text>
</g>
<rect x="76" y="74" width="188" height="152" fill="none" stroke="#ef4444" stroke-width="5" />
<rect x="83" y="81" width="174" height="138" fill="none" stroke="#facc15" stroke-width="3" />
<line x1="170" y1="74" x2="170" y2="226" stroke="#facc15" stroke-width="4" />
<line x1="76" y1="150" x2="264" y2="150" stroke="#ef4444" stroke-width="4" />
<g fill="#164e63" stroke="#bae6fd" stroke-width="1" stroke-dasharray="2,1">
<rect x="58" y="112" width="26" height="20" />
<rect x="160" y="56" width="20" height="26" />
<rect x="256" y="112" width="26" height="20" />
<rect x="160" y="218" width="20" height="26" />
</g>
<g stroke="#06b6d4" stroke-width="0.9" opacity="0.7">
<line x1="88" y1="94" x2="252" y2="94" />
<line x1="88" y1="106" x2="252" y2="106" />
<line x1="88" y1="118" x2="252" y2="118" />
<line x1="88" y1="130" x2="252" y2="130" />
<line x1="88" y1="142" x2="252" y2="142" />
<line x1="88" y1="160" x2="252" y2="160" />
<line x1="88" y1="172" x2="252" y2="172" />
<line x1="88" y1="184" x2="252" y2="184" />
<line x1="88" y1="196" x2="252" y2="196" />
<line x1="88" y1="208" x2="252" y2="208" />
</g>
<!-- 原有標準元件（紫紅框） -->
<g fill="#2e1065" stroke="#e879f9" stroke-width="1">
<rect x="112" y="91" width="12" height="6" />
<rect x="142" y="103" width="16" height="6" />
<rect x="196" y="103" width="10" height="6" />
<rect x="128" y="115" width="14" height="6" />
<rect x="182" y="127" width="18" height="6" />
<rect x="218" y="127" width="12" height="6" />
<rect x="104" y="139" width="15" height="6" />
<rect x="150" y="139" width="12" height="6" />
<rect x="122" y="157" width="16" height="6" />
<rect x="188" y="157" width="14" height="6" />
<rect x="136" y="169" width="12" height="6" />
<rect x="206" y="169" width="16" height="6" />
<rect x="116" y="181" width="14" height="6" />
<rect x="176" y="193" width="18" height="6" />
<rect x="146" y="205" width="14" height="6" />
</g>
<!-- CTS 新增之 Clock Buffer / Delay Cell（亮青藍框標示） -->
<g fill="#0c4a6e" stroke="#38bdf8" stroke-width="1.1">
<rect x="126" y="103" width="13" height="6" />
<rect x="182" y="115" width="14" height="6" />
<rect x="198" y="115" width="12" height="6" />
<rect x="122" y="169" width="12" height="6" />
<rect x="188" y="169" width="14" height="6" />
</g>
<!-- 時脈主幹連線示意（細虛線表示已完成 Clock Net Routing） -->
<g fill="none" stroke="#7dd3fc" stroke-width="0.9" stroke-dasharray="2,2" opacity="0.85">
<polyline points="100,56 100,106 126,106" />
<polyline points="132,109 132,118 182,118" />
<polyline points="132,109 132,172 188,172" />
</g>
</svg>
</div>
</div>
<div class="icc-stage-notes">
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#38bdf8; border:1px solid #0369a1;"></span>
<div>
<strong>2. Clock Buffer / Inverter：</strong><br>
工具為了平衡 Clock 到達各 Flip-flop 的延遲時間（Clock Skew），會在 Core 內自動插入多級 Clock Buffer，並自動對齊至標準元件列上。
</div>
</div>
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#e879f9; border:1px solid #86198f;"></span>
<div>
<strong>3. Clock Net Routing：</strong><br>
<code>clock_opt</code> 在建立 Clock Tree 的同時即完成 <code>CLK</code> 的實體繞線，使 Clock 路徑享有最短且對稱的金屬走線；其餘一般邏輯訊號（Data Nets）則維持未繞線狀態，留待下一階段統一處理。
</div>
</div>
</div>
</div>
<div class="icc-bar icc-bar-bottom">
<strong>4. 階段完成確認：</strong><br>
檢視 <code>report_clock_tree</code> 與 Timing 報告，確認 Clock Skew 在合理範圍、Setup 與 Hold Timing 皆無違規（Slack ≥ 0）後，即可儲存此階段成果並進入下一階段 <strong>Routing（全域與細部繞線）</strong>。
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
  .icc-panel-box {
    border: 1px solid #c9bba6;
    border-radius: 6px;
    background-color: #f4efe6;
    overflow: hidden;
    font-size: 12px;
  }
  .icc-panel-grow {
    flex: 1;
    display: flex;
    flex-direction: column;
  }
  .icc-panel-title {
    background-color: #e3d8c6;
    padding: 5px 6px;
    font-weight: 700;
    color: #4a3b2c;
    text-align: center;
    border-bottom: 1px solid #c9bba6;
    font-size: 11.5px;
  }
  .icc-overview-mini {
    background-color: #0a0a0a;
    height: 68px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .icc-mini-floorplan {
    width: 46px;
    height: 46px;
    border: 1px solid #2d8a8a;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .icc-mini-ring {
    width: 24px;
    height: 24px;
    border: 1.5px solid #d946ef;
  }
  .icc-panel-tabs {
    display: flex;
    background-color: #e3d8c6;
    border-bottom: 1px solid #c9bba6;
  }
  .icc-panel-tabs span {
    flex: 1;
    text-align: center;
    padding: 4px 1px;
    font-size: 10.5px;
    color: #6b5844;
    border-right: 1px solid #c9bba6;
  }
  .icc-panel-tabs span:last-child {
    border-right: none;
  }
  .icc-panel-tabs span.active {
    background-color: #fbf8f1;
    color: #3d3124;
    font-weight: 700;
  }
  .icc-panel-table {
    padding: 4px 5px;
    display: flex;
    flex-direction: column;
    gap: 2px;
    font-family: Consolas, Monaco, monospace;
    font-size: 10.5px;
  }
  .icc-table-head,
  .icc-table-row {
    display: grid;
    grid-template-columns: 1fr 24px 24px;
    align-items: center;
    padding: 2px 2px;
    border-bottom: 1px solid #e6dccb;
  }
  .icc-table-head {
    font-weight: 700;
    color: #4a3b2c;
    background-color: #ebe2d3;
    border-radius: 3px;
  }
  .icc-table-row span:nth-child(2),
  .icc-table-row span:nth-child(3),
  .icc-table-head span:nth-child(2),
  .icc-table-head span:nth-child(3) {
    text-align: center;
  }
  .icc-lyr-swatch {
    display: inline-block;
    width: 10px;
    height: 10px;
    border-radius: 2px;
    border: 1px solid #555;
    vertical-align: middle;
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

---

### 階段五：`05_route.tcl`（實體繞線與優化）

1. **執行指令：**
   ```tcl
   source ./script/05_route.tcl
   ```
2. **指令說明：**
   * `report_timing`（`timing.rpt_beforeroute`）/ `check_zrt_routability`：在正式繞線前先輸出 Pre-Route Timing 基準報告，並透過 Zroute 檢查繞線可行性（Routability），確認無阻擋繞線的障礙或 Pin 存取問題。
   * `set_route_zrt_common_options`：設定 Zroute 繞線規則，啟用 **Redundant Via（雙通孔 / 冗餘通孔）** 插入機制，提高晶片製造的良率（Yield）與可靠性。
   * `route_zrt_group -all_clock_nets`：優先針對所有 **Clock Net** 進行實體繞線，確保上一階段剛長好的 Clock Tree 擁有最佳金屬走線路徑，避免被一般 Signal Net 擠壓而破壞 Clock Skew。
   * `route_zrt_auto`：依序執行 **Global Route**、**Track Assign**與 **Detail Route**，完成全晶片所有 Signal Net 的 Metal 實體連接。
   * `verify_zrt_route` / `report_timing`（`timing.rpt_afterroute`）：檢查繞線後是否存在 Short、Open 或 Spacing 等 DRC 違規，並輸出加入真實繞線 RC 延遲後的 Post-Route Timing 報告。
   * `derive_pg_connection` / `save_mw_cel`：重新確認全晶片 `VCC` 與 `GND` 電源連接關係，並將完成繞線的進度存為 `adder_CHIP.CEL;1` 及備份檔 `route`。
3. **結果確認：** 觀察 GUI 畫面中所有金屬線層（Metal 1 ~ Metal 6）已完整連通，比對 `timing.rpt_beforeroute` 與 `timing.rpt_afterroute` 確認 Setup / Hold Timing 皆無異常，且 Terminal 無 `Error` 訊息即可進入下一階段。

<!-- 階段五：05_Routing.tcl 全域與細部繞線示意卡片 -->
<div class="icc-preview-card">
<div class="icc-preview-header">
介面與結果示意：執行 <code>05_Routing.tcl</code> 後之訊號繞線完成畫面
</div>
<div class="icc-preview-body">
<div class="icc-bar">
<strong>1. 階段狀態與繞線檢查（route_opt）：</strong><br>
執行 <code>route_opt</code> 完成全域繞線（Global Route）、細部繞線（Detail Route）與後繞線時序優化後，所有訊號網路皆已連通。
</div>
<div class="icc-layout-stage">
<div style="display:grid; grid-template-columns: 185px minmax(0, 1fr); gap: 14px; width: 100%; align-items: stretch; box-sizing: border-box;">
<div style="min-width: 0; overflow: hidden; display: flex; flex-direction: column; gap: 8px;">
<div class="icc-panel-box">
<div class="icc-panel-title">Overview</div>
<div class="icc-overview-mini">
<div class="icc-mini-floorplan">
<div class="icc-mini-ring" style="border-color:#2d8a8a;"></div>
</div>
</div>
</div>
<div class="icc-panel-box icc-panel-grow">
<div class="icc-panel-tabs">
<span>Objects</span>
<span class="active">Layers</span>
<span>Settings</span>
</div>
<div class="icc-panel-table">
<div class="icc-table-head" style="grid-template-columns: 1fr 22px 22px;">
<span>Layer</span>
<span>Vis</span>
<span>Clr</span>
</div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal1</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#38bdf8;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>via</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#c084fc;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal2</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#facc15;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>via2</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#f87171;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal3</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#ef4444;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal4</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#4ade80;"></i></span></div>
</div>
</div>
</div>
<div style="min-width: 0; overflow: hidden; background-color: #050505; border-radius: 6px; border: 1px solid #333; display: flex; align-items: center; justify-content: center;">
<svg viewBox="0 0 340 300" style="display: block; width: 100%; max-width: 100%; min-width: 0; height: auto;" aria-label="ICC Routing 訊號繞線完成抽象示意圖">
<rect x="8" y="8" width="324" height="284" fill="none" stroke="#06b6d4" stroke-width="1" />
<g fill="#071919" stroke="#06b6d4" stroke-width="1" font-family="monospace" font-size="8" text-anchor="middle">
<rect x="12" y="12" width="46" height="44" />
<text x="35" y="37" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="282" y="12" width="46" height="44" />
<text x="305" y="37" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="12" y="244" width="46" height="44" />
<text x="35" y="269" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="282" y="244" width="46" height="44" />
<text x="305" y="269" fill="#22d3ee" stroke="none">CORNER</text>
</g>
<g fill="#071919" stroke="#06b6d4" stroke-width="1" font-family="monospace" font-size="7.5" text-anchor="middle">
<rect x="12" y="62" width="46" height="36" />
<text x="35" y="83" fill="#22d3ee" stroke="none">IO_OUT</text>
<rect x="12" y="104" width="46" height="36" stroke="#38bdf8" />
<text x="35" y="125" fill="#7dd3fc" stroke="none">CORE_VCC</text>
<rect x="12" y="146" width="46" height="36" />
<text x="35" y="167" fill="#22d3ee" stroke="none">IO_IN</text>
<rect x="12" y="188" width="46" height="36" />
<text x="35" y="209" fill="#22d3ee" stroke="none">IO_VCC</text>
<rect x="282" y="62" width="46" height="36" />
<text x="305" y="83" fill="#22d3ee" stroke="none">IO_IN</text>
<rect x="282" y="104" width="46" height="36" stroke="#38bdf8" />
<text x="305" y="125" fill="#7dd3fc" stroke="none">CORE_GND</text>
<rect x="282" y="146" width="46" height="36" />
<text x="305" y="167" fill="#22d3ee" stroke="none">IO_IN</text>
<rect x="282" y="188" width="46" height="36" />
<text x="305" y="209" fill="#22d3ee" stroke="none">IO_GND</text>
<rect x="74" y="12" width="52" height="44" stroke="#38bdf8" />
<text x="100" y="37" fill="#7dd3fc" stroke="none">CLK_PAD</text>
<rect x="144" y="12" width="52" height="44" stroke="#38bdf8" />
<text x="170" y="37" fill="#7dd3fc" stroke="none">CORE_VCC</text>
<rect x="214" y="12" width="52" height="44" />
<text x="240" y="37" fill="#22d3ee" stroke="none">RST_PAD</text>
<rect x="74" y="244" width="52" height="44" />
<text x="100" y="269" fill="#22d3ee" stroke="none">IO_OUT</text>
<rect x="144" y="244" width="52" height="44" stroke="#38bdf8" />
<text x="170" y="269" fill="#7dd3fc" stroke="none">CORE_GND</text>
<rect x="214" y="244" width="52" height="44" />
<text x="240" y="269" fill="#22d3ee" stroke="none">IO_OUT</text>
</g>
<!-- 紅黃電源環與十字電源條 -->
<rect x="76" y="74" width="188" height="152" fill="none" stroke="#ef4444" stroke-width="5" opacity="0.85" />
<rect x="83" y="81" width="174" height="138" fill="none" stroke="#facc15" stroke-width="3" opacity="0.85" />
<line x1="170" y1="74" x2="170" y2="226" stroke="#facc15" stroke-width="4" opacity="0.85" />
<line x1="76" y1="150" x2="264" y2="150" stroke="#ef4444" stroke-width="4" opacity="0.85" />
<!-- Power Pad Via 陣列 -->
<g fill="#164e63" stroke="#bae6fd" stroke-width="1" stroke-dasharray="2,1">
<rect x="58" y="112" width="26" height="20" />
<rect x="160" y="56" width="20" height="26" />
<rect x="256" y="112" width="26" height="20" />
<rect x="160" y="218" width="20" height="26" />
</g>
<!-- 水平 Metal 1 電源軌 -->
<g stroke="#06b6d4" stroke-width="0.9" opacity="0.6">
<line x1="88" y1="94" x2="252" y2="94" />
<line x1="88" y1="106" x2="252" y2="106" />
<line x1="88" y1="118" x2="252" y2="118" />
<line x1="88" y1="130" x2="252" y2="130" />
<line x1="88" y1="142" x2="252" y2="142" />
<line x1="88" y1="160" x2="252" y2="160" />
<line x1="88" y1="172" x2="252" y2="172" />
<line x1="88" y1="184" x2="252" y2="184" />
<line x1="88" y1="196" x2="252" y2="196" />
<line x1="88" y1="208" x2="252" y2="208" />
</g>
<!-- 標準元件 -->
<g fill="#2e1065" stroke="#e879f9" stroke-width="1">
<rect x="112" y="91" width="12" height="6" />
<rect x="142" y="103" width="16" height="6" />
<rect x="196" y="103" width="10" height="6" />
<rect x="128" y="115" width="14" height="6" />
<rect x="182" y="127" width="18" height="6" />
<rect x="218" y="127" width="12" height="6" />
<rect x="104" y="139" width="15" height="6" />
<rect x="150" y="139" width="12" height="6" />
<rect x="122" y="157" width="16" height="6" />
<rect x="188" y="157" width="14" height="6" />
<rect x="136" y="169" width="12" height="6" />
<rect x="206" y="169" width="16" height="6" />
<rect x="116" y="181" width="14" height="6" />
<rect x="176" y="193" width="18" height="6" />
<rect x="146" y="205" width="14" height="6" />
</g>
<!-- 訊號繞線：垂直 Metal 2（亮黃色）與水平 Metal 3（亮紅色）連接 Core 與 I/O Pad -->
<g fill="none" stroke-width="1.35">
<!-- 連向上方 CLK_PAD 與 RST_PAD -->
<polyline points="100,56 100,106 142,106" stroke="#facc15" />
<line x1="100" y1="106" x2="142" y2="106" stroke="#ef4444" />
<polyline points="240,56 240,118 196,118" stroke="#facc15" />
<line x1="196" y1="118" x2="240" y2="118" stroke="#ef4444" />
<!-- 連向左側 I/O Pad -->
<line x1="58" y1="80" x2="118" y2="80" stroke="#ef4444" />
<line x1="118" y1="80" x2="118" y2="91" stroke="#facc15" />
<line x1="58" y1="164" x2="122" y2="164" stroke="#ef4444" />
<!-- 連向右側 I/O Pad -->
<line x1="200" y1="80" x2="282" y2="80" stroke="#ef4444" />
<line x1="200" y1="80" x2="200" y2="103" stroke="#facc15" />
<line x1="222" y1="164" x2="282" y2="164" stroke="#ef4444" />
<line x1="222" y1="164" x2="222" y2="169" stroke="#facc15" />
<!-- 連向下方 Output I/O Pad -->
<polyline points="100,244 100,184 116,184" stroke="#facc15" />
<line x1="100" y1="184" x2="116" y2="184" stroke="#ef4444" />
<polyline points="240,244 240,196 194,196" stroke="#facc15" />
<line x1="194" y1="196" x2="240" y2="196" stroke="#ef4444" />
<!-- Core 內部正交繞線網 -->
<polyline points="134,121 134,160 188,160" stroke="#facc15" />
<line x1="134" y1="160" x2="188" y2="160" stroke="#ef4444" />
<polyline points="154,145 154,196 176,196" stroke="#facc15" />
<line x1="154" y1="196" x2="176" y2="196" stroke="#ef4444" />
</g>
</svg>
</div>
</div>
<div class="icc-stage-notes">
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#facc15; border:1px solid #a16207;"></span>
<div>
<strong>2. I/O Pad 與 Core 間的訊號繞線：</strong><br>
原先獨立於四周的輸入/輸出 I/O Pad，已透過黃色垂直金屬線（<code>metal2</code>）與紅色水平金屬線（<code>metal3</code>）跨越 Power Ring，連接至 Core 內部的標準元件接腳。
</div>
</div>
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#ef4444; border:1px solid #991b1b;"></span>
<div>
<strong>3. 正交分層繞線（Preferred Direction）：</strong><br>
繞線工具依 Script 的金屬層規劃執行，並在轉折處插入 Via 換層，避免同層訊號線交叉短路。
</div>
</div>
</div>
</div>
<div class="icc-bar icc-bar-bottom">
<strong>4. 階段完成確認：</strong><br>
執行 <code>verify_zrt_route</code> 確認無 Open（斷線）與 Short（短路），且 Post-Route Setup / Hold Timing 皆無違規後，即可進入下一階段。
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
  .icc-panel-box {
    border: 1px solid #c9bba6;
    border-radius: 6px;
    background-color: #f4efe6;
    overflow: hidden;
    font-size: 12px;
  }
  .icc-panel-grow {
    flex: 1;
    display: flex;
    flex-direction: column;
  }
  .icc-panel-title {
    background-color: #e3d8c6;
    padding: 5px 6px;
    font-weight: 700;
    color: #4a3b2c;
    text-align: center;
    border-bottom: 1px solid #c9bba6;
    font-size: 11.5px;
  }
  .icc-overview-mini {
    background-color: #0a0a0a;
    height: 68px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .icc-mini-floorplan {
    width: 46px;
    height: 46px;
    border: 1px solid #2d8a8a;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .icc-mini-ring {
    width: 24px;
    height: 24px;
    border: 1.5px solid #d946ef;
  }
  .icc-panel-tabs {
    display: flex;
    background-color: #e3d8c6;
    border-bottom: 1px solid #c9bba6;
  }
  .icc-panel-tabs span {
    flex: 1;
    text-align: center;
    padding: 4px 1px;
    font-size: 10.5px;
    color: #6b5844;
    border-right: 1px solid #c9bba6;
  }
  .icc-panel-tabs span:last-child {
    border-right: none;
  }
  .icc-panel-tabs span.active {
    background-color: #fbf8f1;
    color: #3d3124;
    font-weight: 700;
  }
  .icc-panel-table {
    padding: 4px 5px;
    display: flex;
    flex-direction: column;
    gap: 2px;
    font-family: Consolas, Monaco, monospace;
    font-size: 10.5px;
  }
  .icc-table-head,
  .icc-table-row {
    display: grid;
    grid-template-columns: 1fr 24px 24px;
    align-items: center;
    padding: 2px 2px;
    border-bottom: 1px solid #e6dccb;
  }
  .icc-table-head {
    font-weight: 700;
    color: #4a3b2c;
    background-color: #ebe2d3;
    border-radius: 3px;
  }
  .icc-table-row span:nth-child(2),
  .icc-table-row span:nth-child(3),
  .icc-table-head span:nth-child(2),
  .icc-table-head span:nth-child(3) {
    text-align: center;
  }
  .icc-lyr-swatch {
    display: inline-block;
    width: 10px;
    height: 10px;
    border-radius: 2px;
    border: 1px solid #555;
    vertical-align: middle;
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
    
---

### 階段六：`06_dfm.tcl`（DFM 填充、Text Label 與 Bond Pad 連接）

1. **執行指令：**
   ```tcl
   source ./script/06_dfm.tcl
   ```
2. **核心指令說明：**
   * `source addCoreFiller.cmd`：在 Core 內所有空白處填入 **Core Filler Cell**，使 N-Well 與電源軌（Power Rail）保持完整連續，滿足晶圓代工廠的製程密度規範（DFM）。
   * `verify_zrt_route` / `report_timing`（`timing.rpt_addfiller`）/ `derive_pg_connection`：填入 Filler 後再次確認無繞線 DRC 違規、輸出 Timing 報告（`timing.rpt_addfiller`），並重新綁定晶片中 `VCC` 與 `GND` 電源連接關係。
   * `source add_io_text.tcl` / `CreateTextTool`（`m3text`）：自動為四周 Signal IO Pad 加上對應的 Port Name 文字標籤，並手動於電源接腳與 Power Ring 上標註 `IOVCC`、`IOGND`、`VCC` 與 `GND` 文字（`m3text` 層），供後續 **Calibre LVS** 驗證時正確辨識晶片接腳名稱。
   * `source createNplace_bondpads_umc_C.tcl` / `createNplace_bondpads`：採用 **In-line**（直排式）配置，在四周 IO Pad 上方對應位置自動產生並對齊 **Bond Pad**（打線墊），供後續封裝廠進行打線（Wire Bonding）。
   * `save_mw_cel`：將完成 DFM 與 Bond Pad 配置的 Design 存為 `adder_CHIP.CEL;1` 及備份檔 `dfm`。
3. **結果確認：** 觀察 GUI 畫面，確認 Core 內已填滿 Filler Cell、四周 IO Pad 皆已正確掛上 Bond Pad 且電源 Text Label 位於對應金屬層上，Terminal 無 `Error` 訊息即可進入最後階段。

<div style="background-color: #fee2e2; border: 2px solid #dc2626; border-left: 8px solid #b91c1c; color: #7f1d1d; padding: 14px 18px; border-radius: 8px; margin: 16px 0; font-family: 'Noto Sans TC', 'Microsoft JhengHei', sans-serif; font-size: 15px; font-weight: 600; line-height: 1.6; box-shadow: 0 2px 6px rgba(220, 38, 38, 0.15);">
提醒：此處的 Label 位置尚未修改！
</div>

<!-- 階段六：06_finish.tcl 加入 Bonding Pad 與打上 Text Label 示意卡片 -->
<div class="icc-preview-card">
<div class="icc-preview-header">
介面與結果示意：執行 <code>06_finish.tcl</code> 後之 Bonding Pad 與 Text Label 畫面
</div>
<div class="icc-preview-body">
<div class="icc-bar">
<strong>1. 階段狀態確認（Bonding Pad 與 Port Label）：</strong><br>
在完成 Filler 填充後，於四周 I/O Pad 外側擺放 Bonding Pad 並透過 <code>create_text</code> 在頂層金屬打上對應的紅色 Pin Text Label，確保後續實體驗證（LVS）能正確識別所有對外接腳。
</div>
<div class="icc-layout-stage">
<div style="display:grid; grid-template-columns: 185px minmax(0, 1fr); gap: 14px; width: 100%; align-items: stretch; box-sizing: border-box;">
<div style="min-width: 0; overflow: hidden; display: flex; flex-direction: column; gap: 8px;">
<div class="icc-panel-box">
<div class="icc-panel-title">Overview</div>
<div class="icc-overview-mini">
<div class="icc-mini-floorplan" style="width:52px; height:52px; border-style:dashed;">
<div class="icc-mini-ring" style="border-color:#2d8a8a;"></div>
</div>
</div>
</div>
<div class="icc-panel-box icc-panel-grow">
<div class="icc-panel-tabs">
<span>Objects</span>
<span class="active">Layers</span>
<span>Settings</span>
</div>
<div class="icc-panel-table">
<div class="icc-table-head" style="grid-template-columns: 1fr 22px 22px;">
<span>Layer</span>
<span>Vis</span>
<span>Clr</span>
</div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal2</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#facc15;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal3</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#ef4444;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal4</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#4ade80;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal5</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#a855f7;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>metal6</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#f97316;"></i></span></div>
<div class="icc-table-row" style="grid-template-columns: 1fr 22px 22px;"><span>TEXT</span><span>☑</span><span><i class="icc-lyr-swatch" style="background:#dc2626;"></i></span></div>
</div>
</div>
</div>
<div style="min-width: 0; overflow: hidden; background-color: #050505; border-radius: 6px; border: 1px solid #333; display: flex; align-items: center; justify-content: center;">
<svg viewBox="0 0 360 320" style="display: block; width: 100%; max-width: 100%; min-width: 0; height: auto;" aria-label="ICC Finishing Bonding Pad 與 Text Label 抽象示意圖">
<!-- 最外圈 Bonding Pad 區塊（四邊外側，不含四角 Corner） -->
<g fill="#06161a" stroke="#22d3ee" stroke-width="0.9" font-family="monospace" font-size="6.5" text-anchor="middle">
<!-- 左側 Bonding Pads -->
<rect x="6" y="72" width="26" height="32" />
<text x="19" y="85" fill="#7dd3fc" stroke="none">PAD</text>
<text x="19" y="96" fill="#ef4444" stroke="none" font-weight="bold">OUT</text>
<rect x="6" y="110" width="26" height="32" />
<text x="19" y="123" fill="#7dd3fc" stroke="none">PAD</text>
<text x="19" y="134" fill="#ef4444" stroke="none" font-weight="bold">VCC</text>
<rect x="6" y="148" width="26" height="32" />
<text x="19" y="161" fill="#7dd3fc" stroke="none">PAD</text>
<text x="19" y="172" fill="#ef4444" stroke="none" font-weight="bold">IN_A</text>
<rect x="6" y="186" width="26" height="32" />
<text x="19" y="199" fill="#7dd3fc" stroke="none">PAD</text>
<text x="19" y="210" fill="#ef4444" stroke="none" font-weight="bold">IOVCC</text>
<!-- 右側 Bonding Pads -->
<rect x="328" y="72" width="26" height="32" />
<text x="341" y="85" fill="#7dd3fc" stroke="none">PAD</text>
<text x="341" y="96" fill="#ef4444" stroke="none" font-weight="bold">IN_B</text>
<rect x="328" y="110" width="26" height="32" />
<text x="341" y="123" fill="#7dd3fc" stroke="none">PAD</text>
<text x="341" y="134" fill="#ef4444" stroke="none" font-weight="bold">GND</text>
<rect x="328" y="148" width="26" height="32" />
<text x="341" y="161" fill="#7dd3fc" stroke="none">PAD</text>
<text x="341" y="172" fill="#ef4444" stroke="none" font-weight="bold">IN_C</text>
<rect x="328" y="186" width="26" height="32" />
<text x="341" y="199" fill="#7dd3fc" stroke="none">PAD</text>
<text x="341" y="210" fill="#ef4444" stroke="none" font-weight="bold">IOGND</text>
<!-- 上方 Bonding Pads -->
<rect x="86" y="6" width="44" height="22" />
<text x="108" y="20" fill="#ef4444" stroke="none" font-weight="bold">CLK</text>
<rect x="158" y="6" width="44" height="22" />
<text x="180" y="20" fill="#ef4444" stroke="none" font-weight="bold">VCC</text>
<rect x="230" y="6" width="44" height="22" />
<text x="252" y="20" fill="#ef4444" stroke="none" font-weight="bold">RST_N</text>
<!-- 下方 Bonding Pads -->
<rect x="86" y="292" width="44" height="22" />
<text x="108" y="306" fill="#ef4444" stroke="none" font-weight="bold">Y_0</text>
<rect x="158" y="292" width="44" height="22" />
<text x="180" y="306" fill="#ef4444" stroke="none" font-weight="bold">GND</text>
<rect x="230" y="292" width="44" height="22" />
<text x="252" y="306" fill="#ef4444" stroke="none" font-weight="bold">Y_1</text>
</g>
<!-- 原本的 I/O Pad Ring 外框 -->
<rect x="34" y="30" width="292" height="260" fill="none" stroke="#06b6d4" stroke-width="1" />
<!-- 四個 Corner -->
<g fill="#071919" stroke="#06b6d4" stroke-width="1" font-family="monospace" font-size="7.5" text-anchor="middle">
<rect x="38" y="34" width="42" height="36" />
<text x="59" y="55" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="280" y="34" width="42" height="36" />
<text x="301" y="55" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="38" y="250" width="42" height="36" />
<text x="59" y="271" fill="#22d3ee" stroke="none">CORNER</text>
<rect x="280" y="250" width="42" height="36" />
<text x="301" y="271" fill="#22d3ee" stroke="none">CORNER</text>
</g>
<!-- 內圈 I/O Pads -->
<g fill="#071919" stroke="#06b6d4" stroke-width="0.9" font-family="monospace" font-size="7" text-anchor="middle">
<rect x="38" y="72" width="42" height="32" />
<text x="59" y="91" fill="#22d3ee" stroke="none">IO_OUT</text>
<rect x="38" y="110" width="42" height="32" stroke="#38bdf8" />
<text x="59" y="129" fill="#7dd3fc" stroke="none">CORE_VCC</text>
<rect x="38" y="148" width="42" height="32" />
<text x="59" y="167" fill="#22d3ee" stroke="none">IO_IN</text>
<rect x="38" y="186" width="42" height="32" />
<text x="59" y="205" fill="#22d3ee" stroke="none">IO_VCC</text>
<rect x="280" y="72" width="42" height="32" />
<text x="301" y="91" fill="#22d3ee" stroke="none">IO_IN</text>
<rect x="280" y="110" width="42" height="32" stroke="#38bdf8" />
<text x="301" y="129" fill="#7dd3fc" stroke="none">CORE_GND</text>
<rect x="280" y="148" width="42" height="32" />
<text x="301" y="167" fill="#22d3ee" stroke="none">IO_IN</text>
<rect x="280" y="186" width="42" height="32" />
<text x="301" y="205" fill="#22d3ee" stroke="none">IO_GND</text>
<rect x="86" y="34" width="44" height="36" stroke="#38bdf8" />
<text x="108" y="55" fill="#7dd3fc" stroke="none">CLK_PAD</text>
<rect x="158" y="34" width="44" height="36" stroke="#38bdf8" />
<text x="180" y="55" fill="#7dd3fc" stroke="none">CORE_VCC</text>
<rect x="230" y="34" width="44" height="36" />
<text x="252" y="55" fill="#22d3ee" stroke="none">RST_PAD</text>
<rect x="86" y="250" width="44" height="36" />
<text x="108" y="271" fill="#22d3ee" stroke="none">IO_OUT</text>
<rect x="158" y="250" width="44" height="36" stroke="#38bdf8" />
<text x="180" y="271" fill="#7dd3fc" stroke="none">CORE_GND</text>
<rect x="230" y="250" width="44" height="36" />
<text x="252" y="271" fill="#22d3ee" stroke="none">IO_OUT</text>
</g>
<!-- 紅黃電源環與十字電源條 -->
<rect x="94" y="84" width="172" height="152" fill="none" stroke="#ef4444" stroke-width="4.5" opacity="0.85" />
<rect x="100" y="90" width="160" height="140" fill="none" stroke="#facc15" stroke-width="2.5" opacity="0.85" />
<line x1="180" y1="84" x2="180" y2="236" stroke="#facc15" stroke-width="3.5" opacity="0.85" />
<line x1="94" y1="160" x2="266" y2="160" stroke="#ef4444" stroke-width="3.5" opacity="0.85" />
<!-- Power Pad Via 陣列 -->
<g fill="#164e63" stroke="#bae6fd" stroke-width="0.9" stroke-dasharray="2,1">
<rect x="80" y="118" width="22" height="16" />
<rect x="172" y="70" width="16" height="22" />
<rect x="258" y="118" width="22" height="16" />
<rect x="172" y="228" width="16" height="22" />
</g>
<!-- 水平 Metal 1 電源軌 -->
<g stroke="#06b6d4" stroke-width="0.8" opacity="0.6">
<line x1="104" y1="104" x2="256" y2="104" />
<line x1="104" y1="118" x2="256" y2="118" />
<line x1="104" y1="132" x2="256" y2="132" />
<line x1="104" y1="146" x2="256" y2="146" />
<line x1="104" y1="174" x2="256" y2="174" />
<line x1="104" y1="188" x2="256" y2="188" />
<line x1="104" y1="202" x2="256" y2="202" />
<line x1="104" y1="216" x2="256" y2="216" />
</g>
<!-- 訊號繞線示意 -->
<g fill="none" stroke-width="1.2">
<polyline points="108,70 108,118 152,118" stroke="#facc15" />
<line x1="108" y1="118" x2="152" y2="118" stroke="#ef4444" />
<polyline points="252,70 252,132 204,132" stroke="#facc15" />
<line x1="204" y1="132" x2="252" y2="132" stroke="#ef4444" />
<line x1="80" y1="88" x2="132" y2="88" stroke="#ef4444" />
<line x1="80" y1="164" x2="138" y2="164" stroke="#ef4444" />
<line x1="210" y1="88" x2="280" y2="88" stroke="#ef4444" />
<line x1="224" y1="164" x2="280" y2="164" stroke="#ef4444" />
<polyline points="108,250 108,188 134,188" stroke="#facc15" />
<line x1="108" y1="188" x2="134" y2="188" stroke="#ef4444" />
<polyline points="252,250 252,202 202,202" stroke="#facc15" />
<line x1="202" y1="202" x2="252" y2="202" stroke="#ef4444" />
</g>
</svg>
</div>
</div>
<div class="icc-stage-notes">
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#22d3ee; border:1px solid #0e7490;"></span>
<div>
<strong>2. 外圈 Bonding Pad：</strong><br>
四邊 I/O Pad Ring 外側各新增一排與內部 I/O 腳位一對一對齊的 Bonding Pad，作為晶片封裝時打金線的金屬接觸區。
</div>
</div>
<div class="icc-note-item">
<span class="icc-dot" style="background-color:#ef4444; border:1px solid #991b1b;"></span>
<div>
<strong>3. 紅色 Pin Text Label（LVS 接腳識別標籤）：</strong><br>
在每顆 Bonding Pad 的頂層金屬中心處打上對應的紅色文字標籤（如 <code>CLK</code>、<code>RST_N</code>、<code>VCC</code>、<code>GND</code> 與各資料埠名稱），供後續 Calibre LVS 比對 Layout 與 Gate-level Netlist 所用。
</div>
</div>
</div>
</div>
<div class="icc-bar icc-bar-bottom">
<strong>4. 階段完成確認（GDSII 與 Netlist 匯出）：</strong><br>
確認所有 Bonding Pad 皆已對齊、無多餘或漏打的紅色 Text Label 後，即可執行 <code>write_stream</code> 匯出 <code>.gds</code> 版圖檔與 <code>write_verilog</code> 輸出佈局後 Netlist，進入 Calibre DRC / LVS 實體簽核驗證。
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
  .icc-panel-box {
    border: 1px solid #c9bba6;
    border-radius: 6px;
    background-color: #f4efe6;
    overflow: hidden;
    font-size: 12px;
  }
  .icc-panel-grow {
    flex: 1;
    display: flex;
    flex-direction: column;
  }
  .icc-panel-title {
    background-color: #e3d8c6;
    padding: 5px 6px;
    font-weight: 700;
    color: #4a3b2c;
    text-align: center;
    border-bottom: 1px solid #c9bba6;
    font-size: 11.5px;
  }
  .icc-overview-mini {
    background-color: #0a0a0a;
    height: 68px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .icc-mini-floorplan {
    width: 46px;
    height: 46px;
    border: 1px solid #2d8a8a;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .icc-mini-ring {
    width: 24px;
    height: 24px;
    border: 1.5px solid #d946ef;
  }
  .icc-panel-tabs {
    display: flex;
    background-color: #e3d8c6;
    border-bottom: 1px solid #c9bba6;
  }
  .icc-panel-tabs span {
    flex: 1;
    text-align: center;
    padding: 4px 1px;
    font-size: 10.5px;
    color: #6b5844;
    border-right: 1px solid #c9bba6;
  }
  .icc-panel-tabs span:last-child {
    border-right: none;
  }
  .icc-panel-tabs span.active {
    background-color: #fbf8f1;
    color: #3d3124;
    font-weight: 700;
  }
  .icc-panel-table {
    padding: 4px 5px;
    display: flex;
    flex-direction: column;
    gap: 2px;
    font-family: Consolas, Monaco, monospace;
    font-size: 10.5px;
  }
  .icc-table-head,
  .icc-table-row {
    display: grid;
    grid-template-columns: 1fr 24px 24px;
    align-items: center;
    padding: 2px 2px;
    border-bottom: 1px solid #e6dccb;
  }
  .icc-table-head {
    font-weight: 700;
    color: #4a3b2c;
    background-color: #ebe2d3;
    border-radius: 3px;
  }
  .icc-table-row span:nth-child(2),
  .icc-table-row span:nth-child(3),
  .icc-table-head span:nth-child(2),
  .icc-table-head span:nth-child(3) {
    text-align: center;
  }
  .icc-lyr-swatch {
    display: inline-block;
    width: 10px;
    height: 10px;
    border-radius: 2px;
    border: 1px solid #555;
    vertical-align: middle;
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

---

### 階段七：`07_output.tcl`（Sign-off 報告與檔案輸出）

1. **執行指令：**
   ```tcl
   source ./script/07_output.tcl
   ```
2. **指令說明：**
   * `set_write_stream_options` / `write_stream`：設定 GDS Layer Mapping 檔（`-map_layer`），匯出最終的 **GDSII**（`CHIP_lab.gds`），供下一章節 Calibre DRC / LVS 驗證使用。
   * `write_verilog`（搭配 `-no_physical_only_cells`）：輸出 Post-Layout Gate-Level Netlist（`CHIP_pr.v`）。
   * `write_sdf`：輸出包含真實繞線 RC 延遲資訊的 `CHIP_pr.sdf`，供 Post-Layout Gate-Level Simulation 與 STA 使用。
   * `report_timing` / `report_power` / `report_area`：輸出最終 Sign-off 階段的時序、功耗與面積報告（`timing.rpt_final`、`power.rpt_final`、`area.rpt_final`）。
   * `save_mw_cel`：儲存最終完成的 `adder_CHIP.CEL;1` 。
3. **結果確認：** 確認 `output/` 目錄下已順利產出 `CHIP_lab.gds`、`CHIP_pr.v` 與 `CHIP_pr.sdf`，`report/` 目錄下皆有完整的 `*_final` 報告且 Terminal 無 `Error` 訊息，即可關閉 ICC 進入下一章節。

<div style="background-color: #f7f1e6; border: 1.5px solid #4a3b2c; border-left: 8px solid #7c4d25; color: #3d3124; padding: 14px 18px; border-radius: 8px; margin: 18px 0; font-family: 'Noto Sans TC', 'Microsoft JhengHei', sans-serif; font-size: 14.5px; line-height: 1.7; box-shadow: 0 2px 6px rgba(74, 59, 44, 0.08);">
<div style="font-weight: 700; color: #4a3b2c; font-size: 15px; margin-bottom: 4px;">
上機提醒：
</div>
確認檔案皆已正確輸出後，請務必<strong>關閉所有 IC Compiler GUI 視窗</strong>，並回到終端機（<code>icc_shell</code>）輸入 <code style="background-color: #ebe2d3; color: #7c4d25; padding: 2px 6px; border-radius: 4px; font-family: Consolas, Monaco, monospace; font-size: 13.5px;">exit</code> 正常結束程式，以確實釋放工作站資源與 EDA License。
</div>

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/06_Physical Verification.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：06. Physical Verification  ➔
  </a>
</div>
