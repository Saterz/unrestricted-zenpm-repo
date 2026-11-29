# txtstyle.koplugin

> 给 KOReader 的纯文本（`.txt`）文件做**样式微调**的插件。调一次，所有 TXT 通用，换新书不用再调。

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.1.0-orange.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-KOReader-green.svg)](#兼容性)
[![Lua](https://img.shields.io/badge/lua-5.1-2c2d72.svg)](https://www.lua.org/manual/5.1/)

KOReader 读 TXT 时，行距 / 字体 / 缩进 / 对齐这些设置默认**只存在每本书的 sidecar
（`.sdr`）里** —— 换一本新 TXT 就得从头调一遍。中文小说还常常「一行一段 + 段首两个
全角空格」，在等宽字体的 `<pre>` 里排出来非常难看。

这个插件把一套 TXT 排版偏好存进**全局设置**，并在 KOReader 生成样式表时自动注入，
打开任何一本新 TXT 都直接套用。**epub / mobi / pdf 完全不受影响。**

---

## 目录

- [特性](#特性)
- [安装](#安装)
- [快速上手](#快速上手)
- [菜单项一览](#菜单项一览)
- [关于负数](#关于负数)
- [原文自带缩进 / 没有缩进，怎么处理](#原文自带缩进--没有缩进怎么处理)
- [推荐的两套组合](#推荐的两套组合)
- [⚠️ 「TXT 布局自动检测」在中文小说上会毁掉排版](#️-txt-布局自动检测在中文小说上会毁掉排版)
- [crengine 的 4 种 TXT 解析模式](#crengine-的-4-种-txt-解析模式)
- [排查](#排查)
- [技术说明](#技术说明)
- [兼容性](#兼容性)
- [文件结构](#文件结构)
- [致谢](#致谢)
- [License](#license)

---

## 特性

- **全局生效**：设置存在 `G_reader_settings`，不往任何 per-book 文件里写东西。
  打开任何新 `.txt` 都自动带上你的样式。
- **只影响 TXT**：注入前先在 Lua 层判定文档是不是 txt，
  epub / mobi / pdf / cbz 一概不受影响。
- **字体真的能换了**：KOReader 原本给 `<pre>` 硬指定等宽字体，字体菜单对 TXT 无效；
  本插件能把字体、字号缩放、字距都接过来。
- **字距 / 段距 / 缩进支持负值**：中文可以排得更紧凑，或做出悬挂缩进。
- **首行缩进一键预设**：`0` / `+1 字` / `+2 字` / `-2 字` 四档，点一下切换、菜单不关闭，
  可以连着试几个。换书时原文「自带缩进」和「顶格」需要的值正好相反，这个菜单就是为它准备的。
- **可诊断**：内置「诊断信息」，一次打印文档判定 / crengine 格式 / 布局模式 /
  全部设置 / 注入字节数，并对有风险的组合给出明确警告。
- **不破坏原样**：不动 Style tweaks 自身的设置，不动 KOReader 的字体与排版设置，
  卸载即完全恢复原状。

## 安装

KOReader 的插件目录在**程序根目录**下的 `plugins/`，各平台路径不同：

| 平台 | 插件目录 |
| --- | --- |
| Kindle | `koreader/plugins/`（如 `/mnt/us/koreader/plugins/`） |
| Kobo | `.adds/koreader/plugins/` |
| Android | `/sdcard/koreader/plugins/`（或应用私有目录下的 `koreader/plugins/`） |
| PocketBook / Linux | KOReader 安装目录下的 `plugins/` |

不管用哪种方式，最终目录结构必须是：

```
plugins/
└── txtstyle.koplugin/
    ├── _meta.lua
    ├── main.lua
    ├── txtstyle_core.lua
    ├── txtstyle_i18n.lua
    └── README.md
```

> ⚠️ 必须是 `plugins/txtstyle.koplugin/` 这一层，**别多套一层**。
> 如果你是从 Release 下载的 `txtstyle.koplugin.zip`，解压出来结构已经是对的，
> 直接把整个文件夹丢进去即可；但如果是点仓库页的 **Code → Download ZIP**
> 拿到的源码包，解压出来会叫 `txtstyle.koplugin-main/`，
> 得把里面的 `.lua` 文件放进 `txtstyle.koplugin/`，否则插件不会加载。

### 方式一：下载 ZIP（最简单，不需要 Git）

1. 到本仓库的 [Releases](../../releases) 页面，下载最新版的 **`txtstyle.koplugin.zip`**；
2. 解压，把得到的 `txtstyle.koplugin` 文件夹整个放进上面的插件目录；
3. **完全重启 KOReader** —— 退出整个程序再重新进入，不是退出阅读界面。

### 方式二：git clone

```bash
cd /path/to/koreader/plugins
git clone https://github.com/doudou-xsz/txtstyle.koplugin.git
```

因为仓库名本身就是 `txtstyle.koplugin`，clone 下来**不用改名**，直接可用。
以后更新只要 `git pull`。

### 方式三：手动拷贝整个文件夹

把本仓库根目录下的全部文件（至少是那 4 个 `.lua`）拷进
`plugins/txtstyle.koplugin/` 即可。

### 重启之后

插件是在启动时扫描 `plugins/` 目录加载的，**文件放进去但不重启不会生效**。
首次启动后打开一本 `.txt` 就应该已经套上默认样式了。

## 快速上手

1. 打开一本 TXT；
2. 进 **工具 → TXT 排版**（英文界面 `Tools → TXT Style`）；
3. 先点一下「**快速风格 → 标准**」，再按需微调行距和首行缩进预设。

完事。这套设置对以后打开的每一本 TXT 都生效，不用再调。

> 插件是 `is_doc_only` 的，**只在打开一本书之后**才会出现在菜单里 ——
> 停在书库 / 文件管理器界面时菜单中没有它（TXT 排版只在阅读时才有意义）。

## 菜单项一览

菜单入口：**工具 → TXT 排版**。

| 菜单项 | 作用 |
| --- | --- |
| **启用插件** | 总开关。关掉后完全恢复 KOReader 原样 |
| **快速风格** | 一键套用一组参数：紧凑 / 标准 / 宽松大字 |
| **字体** | 跟随 KOReader 正文字体（默认）/ 指定某个字体 / 不干预 |
| **字号缩放** | 相对大小，100% 为不干预，范围 60%–200% |
| **字距** | `letter-spacing`，单位 em，范围 -0.50 ~ +1.00。0 = 不干预，**可为负**（-0.02 ~ -0.05 让中文更紧凑） |
| **行距** | 100% = KOReader 默认，范围 50%–300%。**不支持负数**（CSS 规范限制），想更紧就调到 100% 以下 |
| **段落间距** | 段与段之间的距离，单位 em，范围 -2.00 ~ +2.00。**可为负**（拉近段落） |
| **首行缩进** | 单位 em，范围 -4.00 ~ +4.00，步进 0.10。**可为负**（首行向左伸出） |
| **首行缩进预设** | 一键切换 4 个档位：`0` / `+1 字` / `+2 字` / `-2 字（抵消原文）`，点完菜单不关，可连着试。档位下方就是微调入口 |
| **两端对齐** | 默认开。TXT 常常是左对齐，开这个会好看很多 |
| **折叠多余空白** | `white-space: normal`，让超长行正常折行、折叠多余空格。⚠️ **会吃掉原文自带的行首缩进**（见下） |
| **TXT 布局自动检测** | 对应 KOReader 自带的 `Auto-detect TXT files layout`，**需重开文档生效**。⚠️ **开之前务必读下面那一节** —— 中文小说上它常把大量正常段落误判成章节标题 |
| **归零标题样式** | 默认开。把 crengine 误判出来的 `<title>` / `<subtitle>` 外观拉回普通段落（不加粗、不居中、不放大、不另起一页）。关掉「布局自动检测」时本项无副作用 |
| **立即应用** | 对当前打开的文档重新排版 |
| **查看生效的 CSS** | 打印实际注入的样式，排查用 |
| **诊断信息** | 一次打印：文档判定 / crengine 格式 / TXT 布局模式 / 插件全部设置 / 注入字节数，外加风险警告。**排版不对时先看这个** —— 截图发人也能直接看懂 |
| **自定义 CSS** | 追加你自己的 CSS，兜底用 |

### 关于负数

字距 / 段落间距 / 首行缩进这三项**都接受负值**，直接按住 SpinWidget 的 `-` 拉到 0 以下即可。

- **字距 -0.05 em**：中文正文更紧凑，一页能多放几个字
- **段落间距 -0.50 em**：把段落拉近（用于压制某些文本里过大的段距）
- **首行缩进 -2.00 em**：首行向左伸出（悬挂缩进效果）

⚠️ **行距负值在 CSS 里是非法的**（`line-height` 规范限定非负），所以最低只到 50%。
想比 KOReader 默认更紧，把行距调到 100% 以下就行。

### 原文自带缩进 / 没有缩进，怎么处理

这是两个独立的事，先看「**折叠多余空白**」开关的状态，它决定原文缩进还在不在。
**下面每种情况都对应「首行缩进预设」里的一个档位，点一下就行**：

| 情况 | 折叠多余空白 | 选哪一档（预设） |
| --- | --- | --- |
| 原文**自带**缩进（每段前有全角空格），且你想保留 | **关** | **不加缩进 (0)** —— 原文已缩进，再加就成双倍了 |
| 原文**自带**缩进，但你想要统一的缩进 | 开（原文缩进被折叠掉） | **缩进 2 个字 (2 em)** |
| 原文**没有**缩进（每段顶格） | 开 | **缩进 2 个字 (2 em)** |
| 原文缩进**太多**，想收一点 | 关 | **反向 -2 em**，或进「微调…」写 `-1.00` |

简单记：**开着折叠 = 原文缩进不算数，全靠这里的数值决定；关着折叠 = 原文缩进保留，这里的数值是在它基础上叠加的。**

换书时原文情况常常正好相反，所以才有「首行缩进预设」这个子菜单 ——
点一下切档，菜单不会关，可以连着试几个看哪个顺眼。当前的档位会打勾；
如果你用「微调…」填了非整档的值（比如 `1.50`），那就一个都不打勾，这是正常的。

### 推荐的两套组合

**中文小说（每行一段、段首两个全角空格）**

- 字体：跟随 KOReader 正文字体（记得去「字体」菜单选个中文字体，比如霞鹜文楷 / 思源宋体）
- 行距 `150%`，两端对齐开
- `TXT 布局自动检测`：**关**（默认）—— 保持一行一段，可预测
- **折叠多余空白**：这一项决定原文缩进还在不在，两种都对，看哪个顺眼 ——
  - **关**：原文的全角空格缩进**原样保留** → 预设选 **不加缩进 (0)**，别再叠加
  - **开**：按 CSS 规范 `white-space: normal` 会移除行首空白，原文缩进**会被折叠掉**
    → 预设选 **缩进 2 个字 (2 em)** 补回来（排版最干净）
- 段落间距：`0` 或按需微调

**西文 txt / 被硬换行按 80 列切过的文本**

只有这种文本才谈得上开「TXT 布局自动检测」（为了合并硬换行）。但**先读下一节** ——
这一项是全局的，开一次对所有 TXT 生效，对中文小说的伤害很大。

- 打开 `TXT 布局自动检测`，**并且确认「归零标题样式」是开的**（默认开）
- 行距 `155%`，首行缩进预设选 **缩进 2 个字 (2 em)**，段落间距 `0.30 em`
- 或者直接按一下「标准」快速风格

### ⚠️ 「TXT 布局自动检测」在中文小说上会毁掉排版

**结论先说：中文小说（一行一段 + 空行分隔）读了这个开关只会变差。默认保持关闭。**

打开自动检测后，crengine 通常落到 `DoParaPerLineImport`（`lvxml.cpp:2247`），
它对每一行调一次 `AddPara()`。而 `AddPara()` 里有一条没写在文档里的启发式
（`lvxml.cpp:1734`）：

```cpp
if (singleLineFollowedByEmpty && !(formatFlags & tftEmptyLineDelimPara))
    isHeader = true;
```

`singleLineFollowedByEmpty` 的成立条件是：

- 这一行的**上一行是空行**、**下一行也是空行**；
- 这一行长度**不足 48 个字符**。

满足就把这一行当成**章节标题**，输出 `<title>`。而 KOReader 的 `data/fb2.css` 里
`title` 的样式是：

```css
title, h1, h2, h3, h4, h5, h6, subtitle { text-align: center; text-indent: 0; font-weight: bold; }
title      { font-size: 110%; margin-top: 0.7em; margin-bottom: 0.5em }
title, h1, h2 { page-break-before: always; page-break-inside: avoid; page-break-after: avoid; }
```

**加粗 + 居中 + 110% 字号 + `page-break-before: always`（每一段另起一页）。**

对「一行一段、段与段之间夹一个空行」的中文小说来说，绝大多数段落都满足
「前后都是空行」，只要不足 48 字就会中招 —— 而中文小说的段落普遍很短。

**实测数据**（复刻了 crengine 的 `detectFormatFlags` + `AddPara` 算法，输入为真实 TXT 文件）：

| 排版形态 | 前 2000 行里被误判成 `<title>` 的比例 |
| --- | --- |
| 一行一段 + 段间空行（中文小说常态） | **71.5%** |
| 空行较多、单行偏长 | 22.7% |
| 几乎没有空行 | 6.0% |

结论很清楚：**段落越短、空行越多，误判越严重** —— 而这正是中文小说的典型排版。

症状：**整本书大面积变成居中大粗体，而且几乎每段单独占一页。**

两条应对，任选：

1. **关掉「TXT 布局自动检测」**（回到 KOReader 默认的「按原样渲染」）—— 推荐。
   这个模式下 crengine 只生成 `<pre>` 和 `<empty-line>`，根本不产生 `<title>`
   （`DoPreFormattedImport`，`lvxml.cpp:2375`）。
2. **打开「归零标题样式」**（默认已开）—— 把 `title` / `subtitle` 的字号、
   粗细、居中、分页全部归零，让它们退回普通段落外观。这样即使检测误判，
   视觉上也看不出问题。*代价*：真正的章节标题也不再突出，中文小说里通常可以接受。

> 切换「TXT 布局自动检测」时会弹确认框（往「开」的方向是危险操作）。
> 点了之后**必须重新打开这本书** —— KOReader 源码明确注释过，文档已加载时再调
> `document:setTxtPreFormatted()` 有 segfault 风险（与缓存有关），
> 所以它只在 `ReaderTypeset:init` 时读一次。
>
> 另外，在 KOReader **自带的** 上拉菜单 → 样式 → `Auto-detect TXT files layout`
> 里改这一项，写的是**同一个全局键**（`G_reader_settings.txt_preformatted`）。
> 两边不一致时，「诊断信息」会直接指出来。

### crengine 的 4 种 TXT 解析模式

打开「自动检测」后 crengine 才会去猜；关掉时固定走第 1 种。

| 模式 | 何时启用 | 生成的标签 |
| --- | --- | --- |
| 预格式化 `DoPreFormattedImport` | **默认**（`txt_preformatted = 1`） | 每行一个 `<pre>`，**不含 `<title>`** |
| 每行一段 `DoParaPerLineImport` | 自动检测没看出别的规律时的兜底 | 每行一个 `<p>`，**短行可能变成 `<title>`** |
| 空行分段 `DoEmptyLineParaImport` | 检测到 `avg_right ≥ 80` 且空行约占 2/3 | 空行分隔的连续行合成一个 `<p>` |
| 缩进分段 `DoIdentParaImport` | 检测到行首有 ASCII 空格缩进 | 按缩进切段 |

两个容易踩的点：

- 「空行分段」这条规则**要求 `avg_right ≥ 80`**（平均行长 ≥ 80 字符）。
  中文小说的行普遍短于这个阈值，于是**永远命不中**，反而落到「每行一段」的
  兜底路径上 —— 上面那个标题误判就是这么被触发的。
- 行统计只把 **ASCII 空格和 Tab** 当空白（`lvxml.cpp:1189`），
  **U+3000 全角空格不算**。所以中文小说常见的「行首两个全角空格缩进」
  不会被识别成缩进，`tftParaIdents` 也就永远不会被置上。

**这对本插件的「段落间距」和「首行缩进」很关键**：

- 「每行一个块」模式下，`margin` / `text-indent` 会落到**每一行**。原文本来就是
  一行一段（中文小说常态）时效果正确；但原文是一段多行（硬换行）时，就会在每一行
  都插入间距。
- 「段落」模式（`<p>` 分段）下，段距和缩进按段落生效，符合直觉。

想确认当前这本书是哪一种：菜单 →**诊断信息**，看「实际生效」那一行。

## 排查

- **菜单里找不到「TXT 排版」**：按顺序排查 ——
  1. 必须在**打开一本书之后**找。插件是 `is_doc_only` 的，书库界面不会有；
  2. 位置在 **工具**（扳手图标）菜单里，条目名 `TXT 排版`（英文界面 `TXT Style`）。
     条目按标题排序，`T` 开头位置靠下，要往下翻一点；
  3. 装完必须**完全重启** KOReader（见「安装」）；
  4. 以上都对还是没有 → 看 KOReader 根目录的 `crash.log`，
     搜 `txtstyle` / `Failed to initialize` / `failed to register`。
     插件加载或初始化失败会在日志里留痕。

- **字体没变化**：先确认「字体」不是「不干预字体」；再确认该字体在
  KOReader 的字体列表里确实存在（插件里的字体列表和「字体」菜单是同一份）。
  实在不行，用「自定义 CSS」直接写：

  ```css
  body, p, pre { font-family: "字体名" !important; }
  ```

- **想看实际注入了什么**：菜单 →「查看生效的 CSS」。
- **设置完全不生效（改字体/行距没任何反应）**：先点菜单 →**「诊断信息」**，对照看 ——
  - **「crengine 格式」不是 `TXT`**（比如是 `FictionBook 2.0`）→ 这个 `.txt` 的内容
    其实是 FictionBook XML。1.0.3 之前的版本用 `-cr-only-if: txt-document` 限定样式，
    会被 crengine 整块丢弃、插件静默失效；新版已去掉这个限定，升级即可。
  - **「插件启用」是 `false`** → 去菜单把「启用插件」打开。
  - **「文档判定」是「不是 txt，不注入」** → 文件扩展名不是 `.txt`。
  - **出现 `!!` 开头的警告行** → 那是插件在说「这个组合有风险」，照它给的修复动作做即可。
- **段落间距 / 首行缩进没效果，或者每一行都缩进了**：看「诊断信息」里的「实际生效」。
  是 `1` 就说明当前是「每行一个块」模式，段距和缩进会落到**每一行** ——
  但如果原文是「一行一段」（中文小说常态），每行本来就是一个段落，**效果是对的**，
  不用管。只有原文是「一段多行、被硬换行切过」时才需要考虑打开「自动检测」，
  而它在中文化文本上大概率帮不上忙（见上面那一节），换个没被硬换行的版本更靠谱。
- **整本书大面积变成居中大粗体、几乎每段单独占一页**：这是「TXT 布局自动检测」
  把正常段落误判成章节标题了（见上面那一节）。处理二选一：打开「归零标题样式」，
  或关掉「TXT 布局自动检测」，**然后重开本书**。「诊断信息」会直接把这种情况点出来。
- **不想要了**：菜单 →「恢复默认设置」，或直接删掉插件目录。

## 技术说明

- 注入点：包装 `ReaderStyleTweak:getCssText()`。`ReaderTypeset` 在
  `onReadSettings` / `onApplyStyleSheet` / `setStyleSheet` 三条路径上都是
  `document:setStyleSheet(self.css, self.ui.styletweak:getCssText())`，
  所以在出口处追加是最省事又最稳的位置。
- 所有设置存在 `G_reader_settings`，键名统一带 `txtstyle_` 前缀。
- 字体判定用的是 crengine 的 `document.is_txt`，退回扩展名匹配。
- **CSS 里故意不写 `-cr-only-if: txt-document;`**（能写，但会踩坑，别加回去）：
  这个 crengine 扩展条件的判定依据是 crengine 内部**按文件内容猜出来**的文档格式
  （`lvstsheet.cpp` 里查 `DOC_PROP_FILE_FORMAT_ID == doc_format_txt`），而 crengine
  判定格式的方式是依次尝试 FB2 → SVG → RTF → HTML → TXT 各解析器
  （`lvdocview.cpp` 的 `ParseDocument()`，**FB2 排在第一个**）。
  于是那些内容其实是 FictionBook XML、只是名字叫 `.txt` 的文件会被判成 `fb2-document`，
  条件不成立时 crengine 会把**整条声明整块丢弃** —— 插件的字体/行距/缩进全部静默失效，
  而且 `crash.log` 里一个字都不会有。
  所以「是不是 txt」只在 Lua 层判一次（`Core.isTxtDocument`，基于 KOReader 的
  `doc.is_txt`，也就是扩展名）；非 txt 文档根本不会走到注入那一步。
- **「归零标题样式」为什么默认开**：crengine 打开自动检测后会把
  「前后都是空行、不足 48 字」的普通段落当成章节标题（`AddPara`，`lvxml.cpp:1734`），
  而 `fb2.css` 给 `title` 的是「加粗 / 居中 / 110% / `page-break-before: always`」。
  对中文小说这等于毁掉整本书。所以插件默认追加一条规则把 `title` / `subtitle`
  的外观归零。它在预格式化模式下**完全无副作用** —— 那种模式不生成 `<title>`
  （`DoPreFormattedImport`，`lvxml.cpp:2375`），所以默认开是安全的。
  想验证「原始效果」时可以把它关掉。
- 判断不出来的情况请用户看菜单里的「诊断信息」，那里同时打印了 KOReader 的判定
  和 crengine 的判定。
- **菜单注册**：新版 KOReader **不会自动调用**插件的 `addToMainMenu`。
  插件必须在 `init()` 里调 `self.ui.menu:registerToMainMenu(self)`，
  否则 `addToMainMenu` 永远不被触发，菜单里什么都看不到（最易踩的坑）。
  本插件已按此写法实现。
- `is_doc_only = true` 让插件只在打开文档时实例化（`filemanager.lua` 按此
  标志过滤），书库界面不加载。
- 不写 per-book sidecar，不动 Style tweaks 自身的设置项，不动
  KOReader 的字体/排版设置。

## 兼容性

| 项目 | 说明 |
| --- | --- |
| **已实测版本** | KOReader **2026.07.1**，读写正常 |
| **KOReader 版本** | 需要提供 `menu:registerToMainMenu` API 的版本（2022 年之后的正式版均可） |
| **设备** | Kindle / Kobo / Android / PocketBook / Linux 等所有 KOReader 支持的平台。本插件只用 KOReader 的公共 API，不依赖任何平台特性，但尚未在所有平台上逐一实测 |
| **影响范围** | 仅 `.txt`。epub / mobi / azw3 / pdf / cbz 完全不受影响 |
| **Lua 版本** | 5.1（KOReader 内置），只用标准库，无第三方依赖 |

## 文件结构

```
txtstyle.koplugin/
├── _meta.lua            插件元数据（名称 / 描述 / 版本）
├── main.lua             插件主体：菜单与交互
├── txtstyle_core.lua    设置存储 + CSS 生成 + 样式表钩子
├── txtstyle_i18n.lua    中文兜底（第三方插件的词条不在 KOReader 的 .mo 里）
├── README.md            本文件
├── CHANGELOG.md         版本变更记录
└── LICENSE              GPL-3.0
```

## 致谢

- [KOReader](https://github.com/koreader/koreader) —— 本插件只是挂在它的样式表出口上做了一层追加。
- KOReader 核心开发者 **poire-z**，TXT 渲染机制与 `AddPara()` 启发式的结论来自
  其在 issue 中的说明与源码注释。

## License

[GPL-3.0](LICENSE) © 2026 txtstyle.koplugin contributors

选用 GPL-3.0 是为了与 KOReader 主程序保持一致 —— 本插件依赖并修改了 KOReader 的
运行时行为，同协议分发最省心。
