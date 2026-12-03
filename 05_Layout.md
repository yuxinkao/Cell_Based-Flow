---
title: 05. Layout
nav_order: 6
---
# 05. Layout（APR 實體設計）

## 1. 步驟目的與 APR 流程總覽

**APR（Auto Place and Route，自動擺放與繞線）** 是數位 IC 設計中將邏輯電路轉換為實體幾何圖形的關鍵階段。本階段使用 **Synopsys IC Compiler（ICC）**，讀入前級 DFT 產出的 Gate-Level Netlist（`.v`）、時序限制檔（`.sdc`）與 SCANDEF（`.def`），在滿足 **Timing（時序）**、**Power（功耗）** 與 **Area（面積）** 的條件下，完成晶片內部元件擺放與金屬層繞線，最終輸出可供製造的 **GDSII** 版圖檔案。

### 1.1 APR 六大標準執行階段

完整的晶片級（Chip-Level）APR 流程依序包含以下六個主要步驟：

<div style="text-align: center; margin: 24px 0;">
<svg width="100%" height="115" viewBox="0 0 820 115" xmlns="http://www.w3.org/2000/svg" style="max-width: 820px; font-family: sans-serif;">
  <defs>
    <marker id="apr-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#475569"/>
    </marker>
  </defs>
  <rect x="4" y="4" width="812" height="107" rx="10" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5"/>

  <!-- Step 1 -->
  <rect x="16" y="24" width="114" height="66" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.8"/>
  <text x="73" y="46" font-size="11.5" font-weight="bold" fill="#1e40af" text-anchor="middle">1. Design Setup</text>
  <text x="73" y="64" font-size="10.5" fill="#334155" text-anchor="middle">建置 Milkyway</text>
  <text x="73" y="79" font-size="10.5" fill="#334155" text-anchor="middle">讀入 Netlist/SDC</text>
  <line x1="130" y1="57" x2="147" y2="57" stroke="#475569" stroke-width="1.8" marker-end="url(#apr-arrow)"/>

  <!-- Step 2 -->
  <rect x="150" y="24" width="114" height="66" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.8"/>
  <text x="207" y="46" font-size="11.5" font-weight="bold" fill="#1e40af" text-anchor="middle">2. Floorplan</text>
  <text x="207" y="64" font-size="10.5" fill="#334155" text-anchor="middle">規劃 Core 面積</text>
  <text x="207" y="79" font-size="10.5" fill="#334155" text-anchor="middle">擺放 IO / Power Ring</text>
  <line x1="264" y1="57" x2="281" y2="57" stroke="#475569" stroke-width="1.8" marker-end="url(#apr-arrow)"/>

  <!-- Step 3 -->
  <rect x="284" y="24" width="114" height="66" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.8"/>
  <text x="341" y="46" font-size="11.5" font-weight="bold" fill="#1e40af" text-anchor="middle">3. Placement</text>
  <text x="341" y="64" font-size="10.5" fill="#334155" text-anchor="middle">擺放 Standard Cell</text>
  <text x="341" y="79" font-size="10.5" fill="#334155" text-anchor="middle">Scan Chain 重排</text>
  <line x1="398" y1="57" x2="415" y2="57" stroke="#475569" stroke-width="1.8" marker-end="url(#apr-arrow)"/>

  <!-- Step 4 -->
  <rect x="418" y="24" width="114" height="66" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.8"/>
  <text x="475" y="46" font-size="11.5" font-weight="bold" fill="#1e40af" text-anchor="middle">4. CTS</text>
  <text x="475" y="64" font-size="10.5" fill="#334155" text-anchor="middle">建立 Clock Tree</text>
  <text x="475" y="79" font-size="10.5" fill="#334155" text-anchor="middle">平衡 Clock Skew</text>
  <line x1="532" y1="57" x2="549" y2="57" stroke="#475569" stroke-width="1.8" marker-end="url(#apr-arrow)"/>

  <!-- Step 5 -->
  <rect x="552" y="24" width="114" height="66" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.8"/>
  <text x="609" y="46" font-size="11.5" font-weight="bold" fill="#1e40af" text-anchor="middle">5. Routing</text>
  <text x="609" y="64" font-size="10.5" fill="#334155" text-anchor="middle">訊號線實體繞線</text>
  <text x="609" y="79" font-size="10.5" fill="#334155" text-anchor="middle">修補 DRC / Timing</text>
  <line x1="666" y1="57" x2="683" y2="57" stroke="#475569" stroke-width="1.8" marker-end="url(#apr-arrow)"/>

  <!-- Step 6 -->
  <rect x="686" y="24" width="118" height="66" rx="6" fill="#ecfdf5" stroke="#059669" stroke-width="1.8"/>
  <text x="745" y="46" font-size="11.5" font-weight="bold" fill="#065f46" text-anchor="middle">6. DFM &amp; Stream Out</text>
  <text x="745" y="64" font-size="10.5" fill="#334155" text-anchor="middle">補 Filler / Bond Pad</text>
  <text x="745" y="79" font-size="10.5" fill="#334155" text-anchor="middle">輸出 GDSII / Netlist</text>
