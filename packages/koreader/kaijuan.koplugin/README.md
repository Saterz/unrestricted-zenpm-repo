<div align="center">

# 開卷文獻庫（kaijuan.koplugin）

**連上 Wi-Fi，把台灣多座免費書庫搬進閱讀器。**

不用開電腦、不用接線、不碰盜版網站。<br />
故宮特展、中研院開放博物館、全國法規、考選部歷屆試題、古籍佛典與自家 Calibre 書庫——<br />
**點一下，就排成一本乾淨好讀的離線電子書。**

[![Release](https://img.shields.io/github/v/release/aminztw/kaijuan.koplugin?label=Release&style=flat-square&color=2f363d)](https://github.com/aminztw/kaijuan.koplugin/releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-Kindle%20%7C%20Kobo%20%7C%20Android-586069?style=flat-square)](#快速安裝)
[![License](https://img.shields.io/badge/License-AGPL--3.0-586069?style=flat-square)](LICENSE)

[⬇️ 下載最新版](https://github.com/aminztw/kaijuan.koplugin/releases/latest/download/kaijuan.koplugin.zip) · [🚀 快速安裝](#快速安裝) · [📚 支援書源](#支援書源) · [❓ 常見問題](#常見問題) · [📝 更新紀錄](CHANGELOG.md) · [🛠️ 開發說明](DEVELOPMENT.md) · [🌐 English](README.en.md)

<br />

<img src="docs/screenshots/hero.png" width="880" alt="開卷文獻庫實機畫面：逛書架、開放博物館主題展示與純 CSS 直排離線書封" />

</div>

---

在閱讀器上想找下一本書，不該每次都先開電腦下載、再找傳輸線。**開卷文獻庫**專為電子紙打造，把台灣公開文化資產與世界公領域經典收進同一個書架，飛航模式也能隨時翻目錄。

## 一、免打字隨手逛：台灣專屬書庫 × 世界公領域館藏

在電子紙上打字麻煩，所以我們把**免打字逛書架**放在最前面。政府出版品、開放博物館、考選部近五年試題、六法與各機關法規命令、古典詩詞與 CBETA 佛典都有本地輕量索引，離線就能瀏覽；進入任何分類點右上角 **`☆ 常逛`** 可釘選最多 8 個捷徑，逛書架頂端還會記住 **`↺ 上次瀏覽`**。

| <img src="docs/screenshots/browse.png" width="220" alt="開卷文獻庫逛書架實機截圖" /> | <img src="docs/screenshots/datagov.png" width="220" alt="臺灣政府書庫分類實機截圖" /> | <img src="docs/screenshots/openmuseum.png" width="220" alt="開放博物館主題展示書架實機截圖" /> |
| :---: | :---: | :---: |
| **逛書架**<br />多座免費合法中文書源持續擴充 | **臺灣政府書庫**<br />故宮展覽、古蹟與地方書刊 | **開放博物館**<br />中研院特展與免打字分類快篩 |
| <img src="docs/screenshots/moex.png" width="220" alt="考選部歷屆試題年度快篩實機截圖" /> | <img src="docs/screenshots/wikisource.png" width="220" alt="維基開放書庫實機截圖" /> | <img src="docs/screenshots/gutenberg.png" width="220" alt="古騰堡中文書庫實機截圖" /> |
| **考選部歷屆試題**<br />免打字年度快篩、簡潔好讀 | **維基開放書庫**<br />古籍、導遊、教材與專題長文 | **古騰堡中文書庫**<br />公領域經典中文書即點下載 |

## 二、只記得書名？繁簡雙向，一次搜遍全館

查 `紅樓夢` 或 `红楼梦`，都會自動繁簡雙向比對並去除重複；結果頁上方提供**來源數量篩選膠囊**，還能按右上「過濾」即時篩選標題、機關與古蹟類型。相同關鍵字、書源與繁簡設定的搜尋會保留 10 分鐘，立即返回結果頁並省下重複請求；已抓過的書自動標記 `✓ 已下載`，點一下改為「立即閱讀」，不怕抓兩份。

維基文庫若偵測到《唐詩三百首》、古文選本或《史記》這類**目錄／版本頁**，會先提供「逐篇瀏覽」或「選擇版本」，不會把只有目錄連結的主頁誤當成整本 EPUB；完整書籍仍維持直接下載整本。判斷模糊或結構分析失敗時，仍可選「查看／下載整頁」退回原作頁。

| <img src="docs/screenshots/home.png" width="240" alt="開卷文獻庫找書首頁實機截圖" /> | <img src="docs/screenshots/search.png" width="240" alt="開卷文獻庫跨書源搜尋結果實機截圖" /> |
| :---: | :---: |
| **找書首頁**<br />一鍵試搜、最近下載與右上 `☰` 選單 | **跨書源搜尋**<br />繁簡雙向去重與即時來源篩選 |

## 三、沒有廣告網頁，只有純 CSS 書封與潔淨直排內文

下載展覽、法規或佛典時，開卷不會把一整坨雜亂網頁塞進你的閱讀器。外掛會即時清除腳本與側邊欄，將互動區塊轉成好讀條列，排成**直橫排通用的純 CSS 書封**與潔淨 HTML——進書頁就能自由調字級、切直排，並在頁尾清楚保留提供機關與授權來源。

| <img src="docs/screenshots/detail.png" width="220" alt="書籍詳情與授權標示實機截圖" /> | <img src="docs/screenshots/reader_cover.png" width="220" alt="直橫排通用純 CSS 離線書封實機截圖" /> | <img src="docs/screenshots/reader_body.png" width="220" alt="潔淨離線直排內文閱讀實機截圖" /> |
| :---: | :---: | :---: |
| **詳情與授權清楚標示**<br />來源機關、`OGDL-TW-1.0`／CC 一目了然 | **純 CSS 離線書封**<br />直橫排皆宜，像一本真正的書 | **潔淨直排內文**<br />無廣告、無雜訊、離線順暢閱讀 |

## 四、不只免費書庫，也能直連家裡的 Calibre／OPDS 書房

- **自訂私人 OPDS 書庫**：切到 **我的書庫** 填入網址即可（必要時自動補 `/opds`），支援多層資料夾與選填帳號密碼。
- **Kobo 免 `curl` 原生相容**：偵測缺少 `curl` 或失敗時，自動改用 KOReader 內建 LuaSec／HTTP 堆疊，並處理同源認證保護與串流寫入。
- **電子紙雙模式介面**：黑白機維持高對比純黑白；Kaleido 3 彩色電子紙自動啟用書源專屬色條與柔和狀態膠囊。
- **安心下載設計**：下載前檢查剩餘空間、點一下即可取消並清除暫存檔，支援依書源自動分類子資料夾；首頁右上角 `☰` 可隨時「更新本地索引」與「檢查外掛更新」。

---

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
## 📚 支援書源一覽

<details open>
<summary><b>展開／收合完整書源、授權與格式對照表（依「逛書架」預設順序排列，持續擴充中）</b></summary>

| 書源名稱 | 內容特色 | 逛書架分類 | 支援格式 |
| --- | --- | --- | --- |
| **臺灣政府書庫**（[`data.gov.tw`](https://data.gov.tw/)／[`data.boch.gov.tw`](https://data.boch.gov.tw/)／[`data.taipei`](https://data.taipei/)） | 臺灣官方免費公開出版品、文資導覽與臺北市出版品（`OGDL-TW-1.0`／`CC`／`CC BY-NC` 顯名授權，`NC` 僅供個人非商業閱讀；排除法規條文類避免重疊） | 5 大精選：臺灣古蹟與文化資產、博物館與藝文特展、自然生態與專欄、原民與地方書刊、白皮書與政府年報；另含「探索全臺官方書刊」與「臺北市出版品書庫（《臺北文獻》、文史藝術、科普自然、城市生活）」 | PDF、離線潔淨 HTML（直橫排通用純 CSS 書封） |
| **開放博物館**（[`openmuseum.tw`](https://openmuseum.tw/)） | 中央研究院數位文化中心策展平臺（僅收錄 `PDM`／`CC0`／`OGDL-TW-1.0`／`CC BY`／`CC BY-SA`／`CC BY-NC`／`CC BY-NC-SA` 開放授權比例 ≥ 50% 之長文展示，單件受限展品自動略過，`NC` 僅供個人非商業閱讀） | **4 大類快篩**：歷史考古、藝術文化、自然科學、攝影生活（輕量索引免連線瀏覽，點擊時即時轉製離線閱讀檔） | 離線潔淨 HTML（直橫排通用純 CSS 書封、互動區塊純文字降級、誌謝與顯名頁尾） |
| **國家文化記憶庫**（[`tcmb.culture.tw`](https://tcmb.culture.tw/)） | 文化部官方開放資料 API（嚴格排除 `ND`／僅限瀏覽／權利不明，僅收錄 `OGDL-TW-1.0`／`CC0`／`PDM`／`CC BY`／`CC BY-SA`／`CC BY-NC`／`CC BY-NC-SA` 條目，`NC` 僅供個人非商業閱讀） | **9 大官方主題**：藝術人文、民俗宗教、空間遷徙、人物團體、社會政治、多元族群、產業經濟、生態環境與其他（支援主題離線搜尋與分頁） | 離線潔淨 HTML（單篇與置頂分頁精選合輯含目錄，保留典藏機關、授權與原始網址） |
| **維基開放書庫**（[`Wikisource`](https://zh.wikisource.org/)／[`Wikivoyage`](https://zh.wikivoyage.org/)／[`Wikibooks`](https://zh.wikibooks.org/)／[`Wikipedia`](https://zh.wikipedia.org/)） | 表驅動整合四大維基站點（CC BY-SA 4.0）：古籍詩詞史書、城市景點攻略、開放教材、知識專題長文 | **維基文庫**（14 大古籍分類，EPUB 3 即時打包）；**維基導遊**（臺灣／日本熱門城市）；**維基教科書**（支援子頁面章節選單）；**維基百科**（精選專題長文）；書庫內支援跨 4 站限額搜尋 | EPUB 3、TXT（文庫）；離線潔淨 HTML（導遊／教科書／百科，檔名前綴防撞名） |
| **寶島書庫**（[`epub.tw`](https://www.epub.tw/)） | 台灣精選 CC 與公領域繁中電子書 | 依網站分類即時瀏覽 | EPUB（部分為外部頁面取得） |
| **古騰堡中文書庫**（[`Project Gutenberg`](https://www.gutenberg.org/)） | 國際公領域中文館藏（排除有聲書） | 直接翻頁瀏覽全部館藏 | EPUB、MOBI、TXT |
| **公開數位圖書館**（[`Internet Archive`](https://archive.org/)） | 免借閱公開中文書與古籍掃描本 | 熱門、文學、歷史、哲學、臺灣文獻 | EPUB、MOBI、PDF、DjVu、TXT、CBZ、CBR |
| **全國法規資料庫**（[`law.moj.gov.tw`](https://law.moj.gov.tw/)） | 中華民國現行有效法規（依《著作權法》第 9 條，自動剔除已廢止法規） | **憲法與法律**（六法體系，內建免連線瀏覽與搜尋）；**法規命令**（依主管機關分檔按需載入，每週自動同步） | 離線潔淨 HTML（逐行串流解析防 OOM、支援編／章／節目錄跳轉、直橫排通用純 CSS 書封） |
| **考選部歷屆試題**（[`moex.gov.tw`](https://wwwq.moex.gov.tw/exam/wFrmExamQandASearch.aspx)） | 考選部考畢試題查詢平臺（依《著作權法》第 9 條公有領域自由利用） | **3 大類**：高普初考與地特、公務人員特考、專技人員考試（支援免打字年度快篩、共同科目置頂、依 `u` 值比對自動快取更新） | PDF（試題／標準答案／更正答案，FAT32 安全檔名分夾儲存） |
| **宗教經典書庫**（[`CBETA`](https://github.com/DILA-edu/CBETA-txt)／[`Wikisource`](https://zh.wikisource.org/)／[`QuranEnc.com`](https://quranenc.com/)） | 整合四大傳統開放授權經典：CBETA 非商業免費流通、1919 和合本與道教古籍公有領域（Wikisource CC BY-SA 4.0）、古蘭經 QuranEnc 原文（標示版本）＋早期公有領域漢譯本 | **佛教**（CBETA 精選 28 部核心佛典，長經按卷下載）；**道教**（正統道藏＋《道德經》《莊子》共 28 部）；**基督教**（常見 7 卷精選＋和合本全套 66 卷）；**伊斯蘭教**（全本 EPUB 與古譯本置頂直出＋全部 114 章按章閱讀） | 離線潔淨 HTML（純 CSS 書封、逐行串流排版、授權頁尾）、EPUB |

</details>

> [!TIP]
> 進入 **臺灣政府書庫** 後，點右上「**自訂**」可探索全臺官方書刊、一鍵「**★ 收藏**」或手動輸入 `data.gov.tw` 資料集編號。

<a id="常見問題"></a>
## ❓ 常見問題

<details>
<summary>裝好後找不到「開卷文獻庫」？</summary>

請確認路徑為 `plugins/kaijuan.koplugin/main.lua` 與 `_meta.lua`（第一層不要多包資料夾），再重啟 KOReader。
</details>

<details>
<summary>臺灣政府書庫的授權與 A4 PDF 閱讀體驗？</summary>

所有內建與探索項目皆採「**政府資料開放授權條款－第1版（OGDL-TW-1.0）**」或相容開放授權，外掛會自動於書目與文章頁尾標示提供機關與授權來源。閱讀 A4 排版的政府 PDF 時，建議搭配 KOReader 內建的「**自動裁邊**」或「**頁面重排（Reflow）**」功能；文字型 HTML 文章則可直接自由調整字級與行距。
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
<summary>相同搜尋為什麼沒有重新查詢？</summary>

為減少網路等待與政府／維基來源請求，同一關鍵字、啟用書源與繁簡設定會在 10 分鐘內重用完整結果。條件改變、超過 10 分鐘，或從首頁右上選單「**更新本地索引**」後都會重新查詢；含書源錯誤的結果不會快取。
</details>

<details>
<summary>維基選集只會顯示目錄，能直接讀每一篇嗎？</summary>

可以。開卷會依頁面結構判斷高密度分篇清單或版本頁，提供「逐篇瀏覽／選擇版本」；例如《唐詩三百首》可逐首下載、《古文觀止》可逐卷／逐篇匯出。已標示 `edition=yes` 的完整書仍直接下載整本，任何判斷失敗都可退回原頁下載。
</details>

<details>
<summary>怎麼連接家裡的 Calibre／Kavita／Komga？</summary>

切到 **我的書庫 → ＋ 新增私人書庫（OPDS）**，填入網址（如 `http://192.168.1.10:8080/opds`）；無密碼時帳號密碼留空即可。
</details>

<details>
<summary>同時裝 KindleFetch 或其他外掛會衝突嗎？</summary>

不會。所有內部模組皆隔離在 `kaijuan.*` 命名空間下，不會覆寫其他外掛的同名模組。
</details>

---

<p align="center">
  <em>好的書架不該需要教學——點開、挑一本、安靜地讀下去。</em>
</p>

## 🧭 KOReader TW 繁中閱讀外掛家族

| 專案 | 特色 |
| --- | --- |
| **[KOReader TW](https://github.com/aminztw/koreader-tw)** | 繁中直排、彩機優化、預載以下四支外掛 |
| **開卷文獻庫**（本外掛） | 連 Wi-Fi 逛台灣公開書庫與自家 OPDS，一鍵排成離線電子書 |
| **[隨身辭典](https://github.com/aminztw/pocketdictionary.koplugin)** | 教育部四部辭典、直排萌典、繁簡互通與原生書櫃同步 |
| **[繁中字型管理](https://github.com/aminztw/tcfontman.koplugin)** | 免費開源正文、簡轉繁、全字庫 Ext-B 與注音字型一鍵安裝 |
| **[離線注音鍵盤](https://github.com/aminztw/bopomofo.koplugin)** | 17 萬筆詞庫大千注音、低閃爍局部更新與即時繁簡切換 |

## 🙏 致謝與授權

- 中立 KOReader 客戶端——**不託管、重製或散布任何電子書本體**。GitHub 僅存放輕量開放資料索引（`data/datagov_index.json`、`data/openmuseum_index.json`、`data/cbeta_index.json`、`data/moj_law/`、`data/taipei_pub/`、`data/moex/`）與精簡文資分片（`data/boch/`）。各作品著作權皆屬原平臺、機關與上傳者。
- 感謝 **data.gov.tw**、**臺北市資料大平臺（`data.taipei`）**、**文化部文資局（`data.boch.gov.tw`）**、**文化部國家文化記憶庫（`tcmb.culture.tw`）**、**中研院開放博物館（`openmuseum.tw`）**、**全國法規資料庫（`law.moj.gov.tw`）**、**考選部考畢試題查詢平臺（`moex.gov.tw`）**、**CBETA（`DILA-edu/CBETA-txt`）**、**epub.tw**、**Wikimedia**、**Project Gutenberg**、**Internet Archive** 與 KOReader 社群。
- 架構、測試與打包見 [`DEVELOPMENT.md`](DEVELOPMENT.md) · 更新紀錄見 [`CHANGELOG.md`](CHANGELOG.md) · 外掛程式碼採 **GNU AGPLv3** 授權（[`LICENSE`](LICENSE)）；`data/` 輕量索引與下載書檔依各書源原始授權（OGDL-TW-1.0、CC、公有領域、CBETA 等）分開適用。
- <sub>命名小記：`kaijuan` 取自「開卷有益」，外掛介面顯示「開卷文獻庫」。</sub>
