---
title: 02. Lint
nav_order: 3
---
# 02. Lint

---

**預計講解時長：** 5 分鐘  
**預計實作時長：** 10 分鐘  
**使用工具：** SpyGlass  

---

## 1. 步驟目的與觀念說明

在進行邏輯合成（Synthesis）之前，透過 Spyglass 提早找出 Design 中的潛在語法與結構瑕疵（例如：非預期的 Latch 推論、未連接訊號、位元寬度不匹配、多重驅動源或跨時脈域風險），完善 Coding Style，確保 RTL 程式碼具備良好的可合成性（Synthesizability）與設計規範一致性。

---

## 2. 上機實作步驟

<div class="ws-path">
  <strong>Lint 執行目錄：</strong><code>~/202612VLSI/RTL/</code><br>
  <strong>說明：</strong>請於 <code>RTL</code> 資料夾內開啟終端機，並於成功載入 <code>SpyGlass</code> 環境後，輸入 <code>spyglass</code> 開啟 tool。
</div>

### 步驟一：於 RTL 資料夾開啟終端機並載入 EDA 環境

請先切換至 `~/202612VLSI/RTL` 資料夾開啟終端機（或在終端機中 `cd` 至該目錄），接著切換至 C Shell（`csh`）並透過 `menu` 指令選擇載入 **SpyGlass**：

```bash
csh
menu
```

### 步驟二：啟動 SpyGlass 工具

待終端機畫面顯示 SpyGlass 環境載入完成後，於同一終端機輸入以下指令開啟工具介面：

```bash
spyglass
```

### 步驟三：匯入設計檔案並執行 Lint 檢查

<div style="background:#f7f2e9; border:1px solid #cbbba0; border-radius:8px; padding:12px; margin:16px 0; font-family:sans-serif; color:#2c2520; font-size:13px;">
  <div style="background:#5c4d42; color:#fffdf9; padding:5px 12px; border-radius:5px 5px 0 0; font-weight:bold; display:flex; justify-content:space-between;">
    <span>SpyGlass Explorer: spyglass-1.prj</span>
    <span>操作順序：① → ② → ③ → ④</span>
  </div>

  <div style="border:1px solid #cbbba0; border-top:none; background:#fffdf9; border-radius:0 0 5px 5px; padding:10px;">
    <div style="display:flex; gap:8px; flex-wrap:wrap; background:#efe6d8; padding:8px; border-radius:5px; margin-bottom:8px;">
      <span style="padding:4px 8px; color:#6e5a4f;">File / Edit / View</span>
      <span style="background:#fdfaf5; border:1.5px solid #a66a3c; color:#8b3a2b; font-weight:bold; padding:4px 10px; border-radius:4px;">① Design Setup（Add File）</span>
      <span style="background:#fdfaf5; border:1.5px solid #a66a3c; color:#8b3a2b; font-weight:bold; padding:4px 10px; border-radius:4px;">② Goal Setup（全選 lint）</span>
      <span style="background:#e6f2e6; border:1.5px solid #4a7c4a; color:#2d5a2d; font-weight:bold; padding:4px 10px; border-radius:4px;">④ Analyze Results（自動切換）</span>
    </div>

    <div style="display:flex; align-items:center; gap:8px; background:#f9f6f0; border:1px solid #d8cbb8; padding:6px 10px; border-radius:5px; margin-bottom:8px;">
      <span style="background:#4a7c4a; color:#fff; font-weight:bold; padding:3px 10px; border-radius:4px;">▶ ③ Run Goal</span>
      <span style="background:#fff; border:1px solid #cbbba0; padding:2px 8px; border-radius:3px;">lint/lint_rtl ▼</span>
    </div>

    <div style="display:flex; gap:8px; margin-bottom:8px;">
      <div style="flex:1; border:1px solid #d8cbb8; border-radius:4px; padding:8px; background:#fdfaf5;">
        <div style="font-weight:bold; border-bottom:1px solid #e6dccf; padding-bottom:4px; margin-bottom:4px;">Instances</div>
        <div style="color:#2d5a2d; font-weight:bold;">T adder</div>
      </div>
      <div style="flex:3; border:1px solid #d8cbb8; border-radius:4px; padding:8px; background:#fff; font-family:monospace; color:#5c4d42;">
        module adder ( input wire clk, arst_n, ... );<br>
        &nbsp;&nbsp;// RTL 程式碼檢視區 (adder.v)
      </div>
    </div>

    <div style="border:1.5px solid #a66a3c; border-radius:4px; padding:8px; background:#f4ece1;">
      <div style="font-weight:bold; color:#8b3a2b; margin-bottom:3px;">④ 下方視窗：Message Tree（檢查結果判讀）</div>
      <div>展開 <b>Design Read</b> 與各規則資料夾，確認無任何 <b>Error</b>（若有 <b>Warning</b> 需評估是否影響合成）。</div>
    </div>
  </div>
</div>

1. **匯入設計檔案：** 開啟 SpyGlass GUI 後，點擊左側 **add file**，加入位於 `RTL` 資料夾中的待測設計檔案（`adder.v`），點擊 **Add** 並按 **OK** 離開。
2. **設定檢查目標：** 點擊上方的 **goal setup**，全選 **lint** 相關檢查項目後按下 **Run goal(s)**。
3. **判讀檢查結果：** 檢視下方 **Message** 視窗中的 **Error** 與 **Warning** 項目（不可有任何 `Error`；若有 `Warning` 需評估是否會產生非預期元件），確認無誤後即可關閉視窗。
4. **修改後重測規範：** 若有修改 RTL 程式碼，標準流程須重新執行一次 **VCS 功能模擬** 以確保修改後的電路行為仍正確無誤，確認通過後再進入下一階段（Synthesis）。

> **上機提醒：** 本次上機實作因課程時間關係，確認 Lint 檢查無誤後不再次進行 VCS 模擬，可直接進入下一階段。

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/03_Synthesis.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：03. Synthesis  ➔
  </a>
</div>
