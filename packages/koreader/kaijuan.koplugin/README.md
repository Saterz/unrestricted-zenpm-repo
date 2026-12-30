<div align="center">

# kaijuan.koplugin — 開卷文獻庫

在 Kindle、Kobo 或 Android 上連 Wi-Fi 直接搜尋、逛書架與下載免費合法中文電子書。

[![Release](https://img.shields.io/github/v/release/aminztw/kaijuan.koplugin?label=Release&style=flat-square&color=2f363d)](https://github.com/aminztw/kaijuan.koplugin/releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-Kindle%20%7C%20Kobo%20%7C%20Android-586069?style=flat-square)](#快速安裝)
[![License](https://img.shields.io/badge/License-MIT-586069?style=flat-square)](LICENSE)

[⬇️ 下載最新版](https://github.com/aminztw/kaijuan.koplugin/releases/latest/download/kaijuan.koplugin.zip) · [🚀 快速安裝](#快速安裝) · [⭐ 核心特色](#核心特色) · [📚 支援書源](#支援書源) · [❓ 常見問題](#常見問題) · [📝 更新紀錄](CHANGELOG.md) · [🛠️ 開發說明](DEVELOPMENT.md) · [🌐 English](README.en.md)

</div>

---

| <img src="docs/screenshots/home.png" width="240" alt="開卷文獻庫找書首頁實機截圖" /> | <img src="docs/screenshots/browse.png" width="240" alt="開卷文獻庫逛書架實機截圖" /> | <img src="docs/screenshots/search.png" width="240" alt="開卷文獻庫跨書源搜尋結果實機截圖" /> |
| :---: | :---: | :---: |
| **找書首頁**<br />開卷文獻庫與一鍵試搜 | **逛書架**<br />臺灣政府書庫與全國法規置頂 | **跨書源搜尋**<br />書源篩選與古蹟文資導覽 |
| <img src="docs/screenshots/datagov.png" width="240" alt="臺灣政府書庫分類實機截圖" /> | <img src="docs/screenshots/wikisource.png" width="240" alt="維基文庫書架實機截圖" /> | <img src="docs/screenshots/gutenberg.png" width="240" alt="古騰堡中文書庫實機截圖" /> |
| **臺灣政府書庫**<br />五大精選與探索全臺官方書刊 | **維基文庫書架**<br />古典名著、儒道與中醫典籍 | **古騰堡中文書庫**<br />公領域經典中文書即點下載 |

<a id="核心特色"></a>
## ⭐ 核心特色

- **多款免費合法中文書源＋私人書庫**：內建 **臺灣政府書庫（`data.gov.tw`／`data.boch.gov.tw`）**、**全國法規資料庫（`law.moj.gov.tw`）**、**CBETA 中華電子佛典（`DILA-edu/CBETA-txt`）**、寶島書庫、維基文庫、古騰堡中文書庫與公開數位圖書館，也能連接自家 **Calibre／Calibre-Web／Kavita／Komga** OPDS 書庫。
- **繁簡雙向搜尋＋書架本地過濾**：查 `紅樓夢` 或 `红楼梦` 都會同時搜尋並去重；逛書架與搜尋結果可按右上「過濾」即時篩選標題、機關與古蹟建築類型，古蹟／歷史建築、法規大分類與政府書庫五大探索主題另提供電子紙**免打字快篩列**；已下載書目自動標記 `✓ 已下載`。
- **離線優先、按需喚醒 Wi-Fi**：飛航模式下仍可直接逛本地索引書架（政府書庫、法規、佛典、維基精選）與開啟已下載書籍；實際下載、更新索引或瀏覽純線上書源時才檢查網路。支援空間檢查、取消下載、一鍵「**立即閱讀**」與依書源自動分類子資料夾；原生相容 **Kobo 無 `curl` 環境**。
- **電子紙友善大字卡片與一鍵關閉**：白底黑字高對比排版，支援左右滑動與實體翻頁鍵；首頁右上角單一選單圖示（`☰`）整合使用說明、文獻庫設定、最近下載、檢查外掛更新與關閉文獻庫，任一子頁右上「**關閉**」可一鍵退出整個文獻庫。

<a id="快速安裝"></a>
## 🚀 快速安裝

> [!TIP]
> **[KOReader TW](https://github.com/aminztw/koreader-tw)** 已內建本外掛（**搜尋 → 開卷文獻庫**），免另外安裝。

1. 下載 **[kaijuan.koplugin.zip](https://github.com/aminztw/kaijuan.koplugin/releases/latest/download/kaijuan.koplugin.zip)**（或至 [Releases](https://github.com/aminztw/kaijuan.koplugin/releases/latest) 下載／`git clone`）並解壓縮。
2. 將 `kaijuan.koplugin/` 複製到對應位置：

   | 裝置 | 路徑 |
   | --- | --- |
   | **Kindle** | `koreader/plugins/kaijuan.koplugin/` |
   | **Kobo** | `.adds/koreader/plugins/kaijuan.koplugin/`（須顯示隱藏檔案） |
   | **Android** | `/sdcard/koreader/plugins/kaijuan.koplugin/` |

3. 重新啟動 KOReader，從 **搜尋 → 開卷文獻庫** 開啟（也可綁定手勢或 QuickMenu）。

<a id="支援書源"></a>
## 📚 支援書源

以下依「逛書架」預設順序排列：

| 書源名稱 | 內容特色 | 逛書架分類 | 支援格式 |
| --- | --- | --- | --- |
| **臺灣政府書庫**（[`data.gov.tw`](https://data.gov.tw/)／[`data.boch.gov.tw`](https://data.boch.gov.tw/)／[`data.taipei`](https://data.taipei/)） | 臺灣官方免費公開出版品、文資導覽與臺北市出版品（`OGDL-TW-1.0`／`CC`／`CC BY-NC` 顯名授權，`NC` 僅供個人非商業閱讀；排除法規條文類避免重疊） | 5 大精選：臺灣古蹟與文化資產、博物館與藝文特展、自然生態與專欄、原民與地方書刊、白皮書與政府年報；另含「探索全臺官方書刊」與「臺北市出版品書庫（《臺北文獻》、文史藝術、科普自然、城市生活）」 | PDF、離線潔淨 HTML（直橫排通用純 CSS 書封） |
| **開放博物館**（[`openmuseum.tw`](https://openmuseum.tw/)） | 中央研究院數位文化中心策展平臺（僅收錄 `PDM`／`CC0`／`OGDL-TW-1.0`／`CC BY`／`CC BY-SA`／`CC BY-NC`／`CC BY-NC-SA` 開放授權比例 ≥ 50% 之長文展示，單件受限展品自動略過，`NC` 僅供個人非商業閱讀） | **4 大類快篩**：歷史考古、藝術文化、自然科學、攝影生活（輕量索引免連線瀏覽，點擊時即時轉製離線閱讀檔） | 離線潔淨 HTML（直橫排通用純 CSS 書封、互動區塊純文字降級、誌謝與顯名頁尾） |
| **維基開放書庫**（[`Wikisource`](https://zh.wikisource.org/)／[`Wikivoyage`](https://zh.wikivoyage.org/)／[`Wikibooks`](https://zh.wikibooks.org/)／[`Wikipedia`](https://zh.wikipedia.org/)） | 表驅動整合四大維基站點（CC BY-SA 4.0）：古籍詩詞史書、城市景點攻略、開放教材、知識專題長文 | **維基文庫**（14 大古籍分類，EPUB 3 即時打包）；**維基導遊**（臺灣／日本熱門城市）；**維基教科書**（支援子頁面章節選單）；**維基百科**（精選專題長文）；書庫內支援跨 4 站限額搜尋 | EPUB 3、TXT（文庫）；離線潔淨 HTML（導遊／教科書／百科，檔名前綴防撞名） |
| **寶島書庫**（[`epub.tw`](https://www.epub.tw/)） | 台灣精選 CC 與公領域繁中電子書 | 依網站分類即時瀏覽 | EPUB（部分為外部頁面取得） |
| **古騰堡中文書庫**（[`Project Gutenberg`](https://www.gutenberg.org/)） | 國際公領域中文館藏（排除有聲書） | 直接翻頁瀏覽全部館藏 | EPUB、MOBI、TXT |
| **公開數位圖書館**（[`Internet Archive`](https://archive.org/)） | 免借閱公開中文書與古籍掃描本 | 熱門、文學、歷史、哲學、臺灣文獻 | EPUB、MOBI、PDF、DjVu、TXT、CBZ、CBR |
| **全國法規資料庫**（[`law.moj.gov.tw`](https://law.moj.gov.tw/)） | 中華民國現行有效法規（依《著作權法》第 9 條，自動剔除已廢止法規） | **憲法與法律**（六法體系，內建免連線瀏覽與搜尋）；**法規命令**（依主管機關分檔按需載入，每週自動同步） | 離線潔淨 HTML（逐行串流解析防 OOM、支援編／章／節目錄跳轉、直橫排通用純 CSS 書封） |
| **考選部歷屆試題**（[`moex.gov.tw`](https://wwwq.moex.gov.tw/exam/wFrmExamQandASearch.aspx)） | 考選部考畢試題查詢平臺（依《著作權法》第 9 條公有領域自由利用） | **3 大類**：高普初考與地特、公務人員特考、專技人員考試（支援免打字年度快篩、共同科目置頂、依 `u` 值比對自動快取更新） | PDF（試題／標準答案／更正答案，FAT32 安全檔名分夾儲存） |
| **CBETA 中華電子佛典**（[`DILA-edu/CBETA-txt`](https://github.com/DILA-edu/CBETA-txt)） | CBETA 非商業免費流通授權 | **精選常用經典**置頂＋般若、法華、淨土、禪宗、華嚴／寶積／涅槃、唯識／中觀與論、經集、阿含等部類（長經按卷下載） | 離線潔淨 HTML（逐行串流排版、支援卷／品目錄跳轉、直橫排通用純 CSS 書封） |

- **自訂私人 OPDS 書庫**：到 **我的書庫** 填入網址即可（必要時自動補 `/opds`），支援多層資料夾與選填帳號密碼。
- **三分頁與選單介面**：**找書**（搜尋／試搜／最近下載）、**逛書架**（免打字依分類找書；進入任意分類點右上「**☆ 常逛**」可收藏最多 8 個捷徑，並於逛書架頂端提供 **「★ 常逛分類」** 與 **「↺ 上次瀏覽」** 快速入口）、**我的書庫**（管理 OPDS）。首頁右上角點選單圖示（`☰`）可開啟 **使用說明**、**文獻庫設定**（含依書源自動分類子資料夾）、**最近下載**、**更新本地索引**、**檢查外掛更新** 與 **關閉開卷文獻庫**。
- **臺灣政府書庫進階自訂**：點進書架後可於右上「**自訂**」探索全臺官方書刊、一鍵「**★ 收藏**」或手動輸入 `data.gov.tw` 資料集編號新增至「**我的收藏與自訂**」。

> [!TIP]
> 臺灣政府書庫、全國法規與 CBETA 佛典索引支援離線瀏覽；若要取得最新書目，可點首頁右上角選單 **「更新本地索引」**。

<a id="常見問題"></a>
## ❓ 常見問題

<details>
<summary>裝好後找不到「開卷文獻庫」？</summary>

請確認路徑為 `plugins/kaijuan.koplugin/main.lua` 與 `_meta.lua`（第一層不要多包資料夾），再重啟 KOReader。
</details>

<details>
<summary>臺灣政府書庫的授權與 A4 PDF 閱讀體驗？</summary>

所有內建與探索項目皆採「**政府資料開放授權條款－第1版（OGDL-TW-1.0）**」，外掛會自動於書目與文章頁尾標示提供機關與授權來源。閱讀 A4 排版的政府 PDF 時，建議搭配 KOReader 內建的「**自動裁邊**」或「**頁面重排（Reflow）**」功能，閱讀會更舒適；文字型 HTML 文章（如故宮展覽、科博館故事、古蹟與歷史建築導覽）則可直接自由調整字級與行距。
</details>

<details>
<summary>Kobo 沒有內建 curl 可以正常逛書架與下載嗎？</summary>

可以。偵測到環境缺少 `curl` 或呼叫失敗時，外掛會自動切換至 KOReader 內建 LuaSec／HTTP 堆疊，並處理手動轉向、同源認證保護與串流寫入下載。
</details>

<details>
<summary>維基文庫下載比較慢可以取消嗎？</summary>

維基文庫會在按下下載時即時打包 EPUB 3，大部頭名著約需 10～60 秒（逾時上限 90 秒）。過程點螢幕或按任意鍵就能取消並清掉暫存檔。
</details>

<details>
<summary>為什麼寶島書庫部分書籍只顯示「查看」？</summary>

少數書目是連到外部平台（如 Kobo、Gumroad）取得，非直接 EPUB 連結；點進去可查看書介與取得網址，不會誤抓網頁檔。
</details>

<details>
<summary>下載過的書會重複下載嗎？</summary>

不會。資料夾內已有同書時會標示 `✓ 已下載` 並將按鈕改為「**閱讀**」，詳情頁也會優先顯示「**立即閱讀**」。
</details>

<details>
<summary>怎麼連接家裡的 Calibre／Kavita／Komga？</summary>

切到 **我的書庫 → ＋ 新增私人書庫（OPDS）**，填入網址（如 `http://192.168.1.10:8080/opds`）；無密碼時帳號密碼留空即可。
</details>

<details>
<summary>同時裝 KindleFetch 或其他外掛會衝突嗎？</summary>

不會。所有內部模組皆隔離在 `kaijuan.*` 命名空間下，不會覆寫其他外掛的同名模組。
</details>

## 🙏 致謝與授權

- 本外掛僅為 KOReader 中立客戶端，**不託管、不重製、不散布任何電子書本體**；僅於 GitHub 託管輕量開放資料索引（`data/datagov_index.json`、`data/cbeta_index.json`、`data/moj_law/`、`data/taipei_pub/`、`data/moex/`）與依 OGDL-TW-1.0 授權精簡拆分之文化資產導覽資料（`data/boch/`）。內容授權歸各原站台、提供機關與上傳者所有，請依所在地法規合理使用。
- 感謝 **政府資料開放平臺（data.gov.tw）**、**臺北市資料大平臺（data.taipei）**、**文化部文化資產局（data.boch.gov.tw）**、**法務部全國法規資料庫（law.moj.gov.tw）**、**考選部考畢試題查詢平臺（moex.gov.tw）**、**CBETA 中華電子佛典協會（DILA-edu/CBETA-txt）**、**寶島書庫（epub.tw）**、**維基文庫（Wikimedia）**、**Project Gutenberg**、**Internet Archive** 與 KOReader 社群。
- 技術架構、測試指令與發佈流程見 [`DEVELOPMENT.md`](DEVELOPMENT.md)，變更紀錄見 [`CHANGELOG.md`](CHANGELOG.md)，授權採 [`MIT License`](LICENSE)。
- <sub>命名小記：`kaijuan` 取自「開卷有益」，介面以「開卷文獻庫」呈現。</sub>
