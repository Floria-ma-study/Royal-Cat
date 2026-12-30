# 🐾 貓皇起居注

貓咪日常與照護管理系統｜古風簡潔的健康紀錄工具

以東方古典宮廷美學打造，協助每位愛貓皇的「史官」記錄貓咪的日常與健康，並在看診前整理成一頁式身體報告。

## 功能

| 頁面 | 內容 |
|---|---|
| 貓皇御容 | 貓咪基本資料與照片 |
| 御膳日誌 | 飲食與飲水紀錄 |
| 龍體日誌 | 日常健康狀況與異常紀錄 |
| 貓皇過敏 | 過敏紀錄 |
| 貓皇驅蟲、疫苗 | 驅蟲與預防針紀錄 |
| 診視報告管理 | 就診紀錄 |
| AI史官編篡 | 一頁式報告、AI 診前身體報告 |

- 四種色系：青龍、朱雀、白虎、玄武
- 響應式版面，適用手機、平板與桌機
- 報告可匯出 PDF 與 xlsx

## 線上使用

網址：`https://<你的帳號>.github.io/<repository 名稱>/`

## 部署到 GitHub Pages

1. 將 `code_artifact.html` 改名為 `index.html`。
2. 上傳 `index.html` 與 `README.md` 到 repository。
3. 進入 **Settings → Pages**。
4. Source 選 **Deploy from a branch**，分支選 `main`、資料夾選 `/ (root)`，按 **Save**。
5. 稍候片刻，即可由頁面顯示的網址開啟。

## 使用 AI史官編篡

AI 功能使用**您自己的** Google Gemini API Key。

1. 到 [Google AI Studio API Keys](https://aistudio.google.com/app/apikey) 申請金鑰。
2. 先在各頁面登錄紀錄。
3. 開啟「AI史官編篡」，貼上金鑰、勾選同意事項與要納入的卷宗。
4. 視需要補充環境接觸史、目前服用藥物與異常照片。
5. 生成報告後，匯出 PDF 或 xlsx。

說明：

- 御膳日誌與龍體日誌僅取最近兩週資料。
- 預設模型為 `gemini-3.8-flash`，忙碌時改用 `gemini-3.6-flash`。
- 異常照片僅放入報告，不會傳給 AI，重新整理後即清除。

## 隱私與安全

- 本網站沒有後端伺服器，紀錄儲存在您瀏覽器的 local storage。清除瀏覽器資料會一併刪除紀錄。
- API Key 可選擇是否記住，也可隨時清除。公用電腦請勿記住金鑰。
- 同一個 `<帳號>.github.io` 底下的網頁可讀取彼此的 local storage。
- 使用 AI 功能時，您勾選的紀錄與補充內容會傳送給 Google。
- 使用免費金鑰時，Google 會使用送出的內容及 AI 回應改進其產品與服務，並可能由人工審閱。請勿填寫個人或敏感資料。
- 請勿把 API Key 寫進程式碼或提交到 GitHub。

## 技術

- 單一 HTML 檔（HTML、CSS、JavaScript）
- [Tailwind CSS](https://tailwindcss.com/)（CDN 版，Console 會顯示不建議用於正式環境的警告，不影響運作）
- [Chart.js](https://www.chartjs.org/)
- [SheetJS](https://sheetjs.com/)（匯出 xlsx 時載入）
- Google Gemini API

## 免責聲明

本網站僅供紀錄與整理資料使用。AI 生成內容可能有誤，不能取代獸醫診斷。貓咪出現異常時，請儘速就醫。
