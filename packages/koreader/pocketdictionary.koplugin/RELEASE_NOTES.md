# v1.5.11 · 2027-01-02

## Pocket Dictionary — 隨身辭典（Standalone Offline Dictionary Plugin for KOReader）

### 下載版本 / Downloads
- **`pocketdictionary.koplugin.zip`**：輕量外掛本體（約 200 KB）。

### 教育部辭典直排顯示（KOReader TW）/ Vertical Layout for MOE Dictionaries
- 執行期自動偵測 `koreader-tw`／`koreader-tategumi` 的直排能力（原版 KOReader 透過快速預檢直接略過、零額外負擔並維持原本橫排與 UI 隱藏）。
- 僅套用於四部教育部中文辭典（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典），於結果頁頂部提供一鍵 **「直排／橫排」** 切換，並於「設定 → 中文查詢」提供排版選項（`zhdict_moe_layout`）。
- 支援韻母右側注音聲調（`ˊ ˇ ˋ` `<ruby>` 呈現與輕聲 `˙` 直立）、1–2 位數編號縱中橫（`text-combine-upright`）、分頁模式由右至左翻頁、底部分頁列／滑動／實體翻頁鍵，以及 `getLinkFromPosition(..., false)` 搭配 `getPageLinks(false)` 矩形命中的直排詞條連結跳查。
- 與主閱讀書完全隔離（不呼叫 `readDefaults()`／`setAsPreferredFontWithBias()`），建立失敗時自動無縫退回橫排 `ScrollHtmlWidget`。

### 教育部官方字典 / MOE Official Dictionaries
教育部國語辭典系列（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典）現在可**直接在外掛內的「管理字典 / Manage dictionaries」介面一鍵下載安裝**，無需再下載大型整合壓縮檔。

如需離線手動安裝，請至獨立字典發布頁下載各字典 ZIP（內含 `MOE_USAGE_INSTRUCTIONS.odt`）並解壓縮至 KOReader 的 `data/dict/` 目錄：
- <https://github.com/aminztw/pocketdictionary.koplugin/releases/tag/dicts-latest>

### 原生閱讀器字典整合 / Native E-Reader Dictionary Integration
- **Kobo（Nickel）**：可於「管理字典 → 下載中文」一鍵下載官方 Kobo 原生格式字典並安裝至 `.kobo/custom-dict/dicthtml-TW.zip`（免改設定檔、免補丁；於 Kobo 原生介面顯示為「客製化／TW」，並可切換 `dicthtml-zh.zip` 或 `dicthtml-zh-TW.zip`），另針對 Kobo 離線狀態加入 Wi-Fi 防呆提示，避免冷啟動 Wi-Fi 導致重開機。含注音的字典會使用 Kobo `fonts/` 內的 Noto Sans CJK TC；若 KOReader TW 內建字型可用，安裝時會嘗試複製，失敗也不會阻擋字典安裝。
- **BOOX / HyRead（Android）**：可將已安裝的 StarDict 字典（含教育部中文與多語字典）一鍵匯出至閱讀器原生字典資料夾（BOOX `/storage/emulated/0/dicts`、HyRead `/storage/emulated/0/Dict` 或自訂路徑），並支援展開 `.dict.dz` 以提升 HyRead 相容性。
- 下載、複製或刪除字典後會即時刷新 KOReader 原生「管理字典」快取。

### 外掛線上更新 / Built-in Plugin Self-Updater
- 新增獨立版外掛自我更新功能：於右上角更多選單（`⋯`）點選 **「檢查外掛更新 / Check for plugin updates」**，透過 HTTPS 讀取 `plugin-manifest.json` 檢查新版並自動比對 SHA-256 校驗碼與所有 `.lua` 檔案語法（`loadfile()`）。
- 採用同磁碟區原子置換更新與自動回滾機制，更新過程保留 `dicts/` 字典資料夾；沿用 Kobo 離線狀態 Wi-Fi 防呆提示，若偵測到目前為 KOReader TW 內建版則會先顯示提醒。

