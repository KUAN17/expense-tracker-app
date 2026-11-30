# Expense Tracker App：AI 協作規則

> 本機修改時，冠勳的完整分身規則會從 `C:\Agent` 載入；這份是精簡版，讓雲端或其他環境也照基本規則做事。

## 對話
- 一律用繁體中文，語氣自然、先給結論；說明技術內容用白話。
- 中文和英文、數字之間加半形空格。

## 這個 App
- 家庭記帳 PWA，資料存在冠勳自己的 Google 試算表「家庭財務 2026」（Sheets API）。
- 產品規格和計算規則以 `PRD.md` 為準；功能清單在 `FEATURES.md`，改版紀錄在 `CHANGELOG.md`。
- 正式版分支：`claude/review-expense-app-requirements-X6uFt`，GitHub Pages 發布在 https://kuan17.github.io/expense-tracker-app/
- `dev-supabase` 是 SaaS 版，和正式版分開。

## 修改流程
1. 從正式版分支開一條新分支，在新分支上改。**不要直接推到正式版分支。**
2. 改完在本機開起來測試，給冠勳看過。
3. 推上新分支，開 PR 到正式版分支，PR 說明用白話寫改了什麼、怎麼測。
4. **合併前先讓冠勳確認**：附上 PR 連結、改了什麼、測過什麼，冠勳明確同意後才合併。每個 PR 都要重新確認。正式版分支有分支保護，只能透過 PR 合併。
5. 有功能變動時，同步更新 `CHANGELOG.md`；規格變了也要更新 `PRD.md`、`FEATURES.md`。

## 資料安全
- AI 不直接寫入「家庭財務 2026」試算表；記帳一律透過 App 操作。
- 需要一次性補資料時（例如補記收據），寫成 App 裡的遷移程式，經過 PR 合併後由 App 執行。
- 這是 public repo：程式、註解、commit 訊息不要放帳號、密碼、卡號，也盡量不要寫實際消費細節。
