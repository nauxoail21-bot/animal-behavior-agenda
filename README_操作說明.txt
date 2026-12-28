# 動物行為研討會議程網站

## 檔案
- `index.html`：網站介面與功能
- `agenda.json`：從主辦單位提供的《口頭場次表_1228.pdf》整理出的議程資料

## 本機預覽（Mac）
1. 安裝 Visual Studio Code：https://code.visualstudio.com/
2. 將本資料夾解壓縮後，在 VS Code 選「File > Open Folder」開啟。
3. 安裝 VS Code 擴充套件「Live Server」。
4. 在 `index.html` 按右鍵，選「Open with Live Server」。
5. 瀏覽器會開啟網站。修改檔案後可重新整理查看。

也可以在終端機切換到此資料夾，執行：
`python3 -m http.server 8000`
再用瀏覽器開啟 `http://localhost:8000`。

## 發布成公開網址（GitHub Pages）
1. 到 https://github.com/ 建立免費帳號並登入。
2. 建立一個新的 Repository，例如 `animal-symposium-agenda`，設為 Public。
3. 將本資料夾內的 `index.html` 和 `agenda.json` 上傳到 Repository 根目錄。
4. 開啟 Repository 的 Settings > Pages。
5. 在 Build and deployment 選擇 `Deploy from a branch`，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
6. 等待部署完成，GitHub Pages 會提供公開網址。

## 收藏說明
收藏使用瀏覽器 localStorage，免註冊且每位參加者各自保存。收藏不會上傳到網站管理者，也不會自動跨裝置同步。
若未來需要帳號登入與跨裝置同步，需另接雲端資料庫。

## 資料注意事項
本版從議程 PDF 的表格擷取口頭報告題目、發表者、日期、時段、教室與原始場次分類。自動主題標籤依題目關鍵字初步歸類，建議上線前抽查並修正；正式時間及場地以主辦單位公告為準。