### 安裝方式 / Installation
1. 下載上方 `pocketdictionary.koplugin.zip` 並解壓縮。
2. 將整個 `pocketdictionary.koplugin/` 資料夾複製到設備的 KOReader `plugins/` 目錄：
   - **Kindle**：`koreader/plugins/pocketdictionary.koplugin/`
   - **Kobo**：`.adds/koreader/plugins/pocketdictionary.koplugin/`
   - **Android**：`/sdcard/koreader/plugins/pocketdictionary.koplugin/`
3. 重新啟動 KOReader，即可從 **🔍 搜尋 → 隨身辭典**、閱讀反白選單或綁定手勢開啟獨立全螢幕離線隨身辭典，並於外掛內下載所需教育部字典。

**從舊版升級**：先移除或改名舊的 `zhdict.koplugin/`，再安裝 `pocketdictionary.koplugin/`；原有 `zhdict_*` 設定、歷史與收藏會保留。

---

教育部字典內文著作權屬中華民國教育部所有，採創用CC 姓名標示－禁止改作 臺灣3.0版（CC BY-ND 3.0 TW）釋出；各字典附完整官方使用說明。詳細版本、授權與來源請見 `DICTIONARY_CREDITS.md`。

# v1.5.10 · 2027-01-01

## Pocket Dictionary — 隨身辭典（Standalone Offline Dictionary Plugin for KOReader）

### 下載版本 / Downloads
- **`pocketdictionary.koplugin.zip`**：輕量外掛本體（約 200 KB）。

### 教育部辭典直排顯示（KOReader TW）/ Vertical Layout for MOE Dictionaries
- 執行期自動偵測 `koreader-tw`／`koreader-tategumi` 的直排能力（原版 KOReader 透過快速預檢直接略過、零額外負擔並維持原本橫排與 UI 隱藏）。
- 僅套用於四部教育部中文辭典（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典），於結果頁頂部提供一鍵 **「直排／橫排」** 切換，並於「設定 → 中文查詢」提供排版選項（`zhdict_moe_layout`）。
- 支援韻母右側注音聲調（`ˊ ˇ ˋ` `<ruby>` 呈現與輕聲 `˙` 直立）、1–2 位數編號縱中橫（`text-combine-upright`）、分頁模式由右至左翻頁、底部分頁列／滑動／實體翻頁鍵，以及 `getLinkFromPosition(..., false)` 搭配 `getPageLinks(false)` 矩形命中的直排詞條連結跳查。
- 與主閱讀書完全隔離（不呼叫 `readDefaults()`／`setAsPreferredFontWithBias()`），建立失敗時自動無縫退回橫排 `ScrollHtmlWidget`。

### 教育部官方字典 / MOE Official Dictionaries
教育部國語辭典系列（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典）現在可**直接在外掛內的「管理字典 / Manage dictionaries」介面一鍵下載安裝**，無需再下載大型整合壓縮檔。

如需離線手動安裝，請至獨立字典發布頁下載各字典 ZIP（內含 `MOE_USAGE_INSTRUCTIONS.odt`）並解壓縮至 KOReader 的 `data/dict/` 目錄：
- <https://github.com/aminztw/pocketdictionary.koplugin/releases/tag/dicts-latest>

### 原生閱讀器字典整合 / Native E-Reader Dictionary Integration
- **Kobo（Nickel）**：可於「管理字典 → 下載中文」一鍵下載官方 Kobo 原生格式字典並安裝至 `.kobo/custom-dict/dicthtml-TW.zip`（免改設定檔、免補丁；於 Kobo 原生介面顯示為「客製化／TW」，並可切換 `dicthtml-zh.zip` 或 `dicthtml-zh-TW.zip`），另針對 Kobo 離線狀態加入 Wi-Fi 防呆提示，避免冷啟動 Wi-Fi 導致重開機。
- **BOOX / HyRead（Android）**：可將已安裝的 StarDict 字典（含教育部中文與多語字典）一鍵匯出至閱讀器原生字典資料夾（BOOX `/storage/emulated/0/dicts`、HyRead `/storage/emulated/0/Dict` 或自訂路徑），並支援展開 `.dict.dz` 以提升 HyRead 相容性。
- 下載、複製或刪除字典後會即時刷新 KOReader 原生「管理字典」快取。

