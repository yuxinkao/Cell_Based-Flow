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

### 步驟三：匯入設計檔案並執行 Lint 檢查

### 步驟三：匯入設計檔案並執行 Lint 檢查

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#fffdf9', 'primaryTextColor': '#2c2520', 'primaryBorderColor': '#a66a3c', 'lineColor': '#6e5a4f', 'secondaryColor': '#efe6d8', 'tertiaryColor': '#f7f2e9' }}}%%
flowchart LR
    A["1. 點擊左側 <b>add file</b><br>加入 <b>RTL/adder.v</b> → Add → OK"] --> B["2. 點擊上方 <b>goal setup</b><br>全選 <b>lint</b> 項目"]
    B --> C["3. 點擊 <b>Run goal(s)</b><br>執行靜態語法與結構檢查"]
    C --> D{"4. 檢視 <b>Message</b> 視窗<br>是否有 Error / Warning？"}
    D -- "無 Error（通過）" --> E["關閉視窗<br>進入下一章 Synthesis"]
    D -- "有 Error 或需修正" --> F["修改 RTL 程式碼<br>（標準流程需重跑 VCS 模擬）"]
```

1. **匯入設計檔案：** 開啟 SpyGlass GUI 後，點擊左側 **add file**，加入位於 `RTL` 資料夾中的待測設計檔案（`adder.v`），點擊 **Add** 並按 **OK** 離開。
2. **設定檢查目標：** 點擊上方的 **goal setup**，全選 **lint** 相關檢查項目後按下 **Run goal(s)**。
3. **判讀檢查結果：** 檢視下方 **Message** 視窗中的 **Error** 與 **Warning** 項目（不可有任何 `Error`；若有 `Warning` 需評估是否會產生非預期 Latch 或合成落差），確認無誤後即可關閉視窗。
4. **修改後重測規範：** 若有修改 RTL 程式碼，標準流程須重新執行一次 **VCS 功能模擬** 以確保修改後的電路行為仍正確無誤，確認通過後再進入下一階段（Synthesis）。

> **上機提醒：** 本次上機實作因課程時間關係，確認 Lint 檢查無誤後不再次進行 VCS 模擬，可直接進入下一階段。

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/03_Synthesis.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：03. Synthesis  ➔
  </a>
</div>
