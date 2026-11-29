# v0.2.6 · 2026-11-28

## v0.2.6

章節書（七貓／番茄等）的自動翻譯改為逐章、靜默。

### 章節書

- **只看當前章節**：開書或切章時只檢查「你正在看的那一章」是否已是目標字形，需要才翻譯，譯完不再觸發
- **離線簡繁完全靜默**：不彈進度視窗、不彈底部提示，任務仍列於「背景工作」可查看與取消
- **Edge 翻譯仍會彈窗**：因為需要聯網、耗時較長，保留「後台運行／取消」
- 標記格式升級為 `v2:`，首次執行會完整重修一次，補回舊邏輯漏掉的章節
- 每次執行後刷新標記，避免誤判造成反覆重試

### EPUB

維持整本判斷（stamp + 檔案 mtime）：

- 設定改變、或檔案被覆蓋／重新匯入（mtime 較新）→ 重做
- 目標等於原書語言 → 直接還原 `.orig`

### 修正

- `installHooks` 在重構時遺失，導致開書 hook 未生效（章節書完全不會自動翻譯）
- 部署腳本改為比對 checksum，避免 FAT/USB 傳輸截斷造成插件載入失敗

### 工具

```sh
scripts/deploy_plugin.sh          # 部署並驗證每個檔案
python3 tests/check_undefined.py  plugins/translate.koplugin/*.lua
python3 tests/check_duplicates.py plugins/translate.koplugin/*.lua
python3 tests/check_declarations.py
luajit tests/test_translate.lua   # 85
luajit tests/test_modules.lua     # 63
```

# v0.2.5 · 2026-11-28

## v0.2.5

### 改名

插件早已不再只是「簡轉繁」，`s2t` 前綴統一改為 `translate`：

| 項目 | 之前 | 現在 |
|---|---|---|
| 模組檔名 | `s2t_cache.lua` … | `translate_cache.lua` … |
| 插件 name | `s2t` | `translate` |
| 日誌標籤 | `s2t:` | `translate:` |
| 背景工作名稱 | `s2t.convert` / `s2t.clean` | `translate.convert` / `translate.clean` |
| 快捷面板 id | `s2t_switch` | `translate_switch` |

刻意保留：`translate.cfg` 的 `s2t` 欄位（設定相容）、`book.s2t` / `book.t2s` 快取檔名（舊快取可用）、OpenCC 詞表名。

### 升級注意

舊版殘留的 `s2t_*.lua` 必須刪除，否則會與新模組並存：

```sh
rm -f /Volumes/Kindle/koreader/plugins/translate.koplugin/s2t_*.lua
unzip -o translate.koplugin-v0.2.5.zip -d /Volumes/Kindle/koreader/plugins/
```

完全退出並重開 KOReader。設定與快取不受影響。

### 修正（承 v0.2.4）

- 章節書自動翻譯恢復（`autoPrepare` 在重構中遺失，已補回並加上錯誤記錄）

# v0.2.4 · 2026-11-28

## v0.2.4

外掛拆成多個模組，並修正重構期間暴露的一批問題。

### 重構

| 檔案 | 職責 |
|---|---|
| `main.lua` | 入口、hook、背景監看、轉換主流程（2,497 → 1,396 行） |
| `s2t_edge.lua` | Edge 翻譯引擎 |
| `s2t_menu.lua` | 選單與快捷面板 |
| `s2t_convert.lua` | OpenCC 簡繁、標點、排版清理 |
| `s2t_jobs.lua` | 背景工作、進度視窗、忙碌標記 |
| `s2t_epub.lua` | EPUB 路徑、`dc:language`、抽樣 |
| `s2t_chapter.lua` | 章節目錄、新章偵測、還原 |
| `s2t_config.lua` | 設定、語言、stamp |
| `s2t_fsutil.lua` | marker／copy／listDir |
| `s2t_cache.lua` | 快取佈局、`applied_lang` |
| `s2t_html.lua` | 單段 HTML 翻譯 |
| `s2t_dbg.lua` | 診斷記錄 |

