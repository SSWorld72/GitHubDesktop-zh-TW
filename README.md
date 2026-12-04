# GitHub Desktop 繁體中文化

Unofficial Traditional Chinese (Taiwan) translation for GitHub Desktop on Windows.

把 GitHub Desktop（Windows 版）的介面翻譯成繁體中文（台灣）。非官方翻譯，與 GitHub 無關。

- 目前版本：GitHub Desktop 3.7.1，翻譯版本 v1.0.3.2。
- 關於視窗中「負責任地使用 GitHub Desktop 中的 Copilot」連結下方會顯示「繁體中文翻譯：SSWorld（由 Claude 協助）」，可用來確認 `renderer.js` 已套用。

## 一、檔案

| 路徑 | 內容 |
| :--- | :--- |
| `3.7.1/zh-TW/main.js` | 翻譯後的主選單 |
| `3.7.1/zh-TW/renderer.js` | 翻譯後的視窗畫面 |
| `3.7.1/zh-TW/*.js.LICENSE.txt` | 第三方套件授權聲明，與安裝目錄內的檔案相同 |
| `glossary.md` | 用詞對照表，翻譯一律以此為準 |
| `changelog.md` | 每一版的修改內容 |
| `LICENSE` | MIT 授權 |

## 二、套用與還原