### 外掛線上更新 / Built-in Plugin Self-Updater
- 新增獨立版外掛自我更新功能：於右上角更多選單（`⋯`）點選 **「檢查外掛更新 / Check for plugin updates」**，透過 HTTPS 讀取 `plugin-manifest.json` 檢查新版並自動比對 SHA-256 校驗碼與所有 `.lua` 檔案語法（`loadfile()`）。
- 採用同磁碟區原子置換更新與自動回滾機制，更新過程保留 `dicts/` 字典資料夾；沿用 Kobo 離線狀態 Wi-Fi 防呆提示，若偵測到目前為 KOReader TW 內建版則會先顯示提醒。

### 安裝方式 / Installation
1. 下載上方 `pocketdictionary.koplugin.zip` 並解壓縮。
2. 將整個 `pocketdictionary.koplugin/` 資料夾複製到設備的 KOReader `plugins/` 目錄：
   - **Kindle**：`koreader/plugins/pocketdictionary.koplugin/`
   - **Kobo**：`.adds/koreader/plugins/pocketdictionary.koplugin/`
   - **Android**：`/sdcard/koreader/plugins/pocketdictionary.koplugin/`
3. 重新啟動 KOReader，即可從 **🔍 搜尋 → 隨身辭典**、閱讀反白選單或綁定手勢開啟獨立全螢幕離線隨身辭典，並於外掛內下載所需教育部字典。

**從舊版升級**：先移除或改名舊的 `zhdict.koplugin/`，再安裝 `pocketdictionary.koplugin/`；原有 `zhdict_*` 設定、歷史與收藏會保留。

---

教育部字典內文著作權屬中華民國教育部所有，採創用CC 姓名標示－禁止改作 臺灣3.0版（CC BY-ND 3.0 TW）釋出；各字典附完整官方使用說明。詳細版本、授權與來源請見 `DICTIONARY_CREDITS.md`。

# v1.5.9 · 2027-01-01

## Pocket Dictionary — 隨身辭典（Standalone Offline Dictionary Plugin for KOReader）

### 下載版本 / Downloads
- **`pocketdictionary.koplugin.zip`**：輕量外掛本體（約 200 KB）。

### 教育部辭典直排顯示（KOReader TW）/ Vertical Layout for MOE Dictionaries
- 執行期自動偵測 `koreader-tw`／`koreader-tategumi` 的直排能力（原版 KOReader 透過快速預檢直接略過、零額外負擔並維持原本橫排與 UI 隱藏）。
- 僅套用於四部教育部中文辭典（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典），於結果頁頂部提供一鍵 **「直排／橫排」** 切換，並於「設定 → 中文查詢」提供排版選項（`zhdict_moe_layout`）。
- 支援韻母右側注音聲調（`ˊ ˇ ˋ` `<ruby>` 呈現與輕聲 `˙` 直立）、1–2 位數編號縱中橫（`text-combine-upright`）、分頁模式由右至左翻頁、底部分頁列／滑動／實體翻頁鍵，以及 `getLinkFromPosition(..., false)` 搭配 `getPageLinks(false)` 矩形命中的直排詞條連結跳查。
- 與主閱讀書完全隔離（不呼叫 `readDefaults()`／`setAsPreferredFontWithBias()`），建立失敗時自動無縫退回橫排 `ScrollHtmlWidget`。

### 教育部官方字典 / MOE Official Dictionaries
教育部國語辭典系列（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典）現在可**直接在外掛內的「管理字典 / Manage dictionaries」介面一鍵下載安裝**，無需再下載大型整合壓縮檔。

如需離線手動安裝，請至獨立字典發布頁下載各字典 ZIP（內含 `MOE_USAGE_INSTRUCTIONS.odt`）並解壓縮至 KOReader 的 `data/dict/` 目錄：
- <https://github.com/aminztw/pocketdictionary.koplugin/releases/tag/dicts-latest>

