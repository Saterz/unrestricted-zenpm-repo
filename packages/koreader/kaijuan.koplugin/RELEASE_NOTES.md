# v1.8.3 · 2027-01-02

## 開卷文獻庫外掛（kaijuan.koplugin）

### 安裝方式 / Installation
1. 下載下方 **`kaijuan.koplugin.zip`** 並解壓縮。
2. 將整個 `kaijuan.koplugin/` 資料夾複製到設備的 KOReader `plugins/` 目錄：
   - **Kindle**：`koreader/plugins/kaijuan.koplugin/`
   - **Kobo**：`.adds/koreader/plugins/kaijuan.koplugin/`
   - **Android**：`/sdcard/koreader/plugins/kaijuan.koplugin/`
3. 重新啟動 KOReader，於 **搜尋 → 開卷文獻庫** 開啟外掛。

---

Download **`kaijuan.koplugin.zip`**, extract `kaijuan.koplugin/` into your KOReader `plugins/` folder, restart KOReader, and open **Search → 開卷文獻庫**.

# v1.8.2 · 2027-01-01

## kaijuan.koplugin v1.8.2

- 維基文庫的高密度目錄、分卷／作者選集與版本頁現在會顯示「逐篇瀏覽」或「選擇版本」，例如《唐詩三百首》可逐首匯出，《古文觀止》可逐篇／逐卷匯出。
- 已標示 `edition=yes` 的完整作品仍走整本 WS-Export；分類失敗或判斷模糊會退回「查看／下載整頁」。頁面結構分析快取 24 小時，包含 fork 子程序可共用的磁碟快取。
- 沿用 v1.8.1 的 10 分鐘搜尋結果快取、6 小時寶島書庫目錄快取與索引縮水保護。

## 安裝方式

下載下方 `kaijuan.koplugin.zip`、解壓後放入 KOReader 的 `plugins/`，重新啟動 KOReader，從「搜尋 → 開卷文獻庫」開啟。
