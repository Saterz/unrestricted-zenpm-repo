<div align="center">

# tcfontman.koplugin — 繁中字型管理

連 Wi-Fi 直接下載並管理 18 款免費繁中、簡轉繁與注音字型，跟原廠書櫃共用空間不佔兩份。

[![Release](https://img.shields.io/github/v/release/aminztw/tcfontman.koplugin?label=Release&style=flat-square&color=2f363d)](https://github.com/aminztw/tcfontman.koplugin/releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-Kindle%20%7C%20Kobo%20%7C%20Android-586069?style=flat-square)](#快速安裝)
[![License](https://img.shields.io/badge/License-MIT-586069?style=flat-square)](LICENSE)

[⬇️ 下載最新版](https://github.com/aminztw/tcfontman.koplugin/releases/latest/download/tcfontman.koplugin.zip) · [🚀 快速安裝](#快速安裝) · [⭐ 核心特色](#核心特色) · [📚 18 款字型清單](#fonts) · [❓ 常見問題](#常見問題) · [📝 更新紀錄](CHANGELOG.md) · [🛠️ 開發說明](DEVELOPMENT.md) · [🌐 English](#english)

</div>

---

| <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/home.png" width="240" alt="主畫面大字卡片" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/detail.png" width="240" alt="詳情頁即時試讀預覽" /> |
| :---: | :---: |
| **主畫面卡片**<br />大字卡片，6 吋螢幕一頁 3 張 | **詳情頁即時試讀**<br />裝完當場預覽（圖為白鷺楷簡轉繁） |
| <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/cns_extb.png" width="240" alt="全字庫正楷體與 Ext-B 補字包詳情頁" /> | <img src="https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/assets/screenshots/guide.png" width="240" alt="使用指南" /> |
| **全字庫與 Ext-B 補字包**<br />CNS 11643 正楷預覽與一鍵補字 | **使用指南**<br />內建 4 頁圖解操作指引 |

<a id="核心特色"></a>
## ⭐ 核心特色

- **直接從官方來源下載**：外掛本身不夾帶字型，點安裝才從原作者 GitHub 抓檔並驗證完整度；下載前先檢查空間、點一下即可取消。
- **8 款簡轉繁免改書檔**：套用後簡體書會自動顯示成繁體，部分也支援台灣慣用詞轉換。
- **裝完當場試讀**：高對比大字卡片設計，在詳情頁就能直接用新字型預覽效果。
- **不重複佔空間**：預設與 Kindle／Kobo 原廠書櫃共用字型資料夾，原本放過的同名字型也能納入管理。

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

3. 重新啟動 KOReader，打開 **工具 → 更多工具 → 繁中字型管理**（KOReader TW 為 **工具 → 繁中字型管理**），即可篩選分類、預覽與切換存放資料夾。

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
## 📚 收錄的 18 款免費字型

全部採用免費開源或政府開放資料授權（SIL OFL 1.1／IPA Font License 1.0／OGDL-TW-1.0），完整欄位見 [`fonts.json`](fonts.json)。

<details>
<summary><b>展開查看全部 18 款字型清單與大小</b></summary>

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

HyRead 系統內建芫荽。到右上角 **設定** 切換為「KOReader 專用資料夾」即可避開衝突。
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

更新外掛即可；也可在 **設定 → 更新遠端字型清單** 貼上：

```text
https://raw.githubusercontent.com/aminztw/tcfontman.koplugin/main/fonts.json
```
</details>

## 🙏 致謝與授權

- 感謝 [`huthief`](https://github.com/huthief/BailuKai)、[`ButTaiwan`](https://github.com/ButTaiwan/iansui)、[`ayaka14732`](https://github.com/ayaka14732/FanWunMing)、[`justfont`](https://github.com/justfont/open-huninn-font)、[`tbdavid2019`](https://github.com/tbdavid2019/fonts-TW)、[`lxgw`](https://github.com/lxgw/LxgwNeoZhiSong)、[`Chenyu-otf`](https://github.com/Chenyu-otf/chenyuluoyan_thin)、國家發展委員會（[`CNS 11643 全字庫`](https://data.gov.tw/dataset/5961)，OGDL-TW-1.0）與 KOReader 社群。
- 外掛採 [`MIT License`](LICENSE)，各字型依原授權發行。紀錄見 [`CHANGELOG.md`](CHANGELOG.md)，架構見 [`DEVELOPMENT.md`](DEVELOPMENT.md)。

---

<a id="english"></a>
## 🌐 English

**tcfontman.koplugin** downloads and manages 18 free open-source Traditional Chinese, S2T, and Bopomofo fonts over Wi-Fi on Kindle, Kobo, and Android—including GenRyuMin 2 TW and CNS 11643 TW-Sung / TW-Kai with optional Ext-B fallback packs—sharing native font folders to save space, with integrity checks and in-app previews.

- **Install**: Extract **[tcfontman.koplugin.zip](https://github.com/aminztw/tcfontman.koplugin/releases/latest/download/tcfontman.koplugin.zip)** into `plugins/`, restart, and open **Tools → More tools → 繁中字型管理** (pre-installed at **Tools → 繁中字型管理** in [KOReader TW](https://github.com/aminztw/koreader-tw)).
- **Links**: [Latest release](https://github.com/aminztw/tcfontman.koplugin/releases/latest) · [Changelog](CHANGELOG.md) · [Development](DEVELOPMENT.md) · [`fonts.json`](fonts.json) · [MIT License](LICENSE)
