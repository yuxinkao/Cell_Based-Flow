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

#### 1. 匯入設計檔案（Design Setup）
開啟工具介面後（預設停在 **Design Setup** 分頁），點擊左側邊欄的 **Add File(s)**，加入位於 `RTL` 資料夾中的待測設計檔案（`adder.v`），點擊 **Add** 並按 **OK** 離開。

<div style="background:#f7f2e9; border:1px solid #cbbba0; border-radius:8px; padding:10px; margin:10px 0 20px 0; font-family:sans-serif; color:#2c2520; font-size:13px;">
  <div style="background:#5c4d42; color:#fffdf9; padding:4px 10px; border-radius:5px 5px 0 0; font-weight:bold;">
    操作示意 ①：初始匯入畫面（Design Setup）
  </div>
  <div style="border:1px solid #cbbba0; border-top:none; background:#fffdf9; border-radius:0 0 5px 5px; padding:10px;">
    <div style="display:flex; gap:6px; flex-wrap:wrap; background:#efe6d8; padding:6px; border-radius:4px; margin-bottom:8px;">
      <span style="background:#e6f2e6; border:1.5px solid #4a7c4a; color:#2d5a2d; font-weight:bold; padding:3px 8px; border-radius:4px;">Design Setup（目前分頁）</span>
      <span style="background:#e8e4dc; color:#999; padding:3px 8px; border-radius:4px;">Goal Setup（未啟用）</span>
      <span style="background:#e8e4dc; color:#999; padding:3px 8px; border-radius:4px;">Analyze Results（未啟用）</span>
    </div>
    <div style="display:flex; gap:8px;">
      <div style="flex:1; min-width:140px; border:1.5px solid #a66a3c; border-radius:4px; padding:8px; background:#fdfaf5;">
        <div style="font-weight:bold; color:#8b3a2b; margin-bottom:4px;">▶ 點擊左側：Add File(s)</div>
        <div>加入 <b>adder.v</b> → Add → OK</div>
      </div>
      <div style="flex:2; border:1px solid #d8cbb8; border-radius:4px; padding:8px; background:#fff; display:flex; align-items:center; justify-content:center; color:#8c7d70;">
        （已匯入檔案清單顯示區）
      </div>
    </div>
  </div>
</div>

---

#### 2. 勾選檢查項目並執行（Goal Setup）
檔案加入完成後，上方工具列的 **Goal Setup** 分頁會亮起。點擊切換至 **Goal Setup**，在主畫面的檢查項目清單中勾選 **lint** 資料夾，接著點擊第二排工具列左側的綠色 **Run Goal(s)** 按鈕開始執行檢查。

<div style="background:#f7f2e9; border:1px solid #cbbba0; border-radius:8px; padding:10px; margin:10px 0 20px 0; font-family:sans-serif; color:#2c2520; font-size:13px;">
  <div style="background:#5c4d42; color:#fffdf9; padding:4px 10px; border-radius:5px 5px 0 0; font-weight:bold;">
    操作示意 ②：選擇檢查目標並執行（Goal Setup）
  </div>
  <div style="border:1px solid #cbbba0; border-top:none; background:#fffdf9; border-radius:0 0 5px 5px; padding:10px;">
    <div style="display:flex; gap:6px; flex-wrap:wrap; background:#efe6d8; padding:6px; border-radius:4px; margin-bottom:6px;">
      <span style="background:#fdfaf5; border:1px solid #cbbba0; color:#6e5a4f; padding:3px 8px; border-radius:4px;">Design Setup</span>
      <span style="background:#e6f2e6; border:1.5px solid #4a7c4a; color:#2d5a2d; font-weight:bold; padding:3px 8px; border-radius:4px;">① 點擊切換：Goal Setup</span>
      <span style="background:#e8e4dc; color:#999; padding:3px 8px; border-radius:4px;">Analyze Results（執行後亮起）</span>
    </div>
    <div style="background:#f9f6f0; border:1px solid #d8cbb8; padding:5px 8px; border-radius:4px; margin-bottom:8px;">
      <span style="background:#4a7c4a; color:#fff; font-weight:bold; padding:2px 8px; border-radius:3px;">▶ ③ 點擊執行：Run Goal(s)</span>
    </div>
    <div style="border:1.5px solid #a66a3c; border-radius:4px; padding:8px; background:#fdfaf5;">
      <div style="font-weight:bold; color:#8b3a2b; margin-bottom:4px;">② 檢查目標清單區（Goal）</div>
      <div style="font-family:monospace; font-size:12px; line-height:1.6;">
        ☑ <b>lint</b> &nbsp;← 勾選此項目（涵蓋基本語法與可合成性檢查）<br>
        ☐ adv_lint / constraints / cdc / dft / power ...（其餘項目無須勾選）
      </div>
    </div>
  </div>