### 原生閱讀器字典整合 / Native E-Reader Dictionary Integration
- **Kobo（Nickel）**：可於「管理字典 → 下載中文」一鍵下載官方 Kobo 原生格式字典並安裝至 `.kobo/custom-dict/dicthtml-TW.zip`（免改設定檔、免補丁；於 Kobo 原生介面顯示為「客製化／TW」，並可切換 `dicthtml-zh.zip` 或 `dicthtml-zh-TW.zip`），另針對 Kobo 離線狀態加入 Wi-Fi 防呆提示，避免冷啟動 Wi-Fi 導致重開機。
- **BOOX / HyRead（Android）**：可將已安裝的 StarDict 字典（含教育部中文與多語字典）一鍵匯出至閱讀器原生字典資料夾（BOOX `/storage/emulated/0/dicts`、HyRead `/storage/emulated/0/Dict` 或自訂路徑），並支援展開 `.dict.dz` 以提升 HyRead 相容性。
- 下載、複製或刪除字典後會即時刷新 KOReader 原生「管理字典」快取。

### 外掛線上更新 / Built-in Plugin Self-Updater
- 新增獨立版外掛自我更新功能：於右上角更多選單（`⋯`）點選 **「檢查外掛更新 / Check for plugin updates」**，透過 HTTPS 讀取 `plugin-manifest.json` 檢查新版並自動比對 SHA-256 校驗碼與所有 `.lua` 檔案語法（`loadfile()`）。
- 採用同磁碟區原子置換更新與自動回滾機制，更新過程保留 `dicts/` 字典資料夾；沿用 Kobo 離線狀態 Wi-Fi 防呆提示，若偵測到目前為 KOReader TW 內建版則會先顯示提醒。

### 安裝方式 / Installation
1. 下載上方 `pocketdictionary.koplugin.zip` 並解壓縮。
2. 將整個 `pocketdictionary.koplugin/` 資料夾複製到設備的 KOReader `plugins/` 目錄：
   - **Kindle**：`koreader/plugins/pocketdictionary.koplugin/`
   - **Kobo**：`.adds/koreader/plugins/pocketdictionary.koplugin/`
   - **Android**：`/sdcard/koreader/plugins/pocketdictionary.koplugin/`
3. 重新啟動 KOReader，即可從 **🔍 搜尋 → 隨身辭典**、閱讀反白選單或綁定手勢開啟獨立全螢幕離線隨身辭典，並於外掛內下載所需教育部字典。

**從舊版升級**：先移除或改名舊的 `zhdict.koplugin/`，再安裝 `pocketdictionary.koplugin/`；原有 `zhdict_*` 設定、歷史與收藏會保留。

---

教育部字典內文著作權屬中華民國教育部所有，採創用CC 姓名標示－禁止改作 臺灣3.0版（CC BY-ND 3.0 TW）釋出；各字典附完整官方使用說明。詳細版本、授權與來源請見 `DICTIONARY_CREDITS.md`。

# v1.5.8 · 2027-01-01

## Pocket Dictionary — 隨身辭典（Standalone Offline Dictionary Plugin for KOReader）

### 下載版本 / Downloads
- **`pocketdictionary.koplugin.zip`**：輕量外掛本體（約 200 KB）。

### 教育部辭典直排顯示（KOReader TW）/ Vertical Layout for MOE Dictionaries
- 執行期自動偵測 `koreader-tw`／`koreader-tategumi` 的直排能力（原版 KOReader 透過快速預檢直接略過、零額外負擔並維持原本橫排與 UI 隱藏）。
- 僅套用於四部教育部中文辭典（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典），於結果頁頂部提供一鍵 **「直排／橫排」** 切換，並於「設定 → 中文查詢」提供排版選項（`zhdict_moe_layout`）。
- 支援韻母右側注音聲調（`ˊ ˇ ˋ` `<ruby>` 呈現與輕聲 `˙` 直立）、1–2 位數編號縱中橫（`text-combine-upright`）、分頁模式由右至左翻頁、底部分頁列／滑動／實體翻頁鍵，以及 `getLinkFromPosition(..., false)` 搭配 `getPageLinks(false)` 矩形命中的直排詞條連結跳查。
- 與主閱讀書完全隔離（不呼叫 `readDefaults()`／`setAsPreferredFontWithBias()`），建立失敗時自動無縫退回橫排 `ScrollHtmlWidget`。

### 教育部官方字典 / MOE Official Dictionaries
教育部國語辭典系列（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典）現在可**直接在外掛內的「管理字典 / Manage dictionaries」介面一鍵下載安裝**，無需再下載大型整合壓縮檔。

