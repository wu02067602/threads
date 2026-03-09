# Threads 帖文爬蟲 — 詳細使用說明與限制

> 基於 [kukuo6666/threads-crawler](https://github.com/kukuo6666/threads-crawler)，已強化解析邏輯以正確提取 Threads 貼文資料。

---

## 一、專案概述

本工具用於抓取 **Threads**（Meta 社群平台）指定用戶的公開貼文，無需登入即可取得：

- 貼文文字內容
- 作者資訊（使用者名稱、驗證狀態）
- 互動數據（讚數、留言數、轉發數）
- 發佈時間（Unix timestamp）
- 貼文 ID 與 code（可用於建構貼文 URL）

**技術原理**：使用 Playwright 載入 `threads.net` 個人頁面，從頁面內嵌的 `script[type="application/json"]` 中解析 `thread_items` 結構取得貼文資料。

---

## 二、環境需求

| 項目 | 需求 |
|------|------|
| **Python** | 3.8 以上 |
| **作業系統** | Windows / macOS / Linux |
| **網路** | 可連線至 `threads.net` |
| **磁碟** | 約 500MB（含 Playwright Chromium） |

---

## 三、安裝步驟

### 1. 取得專案

```bash
git clone https://github.com/kukuo6666/threads-crawler.git
cd threads-crawler
```

### 2. 建立虛擬環境（建議）

```bash
python3 -m venv .venv

# Linux/macOS
source .venv/bin/activate

# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
```

### 3. 安裝 Python 依賴

```bash
pip install -r requirements.txt
```

依賴包含：`requests`、`beautifulsoup4`、`playwright`、`nested-lookup`、`fastapi`、`uvicorn` 等。

### 4. 安裝 Playwright 瀏覽器

```bash
python3 -m playwright install chromium
```

首次執行會下載 Chromium（約 150MB），請確保網路穩定。

---

## 四、使用方法

### 基本指令

```bash
python3 main.py -u <使用者名稱>
```

或使用完整參數：

```bash
python3 main.py --username <使用者名稱>
```

### 範例

```bash
# 抓取 @jinanmoonmoon 的貼文
python3 main.py -u jinanmoonmoon

# 抓取 @zuck 的貼文
python3 main.py -u zuck
```

**注意**：使用者名稱不需加 `@` 前綴。

### 執行流程

1. 程式啟動，顯示 `Fetching threads for user @<username>...`
2. Playwright 以 headless 模式開啟 Chromium，造訪 `https://www.threads.net/@<username>`
3. 等待頁面載入完成（`networkidle`）
4. 將 HTML 存至 `output/page_source_YYYYMMDD_HHMMSS.html`
5. 解析 HTML 中的 JSON 資料，提取貼文
6. 將結果寫入 `output/posts_<username>_YYYYMMDD_HHMMSS.json`

---

## 五、輸出格式

### 檔案位置

- **JSON 結果**：`output/posts_<username>_YYYYMMDD_HHMMSS.json`
- **原始 HTML**：`output/page_source_YYYYMMDD_HHMMSS.html`

### JSON 結構

```json
[
  {
    "author": {
      "username": "jinanmoonmoon",
      "verified": false
    },
    "posted_at": 1766548926,
    "content": "貼文文字內容...",
    "interactions": {
      "likes": "1745",
      "comments": "0",
      "shares": "0"
    },
    "id": "3794409871509701892_63409627086",
    "code": "DSoc6yrkkUE"
  }
]
```

| 欄位 | 說明 |
|------|------|
| `author.username` | 發文者使用者名稱 |
| `author.verified` | 是否為驗證帳號 |
| `posted_at` | 發佈時間（Unix timestamp） |
| `content` | 貼文文字內容 |
| `interactions.likes` | 讚數 |
| `interactions.comments` | 留言數 |
| `interactions.shares` | 轉發數 |
| `id` | 貼文唯一 ID |
| `code` | 貼文短碼，可組成 URL：`https://www.threads.net/@username/post/{code}` |

---

## 六、限制與注意事項

### 1. 貼文數量限制

- **僅抓取首頁可見貼文**：約 5–20 則（依 Threads 預載數量而定）
- **不支援捲動載入更多**：目前無法自動載入「載入更多」的貼文
- 若需大量歷史貼文，需自行實作捲動或分頁邏輯

### 2. 資料範圍

- **僅文字內容**：可取得貼文文字，圖片/影片 URL 需另行解析
- **回覆串**：同一則貼文若有多則回覆，會以多筆 `thread_items` 呈現，目前會一併解析
- **私密帳號**：若帳號設為私密，可能無法取得貼文或僅取得部分資訊

### 3. 技術限制

- **依賴 Threads 頁面結構**：若 Meta 變更 `thread_items` 或 JSON 結構，解析可能失效
- **無登入**：以未登入狀態存取，可能受 rate limit 或地區限制影響
- **單一使用者**：每次執行僅能指定一個使用者名稱，批次需自行寫腳本

### 4. 穩定性

- **網路**：需能穩定連線至 `threads.net`
- **反爬機制**：過於頻繁請求可能觸發限制，建議每次抓取間隔至少數十秒
- **Playwright**：需正確安裝 Chromium，否則會出現 `Executable doesn't exist` 錯誤

---

## 七、常見問題

### Q1：出現 `Executable doesn't exist at .../chromium`

**原因**：Playwright 的 Chromium 未安裝或路徑錯誤。

**解法**：
```bash
python3 -m playwright install chromium
```

### Q2：`No posts found in the HTML content`

**可能原因**：
- 該使用者沒有貼文
- 帳號為私密
- Threads 頁面結構變更，導致解析失敗

**解法**：檢查 `output/page_source_*.html` 是否包含 `thread_items`，若有則可能是解析邏輯需更新。

### Q3：`保存頁面源代碼時發生錯誤`

**可能原因**：網路逾時、連線被拒、或 Playwright 未正確安裝。

**解法**：確認網路正常，並重新執行 `playwright install chromium`。

### Q4：中文或 emoji 顯示異常

**解法**：輸出為 UTF-8 編碼，讀取時請使用支援 UTF-8 的編輯器或程式。

### Q5：想抓取多個使用者

**解法**：可寫簡單 shell 腳本：

```bash
for user in user1 user2 user3; do
  python3 main.py -u "$user"
  sleep 10  # 避免請求過於密集
done
```

---

## 八、專案結構

```
threads-crawler/
├── main.py              # 主程式入口
├── scarch_html.py       # 使用 Playwright 取得頁面 HTML
├── scarch_parser.py     # 解析 HTML，提取 thread_items
├── requirements.txt     # Python 依賴
├── output/              # 輸出目錄（自動建立）
│   ├── page_source_*.html   # 原始 HTML
│   └── posts_*.json        # 解析後的貼文 JSON
├── README.md            # 專案說明
└── USAGE.md             # 本使用說明
```

---

## 九、法律與使用條款

- 本工具僅供**個人研究、學習**使用
- 使用前請閱讀 [Threads 使用條款](https://www.threads.net/legal/terms-of-use) 與 [Meta 服務條款](https://www.facebook.com/terms.php)
- 請勿用於商業用途、大量爬取、或違反平台政策的行為
- 使用者須自行承擔使用本工具所產生的責任

---

## 十、更新紀錄

| 日期 | 變更 |
|------|------|
| 2026-03 | 新增從 `script[application/json]` 解析 `thread_items`，修正 DOM 選擇器失效問題 |
| 2025-04 | 新增 `nested-lookup` 依賴，支援 JSON 巢狀結構解析 |
| 2024-03 | 初始版本，基本爬取與 DOM 解析 |

---

*如有問題或建議，歡迎至原專案 [kukuo6666/threads-crawler](https://github.com/kukuo6666/threads-crawler) 提出。*
