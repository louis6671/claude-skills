---
name: namefilm
description: >
  當使用者提供影片資料夾路徑（或檔案清單）時，自動產生一份美觀的 HTML 集數清單檔案。
  適用於以下情境：
  - 資料夾內有多個季數子目錄（s1、s2 … 或 S1、S2 …），每個子目錄內含 [SXX.EYY] 格式的集數檔案
  - 資料夾內只有一層的編號檔案（沒有季數結構），直接列出編號與名稱
  使用 /namefilm 指令、或使用者提供影片目錄路徑並要求產生目錄/清單/集數表時，務必觸發此技能。
---

# namefilm 技能

使用者會提供一個本機路徑（資料夾或檔案列表）。你的任務是讀取目錄結構、解析檔名，並在同一目錄下產生一份 HTML 集數清單。

---

## 第一步：判斷資料夾類型

用 `ls` 讀取使用者給的路徑，判斷屬於哪一種結構：

### 類型 A：多季結構
子目錄名稱為 `s1`、`s2`…（大小寫不限），或 `S01`、`S02` 等格式。  
→ 對每個子目錄執行 `ls`，讀取所有集數檔案。

### 類型 B：單層編號結構
目錄內直接是編號檔案，沒有季數子目錄。  
→ 直接讀取該目錄的所有檔案。

---

## 第二步：解析檔名

### 類型 A 檔名格式（有季集代碼）
```
[S07.E03] 岔路花園.mp4
```
- 集數代碼：`[S07.E03]`
- 集數名稱：`岔路花園`（去除副檔名）
- 集數總數：計算每一季不重複的 E 編號數量（若同一集有兩個檔案如 `_1` 備份，不重複計入）

### 類型 B 檔名格式（僅編號）
```
01. 電影名稱.mp4
001 電影名稱.mkv
No.1 電影名稱.mp4
```
- 保留原始編號與名稱，去除副檔名即可
- 不需要硬套 `[SXX.EYY]` 格式

---

## 第三步：產生 HTML

輸出檔名：`{主要名稱}_集數清單.html`，存放於使用者提供的目錄路徑下。

### HTML 樣式規範（深色主題，固定使用）

```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{劇名} — 集數清單</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, "Noto Sans TC", sans-serif;
      background: #0d0d1a;
      color: #e8e8f0;
      padding: 40px 20px;
    }
    h1 {
      text-align: center;
      font-size: 2rem;
      margin-bottom: 8px;
      color: #c9a0dc;
      letter-spacing: 2px;
    }
    .subtitle {
      text-align: center;
      color: #888;
      margin-bottom: 40px;
      font-size: 0.9rem;
    }
    .seasons {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 28px;
      max-width: 1200px;
      margin: 0 auto;
    }
    .season {
      background: #1a1a2e;
      border: 1px solid #2e2e4e;
      border-radius: 12px;
      overflow: hidden;
    }
    .season-header {
      background: linear-gradient(135deg, #4a2060, #1e3a6e);
      padding: 14px 20px;
      font-size: 1.1rem;
      font-weight: bold;
      letter-spacing: 1px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .season-header .count {
      font-size: 0.8rem;
      font-weight: normal;
      background: rgba(255,255,255,0.15);
      padding: 2px 10px;
      border-radius: 20px;
    }
    .episode-list {
      list-style: none;
      padding: 10px 0;
    }
    .episode-list li {
      padding: 8px 20px;
      font-size: 0.88rem;
      display: flex;
      align-items: baseline;
      gap: 10px;
      border-bottom: 1px solid #22223a;
    }
    .episode-list li:last-child { border-bottom: none; }
    .ep-code {
      color: #7eb8f7;
      font-family: monospace;
      font-size: 0.82rem;
      white-space: nowrap;
      flex-shrink: 0;
    }
    .ep-title { color: #ddd; }
  </style>
</head>
```

### 類型 A：多季 HTML 結構

- `<h1>` 顯示劇名（取自資料夾名稱，去除前綴編號與括號內平台名）
- 副標題：`{英文名} — 第 X–Y 季集數清單`（若無英文名則省略）
- 每一季一個 `.season` 卡片，標題格式：`第N季 Season N`，右側顯示集數 badge
- 每集一行：左側 `ep-code` 顯示 `[SXX.EYY]`，右側 `ep-title` 顯示集數名稱

### 類型 B：單層編號 HTML 結構

- `<h1>` 顯示作品名稱
- 使用單一 `.season` 卡片，標題直接顯示作品名稱與總數 badge
- 每筆一行：左側 `ep-code` 顯示原始編號，右側 `ep-title` 顯示名稱

---

## 注意事項

- **重複集數檔案**：若同一個 E 編號出現兩個檔案（如 `線索.mp4` 和 `線索_1.mp4`），HTML 只列一次，集數計數也只計一次。
- **季數排序**：依季數由小到大排列（S1 → S2 → …）。
- **季數範圍標示**：副標題中若所有季連續則寫 `第 1–7 季`，若有缺漏則列出實際有的季，如 `第 2–5、7 季`。
- **檔名雜訊**：忽略非影片檔案（如 `temp_*` 資料夾、`.DS_Store`、字幕檔等），只處理 `.mp4`、`.mkv`、`.avi`、`.mov` 等常見影片副檔名。
- **劇名擷取**：資料夾名稱常含前綴編號（如 `0029 童話小鎮 S1-S7 (Disney)`），取中間的中文名稱即可。