</svg>
</div>

1. **Design Setup（環境與資料庫建置）：**
   建立 **Milkyway Library** 並掛載製程技術檔（`.tf`）、Cell 與 IO Pad 實體庫以及 RC 寄生參數檔（TLU+），接著讀入 DFT 後的 Netlist 與修改版 `.sdc`，完成設計連結（Link）。
2. **Floorplan & Power Planning（平面規劃與電源網路建置）：**
   決定晶片核心（Core）尺寸與長寬比，擺放四周的 **IO Pad** 腳位位置，並鋪設圍繞核心的 **Power Ring**（`VDD` / `VSS` 電源環）與橫跨核心的 **Power Strap**（電源條），確保全晶片供電穩定且避免 IR Drop 過大。
3. **Placement（標準元件擺放）：**
   將數以千計的 Standard Cell 自動擺放至 Core 內的 Row（列）上，並依據實際實體位置執行 **Scan Chain Reordering**，大幅縮短掃描鏈的繞線長度並降低壅塞（Congestion）。
4. **CTS（Clock Tree Synthesis，時脈樹合成）：**
   在所有 Flip-Flop 的 Clock 腳位之間插入 Clock Buffer / Inverter，建立平衡的樹狀結構，將 **Clock Skew**（時脈偏斜）與 Insertion Delay 控制在規範內，並開始檢查真實的 Hold Time。
5. **Routing（實體繞線）：**
   依據金屬層繞線規則（1P6M）完成所有訊號線的實體連接（Global Route → Track Assign → Detail Route），同步進行 Post-Route Timing Optimization，修正 Setup / Hold Violation 與繞線 DRC 違規。
6. **DFM & Stream Out（可製造性設計與版圖輸出）：**
   填入 **Filler Cell** 補齊空隙使 N-Well 連續、加上 **Bond Pad**（打線銲墊）與 Antenna Diode 等 DFM 結構，最後輸出交給晶圓代工廠的 **GDSII** 檔，以及供後續驗證使用的 Post-Layout Netlist（`.v`）與延遲檔（`.sdf`）。

> **上機提醒：** 執行 `source runICC` 前，須先開啟 `runICC` 與 `script` 資料夾內的相關腳本及設定檔（包含 `01_Design_setup.tcl`、`02_Design_planning.tcl`、`create_phy_cell.tcl`、`io.tdf`、`03_Placement.tcl`、`add_tie.tcl`、`04_cts.tcl`、`05_route.tcl`、`06_dfm.tcl` 與 `07_output.tcl`），將路徑中含有 `Erica` 的部分皆改為自己的工作站帳號名稱（預設為個人學號）並存檔。

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/06_Physical Verification.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：06. Physical Verification  ➔
  </a>
</div>
