# v160 · 2026-11-27

## v160 —— 菜单重组，关于重写

### 菜单
原来十几项平铺在一层，现在按用途收成五组：

| 分组 | 内容 |
|---|---|
| 推荐流 | 已登录时显示，点击加载推荐流 |
| 阅读设置 | 字号、字体族、段落缩进、显示图片、回答问题人头像、头像大小 |
| 排版与刷新 | 图片排版、刷新模式（全刷 / 局刷 / 局刷 6 次后全刷 / Regal） |
| 缓存与导出 | 查看图片、清除图片缓存、清除页面缓存、导出 HTML、导出 EPUB |
| 设置 | 推荐流条数（6/12/18/24/30/36）、当前设置一览、关于 |

### 设置
「关于设置」的说明不再散落在各条目里，改为设置分组下的「当前设置一览」：字号、字体、缩进、图片开关、头像、图片排版、刷新模式、每批条数、登录状态、页面缓存过期时间，一屏看完。

### 关于
不再是版本特性流水账，改为「能做什么 / 怎么用 / 数据存放」三段，附当前版本号、缓存目录与项目主页。

### 其他
- 关于与设置一览改用 TextViewer，内容超过一屏可滚动（InfoMessage 会被截断）
- 补上 `DEFAULT_REFRESH_MODE`、`REFRESH_PARTIAL_COUNT` 两个在用但未声明的常量
- 版本号统一由 `PLUGIN_VERSION` 常量驱动

### 一并带入仓库的历史改动（v155–v159）
- v159 推荐流条数可设置（6 的倍数，默认 12，分页预算随之放大）
- v158 修复字体设置崩溃（`cjkFontFaces` 未定义导致 `attempt to call a nil value`）
- v156–v157 字体族名匹配设备字体文件、纯西文字族自动换用同族中文字体

# zhihu.koplugin154 · 2026-11-25

## v154

**New: Refresh Mode (设置 → 刷新模式), default Regal**

| Option | What it does |
| --- | --- |
| 全刷 (Full Refresh) | every repaint asks for `full`: cleanest, ~1s per refresh on Kindle |
| 局刷 (Partial Refresh) | every repaint asks for `partial`: fastest, ghosting builds up |
| 局部刷新 6 次后全刷 | 6 partial page turns, then one full; the picture pass counts as that full |
| Regal 刷新 (Regal, Default) | asks for `flashpartial`; on REAGL panels the driver turns it into a Regal update (high quality, no black flash), falls back to a flashing partial elsewhere |

**Article pictures are no longer refreshed one by one**

- downloading no longer touches the screen at all (the old per-image `setContent` + repaint path is gone)
- once the whole batch is on disk, the next page turn paints all pictures together with the turn itself: one turn, one refresh
- idle fallback: if no page turn happens within 8s the pictures are painted anyway, so a last page can never hide them
- failed downloads keep the `[图片]` placeholder

Install: copy `zhihu.koplugin` into `koreader/plugins/` and restart KOReader.

# zhihu.koplugin153 · 2026-11-25

## v153

### 头像放大 (Avatar size)
- v151 的头像只有正文字号的 1.4 倍（约 30px），e-ink 上几乎看不清；现在默认按正文字号 **4 倍**显示（字号 22 时约 88px），仍受屏幕宽度 16% 上限约束
- 新增「头像大小 / Avatar Size」菜单：小（3 倍）/ 大（4 倍，默认）/ 超大（5 倍）
- 头像源图优先取知乎 `_xl` 大图版本，取不到自动回退原图，放大后不发虚
- 已下载过的头像无需重新下载

### 设置项中英文对照 (Bilingual settings)
- 菜单每一项统一按「中文 (English)」显示，例如「显示图片 (Show Images)」「清除页面缓存 (Clear Page Cache)」
- 覆盖：推荐流、扫码登录、退出登录、字号、段落首行缩进、图片排版、头像开关/大小、字体设置、图片与缓存清理、导出、关于，以及自定义字体对话框按钮

### 安装
下载 `zhihu.koplugin_v153.zip`，解压后把 `zhihu.koplugin` 文件夹放进 `koreader/plugins/`，重启 KOReader。

# zhihu.koplugin132 · 2026-09-09

zhihu.koplugin132

# zhihu.koplugin128 · 2026-08-31

zhihu.koplugin128