安裝目錄：`%LOCALAPPDATA%\GitHubDesktop\app-3.7.1\resources\app\`。

套用：

1. 完全關閉 GitHub Desktop。
2. 先把安裝目錄的 `main.js`、`renderer.js` 複製一份到別的地方保存，用來還原。
3. 把 `3.7.1/zh-TW/main.js` 和 `renderer.js` 複製到安裝目錄，覆蓋原檔。
4. 重新開啟 GitHub Desktop。
5. 確認主選單是中文（`main.js` 已套用），再開啟「說明 → 關於 GitHub Desktop」，確認 Copilot 連結下方有翻譯署名（`renderer.js` 已套用）。

還原：把第 2 步保存的兩個原檔複製回安裝目錄，或重新安裝 GitHub Desktop。

注意：

- GitHub Desktop 自動更新後會建立新的 `app-<版本>\` 資料夾，翻譯不會帶過去，畫面會變回英文。
- 翻譯檔只適用於同一個版本，不能直接複製到其他版本的安裝目錄。

## 三、翻譯過程

| 版本 | 日期 | 內容 |
| :--- | :--- | :--- |
| v1.0.0.0 | 2026-12-03 | 主選單（`main.js`）與拼字檢查右鍵選單 |
| v1.0.1.0 | 2026-12-03 | 起始畫面、工具列、變更與歷程記錄分頁、提交區、提交右鍵選單；相對時間改用中文 |
| v1.0.1.1 | 2026-12-03 | 補翻復原提交區、進度文字、起始畫面清單區；統一「目前儲存庫」「目前分支」 |
| v1.0.2.0 | 2026-12-03 | 變更檔案右鍵選單、建議動作卡片、確定／取消按鈕與常用對話框；修正建議卡片按鈕殘留「(F)」 |
| v1.0.2.1 | 2026-12-03 | 修正共用文字造成的中英混雜，補翻相關選單與檢查訊息 |
| v1.0.3.0 | 2026-12-03 | 逐個介面元件處理，翻譯選項、儲存庫設定、Pull Request、分支、合併與衝突、差異檢視、各種對話框與錯誤訊息 |
| v1.0.3.1 | 2026-12-04 | 關於視窗加入翻譯署名 |
| v1.0.3.2 | 2026-12-04 | 發佈到 GitHub |

每一版的細節見 `changelog.md`。

## 四、翻譯方法

### 4.1 找出要翻的字串

- `main.js` 和 `renderer.js` 都是壓縮成一行的 JavaScript，直接搜尋英文很容易漏掉或誤抓程式內部的值。
- 安裝目錄附有原始碼對照檔（`renderer.js.map`、`main.js.map`），可以查出每個字串來自哪一個介面元件（例如 `app/src/ui/preferences/prompts.tsx`）。
- 依介面元件逐一列出還沒翻的字串，再確認是否會顯示在畫面上。

### 4.2 修改方式

- 逐處修改，不用全域取代，每一處都看得到修改前後。
- 原則上只改字串內容，不改 `id`、`className`、事件名稱等程式用的值。
- 中英文語序不同時，可以調整句子的組成順序，但不增減變數。
- 英文單複數判斷可以直接拿掉。

### 4.3 字串以外的修改

下列位置不只是換字串，GitHub Desktop 改版時都要重新找出並套用（壓縮後的名稱每版不同）：

- 建議卡片的按鈕文字：原本的函式會拿掉選單文字的 `&`，中文的 `擷取(&F)` 會留下 `擷取(F)`。把 `e.replace(/&?&/g,e=>e.length>1?"&":"")` 改為 `e.replace(/\(&[^&]\)|&?&/g,e=>"&&"===e?"&":"")`，英文的結果不變。
- 作業種類（`Rebase`、`Merge`、`Squash`、`Reorder`、`Cherry-pick`）同時是程式判斷用的值。只在顯示的地方加對照表，例如 `{Rebase:"重訂基底",…}[種類]??種類`，判斷用的值不動。用在衝突、中止、進度、需要強制推送等對話框。
- 檔案狀態（`New`、`Modified` 等）同時用來組成樣式名稱，只在滑鼠提示與螢幕報讀文字加對照表。
- CI 檢查群組名稱 `"Other"` 在同一模組內互相比較，5 處一起改為 `"其他"`。
- 只用來顯示、也只在同一模組比較的常數（例如選項視窗的「其他」、建立儲存庫的「無」、Copilot 使用量的「AI 點數」），所有比較處用同一個值。
- 關於視窗的翻譯署名：在 Copilot 連結（可搜尋 `copilot-for-desktop-transparency`）那一段後面新增一個 `p` 元素。

### 4.4 檢查

- `node --check`：語法剖析，只剖析不執行。
- 與英文原檔比對 `id`、`className`、`key`、`case` 標籤與計量事件名稱，必須完全相同；第 4.3 節列出的修改除外。
- 確認 UTF-8 無 BOM、LF 換行、仍為單行壓縮格式。

## 五、翻譯規則摘要

- 用詞以 `glossary.md` 為準，Windows 介面用語以 Microsoft 繁體中文（台灣）為主。
- 選單快速鍵寫成 `檔案(&F)`，字母沿用原文。
- 保留英文的專有名詞：GitHub、Copilot、Pull Request、Issue、Fork、SHA、Shell。
- 會寫進使用者儲存庫的內容保留英文：預設提交摘要（`Create`／`Delete`／`Update 檔名`）、`Initial commit`、教學儲存庫的 README。

## 六、不翻譯的範圍

- 開發者測試選單與測試對話框：一般使用者看不到。
- 只在 macOS 出現的畫面：例如 Finder、Applications 資料夾、命令列工具安裝。
- 日誌與程式內部的判斷值、事件名稱。
- 條款及細則全文。
- Copilot 輔助提交的內部技術錯誤（約 300 句）與其他極少出現的內部錯誤。

## 七、GitHub Desktop 改版時

1. 從新的安裝目錄取得英文原檔 `main.js`、`renderer.js`。
2. 依 `glossary.md` 與舊版翻譯重新套用，不能直接覆蓋，因為壓縮後的函式名稱每版不同。
3. 依第 4.3 節，重新找出並套用每一處字串以外的修改，包含關於視窗的翻譯署名。
4. 用新版的原始碼對照檔找出新增的字串。
5. 完成第 4.4 節的檢查，記錄到 `changelog.md`。

## 八、授權

- GitHub Desktop 原始碼採用 MIT 授權，著作權屬於 GitHub, Inc.。
- 本專案的翻譯檔是修改後的 GitHub Desktop 程式檔，散布時必須保留原本的授權聲明。
- 「GitHub」為 GitHub, Inc. 的商標，本專案為非官方翻譯。