如需離線手動安裝，請至獨立字典發布頁下載各字典 ZIP（內含 `MOE_USAGE_INSTRUCTIONS.odt`）並解壓縮至 KOReader 的 `data/dict/` 目錄：
- <https://github.com/aminztw/pocketdictionary.koplugin/releases/tag/dicts-latest>

### 原生閱讀器字典整合 / Native E-Reader Dictionary Integration
- **Kobo（Nickel）**：可於「管理字典 → 下載中文」一鍵下載官方 Kobo 原生格式字典並安裝至 `.kobo/custom-dict/dicthtml-TW.zip`（免改設定檔、免補丁；於 Kobo 原生介面顯示為「客製化／TW」，並可切換 `dicthtml-zh.zip` 或 `dicthtml-zh-TW.zip`），另針對 Kobo 離線狀態加入 Wi-Fi 防呆提示，避免冷啟動 Wi-Fi 導致重開機。
- **BOOX / HyRead（Android）**：可將已安裝的 StarDict 字典（含教育部中文與多語字典）一鍵匯出至閱讀器原生字典資料夾（BOOX `/storage/emulated/0/dicts`、HyRead `/storage/emulated/0/Dict` 或自訂路徑），並支援展開 `.dict.dz` 以提升 HyRead 相容性。
- 下載、複製或刪除字典後會即時刷新 KOReader 原生「管理字典」快取。

### 外掛線上更新 / Built-in Plugin Self-Updater
- 新增獨立版外掛自我更新功能：於右上角更多選單（`⋯`）點選 **「檢查外掛更新 / Check for plugin updates」**，透過 HTTPS 讀取 `plugin-manifest.json` 檢查新版並自動比對 SHA-256 校驗碼與所有 `.lua` 檔案語法（`loadfile()`）。
- 採用同磁碟區原子置換更新與自動回滾機制，更新過程保留 `dicts/` 字典資料夾；沿用 Kobo 離線狀態 Wi-Fi 防呆提示，若偵測到目前為 KOReader TW 內建版則會先顯示提醒。

### 安裝方式 / Installation
1. 下載上方 `pocketdictionary.koplugin.zip` 並解壓縮。
2. 將整個 `pocketdictionary.koplugin/` 資料夾複製到設備的 KOReader `plugins/` 目錄：
   - **Kindle**：`koreader/plugins/pocketdictionary.koplugin/`
   - **Kobo**：`.adds/koreader/plugins/pocketdictionary.koplugin/`
   - **Android**：`/sdcard/koreader/plugins/pocketdictionary.koplugin/`
3. 重新啟動 KOReader，即可從 **🔍 搜尋 → 隨身辭典**、閱讀反白選單或綁定手勢開啟獨立全螢幕離線隨身辭典，並於外掛內下載所需教育部字典。

**從舊版升級**：先移除或改名舊的 `zhdict.koplugin/`，再安裝 `pocketdictionary.koplugin/`；原有 `zhdict_*` 設定、歷史與收藏會保留。

---

教育部字典內文著作權屬中華民國教育部所有，採創用CC 姓名標示－禁止改作 臺灣3.0版（CC BY-ND 3.0 TW）釋出；各字典附完整官方使用說明。詳細版本、授權與來源請見 `DICTIONARY_CREDITS.md`。

# v1.5.7 · 2027-01-01

## Pocket Dictionary — 隨身辭典（Standalone Offline Dictionary Plugin for KOReader）

### 下載版本 / Downloads
- **`pocketdictionary.koplugin.zip`**：輕量外掛本體（約 200 KB）。

