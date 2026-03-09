# 如何套用 threads-crawler 修改

我無法直接 fork GitHub 倉庫（需要你的帳號權限），但已將所有修改打包成 patch 檔，你可以用以下任一方式取得修改。

---

## 方式一：Fork + 套用 Patch（推薦）

### 步驟 1：Fork 原倉庫

1. 前往 https://github.com/kukuo6666/threads-crawler
2. 點擊右上角 **Fork**，fork 到你的 GitHub 帳號

### 步驟 2：Clone 你的 Fork

```bash
git clone https://github.com/<你的帳號>/threads-crawler.git
cd threads-crawler
```

### 步驟 3：套用 Patch

將 `threads-crawler-full.patch` 放到專案目錄，然後執行：

```bash
git apply threads-crawler-full.patch
```

若出現 `error: patch failed`，可改用三方合併模式：

```bash
git apply --3way threads-crawler-full.patch
```

### 步驟 4：安裝新依賴

```bash
pip install nested-lookup
# 或
pip install -r requirements.txt
```

### 步驟 5：Commit 並 Push 到你的 Fork

```bash
git add .
git commit -m "feat: 新增 JSON 解析、USAGE.md、移除 debug 輸出"
git push origin main
```

---

## 方式二：直接下載修改後的檔案

若 patch 套用失敗，可從此 workspace 複製以下檔案覆蓋：

| 檔案 | 說明 |
|------|------|
| `threads-crawler/scarch_parser.py` | 新增 JSON 解析邏輯 |
| `threads-crawler/scarch_html.py` | 移除 debug 輸出 |
| `threads-crawler/requirements.txt` | 新增 nested-lookup |
| `threads-crawler/README.md` | 更新說明 |
| `threads-crawler/USAGE.md` | 新增使用說明（新檔案） |

---

## 方式三：從此 Workspace 複製整個專案

若你在此 Cursor workspace 有存取權，可直接複製整個 `threads-crawler` 資料夾到地端使用。

---

## Patch 檔案位置

- **完整 patch**：`/workspace/threads-crawler-full.patch`（460 行，含所有修改）

---

## 修改內容摘要

1. **scarch_parser.py**：從 `script[application/json]` 解析 `thread_items`，解決 DOM 選擇器失效
2. **scarch_html.py**：移除 debug 用的 `print` 輸出
3. **requirements.txt**：新增 `nested-lookup>=0.2.25`
4. **USAGE.md**：新增詳細使用說明與限制
5. **README.md**：更新輸出格式與專案結構說明
