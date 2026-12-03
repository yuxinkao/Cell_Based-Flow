---
title: 05. Layout
nav_order: 6
---
# 05. Layout（APR 實體設計）

## 1. 步驟目的與 APR 流程總覽

**APR（Auto Place and Route，自動擺放與繞線）** 是數位 IC 設計中將邏輯電路轉換為實體幾何圖形的關鍵階段。本階段使用 **Synopsys IC Compiler（ICC）**，讀入前級 DFT 產出的 Gate-Level Netlist（`.v`）、時序限制檔（`.sdc`）與 SCANDEF（`.def`），在滿足 **Timing（時序）**、**Power（功耗）** 與 **Area（面積）** 的條件下，完成晶片內部元件擺放與金屬層繞線，最終輸出可供製造的 **GDSII** 版圖檔案。

### 1.1 APR 六大標準執行階段

完整的 Chip-Level APR 流程依序包含以下六個主要步驟：

> **Design Setup** ➔ **Floorplan & Power Plan** ➔ **Placement** ➔ **CTS** ➔ **Routing** ➔ **DFM & Stream Out**

1. **Design Setup（環境與 Milkyway 建置）：**
   建立 **Milkyway Library** 並掛載製程 Tech File（`.tf`）、Cell 與 IO Pad 的 FRAM View 以及 RC 寄生參數檔（TLU+），接著吃進 DFT 後的 Netlist 與修改版 `.sdc`，把整個 Design Link 起來。
2. **Floorplan & Power Plan（平面規劃與電源網路建置）：**
   決定 Core 面積大小（Utilization）與長寬比（Aspect Ratio），擺放四周的 **IO Pad** 位置，並鋪設圍繞 Core 的 **Power Ring**（`VDD` / `VSS`）與橫跨 Core 的 **Power Strap**，確保全晶片供電穩定、避免 IR Drop 過大。
3. **Placement（標準元件擺放）：**
   將數以千計的 Standard Cell 自動擺放至 Core 內的 Row 上，並依據實際實體位置執行 **Scan Chain Reordering**，大幅縮短 Scan Chain 的繞線長度並降低繞線壅塞（Congestion）。
4. **CTS（Clock Tree Synthesis）：**
   在所有 Flip-Flop 的 Clock Pin 之間長出 Clock Buffer / Inverter 樹狀結構，把 **Clock Skew** 與 Clock Latency 控制在規格內，並在此階段開始檢查真實的 Hold Time。
5. **Routing（實體繞線）：**
   依據 Metal Layer 繞線規則（1P6M）完成所有 Signal Net 的實體連接（Global Route → Track Assign → Detail Route），同步進行 Post-Route Timing Optimization，修掉 Setup / Hold Violation 與繞線 DRC 違規。
6. **DFM & Stream Out（可製造性處理與版圖輸出）：**
   填入 **Filler Cell** 補齊空隙使 N-Well 連續、加上 **Bond Pad**（打線墊）與 Antenna Diode 等 DFM 結構，最後輸出交給 Foundry（晶圓代工廠）Tape-out 的 **GDSII** 檔，以及供後續驗證使用的 Post-Layout Netlist（`.v`）與延遲檔（`.sdf`）。

> **上機提醒：** 執行 `source runICC` 前，須先開啟 `runICC` 與 `script` 資料夾內的相關腳本及設定檔（包含 `01_Design_setup.tcl`、`02_Design_planning.tcl`、`create_phy_cell.tcl`、`io.tdf`、`03_Placement.tcl`、`add_tie.tcl`、`04_cts.tcl`、`05_route.tcl`、`06_dfm.tcl` 與 `07_output.tcl`），將路徑中含有 `Erica` 的部分皆改為自己的工作站帳號名稱（預設為個人學號）並存檔。

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/06_Physical Verification.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：06. Physical Verification  ➔
  </a>
</div>
