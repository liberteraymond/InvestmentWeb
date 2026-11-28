# 美股轉勢監察器 · InvestmentWeb

> 90天歷史回填 & 趨勢濾網版 — 全 API 驅動的單頁投資儀表盤

A single-file, fully API-driven dashboard that monitors US-equity regime shifts.
Everything lives in [`index.html`](./index.html) — no build step, no bundler, no backend.

**Live site:** <https://liberteraymond.github.io/InvestmentWeb/>

---

## 功能 Features

| # | 區塊 Section | 說明 Description |
|---|-------------|------------------|
| ① | 綜合風險儀表盤 | Summary & Risk Engine — 總體風險分數、燈號狀態、關鍵指標摘要 |
| ② | 90 天歷史趨勢監察圖 | Historical Trend Chart — 複合指標與各資產 90 天走勢（Chart.js） |
| ③ | 區塊一：四大領先預警指標 | 總權重 70 分 — 領先訊號監控 |
| ④ | 區塊二：美元流動性水庫與市場定價 | 總權重 30 分 ＋ 輔助指標 |
| ⑤ | 三階段分批建倉檢核表 ＋ 趨勢濾網 | DCA Trigger Tracker — 分批建倉條件檢核 |
| ⑥ | 操作日誌快照 | Decision Log — 記錄與匯出每日操作決策 |

其他功能 Other features：

- 深色／淺色模式切換（狀態持久化於 `localStorage`）
- 強制刷新 API、清除本地快取、重置所有手動覆寫
- 情境模擬（scenario simulation）與手動覆寫
- 離線快取：API 失效時降級顯示已快取資料
- 響應式版面，手機／桌面皆可用

---

## 資料來源 Data sources

| 資料源 | 用途 | 需要 API Key？ |
|--------|------|---------------|
| [Twelve Data](https://twelvedata.com) | TLT、HYG、IEF、USD/JPY 時序報價 | **是** |
| [FRED](https://fred.stlouisfed.org) | RRPONTSYD、WTREGEN | 否 |
| [New York Fed](https://www.newyorkfed.org/markets/desk-operations/reverse-repo) | Reverse Repo 餘額 | 否 |
| [US Fiscal Data](https://fiscaldata.treasury.gov) | DTS — Treasury Operating Cash Balance | 否 |
| [DefiLlama](https://defillama.com/stablecoins) | 穩定幣總量 | 否 |
| [CoinGecko](https://www.coingecko.com) | Bitcoin 市價 90 天 | 否 |

### Twelve Data API Key

只有 Twelve Data 需要金鑰，其餘資料源免金鑰。取得步驟：

1. 到 <https://twelvedata.com/pricing> 註冊並取得免費或付費 API Key
2. 在頁面頂部 **API Key** 欄位貼上金鑰，按 Enter
3. 金鑰會存放在瀏覽器的 `localStorage`（鍵名 `usm_td_api_key`），只留存在本機，不會上傳到任何伺服器

> ⚠️ **本倉庫不含任何金鑰。** 金鑰由使用者於執行時輸入，僅存在於瀏覽器 `localStorage`。

---

## 本地執行 Running locally

因為頁面會向外部 API 發出 `fetch` 請求，建議用本機伺服器開啟，而非直接雙擊 `index.html`：

```bash
# 任何靜態伺服器皆可，例如 Python
python -m http.server 8000

# 或 Node.js
npx serve .
```

然後開啟 <http://localhost:8000>。

### 本機儲存的鍵值 localStorage keys

| 鍵名 | 內容 |
|------|------|
| `usm_td_api_key` | Twelve Data API Key |
| `usm_cache_v1` | API 快取與快取時間戳 |
| `usm_theme` | 主題（dark / light） |
| `usm_decision_log_v1` | 操作日誌 |

---

## 部署 Deployment（GitHub Pages）

本倉庫已啟用 GitHub Pages，設定為 **Deploy from a branch → `main` / root**。

每次推送後 Pages 會自動重新部署：

```bash
git push origin main
```

頁面網址：<https://liberteraymond.github.io/InvestmentWeb/>

若需手動觸發重新部署：前往 repo 的 **Settings → Pages → Build and deployment → Re deploy**。

---

## 維護 Maintenance

```bash
git clone https://github.com/liberteraymond/InvestmentWeb.git
cd InvestmentWeb
# 編輯 index.html
git add index.html
git commit -m "描述你的變更"
git push origin main
```

### 程式結構 Code layout

整個應用程式都在 `index.html` 內，大致分為三段：

| 行數範圍 | 內容 |
|----------|------|
| 1–~120 | `<head>`、Tailwind CDN 設定、CSS 變數（淺色／深色主題 token） |
| ~130–480 | HTML 結構：header 工具列與六個 section |
| ~480–2202 | JavaScript：狀態、API 抓取層、風險引擎、圖表渲染、事件綁定 |

### 常見修改 Common changes

- **調整配色**：修改 `:root` 與 `.dark` 的 CSS 變數
- **新增指標**：在指標定義表中加入項目，並同步 `fetch` 層與權重計算
- **改變權重**：區塊一 70 分、區塊二 30 分的總權重設定

---

## 技術棧 Tech stack

- 純 HTML / CSS / JavaScript（無框架、無建置步驟）
- [Tailwind CSS](https://tailwindcss.com)（CDN）— 工具版面
- [Chart.js](https://www.chartjs.org/) 4.4.1 — 趨勢圖表
- [Google Fonts](https://fonts.google.com/) — Inter、JetBrains Mono、Noto Sans TC

---

## 免責聲明 Disclaimer

本專案僅供學習與研究用途，**不構成任何投資建議**。所有數據來自第三方公開 API，可能存在延遲或錯誤。使用者須自行判斷並承擔投資風險。

## License

MIT