</div>

---

#### 3. 判讀檢查結果（Analyze Results）
檢查執行完畢後，畫面會自動跳轉至 **Analyze Results** 分頁。請檢視下方訊息視窗中的 **Error** 與 **Warning** 項目（不可有任何 `Error`；若有 `Warning` 需評估是否會產生非預期元件），確認無誤後即可關閉視窗。

<div style="background:#f7f2e9; border:1px solid #cbbba0; border-radius:8px; padding:10px; margin:10px 0 20px 0; font-family:sans-serif; color:#2c2520; font-size:13px;">
  <div style="background:#5c4d42; color:#fffdf9; padding:4px 10px; border-radius:5px 5px 0 0; font-weight:bold;">
    操作示意 ③：檢視分析結果（Analyze Results）
  </div>
  <div style="border:1px solid #cbbba0; border-top:none; background:#fffdf9; border-radius:0 0 5px 5px; padding:10px;">
    <div style="display:flex; gap:6px; flex-wrap:wrap; background:#efe6d8; padding:6px; border-radius:4px; margin-bottom:8px;">
      <span style="background:#fdfaf5; border:1px solid #cbbba0; color:#6e5a4f; padding:3px 8px; border-radius:4px;">Design Setup</span>
      <span style="background:#fdfaf5; border:1px solid #cbbba0; color:#6e5a4f; padding:3px 8px; border-radius:4px;">Goal Setup</span>
      <span style="background:#e6f2e6; border:1.5px solid #4a7c4a; color:#2d5a2d; font-weight:bold; padding:3px 8px; border-radius:4px;">Analyze Results（自動跳轉）</span>
    </div>
    <div style="display:flex; gap:8px; margin-bottom:8px;">
      <div style="flex:1; border:1px solid #d8cbb8; border-radius:4px; padding:8px; background:#fdfaf5;">
        <div style="font-weight:bold; font-size:12px; border-bottom:1px solid #e6dccf; padding-bottom:2px; margin-bottom:4px;">模組階層</div>
        <div style="color:#2d5a2d; font-weight:bold;">adder</div>
      </div>
      <div style="flex:2; border:1px solid #d8cbb8; border-radius:4px; padding:8px; background:#fff; font-family:monospace; font-size:12px; color:#5c4d42;">
        module adder (...);<br>// 程式碼檢視區
      </div>
    </div>
    <div style="border:1.5px solid #a66a3c; border-radius:4px; padding:8px; background:#f4ece1;">
      <div style="font-weight:bold; color:#8b3a2b;">▶ 檢視下方訊息視窗（結果判讀）</div>
      <div>展開檢查結果清單，確認無任何 <b>Error</b> 即可關閉視窗進入下一章。</div>
    </div>
  </div>
</div>

---

#### 4. 修改後重測規範
若有修改 RTL 程式碼，標準流程須重新執行一次 **VCS 功能模擬** 以確保修改後的電路行為仍正確無誤，確認通過後再進入下一階段（Synthesis）。

> **上機提醒：** 本次上機實作因課程時間關係，確認 Lint 檢查無誤後不再次進行 VCS 模擬，可直接進入下一階段。

<div class="page-end-nav">
  <span class="page-end-text">本章節已閱讀完畢，請確認以上實作皆已完成。</span>
  <a href="{{ '/03_Synthesis.html' | relative_url }}" class="next-chapter-btn">
    前往下一章：03. Synthesis  ➔
  </a>
</div>
