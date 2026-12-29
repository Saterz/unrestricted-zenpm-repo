# v1.2.12 · 2026-12-13

## v1.2.12

新增低频诊断日志以定位「无传输不关闭」：每约 60 秒在看护运行时记一行 wd diag（idle/offline/ip/bytes/last_bytes/traffic），并在看护启动时记 watchdog armed + baseline bytes。用于区分「看护没 arm」与「bytes 被持续刷新导致 idle 计时反复归零」。休眠期间不写，看护判定逻辑与 v1.2.11 完全相同，仅加日志。

Added low-frequency watchdog diagnostic logging (one line per ~60s) to pinpoint "no auto-close on idle". Watchdog decisions are identical to v1.2.11 — logging only.

# v1.2.11 · 2026-12-11

## v1.2.11

修复「长时间无传输不自动关闭」：看护改用 os.time() 真实时间戳累计，息屏/唤醒不再清零计数，唤醒后第一条 tick 直接把息屏时长算进去，达 2 分钟无网络 / 5 分钟无传输即自动关闭。挂起路径仍零 fork / 零 LIPC，不影响息屏省电。

Fixed no auto-close after prolonged inactivity: the watcher now uses os.time() real timestamps instead of tick counters, so screen-off/wake cycles no longer reset it. Note: this is a KOReader-side watcher; it stops when KOReader exits.

# v1.2.10 · 2026-12-11

## v1.2.10

修复 KOReader 首页（Home Screen）关于弹窗排版居中：所有弹窗改用自包含的 LeftInfoMessage（TextBoxWidget 写死 alignment=left），首页与阅读页排版完全一致——三个标题顶格、其余缩进两个全角空格。

Fixed centered About popup on KOReader Home Screen: all popups now use a self-contained LeftInfoMessage with alignment hardcoded to left, so Home Screen and reading view render identically.

# v1.2.9 · 2026-12-10

## 变更
- 目录查找回退到 v1.1.6 稳定方案：每次调用实时定位（显式 FB_HOME → config.xml 的 id 扫描 → 固定路径兜底），只判目录存在；移除持久锁 /tmp 缓存与严格文件校验，根治重启/挂起后偶发「找不到 KUAL 扩展目录」。
- 关于页排版：仅「网页文件管理器 / 当前状态 / 依赖项目」三行顶格，其余行缩进两个全角空格。
- 精简两个脚本注释：删除版本迭代、由来解释、实现方案叙述，仅保留功能区介绍与可修改参数说明；功能代码零改动。
- 弹窗左对齐（alignment=left）。

## 安装
下载下方 asset `kofb.koplugin_v1.2.9.zip`，解压后将 `kofb.koplugin` 文件夹放入 `koreader/plugins/`。核心程序仍需按 README 从仓库安装 KUAL 补丁。

稳定性：176+11 项测试连续 3 轮全过，语法检查通过。

# v1.2.2 · 2026-12-10

## v1.2.2 — 固定目录锁定，根治偶发「找不到 KUAL 扩展目录」

两份 crash.log 显示两次启动失败都紧跟长时间 suspend/resume，且 `fork failed` 为 **0 次** —— 此前 v1.2.1 的 fork 自愈并未命中真因。

**真正原因**：resume 后 `/tmp` 被清、原缓存 `/tmp/fb_ext_dir` 丢失，叠加 `/mnt/us` 挂载瞬时抖动，顶层 `find_ext` 全量扫描偶发失败 → 误报「找不到目录」，而目录与文件其实都在。

**修复**：既然按指引安装的目录固定不变，改为 **一次定位、持久锁定**：找到后写入 `/mnt/us/.kofb_ext_lock`（持久存储，不受息屏/清 `/tmp` 影响），此后每次直接读锁定值，稳态零扫描、零 fork；仅当锁定目录失效（卸载/挪走）才重扫。另在 start 失败路径写诊断日志 `/tmp/fb_ext_diag.log`（记录目录、锁定/缓存值、核心与端口日志尾部），便于日后提取定位。

**若仍复现请提取**：`/tmp/fb_ext_diag.log` 及 `crash.log` 中含 `kofb` 的行。

### 安装
把 `kofb.koplugin` 目录放入 KOReader 的 `plugins/` 下，重启 KOReader；需先按仓库 https://github.com/Gh9518/kindle-filebrowser-optimized 指引安装 KUAL 补丁并让核心就位。

---

## v1.2.2 — Persistent directory lock fixes intermittent 'extension not found'

Both crash logs show failures right after long suspend/resume with **zero** `fork failed` — v1.2.1's fork self-heal missed the real cause.

**Root cause**: on resume `/tmp` was cleared, losing the `/tmp/fb_ext_dir` cache, and transient `/mnt/us` mount jitter made the top-level scan fail — while the directory and files were intact.

**Fix**: locate once and lock persistently to `/mnt/us/.kofb_ext_lock` (survives suspend/tmp clears); steady state is zero-scan, zero-fork; re-scan only if the lock becomes invalid. Start failures now write diagnostics to `/tmp/fb_ext_diag.log`.

**If it still recurs, extract**: `/tmp/fb_ext_diag.log` and the `kofb` lines from `crash.log`.
