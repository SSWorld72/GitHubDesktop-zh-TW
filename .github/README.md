# GitHub Desktop 繁體中文翻譯

Unofficial Traditional Chinese (Taiwan) translation for GitHub Desktop on Windows.

GitHub Desktop（Windows 版）的非官方繁體中文（台灣）翻譯，與 GitHub, Inc. 無關。

## 適用版本

| GitHub Desktop | 翻譯檔資料夾 |
| :--- | :--- |
| 3.7.1 | `3.7.1/zh-TW/` |

- 翻譯檔只適用於同一個版本，不能套用到其他版本。
- GitHub Desktop 自動更新到新版本後，畫面會變回英文，要等對應版本的翻譯檔。

## 翻譯範圍

- 主選單與右鍵選單。
- 主視窗：變更、歷程記錄、分支、Pull Request、合併與衝突處理、差異檢視。
- 選項、儲存庫設定，以及各種對話框與常見錯誤訊息。

保留英文的部分：

- 產品名稱與 Git 專有名詞：GitHub、Copilot、Pull Request、Issue、Fork、SHA。
- 會寫進儲存庫的內容：預設提交摘要、`Initial commit`。
- 開發者測試選單、只在 macOS 出現的畫面、條款及細則全文、少數內部錯誤訊息。

## 安裝

1. 完全關閉 GitHub Desktop。
2. 在檔案總管的網址列輸入下列路徑開啟安裝目錄：

   ```text
   %LOCALAPPDATA%\GitHubDesktop\app-3.7.1\resources\app\
   ```

3. 先把安裝目錄的 `main.js`、`renderer.js` 複製一份到別的地方保存，用來還原。
4. 把本專案 `3.7.1/zh-TW/` 的 `main.js`、`renderer.js` 複製到安裝目錄，覆蓋原檔。
5. 重新開啟 GitHub Desktop。

確認是否套用成功：

- 主選單變成中文：`main.js` 已套用。
- 開啟「說明 → 關於 GitHub Desktop」，下方有「繁體中文翻譯：SSWorld（由 Claude 協助）」：`renderer.js` 已套用。

## 還原

任選一種：

- 把第 3 步保存的兩個原檔複製回安裝目錄。
- 重新安裝 GitHub Desktop。

## 授權

- GitHub Desktop 採用 MIT 授權，本專案沿用相同授權，見 [LICENSE](../LICENSE)。
- 翻譯檔內含的第三方套件授權聲明見 `3.7.1/zh-TW/*.js.LICENSE.txt`。
- 「GitHub」為 GitHub, Inc. 的商標。本專案為非官方翻譯，與 GitHub, Inc. 無關。