模組全部加 `s2t_` 前綴 —— `require("cache")` 之類的普通名字會被其他外掛的同名模組攔截。

### 修正

- **章節書不再自動翻譯**：`autoPrepare` 在重構時被誤刪，hook 呼叫 nil 且被 `pcall` 吞掉
- **轉換即崩潰**：`getArchiver` / `isEpubPath` 同樣被誤刪
- **未翻譯的書也顯示「清除：原文備份」**：備份改為只在真正改寫前建立，選單再以 `applied_lang`／`ctmode`／檔案大小判斷
- **目標語言有快取卻重做**：快取查找同時考慮 Edge 成品（`book.tr-<lang>`）與離線成品（`book.s2t`/`t2s`）
- **`<br><br>` 假分段從未生效**：Lua pattern 的 `+` 不能修飾捕獲組，改用反覆替換
- **繁體→簡體→繁體被擋**：改以內容與 `applied_lang` 判斷，不再信 `dc:language`

### 開發者

新增三個靜態檢查，對應這輪實際踩到的三類錯誤：

```sh
python3 tests/check_duplicates.py plugins/translate.koplugin/*.lua
python3 tests/check_declarations.py
python3 tests/check_undefined.py  plugins/translate.koplugin/*.lua
luajit tests/test_translate.lua   # 85
luajit tests/test_modules.lua     # 61
```

### 安裝

```sh
unzip translate.koplugin-v0.2.4.zip -d /Volumes/Kindle/koreader/plugins/
```
完全退出並重開 KOReader。舊版殘留的 `config.lua` / `cache.lua` 等檔案請一併刪除。

# v0.2.3 · 2026-11-28

## v0.2.3

### 修正

- **「這本書已在翻譯中」卡住**：忙碌標記原本只在任務正常回報時清除；取消、worker 崩潰或系統掛起都會令它殘留，之後再按翻譯就被擋，而背景工作清單其實是空的。
  現在每次觸發前會向 `workers.tasks` 查證該任務是否仍存在且未完成，否則視為過期並清除（附 600 秒時間保險）。標記也改為在有任務成功入隊後才設定。

### 安裝

```sh
unzip translate.koplugin-v0.2.3.zip -d /Volumes/Kindle/koreader/plugins/
```
完全退出並重開 KOReader。

# v0.2.2 · 2026-11-28

## v0.2.2

以「書本語言 → 目標語言」的正確性為主的一輪修正。

### 修正

- **語言判斷改用內容，不再信 metadata**：`dc:language` 在轉換後仍是原值，導致：
  - 繁 → 簡之後無法轉回繁體（被誤判「已是目標語言」）
  - 簡 → 英 → 繁 會誤走離線簡繁（對英文內文無效）
- **新增 `applied_lang`**：逐本記錄上次套用的目標語言；清除快取或還原原文時一併重設
- **目標 = 原書語言時直接還原 `.orig`**：英文書轉中文後轉回英文，零 API、與原文完全一致
- **中途偏離（例如轉過英文）再轉中文**：先還原原文再做離線簡繁，避免用二手譯文
- **章節書新章節**：`dirNeedsWork()` 比對最大章節編號，修正新章被「已完成」擋掉的問題
- **`clean` 納入 stamp**：切換「翻譯時一併重新排版」不再誤用舊快取

### 介面

- 目標語言改回一般 radio 子選單；標點設定移入「翻譯設定」
- 所有翻譯（含離線簡繁）都會顯示進度視窗，可「後台運行」或「取消」
- 「快取與備份」分為「保留」與「清除」；無備份時不顯示「清除：原文備份」，逐語言清除
- 「保留：其他語言快取」關閉時，只保留當前語言成品（逐段 jsonl 保留）

### 安裝

```sh
unzip translate.koplugin-v0.2.2.zip -d /Volumes/Kindle/koreader/plugins/
```
完全退出並重開 KOReader。設定沿用 `translate.cfg`。
