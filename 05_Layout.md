---
title: 05. Layout
nav_order: 6
---
# 05. Layout（APR 實體設計）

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

{: .warning }
> **關於本教學腳本的適用範圍**
> * **教學目的：** 本網頁內容僅聚焦於 Physical Design 的入門觀念與基本流程（包含基礎 Floorplan、Placement、CTS 與 Routing 示範）。
> * **實作差異：** 範例中的參數設定經過高度簡化，**無法直接滿足實際晶片下線（Tape-out）的 PPA 與簽核（Sign-off）要求**。
> * **進階調整：** 實際執行設計專案時，請依據 Chip 規模、時脈架構與製程規範，自行查閱相關資料，對 Tcl Script 進行客製化新增與修改。

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/06_Physical Verification.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：06. Physical Verification  ➔
  </a>
</div>
