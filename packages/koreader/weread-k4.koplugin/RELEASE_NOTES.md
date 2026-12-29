# v9.16 · 2026-12-18

**本版要点**
- 大书架同步恢复：`/shelf/sync` 使用仅针对该 API 的 16MiB mid-body 上限，解决约 10k 本书响应被默认 4MiB 截断的问题；缓存写成功才记账，错误响应不再落盘为空书架。
- 修复 K4 FAT-like 文件系统上的凭据写入失败：chmod 成功后 755/777 不再误判，改为一次性告警，其他异常模式仍 fail-closed。
- 修复阅读中偶发“登录已过期”假阳性：无 Set-Cookie 的瞬态续期不再判真过期；成功续期清除认证计数与 latch；重启后的持久提示由首次成功上报清除。
- 近期审查修复：QR pacing 小数 token、离线上传 owner 释放、单章 EPUB 补 `toc.ncx` 并 fail-closed、pacing defer 重排而非计失败、Cookie 满额仍更新已有键、gateway API 分接口限额。
- 传输层仅支持 LuaSec；移除休眠的 k4tls 绑定与 Rust TLS 资产，旧 `WEREAD_TLS_BACKEND=k4tls` 安全回退。
- 移除扫码登录页的一次性第三方插件风险提示；README 与 About 版本同步为 v9.16。

**升级注意**
- K4 的 `/mnt/us` 不保留 POSIX 权限：chmod 600 成功后 stat 仍可能是 755/777；插件会记录一条告警并继续持久化，这是文件系统限制。
- 传输仅使用 LuaSec；解压后应得到顶层 `weread_K4.koplugin/`，复制到 `plugins/` 后重启 KOReader。
- 大书架使用 16MiB 作为防失控上限，并非建议占用量；同步后缓存 30 分钟内不再后台重复拉取属于预期行为。

**已知限制**
- 服务端真实过期（HTTP 401/403、短 `wr_skey`、明确 invalid session）仍需重新扫码登录。
- ProgressSync 在无网络等待后会记录 `pull retries exhausted`；这是离线告警，不是插件崩溃。
- KOReader 自身的 `liblipclua`、`taps_and_gestures` 警告与本插件无关。
- K4 偶发离线/掉线仍可能导致进度上报或同步短暂失败；恢复网络后会自动重试或在下次打开重试。
- 发布 tag 对应的 CI verify 首次因 ANSI 色码导致精确 grep 失败；已在 main 上修正为 `luacheck --no-color`，不影响本包内容。

**包信息**：291,265 B · SHA256 `b1d01f65adf0ebccba9f29b804e2851834e9b832f7ad4a42c750bb9aee3870f9` · 基准 `b0a3a99` · 发布 `1f61473` · `0.6.0-k4-v9.16`

# v9.15 · 2026-12-08

**本版要点**
- 新增「安全模式」
- 新增「请求节流」
- 阅读时长上报改为实时直发
- 移除离线补报
- 「心跳报文省略位置」默认关闭，可手动开启
- 服务端按书致命错误码立即终止下载与上报
- 认证失败二次确认

**升级注意**
- 旧配置里 `watermarks/ledgers/watermark` 会被安全清除，不影响其它设置与进度同步。
- 心跳省略位置默认关；此前显式开启的保留。
- 离线时长不再补报，升级前积压不会补发。
- 传输后端为 LuaSec；解压得顶层 `weread_K4.koplugin/`，复制到 `plugins/` 重启。

**已知限制**
- K4 无 IPv6，DNS 偶发返回 IPv6 地址会短暂失败，已由过滤+单次重试恢复。
- Wi-Fi 图标只表示链路连接，不代表服务可达。
- 上报同步内联，个别 tick 可能略超 1 秒（有预算与翻页避让）。
- 心跳省略位置需服务端兼容，被拒后该书本会话回退完整报文。

**包信息**：278,782 B · SHA256 `4a45dc82983cdef63f65ec26dfece21d7ab6413b471077e1eaed3203ca4f8f30` · 基准 `7a99b73` · `0.6.0-k4-v9.15`

# v9.14 · 2026-12-02

# weread_K4 v9.14 · 2026-12-02

### Fixed / 修复