### 教育部辭典直排顯示（KOReader TW）/ Vertical Layout for MOE Dictionaries
- 執行期自動偵測 `koreader-tw`／`koreader-tategumi` 的直排能力（原版 KOReader 透過快速預檢直接略過、零額外負擔並維持原本橫排與 UI 隱藏）。
- 僅套用於四部教育部中文辭典（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典），於結果頁頂部提供一鍵 **「直排／橫排」** 切換，並於「設定 → 中文查詢」提供排版選項（`zhdict_moe_layout`）。
- 支援韻母右側注音聲調（`ˊ ˇ ˋ` `<ruby>` 呈現與輕聲 `˙` 直立）、1–2 位數編號縱中橫（`text-combine-upright`）、分頁模式由右至左翻頁、底部分頁列／滑動／實體翻頁鍵，以及 `getLinkFromPosition(..., false)` 搭配 `getPageLinks(false)` 矩形命中的直排詞條連結跳查。
- 與主閱讀書完全隔離（不呼叫 `readDefaults()`／`setAsPreferredFontWithBias()`），建立失敗時自動無縫退回橫排 `ScrollHtmlWidget`。

### 教育部官方字典 / MOE Official Dictionaries
教育部國語辭典系列（重編國語辭典修訂本／萌典、國語辭典簡編本、成語典、國語小字典）現在可**直接在外掛內的「管理字典 / Manage dictionaries」介面一鍵下載安裝**，無需再下載大型整合壓縮檔。

如需離線手動安裝，請至獨立字典發布頁下載各字典 ZIP（內含 `MOE_USAGE_INSTRUCTIONS.odt`）並解壓縮至 KOReader 的 `data/dict/` 目錄：
- <https://github.com/aminztw/pocketdictionary.koplugin/releases/tag/dicts-latest>

### 原生閱讀器字典整合 / Native E-Reader Dictionary Integration
- **Kobo（Nickel）**：可於「管理字典 → 下載中文」一鍵下載官方 Kobo 原生格式字典並安裝至 `.kobo/custom-dict/dicthtml-TW.zip`（免改設定檔、免補丁；於 Kobo 原生介面顯示為「客製化／TW」，並可切換 `dicthtml-zh.zip` 或 `dicthtml-zh-TW.zip`），另針對 Kobo 離線狀態加入 Wi-Fi 防呆提示，避免冷啟動 Wi-Fi 導致重開機。
- **BOOX / HyRead（Android）**：可將已安裝的 StarDict 字典（含教育部中文與多語字典）一鍵匯出至閱讀器原生字典資料夾（BOOX `/storage/emulated/0/dicts`、HyRead `/storage/emulated/0/Dict` 或自訂路徑），並支援展開 `.dict.dz` 以提升 HyRead 相容性。
- 下載、複製或刪除字典後會即時刷新 KOReader 原生「管理字典」快取。

### 外掛線上更新 / Built-in Plugin Self-Updater
- 新增獨立版外掛自我更新功能：於右上角更多選單（`⋯`）點選 **「檢查外掛更新 / Check for plugin updates」**，透過 HTTPS 讀取 `plugin-manifest.json` 檢查新版並自動比對 SHA-256 校驗碼與所有 `.lua` 檔案語法（`loadfile()`）。
- 採用同磁碟區原子置換更新與自動回滾機制，更新過程保留 `dicts/` 字典資料夾；沿用 Kobo 離線狀態 Wi-Fi 防呆提示，若偵測到目前為 KOReader TW 內建版則會先顯示提醒。

### 安裝方式 / Installation
1. 下載上方 `pocketdictionary.koplugin.zip` 並解壓縮。
2. 將整個 `pocketdictionary.koplugin/` 資料夾複製到設備的 KOReader `plugins/` 目錄：
   - **Kindle**：`koreader/plugins/pocketdictionary.koplugin/`
   - **Kobo**：`.adds/koreader/plugins/pocketdictionary.koplugin/`
   - **Android**：`/sdcard/koreader/plugins/pocketdictionary.koplugin/`
3. 重新啟動 KOReader，即可從 **🔍 搜尋 → 隨身辭典**、閱讀反白選單或綁定手勢開啟獨立全螢幕離線隨身辭典，並於外掛內下載所需教育部字典。

**從舊版升級**：先移除或改名舊的 `zhdict.koplugin/`，再安裝 `pocketdictionary.koplugin/`；原有 `zhdict_*` 設定、歷史與收藏會保留。

---

教育部字典內文著作權屬中華民國教育部所有，採創用CC 姓名標示－禁止改作 臺灣3.0版（CC BY-ND 3.0 TW）釋出；各字典附完整官方使用說明。詳細版本、授權與來源請見 `DICTIONARY_CREDITS.md`。
