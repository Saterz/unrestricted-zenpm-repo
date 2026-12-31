# txt2epub

KOReader 插件：一键把 TXT / Word / Markdown / HTML / RTF 等文档转成带多级目录、书封面与排版精修的 EPUB，并可把 EPUB 转成 Kindle 原生 AZW3。输出保存在原文件同目录。

## 创作初衷

在墨水屏设备上读网文、TXT 与 Word 文档时，目录混乱、排版生硬、大文件转换卡顿崩溃是常见困扰；而在 Kindle 上阅读又需要 AZW3 格式。本插件希望把转换变成一步到位的动作：打开文档点一下，就得到一本目录清晰、样式耐看、可直接沉浸阅读的书，并能在 EPUB 与 AZW3 之间顺畅衔接。

实现上遵循两个原则：**自解析源文件、流式低内存**，不依赖设备上的 zlib / iconv / FFI，让大部头在 Kindle 等低内存设备上也能稳定转换；**转换时把样式静态烘焙进 EPUB**，不安装常驻阅读钩子，对 KOReader 的常驻内存零增量。

## 功能介绍

### 支持格式

| 格式 | 转换方式 |
| --- | --- |
| `.txt` | 插件自解析，按章节标题或空格缩进切分，兼容 GBK |
| `.docx` | 纯 Lua 直接解析 OOXML（STORED / DEFLATE），不依赖设备 zlib |
| `.md` / `.markdown` | 插件自解析 ATX / Setext 标题与常用行内标记 |
| `.html` / `.htm` | 插件自解析 `<title>` 与 `<h1>`~`<h6>` 标题层级 |
| `.rtf` | 插件自解析，正确解码 Unicode 转义，目录与正文完整 |
| `.doc` / FB2 / EPUB | 由 KOReader 已打开文档的 DOM 兜底 |

### 目录与章节识别

卷/部/册/篇 → 章/回 → 节/集/幕 三级嵌套，生成 EPUB3 `nav.xhtml` 与 EPUB2 `toc.ncx`。内置稳健识别（中文数字校验、特例标题、误判过滤与段落回流），无显式标题时可按空格缩进切分；Word 标题样式缺失时从正文恢复，EPUB 直接解析源文件以完整保留多章节与中文目录。

### 排版与字体

- 三套排版预设（**紧凑 / 标准 / 宽松**），采用「预设基准 + 微调覆盖」：行高、段距、首行缩进、字号、字距、两端对齐等改过覆盖、未改沿用，可一键重置；样式烘焙进 `style.css`，墨水屏友好。
- 字体分**标题 / 目录 / 正文**三类角色字体，另有**英文 / 数字**个性字体；列表以每个字体自身渲染名字显示，所见即所得。选中的字体写成单个规范名，避免多候选展开混入异常名称。
- **排版预览**：用当前全部设置生成迷你 EPUB，真机直观确认效果。

### 封面与前置信息

- **整页式书名封面**：固定 px 配合继承隔离，书名不随正文字号缩放、始终不分页；书名字号按字数自适应，短名更大、长名递减防换行，作者与声明固定在页面下部约 550px 处，EPUB 与 AZW3 一致。不内嵌字体、不生成 PNG 图片。
- **前置信息结构化**：书首「书名 / 作者 / 简介」自动识别剥离——书名与作者写入封面及元数据（无作者时记 `txt2epub`），简介独立成页，不污染第一章正文。

### 转换 AZW3

内置 boko 0.6.0（ARMv7 静态二进制）把 EPUB 转为 Kindle 原生 AZW3，支持上千章节、长文本与中文，不截断。样式与字体沿用源 EPUB，不嵌入字体文件；如需在 Kindle 使用自定义字体，把字体文件放进设备 `fonts/` 目录并在原生 `Aa → Font` 选 **Publisher Font**（KOReader 中需关闭覆盖出版商字体）。设备需允许 KOReader 执行外部二进制；boko 为 GPL-3.0-or-later，非商用开源社区分享合规，商用需另行评估。

### 低内存与交互

DOCX 流式「解压即解析」、有目录文档逐章惰性转换、超长章按 256 KB 分片、内置最小 ZIP 写入器，1500 章大书亦不卡死。转换完成弹框询问是否立即打开阅读；小文件进度框只显示起始帧以避免墨水屏重影。

菜单入口为**「工具 › TXT2EPUB」**：**转换EPUB / 排版设置 / 转换AZW3**。安装只需把发布包解压出的 `txt2epub.koplugin/` 整个复制到 KOReader 的 `plugins/` 目录，完全退出并重启 KOReader。

## 致谢

本插件在转换细节上借鉴了以下开源项目，谨致谢意：

- [AnkioTomas/moon](https://github.com/AnkioTomas/moon)：稳健章节识别与段落回流合并。
- [doudou-xsz/txtstyle.koplugin](https://github.com/doudou-xsz/txtstyle.koplugin)：排版预设参数模型与字体枚举。
- [michael-galaxy/toc_extractor.koplugin](https://github.com/michael-galaxy/toc_extractor.koplugin)：多级目录识别思路。
- [zacharydenton/boko](https://github.com/zacharydenton/boko)：AZW3 转换引擎，随包附带其 ARMv7 静态二进制 `bin/boko`（v0.6.0，GPL-3.0-or-later），许可证文本见 `bin/LICENSE.boko`。

本插件运行于 [KOReader](https://github.com/koreader/koreader) 之上。