- 封面 URL 归一化补 `/s_` token（port upstream cc100e0，PR #186）：小图封面源不再停留在低清 token，统一升级到 t9_；整本 EPUB 发布封面经同一 helper 同步受益。
  Cover URL normalization now also maps the `/s_` token to `/t9_` (ported from upstream cc100e0, PR #186); small cover sources no longer stay low-resolution, and the full-book EPUB published cover benefits through the same helper.

### Changed / 变更

- 位置映射全书分支由逐章线性扫描改为二分查找，并支持 `options.catalog` 预构建目录复用（port upstream 81e139a，#170）：`capture_local` 将章节目录缓存进 `document_context`，read-report tick 不再每 30 秒重建目录（上游同项改造实测 2290.7ms → 119.8ms）。
  The full-book branch of position mapping now binary-searches the nondecreasing cumulative word counts and accepts a prebuilt catalog via `options.catalog` (ported from upstream 81e139a, #170); `capture_local` caches the catalog in `document_context` so the per-tick read report stops rebuilding it (upstream measured 2290.7ms → 119.8ms for the same change).

# v9.13 · 2026-11-15

### Added / 新增

- 扫码登录限时自动关闭：提示条如实显示「请在 5 分钟内扫码，超时将自动关闭」，到期静默关闭不弹窗；轮询超时 8s→3s（K4 菜单式交互下 UI 不冻结）。
  The QR login dialog auto-closes silently after 5 minutes; polling timeout reduced from 8s to 3s to eliminate UI freezes on K4.
- 下载器图片逐项写盘：每张图片下载成功后立即写入暂存目录，单章累计上限 64 MiB / 200 张（不再全量驻留内存）。
  Chapter images are written to the spool directory immediately after download; per-chapter cumulative limits (64 MiB / 200 images) prevent OOM.
- 下载前自动清理页缓存（Kindle 限定）：扩大下载前可用内存余量；download_perf 每行附 memfree_kb 供崩溃取证。
  Page cache is dropped at download start on Kindle devices; download_perf now records MemFree for post-crash forensics.

### Fixed / 修复

- 断点恢复后成功补下的章节不再被旧失败记录阻止发布整本 EPUB（D-01）。
  A chapter that failed in a previous session and succeeded on resume is properly cleared from the failed list, allowing the book to publish.
- 资产元数据写入失败时章节不再被标记为完成（D-04），避免恢复后生成缺图 EPUB。
  Asset metadata write failures now fail the chapter instead of marking it complete.
- 章节正文响应补硬性 8 MiB 大小限制（D-06）。
  Chapter shard responses now have a hard 8 MiB size cap.
- k4tls 从主线剔除：菜单 Rust TLS 条目删除、settings 恢复删除；LuaSec 为主线唯一传输后端。k4tls-archived 分支保留完整功能。
  k4tls removed from the mainline: menu entry and settings restore removed; LuaSec is the sole transport backend. Full k4tls code preserved in the k4tls-archived branch.
- main.lua init 的 pcall 防御修正（require 求值在 pcall 之前），standby_guard 缺失不再导致插件加载失败。
  Fixed init pcall defense: require evaluation now properly wrapped, preventing plugin load failure on missing standby_guard.
- 账号管理从设置移入主菜单账号子菜单（菜单简化，单一入口）。
  Account management items consolidated into the main menu account submenu, removed from Settings.


- 登录菜单项会话状态化显示：Cookie 过期显示「会话已过期 · 用户名」，重启后由持久 footer hint 快照兜底。
  The login item now reflects session state rather than credential presence alone, with a persisted footer-hint snapshot across restarts.
- 登录项长按清除账户：`hold_callback → confirmClearAccount`（ConfirmBox 二次确认）。
  A hold gesture on the login item routes to the existing confirmClearAccount dialog.

### Changed / 变更

- 2026-11-12 三仓审查后，`tools/check_version_sync.py` 同时校验 `README.md` 的版本字面量；`client.lua` 的 k4tls 注释与默认后端（`luasec`）对齐；`README.md` 三处版本更新为 v9.12。
  After the 2026-11-12 three-repo audit, the version gate also checks README.md, the k4tls comment matches the actual luasec default, and README quotes v9.12.

# v9.12 · 2026-11-10

# weread_K4 v9.12 · 2026-11-10

### Fixed / 修复

- 修复扫码登录底部按键提示条始终不显示的问题：`UIManager:show()` 不带刷新类型时 KOReader 会直接丢弃硬件刷新，提示条画进了缓冲区却从未上屏；现改为非闪烁刷新、只覆盖提示条区域。
  Fixed the bottom key-legend bar never appearing during QR login: `UIManager:show()` without a refresh type drops the e-ink refresh entirely, so the bar was painted into the framebuffer but never reached the panel; the legend strip is now refreshed explicitly with a non-flashing update.
