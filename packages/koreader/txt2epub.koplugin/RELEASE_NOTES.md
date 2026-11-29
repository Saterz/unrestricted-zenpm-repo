# v2.1.0 · 2026-11-15

修复真机日志里的两个问题，并新增 Markdown / HTML 自解析。

**1. 大文件 .doc 转换「有正文、无目录」**
根因：`big_novel.doc` 的 363 个标题全部使用 U+3000 全角空格（`第1章　章节标题1`），旧 `chapterTitle` 的后缀校验只认 ASCII 空白/标点，导致「正文标题 0」→ 不重切；再叠加硬切 15 片只有第 1 片进目录，最终 nav/ncx 只剩 1 条。
修复：Unicode 空白/中文标点归一化、第二层「纯文本重建」兜底（DOM 无块级标签时）、`<br>` 切分、所有硬切分片都进目录；日志新增「重切分方式」与「DOM HTML 样本（前 160 字节）」。
实测：真机场景从「正文标题 0 / 章节 15」变为「**正文标题 363 / 章节 363 / 363 条多级目录**」。

**2. 大 .docx 转换导致 KOReader 被 `Killed`（无 EPUB）**
根因：CRC-32 每字节调用 3 次 `bxor`，旧实现是逐位 32 次循环 + 幂运算，2.8 MB 内容在 Kindle ARM 上耗时分钟级并持续占内存，被内核 OOM killer 杀死（crash.log 无 Lua 堆栈）。
修复：`bxor` 优先 `bit.bxor`(LuaJIT)/`bit32.bxor`，否则半字节查表；解析完立刻释放 ZIP 原始缓冲，段落序列逐段消费置空。实测 2.8 MB STORED docx：LuaJIT **2.02s → 0.36s**、Lua 5.3 **14.82s → 0.70s**，EPUB CRC 校验仍正确。

**3. 新增 .md / .markdown / .html / .htm 插件自解析**（`markup.lua`）
Markdown ATX/Setext 标题、代码块、列表、行内标记；HTML `<title>` 作书名、`<h1>`~`<h6>` 作多级标题，剥离 script/style、解码实体，UTF-8 与 GBK 均可。不依赖 KOReader 是否支持该格式。

**4. 发布包改为含顶层目录** `txt2epub.koplugin/`：解压即得插件目录，直接拷入 `plugins/` 即可。插件文件由 7 个增至 **8 个**（新增 `markup.lua`）。

**5. 测试样本与更名建议**
新增 `big_novel.txt` / `.md` / `.html` 大文件（2.2 MB、3 卷/300 章/60 节、全角空格标题）。README 新增「更名方案」：主推 `doc2epub.koplugin`；本轮按需求保持现名与安装路径不变。

验证：新增 `test_dom_unicode.lua`(42 项) 与 `test_markup.lua`(40 项)；全套 **488 项 × Lua 5.3 / LuaJIT 双解释器通过、0 失败**（17 套件）；安装模拟（解压 → 8 文件 → docx/md/html 端到端）通过。

# v2.0.1 · 2026-11-15

修复大文件 .doc 转换后「正文完整、但无目录、标题也没有排版」。

- 根因：KOReader 对旧版 .doc 的 getToc() 返回 0 条（Word 标题样式被渲染成普通 <p>），全书被按页聚合成 1 个大章再按 256 KB 硬切成 15 个续篇，nav.xhtml / toc.ncx 只剩 1 条无意义目录。
- 修复：从正文 HTML 识别「第一卷 / 第X章 / 第X节」等标题并重切章节，生成真正的多级嵌套目录（EPUB3 nav.xhtml + EPUB2 toc.ncx）与居中加粗的章节标题；已有完整 TOC 的文档不受影响，正文确实无标题时保持原行为。
- 诊断：.txt2epub.log 体检行新增「正文标题数 / 是否重切分」。
- 测试：新增 test_dom_toc.lua（41 项）+ 适配层端到端用例，全套 406 项 × Lua 5.3 / LuaJIT 双解释器通过、0 失败。

安装：解压 zip，把 7 个文件放入 KOReader 的 plugins/txt2epub.koplugin/，完全退出并重启 KOReader。

# v2.0.0 · 2026-11-15

## txt2epub v2.0.0

在 KOReader 中**打开文档 → 工具 › TXT2EPUB › 开始转换**，一键生成同名 `.epub`（含 EPUB3 `nav.xhtml` + EPUB2 `toc.ncx` 多级目录、排版精修）。**无需区分格式、无需另存为**。

### 转换路径
| 源格式 | 处理方式 |
| --- | --- |
| `.txt` | 插件自解析：标题正则 / 空格缩进识别（中文网文最佳） |
| `.docx` | 插件直接解析 OOXML：Word 标题样式 → 多级目录 + 完整正文；**纯 Lua raw DEFLATE 解压，不依赖设备 zlib** |
| `.doc` / RTF / FB2 / EPUB / HTML | KOReader 已打开文档的 DOM 兜底，附空结果体检（提取不到正文时明确提示，不交空书） |

### 本版要点
- **纯 Lua `inflate.lua`**：跨 Lua 5.1/5.3/LuaJIT，内存有界；STORED 与压缩(DEFLATE) docx 均可转换。
- **真机适配层修正**：按 KOReader 真实 TOC 字段（`title/page/depth/xpointer`）读取，修复 `.doc` 等兜底格式真机上无法转换的问题。
- **稳定性加固**：数字字符实体解码不再依赖 `utf8.char`（LuaJIT 会崩）；单个超长段落 / 无 `</p>` 边界的大 HTML 也会切分，单章 XHTML 稳定 < 300 KB，避免 Kindle 低内存卡顿/重启。
- **按钮始终可点**：无法判定源文件时弹出文件选择器让用户点选。

### 安装
下载 `txt2epub.koplugin.zip`，解压出 `txt2epub.koplugin/`（**7 个文件，勿遗漏 `docx.lua` / `inflate.lua`**）放入 KOReader 的 `plugins/` 目录，完全退出并重启 KOReader。

### 验证
全套 **304 项测试 × Lua 5.3 / LuaJIT 双解释器通过**；含 2.69 MB 大 docx、真正的 OLE2 `.doc`、STORED/DEFLATE 对照、真机安装路径模拟。诊断日志在源文件同目录的隐藏文件 `.txt2epub.log`。

详见 [README.md](https://github.com/Gh9518/txt2epub#readme) 与 [CHANGELOG.md](https://github.com/Gh9518/txt2epub/blob/main/CHANGELOG.md)。

# v1.0.0 · 2026-11-03

KOReader plugin to convert TXT to EPUB with multi-level TOC and typography presets.
一键把 TXT 转成带多级目录与排版精修的 EPUB 的 KOReader 插件。

See README.md for install & usage. 安装与使用说明见 README.md。
