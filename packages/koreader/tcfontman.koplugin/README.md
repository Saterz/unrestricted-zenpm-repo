<div align="center">

# 繁中字型管理（tcfontman.koplugin）

**換一套字，像換一種紙張——連上 Wi-Fi，把字體書房裝進閱讀器。**

不用接線、不用四處翻找下載連結，更不必重複佔掉雙倍空間。<br />
免費開源繁中正文、免改書檔簡轉繁、國發會全字庫正字與親子注音字型，<br />
**在閱讀器裡直接挑選、即時試讀、一鍵裝進書櫃。**

[![Release](https://img.shields.io/github/v/release/aminztw/tcfontman.koplugin?label=Release&style=flat-square&color=2f363d)](https://github.com/aminztw/tcfontman.koplugin/releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-Kindle%20%7C%20Kobo%20%7C%20Android-586069?style=flat-square)](#快速安裝)
[![License](https://img.shields.io/badge/License-AGPL--3.0-586069?style=flat-square)](LICENSE)

[⬇️ 下載最新版](https://github.com/aminztw/tcfontman.koplugin/releases/latest/download/tcfontman.koplugin.zip) · [🚀 快速安裝](#快速安裝) · [🧭 選字指南](#quick-pick) · [📚 收錄字型](#fonts) · [❓ 常見問題](#常見問題) · [📝 更新紀錄](CHANGELOG.md) · [🛠️ 開發說明](DEVELOPMENT.md) · [🌐 English](#english)

<br />

<img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/hero.png" width="880" alt="繁中字型管理實機畫面：主畫面大字卡片、白鷺楷即時試讀與全字庫正楷體 Ext-B 補字包" />

</div>

---

挑選字型本來是件享受的事，不該每次都得先用電腦找載點、解壓縮、接傳輸線、再把幾十 MB 的字檔塞進隱藏資料夾。**繁中字型管理**把免費開源字型整理成一座安靜清爽的字體選物店——外掛本身不夾帶任何字型檔，點安裝才直接從原作者 GitHub 或政府開放資料抓取並驗證完整度。

## 一、連 Wi-Fi 挑選、裝完當場試讀

大字高對比卡片專為電子紙設計，6 吋螢幕一頁就能看清 3 款字型。點進詳情頁會清楚說明風格血統、搭配建議與授權來源；裝完不用先切回書裡，**當場就能用新字型試讀預覽**。

| <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/home.png" width="220" alt="主畫面大字卡片實機截圖" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/detail.png" width="220" alt="詳情頁即時試讀預覽實機截圖" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/guide.png" width="220" alt="內建使用指南實機截圖" /> |
| :---: | :---: | :---: |
| **大字分類卡片**<br />精選／簡轉繁／純繁體一鍵篩選 | **裝完當場試讀**<br />版本、大小與搭配建議一目了然 | **圖解使用指南**<br />第一次使用也能照著輕鬆上手 |

## 二、六種閱讀氣質，實機書頁先看再裝

同一段文字，換一套字就換了一種呼吸節奏。以下皆為 HyRead Gaze Pro XC 實機排版樣張——無論長篇小說、輕鬆散文、古籍正字或親子共讀，都能先看質感再決定裝哪一套：

| <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/font-genryu.png" width="230" alt="源流明體實機書頁樣張" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/font-bailukai.png" width="230" alt="白鷺楷實機書頁樣張" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/font-iansui.png" width="230" alt="芫荽實機書頁樣張" /> |
| :---: | :---: | :---: |
| **源流明體（Medium）**<br />台灣紙本明體，長篇繁體小說首選 | **白鷺楷（Medium）**<br />紮實溫潤楷書，支援簡轉繁 | **芫荽（Regular）**<br />台灣硬筆楷體，日常清爽耐讀 |
| <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/font-chenyu.png" width="230" alt="辰宇落雁體實機書頁樣張" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/font-twkai.png" width="230" alt="全字庫正楷體實機書頁樣張" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/font-bpmf.png" width="230" alt="字嗨注音標楷實機書頁樣張" /> |
| **辰宇落雁體（v2.0）**<br />鋼筆手寫筆韻，適合散文與詩集 | **全字庫正楷體（TW-Kai）**<br />CNS 11643 官方正字與直排標點 | **字嗨注音標楷**<br />貼近課本標楷，親子共讀剛剛好 |

## 三、簡體書免改檔自動轉繁，古籍罕字也能一鍵補齊

遇到簡體電子書不必用電腦跑轉檔。套用簡轉繁字型後，書頁立刻轉成繁體中文：在已修復多字連寫排版問題的 **[KOReader TW](https://github.com/aminztw/koreader-tw)** 上，可放心選擇**台灣用語版（`-TW`）**自動轉換「軟體文件、滑鼠、影片、螢幕」等慣用詞；在原版 KOReader 上，詳情頁也貼心提供**穩定通用版（`-T`）**一鍵切換，不重疊、不缺字。

讀古籍、佛典或族譜碰到缺字方塊？在 **全字庫正宋體／正楷體** 詳情頁一鍵加裝 **Ext-B 補字包**，會自動設為 KOReader 備援字型（`fallback_font`），不蓋掉主字型、也不會把字型選單塞亂。

| <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/s2t-before.png" width="220" alt="簡體原文顯示對比截圖" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/s2t-after.png" width="220" alt="套用白鷺楷台灣用語版後實機截圖" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/cns_extb.png" width="220" alt="全字庫正楷體與 Ext-B 補字包詳情頁截圖" /> |
| :---: | :---: | :---: |
| **轉換前：簡體原文**<br />無需修改原書檔案 | **轉換後：台式繁中**<br />白鷺楷 `-TW`（KOReader TW 實測） | **Ext-B 古籍罕字補字包**<br />自動掛載備援字型，不覆蓋主字檔 |

## 四、共用原廠字型夾，設定清爽不佔兩份空間

預設與 **Kindle／Kobo 原廠書櫃共用字型資料夾**，原本就放過的同名字型也能自動接管、不重複佔空間；在內建芫荽等字型的 **Android 裝置（如 HyRead）** 上，則能一鍵切到 KOReader 專用資料夾避開撞名。全新全螢幕卡片設定頁整合**自動彩墨／僅黑白**主題、下載鏡像加速與遠端字型清單更新，下載前後皆會檢查剩餘空間與 SHA-256 完整度。

| <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/settings.png" width="240" alt="繁中字型管理全螢幕卡片式設定頁實機截圖" /> |
| :---: |
| **全螢幕卡片式設定頁**<br />安裝位置、彩墨主題、下載鏡像與遠端清單一目了然 |

---

<a id="快速安裝"></a>
## 🚀 快速安裝

> [!TIP]
> **[KOReader TW](https://github.com/aminztw/koreader-tw)** 已內建並置於 **工具 → 繁中字型管理**；原版 KOReader 位於 **工具 → 更多工具 → 繁中字型管理**。

1. 下載 **[tcfontman.koplugin.zip](https://github.com/aminztw/tcfontman.koplugin/releases/latest/download/tcfontman.koplugin.zip)**（或至 [Releases](https://github.com/aminztw/tcfontman.koplugin/releases/latest) 下載）並解壓縮。
2. 將 `tcfontman.koplugin/` 複製到對應位置：

   | 裝置 | 路徑 |
   | --- | --- |
   | **Kindle** | `koreader/plugins/tcfontman.koplugin/` |
   | **Kobo** | `.adds/koreader/plugins/tcfontman.koplugin/`（須顯示隱藏檔案） |
   | **Android** | `/sdcard/koreader/plugins/tcfontman.koplugin/` |

3. 重新啟動 KOReader，打開 **工具 → 更多工具 → 繁中字型管理**（KOReader TW 為 **工具 → 繁中字型管理**），即可篩選分類、試讀預覽與管理字型資料夾。

<a id="quick-pick"></a>
## 🧭 不知道怎麼挑？先看這裡

| 閱讀需求 | 建議安裝 | 說明 |
| --- | --- | --- |
| **一般閱讀（點「`★精選`」）** | **繁媛明朝**＋**白鷺楷**＋**繁媛黑體** | 三款皆支援簡轉繁，涵蓋多數書種。 |
| **只看繁體書** | **源流明體**＋**芫荽**＋**霞鶩新緻宋＋**＋**jf open 粉圓** | 保留原書繁中用詞與台灣標準字形。 |
| **散文、詩集或輕小說** | **辰宇落雁體**、**888LXGW 文楷**、**888cute**、**888zen** | 輕鬆手寫與文楷風格。 |
| **古籍／官方標準正字** | **全字庫正宋體**、**全字庫正楷體**（可加裝 Ext-B） | 各 3.9 萬字含直排標點表，讀古籍／佛典再加裝 Ext-B 補字包。 |
| **親子共讀（附注音）** | **字嗨注音標楷**、**注音粉圓**、**888Bopomofo 注音**、**注音芫荽** | 課本楷體、輕量圓體與簡轉繁注音。 |

<a id="fonts"></a>
## 📚 收錄的免費開源字型

全部採用免費開源或政府開放資料授權（SIL OFL 1.1／IPA Font License 1.0／OGDL-TW-1.0），完整欄位與校驗值見 [`fonts.json`](fonts.json)。

<details>
<summary><b>展開查看完整收錄字型清單與大小（目前共 18 款，持續精選更新）</b></summary>

### 1. 簡轉繁（7 款正文／手寫＋下方 1 款注音，共 8 款）

| 字型名稱 | 風格與適用情境 | 約略大小 | 官方來源 |
| --- | --- | --- | --- |
| **繁媛明朝（Medium）** `★精選` | 經典明體，適合長篇小說；可選台灣用語版或標準版 | 約 6.7 MB | [`FanWunMing`](https://github.com/ayaka14732/FanWunMing) |
| **白鷺楷（Medium）** `★精選` | 紮實耐讀的楷書；可選台灣用語版或穩定通用版 | 9.7 / 14.1 MB | [`BailuKai`](https://github.com/huthief/BailuKai) |
| **繁媛黑體（Medium）** `★精選` | 現代黑體，適合財經與工具書；可選台灣用語版或標準版 | 約 5.0 MB | [`FanWunHak`](https://github.com/ayaka14732/FanWunHak) |
| **888LXGW 文楷（Medium）** | 柔和耐看的文楷，保留原書用詞不改寫 | 8.6 MB | [`fonts-TW`](https://github.com/tbdavid2019/fonts-TW) |
| **888Roundhand 圓體（Medium）** | 端正圓體，適合長時間閱讀 | 8.3 MB | [`fonts-TW`](https://github.com/tbdavid2019/fonts-TW) |
| **888cute 可愛體（Regular）** | 輕鬆手寫風格，適合散文與輕小說 | 8.2 MB | [`fonts-TW`](https://github.com/tbdavid2019/fonts-TW) |
| **888zen 禪體（Regular）** | 帶手寫筆意的日系圓黑體 | 8.1 MB | [`fonts-TW`](https://github.com/tbdavid2019/fonts-TW) |

### 2. 純繁體（7 款）

| 字型名稱 | 風格與適用情境 | 約略大小 | 官方來源 |
| --- | --- | --- | --- |
| **源流明體（Medium）** | 台灣標準字形紙本明體，長篇繁體小說首選（含直排標點表） | 15.6 MB | [`genryu-font`](https://github.com/ButTaiwan/genryu-font) |
| **芫荽（Regular）** | 台灣硬筆楷體，常用與台客語用字齊全 | 約 9.0 MB（下載 4.6 MB） | [`iansui`](https://github.com/ButTaiwan/iansui) |
| **霞鶩新緻宋＋（Plus）** | 古典修長的鉛字宋體 | 12.2 MB | [`LxgwNeoZhiSong`](https://github.com/lxgw/LxgwNeoZhiSong) |
| **jf open 粉圓（v2.1）** | 台灣圓體，檔案小、筆劃乾淨 | 4.7 MB | [`open-huninn-font`](https://github.com/justfont/open-huninn-font) |
| **辰宇落雁體（v2.0）** | 台灣鋼筆手寫字（電子紙建議微調加粗） | 9.1 MB | [`chenyuluoyan_thin`](https://github.com/Chenyu-otf/chenyuluoyan_thin) |
| **全字庫正宋體（TW-Sung）** | 國發會 CNS 11643 標準正宋（3.9 萬字＋直排標點表，可加裝 Ext-B 補字包） | 33.5 MB（Ext-B 62.9 MB） | [`data.gov.tw/5961`](https://data.gov.tw/dataset/5961) |
| **全字庫正楷體（TW-Kai）** | 國發會 CNS 11643 標準正楷（3.9 萬字＋直排標點表，可加裝 Ext-B 補字包） | 35.0 MB（Ext-B 43.9 MB） | [`data.gov.tw/5961`](https://data.gov.tw/dataset/5961) |

### 3. 注音字型（4 款）

| 字型名稱 | 風格與適用情境 | 約略大小 | 官方來源 |
| --- | --- | --- | --- |
| **字嗨注音標楷（Regular）** | 近國小課本標楷體配注音（純繁） | 約 16.3 MB（下載 9.1 MB） | [`bpmfvs`](https://github.com/ButTaiwan/bpmfvs) |
| **注音芫荽（BpmfIansui）** | 硬筆楷配注音，適合親子共讀（純繁） | 約 7.1 MB（下載 3.6 MB） | [`bpmfvs`](https://github.com/ButTaiwan/bpmfvs) |
| **注音粉圓（Regular）** | 圓體配注音，下載僅 2.5 MB（純繁） | 約 4.4 MB（下載 2.5 MB） | [`bpmfvs`](https://github.com/ButTaiwan/bpmfvs) |
| **888Bopomofo 注音（Regular）** | 支援簡轉繁的注音字型 | 9.1 MB | [`fonts-TW`](https://github.com/tbdavid2019/fonts-TW) |

</details>

<a id="常見問題"></a>
## ❓ 常見問題

<details>
<summary>Kindle 裝完後原生書櫃看不到字型？</summary>

Kindle 原生書櫃僅支援 AZW3 / KFX 自訂字型，舊版 MOBI 不支援；KOReader 內則全部可用。
</details>

<details>
<summary>Kobo 裝完後原生書櫃沒出現？</summary>

完整關機再開機一次，原生書櫃就會重建字型索引。
</details>

<details>
<summary>Android（HyRead Gaze Pro XC）裝芫荽提示撞名？</summary>

HyRead 系統內建芫荽。到右上角 `☰` → **設定與進階工具** 切換為「KOReader 專用資料夾」即可避開衝突。
</details>

<details>
<summary>簡轉繁字型選「台灣用語版」還是「穩定通用版」？</summary>

在 **[KOReader TW](https://github.com/aminztw/koreader-tw)** 上建議選台灣用語版（`-TW`），多字詞連寫轉換完整且不重疊；在原版 KOReader 上若遇到重疊，可直接改選單字對應的穩定通用版（`-T`）。
</details>

<details>
<summary>注音字型的破音字沒自動換音？</summary>

多數電子書未標記破音字，會統一顯示最常見讀音，屬正常現象。
</details>

<details>
<summary>全字庫「Ext-B 古籍罕字補字包」該不該裝？會蓋掉原本字型嗎？</summary>

主字檔已包含 3.9 萬個常用與罕用字；一般小說與現代書不必加裝。讀古籍、佛典或族譜遇到缺字方塊時，再進詳情頁點一鍵安裝 Ext-B，它會自動設為 KOReader 備援字型（`fallback_font`），不混入主字型列表、也不覆蓋原本字型。
</details>

<details>
<summary>日後怎麼更新字型清單？</summary>

更新外掛即可；也可在 **設定與進階工具 → 遠端字型清單** 貼上：

```text
https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/main/fonts.json
```
</details>

## 🧭 KOReader TW 繁中閱讀外掛家族

| 專案 | 特色 |
| --- | --- |
| **[KOReader TW](https://github.com/aminztw/koreader-tw)** | 繁中直排、彩機優化、預載以下四支外掛 |
| **[開卷文獻庫](https://github.com/aminztw/kaijuan.koplugin)** | 連 Wi-Fi 逛台灣公開書庫與自家 OPDS，一鍵排成離線電子書 |
| **[隨身辭典](https://github.com/aminztw/pocketdictionary.koplugin)** | 教育部四部辭典、直排萌典、繁簡互通與原生書櫃同步 |
| **繁中字型管理**（本外掛） | 免費開源正文、簡轉繁、全字庫 Ext-B 與注音字型一鍵安裝 |
| **[離線注音鍵盤](https://github.com/aminztw/bopomofo.koplugin)** | 17 萬筆詞庫大千注音、低閃爍局部更新與即時繁簡切換 |

## 🙏 致謝與授權

- 感謝 [`huthief`](https://github.com/huthief/BailuKai)、[`ButTaiwan`](https://github.com/ButTaiwan/iansui)、[`ayaka14732`](https://github.com/ayaka14732/FanWunMing)、[`justfont`](https://github.com/justfont/open-huninn-font)、[`tbdavid2019`](https://github.com/tbdavid2019/fonts-TW)、[`lxgw`](https://github.com/lxgw/LxgwNeoZhiSong)、[`Chenyu-otf`](https://github.com/Chenyu-otf/chenyuluoyan_thin)、國家發展委員會（[`CNS 11643 全字庫`](https://data.gov.tw/dataset/5961)，OGDL-TW-1.0）與 KOReader 社群。
- 外掛程式碼採 **GNU AGPLv3** 授權（[`LICENSE`](LICENSE)），各字型依其原始開源／開放資料授權發行。紀錄見 [`CHANGELOG.md`](CHANGELOG.md)，架構見 [`DEVELOPMENT.md`](DEVELOPMENT.md)。

---

<a id="english"></a>
## 🌐 English

**tcfontman.koplugin** brings a curated Wi-Fi font library directly into KOReader on Kindle, Kobo, and Android. Browse free open-source Traditional Chinese serif/kai/handwriting faces, S2T (Simplified-to-Traditional) fonts, CNS 11643 official **TW-Sung / TW-Kai** with optional Ext-B fallback packs, and Bopomofo fonts—complete with SHA-256 verification, in-app reading previews, card-based settings with mirror &amp; remote catalog support, and shared native font folders that avoid duplicate storage.

- **S2T compatibility**: On [KOReader TW](https://github.com/aminztw/koreader-tw), multi-char Taiwan-terminology (`-TW`) variants render cleanly without overlap; vanilla KOReader users can select the single-char `-T` variant right inside the detail view.
- **Install**: Extract **[tcfontman.koplugin.zip](https://github.com/aminztw/tcfontman.koplugin/releases/latest/download/tcfontman.koplugin.zip)** into `plugins/`, restart, and open **Tools → More tools → 繁中字型管理** (pre-installed at **Tools → 繁中字型管理** in [KOReader TW](https://github.com/aminztw/koreader-tw)).
- **Links**: [Latest release](https://github.com/aminztw/tcfontman.koplugin/releases/latest) · [Changelog](CHANGELOG.md) · [Development](DEVELOPMENT.md) · [`fonts.json`](fonts.json) · [AGPL-3.0 License](LICENSE)
- **Ecosystem**: Part of [KOReader TW](https://github.com/aminztw/koreader-tw) alongside [KaiJuan Library](https://github.com/aminztw/kaijuan.koplugin), [Pocket Dictionary](https://github.com/aminztw/pocketdictionary.koplugin), and [Offline Bopomofo](https://github.com/aminztw/bopomofo.koplugin).
