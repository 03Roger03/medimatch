# medimatch — 醫指通 智慧醫療分流平台（Node-RED + Gemini API + SQL Server）

> 結合生成式 AI 與政府開放資料的就醫分流網站：使用者描述症狀後，由 Gemini 判斷病症類別、輕重症與建議科別，輕症推薦成藥、需就醫時查詢健保特約診所並線上掛號。診所資料每日自動從健保署開放資料 API 同步，並以 Nominatim 批次地理編碼取得座標。

![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?logo=nodered&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-API-8E75B2?logo=googlegemini&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Open Data](https://img.shields.io/badge/data-%E5%81%A5%E4%BF%9D%E7%BD%B2%E9%96%8B%E6%94%BE%E8%B3%87%E6%96%99-2E7D32)
![License](https://img.shields.io/badge/license-MIT-blue)

本專案以 Node-RED 同時作為網頁伺服器與後端流程引擎：17 個 HTTP 端點提供頁面與 REST API，function 節點負責產生 HTML、呼叫外部 API 與組合 SQL，透過 `node-red-contrib-mssql-plus` 存取 SQL Server。

| 模組 | 頁面／API | 功能 |
|---|---|---|
| 症狀分流 | `/symptom`、`POST /api/classify`、`/triage` | 自由文字＋勾選症狀 → Gemini 分類 → 分流結果 |
| 成藥查詢 | `/medicine` | 依類別瀏覽成藥用法與注意事項 |
| 診所查詢 | `/clinic`、`/api/clinics_search` | 依縣市與科別查詢健保特約診所 |
| 線上掛號 | `/booking`、`POST /api/booking` | 登入後選擇診所、科別、時段掛號 |
| 會員中心 | `/member`、`/api/member-data` | 查看歷次評估與掛號紀錄 |
| 帳號 | `/api/login`、`/api/register`、`/api/logout` | Cookie 登入狀態管理 |

---

## 核心特點與技術亮點

- **以 Prompt 約束 LLM 輸出結構**：要求 Gemini 只回傳單行 JSON（類別、輕重症、建議成藥或就醫、科別、推薦藥品、建議、警語），並設定 `temperature: 0.1` 提高穩定性；解析前會移除可能出現的 Markdown code fence。
- **AI 結果與資料庫雙向整合**：Gemini 推薦的藥品名稱會先到 `medicines` 表比對，資料庫已有的直接帶出完整用法，沒有的則新增進成藥資料庫，讓藥品資料隨使用逐步累積。
- **健保署開放資料自動同步**：每日 03:00 由 inject 節點觸發，分批（offset／limit）抓取健保署特約醫事機構資料，切成每 100 筆一組，以 SQL Server `MERGE` 做 UPSERT，重複執行不會產生重複資料。
- **地址正規化與批次地理編碼**：將全形數字與英文轉半形、「臺」改「台」、中文段數轉阿拉伯數字、移除樓層與括號備註後，以 Nominatim 結構化查詢（縣市區＋路號分離）取得經緯度；每筆間隔 1.5 秒以遵守 Nominatim 使用規範。
- **完整的錯誤回饋**：Gemini 回應 429、403 或格式錯誤時，分別回傳「額度已達上限」「API Key 無效」「AI 回應格式錯誤」，前端可顯示明確訊息。

## 系統架構與技術棧

| 項目 | 內容 |
|---|---|
| 平台 | Node-RED（HTTP in／response 作為 Web 伺服器） |
| 程式語言 | JavaScript（function 節點）、T-SQL |
| 生成式 AI | Google Gemini API（`generateContent`） |
| 資料庫 | Microsoft SQL Server，`node-red-contrib-mssql-plus` |
| 開放資料 | 衛生福利部中央健康保險署 特約醫事機構 API |
| 地理編碼 | OpenStreetMap Nominatim |

```mermaid
flowchart LR
    U[使用者輸入症狀] --> G[Gemini API<br/>分類與建議]
    G --> P{輕症或需就醫}
    P -->|成藥| M[(medicines)]
    P -->|就醫| C[(clinics)]
    C --> B[線上掛號<br/>bookings]
    G --> S[(assessments)]
    NHI[健保署開放資料 API] -->|每日 03:00 MERGE| C
    NOM[Nominatim] -->|批次地理編碼| C
```

## 專案架構目錄

```
medimatch/
├── flows.json              # Node-RED flow 匯出檔（108 個節點、17 個 HTTP 端點）
├── database/
│   └── mediamatch.sql      # 建立資料庫、5 張資料表、索引與示範資料
├── LICENSE
└── README.md
```

## 關鍵技術實作細節

### 1. 症狀分類流程

`POST /api/classify` 收到症狀文字與勾選項目後，合併成一段描述送給 Gemini，要求依固定格式回傳 JSON。解析成功後先查詢資料庫中的對應藥品，再把 AI 判斷與資料庫藥品資訊合併成同一個回應；任何一步失敗都會回傳帶有 `_apiError` 旗標的結果，前端據此顯示錯誤訊息。

### 2. 開放資料同步

同步任務依序處理多個健保署資料集（resource id），每次以 `limit/offset` 取一批資料；回傳筆數等於批次大小代表還有下一頁，否則換下一個資料集，直到全部完成。寫入時以 `med_code`（醫事機構代碼）作為 `MERGE` 的比對鍵，有則更新、無則新增，並記錄 `synced_at`。

### 3. 資料表設計

`users`、`assessments`（AI 評估紀錄）、`bookings`（掛號）、`medicines`（成藥）、`clinics`（健保特約機構，含 `lat/lng/geocode_quality`）。評估與掛號以外鍵連到使用者並設定 `ON DELETE CASCADE`；`clinics` 針對縣市、特約類別與經緯度建立索引以加速查詢。

## 資料來源與授權說明

**本 repo 不含任何 API 金鑰或資料庫連線帳密**。原始 flow 中的 Gemini 金鑰已替換為 `YOUR_GEMINI_API_KEY`，SQL Server 主機名稱改為 `localhost\SQLEXPRESS`；Node-RED 的連線帳密存放在另外的 credentials 檔，未納入版本控制。診所資料來自健保署開放資料，示範用的使用者、評估與掛號資料皆為虛構。

**本系統為課程作品，AI 分流結果不構成醫療建議。**

## 量化成果與效能表現

| 項目 | 數值 |
|---|---|
| Node-RED 節點 | 108 個（function 41、HTTP in 17、MSSQL 15） |
| HTTP 端點 | 17 個（頁面 7、共用 CSS 1、API 9） |
| 資料表 | 5 張、索引 7 個 |
| 預載成藥資料 | 15 筆 |
| 同步批次 | 每批 100 筆 `MERGE` |

## 快速開始

環境需求：Node.js 18 以上、SQL Server（Express 即可）、Google AI Studio 的 Gemini API 金鑰。

```powershell
# 1. 在 SSMS 中執行 database/mediamatch.sql 建立資料庫

# 2. 安裝並啟動 Node-RED
npm install -g --unsafe-perm node-red
node-red
```

3. 開啟 `http://localhost:1880`，右上選單 → **Manage palette** → 安裝 `node-red-contrib-mssql-plus`。
4. **Import** → 選擇 `flows.json` → 在 MSSQL 連線設定中確認主機與帳密 → **Deploy**。
5. 在「Build Gemini Request」節點填入自己的 Gemini 金鑰。
6. 手動觸發「每日 03:00 同步健保診所」與「觸發地址 Geocoding」兩個 inject 節點建立診所資料。
7. 開啟 `http://localhost:1880/home`。

示範帳號：`demo@example.com`／`demo1234`。

## 已知限制與未來改進

- 密碼目前以明碼儲存，正式環境應改為 bcrypt 等雜湊。
- 部分 SQL 以字串跳脫方式組合，應改為 mssql-plus 的參數化查詢。

## 個人貢獻

本專案由本人獨立完成，包含系統規劃、Node-RED flow、Gemini Prompt 設計、資料庫設計與開放資料同步流程。

## 結果圖表

<!-- 將截圖放到 docs/ 資料夾後，取消下面的註解：
![症狀輸入](docs/symptom.png)
![分流結果](docs/triage.png)
![診所查詢](docs/clinic.png)
-->

## 授權

本專案採用 [MIT License](LICENSE)。Copyright (c) 2026 李基旗
