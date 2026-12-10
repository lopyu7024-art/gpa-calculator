# GPA 試算器

Vibe Coding 期中報告小專案。單一 HTML 檔，沒有外部套件，打開 `index.html` 就能用。

## 功能
- 輸入課名、學分、成績，算出本學期 GPA、修習學分與實得學分（F 不計實得）
- 填入之前的累計 GPA 與學分，算出新的累計 GPA
- 目標 GPA 反推：輸入目標與剩餘學分，算出後面平均要拿幾分
- 輸入檢查：學分範圍、未選成績、GPA 超過 4.3 都會在畫面提示

## 成績對照（4.3 等第制）
A+ 4.3、A 4.0、A- 3.7、B+ 3.3、B 3.0、B- 2.7、C+ 2.3、C 2.0、C- 1.7、D 1.0、F 0。各校規定不同，請以學校為準。

## 執行
直接用瀏覽器開啟 `index.html`。

## 自動測試
```bash
pip install playwright
playwright install chromium
python tests/test_gpa.py
```

## 佈署到 GitHub Pages
1. 在 GitHub 建立新 repository，上傳 `index.html` 與 `README.md`
2. Settings → Pages → Branch 選 `main`，資料夾選 `/ (root)`，儲存
3. 1 到 2 分鐘後網址為 `https://<你的帳號>.github.io/<repo 名稱>/`

## 開發方式
全程使用 Vibe Coding：程式碼由 AI 依自然語言對話產生，人負責決定方向、提出需求與驗證結果。
