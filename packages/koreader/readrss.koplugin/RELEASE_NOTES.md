# v1.0.6 · 2026-12-27

## Subscription consistency / 订阅一致性修复

New version number so Storefront can detect the update. Includes all v1.0.5 revised fixes.

- Unsubscribed sources disappear immediately from filters, ordinary news and future refreshes.
- All subscription management uses original URL identity; same-name sources remain distinct.
- Existing favorites, reading state, refresh history and ReadRSS data are preserved.
- 72 Lua files syntax-checked, 32 unit and 51 simulated integration tests passed. Physical BOOX verification pending.

Install: close KOReader, update ReadRSS via Storefront or replace the plugin folder with this ZIP. Do not delete the readrss data folder.

SHA256: `7d1a7cac18b8b686c388ef000357336e4676237ff9ec7b22394d6d06db03d93d`

# v1.0.5 · 2026-12-26

## v1.0.5 正式修订版（12月27日）

- 统一订阅管理、筛选、刷新和退订，以原订阅 URL 为唯一识别依据。
- 退订后立即从普通新闻、筛选、未读和后续刷新中移除；保留原有收藏、已读记录和刷新历史。
- 修复同名订阅混淆、多源共享文章归属和导入重复问题。旧缓存无须清除；无法确定归属的旧文章留在缓存，正常刷新后恢复归属。
- 保留之前的固定全屏菜单、RSSHub 本地实例及全部 v1.0.5 改进。
- 72 Lua files checked; 32 unit and 51 simulated integration checks passed. Physical BOOX testing pending.

版本号仍是 1.0.5，请完全退出 KOReader 后手动覆盖 readrss.koplugin，保留 readrss 数据目录。

# v1.0.4 · 2026-12-26

## v1.0.4 正式版

整合 v1.0.4 的四轮测试版改进。

- RSSHub 订阅中心分组、官方公开实例列表及手动检测、自定义 HTTP/HTTPS 实例。
- 选定默认实例后日常刷新不预扫公共实例；支持设备可用时绑定 Wi-Fi，或启用本地实例可达优先。
- 保留最近十次刷新结果，可重试失败源，并按需检查 RSSHub 备用路径。
- 全流程进度显示为 `更新中 0/41` → `更新中 41/41`，计算包含联网准备、必要的实例检查、内容获取和保存，不显示内部检测过程。
- 兼容原有订阅、缓存、收藏和设置，以及 SimpleUI 快捷方式，不需要重新导入。

61 个 Lua 文件语法检查、全部单元测试、63 源及完整模拟回归通过；真机效果仍需实际验证。

SHA256: `0f4d5e2d96849f0f7225b208b440f12f6c7e62f9961bcb3ba4e5fe925553dad3`

# v1.0.3 · 2026-12-25

## v1.0.3 正式版
本版汇总 v1.0.3-test.1–test.11，保留原有订阅、收藏和阅读记录。

- 下拉刷新支持当前订阅/全部订阅，顶栏分阶段显示下拉、松手更新与进度，回撤可取消。
- 正文音量键先翻页再切换文章；标题字号独立，中文混排及窄屏表格排版改进。
- 分类菜单、统一图标、紧凑筛选按钮，新增 RSSHub 订阅立即可选。
- 正文图片按需加载、显示加载状态与重试入口；自适应内存预算与诊断日志。
- 支持 SimpleUI 快捷操作、保留原卡片布局及独立 readrss 数据目录。

### 安装/更新
退出 KOReader，替换 plugins/readrss.koplugin 文件夹；保留 koreader/readrss 数据目录。已通过 48 个 Lua 文件语法检查、单元测试和完整模拟回归；不同设备的触摸、渲染行为仍可能有所差异。

基于 QuickRSS 的 MIT 开源代码，保留原许可。

# v1.0.2 · 2026-12-25

## 独立数据目录与内存优化 / Memory efficiency

- 独立 `koreader/readrss/` 数据目录，不自动访问或修改原 QuickRSS 数据。首次升级必须手动复制需要的数据。
- 正文按篇存入 `readrss/bodies/`，列表使用轻量索引，按需加载当前正文，保留订阅及收藏，不新增篇数限制。
- 封面只解码一次，图片先检查像素尺寸和当前内存；超预算图片使用单图预览或原图链接。
- 内存紧张时自动降低后台并发至 1–2，正常最多 3；重型图片任务串行。
- 重新排版先释放旧 HTML 控件，退出阅读器释放正文及缓冲；本地启动日志和关于页内存诊断。
- 独立 SimpleUI 操作，原 QuickRSS 未启用时兼容旧操作 ID。

### 迁移（务必先退出 KOReader）
将旧 `quickrss/` 中的 `feeds.opml`、`settings.lua` 复制到 `readrss/`。如需历史和收藏，再复制 `cache.lua`、`cache.lua.old`（若有）和 `images/`。不要删除旧文件，也不要复制 workers。用本包 `readrss.koplugin` 替换插件目录。旧缓存首次转换可能稍慢。

### 验证
30 个 Lua 文件语法检查、63 源刷新模拟、缓存迁移与读取、图片头检查、内存调度等测试通过；300 篇模拟文章的 Lua 堆从约 11.7 MiB 降到 0.9 MiB（不是设备整体内存）。尚需 BOOX 真机测试，不能保证避免所有 Android 系统强杀。

English: Independent data directory, disk-backed article bodies, adaptive concurrency, bounded image decoding and explicit widget cleanup. Manually migrate your data while KOReader is closed.
