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

# v9.11 · 2026-11-10

# weread_K4 v9.11 · 2026-11-10

### Fixed / 修复

- 修复弱网下扫码登录因连接关闭被误判为失败、会话被中断的问题；无 HTTP 状态的请求一律视为传输暂态，继续轮询到会话过期。
  Fixed QR login being aborted when a weak-network poll hits a closed socket; requests without an HTTP status now stay pending until the session expires.
- 二维码对话框改为延迟 0.2 秒渲染并加入会话守卫，避免 Kindle 首帧刷新导致二维码显示不完整。
  Deferred QR dialog rendering by 0.2s with session guards to prevent first-frame clipping on Kindle.

# v9.10 · 2026-11-10

# weread_K4 v9.10 · 2026-11-10

### Fixed / 修复

- 扫码登录提示改为底部锚定条，不再遮挡二维码；取消、超时、失败、完成路径统一关闭提示。  
  QR login hints now appear as a bottom-anchored bar instead of covering the QR code; the hint closes on every exit path (cancel, timeout, failure, completion).
- weread-only 模式下「设置」等菜单项恢复可选：收敛菜单改用与完整菜单同源的 TouchMenu，子菜单、勾选态与方向键导航一致。  
  In weread-only mode, menu entries such as Settings are selectable again: the compact menu now uses the same TouchMenu as the full menu, with working submenus, checkmarks and D-pad navigation.

# v9.9 · 2026-11-09

# weread_K4 v9.9 · 2026-11-10

### Fixed / 修复

- Cookie 续期不再在服务端确认失效会话却返回无效会话密钥时误报成功。  
  Cookie renewal no longer reports success when the server acknowledges a dead session but returns an invalid session key.
- 重新登录后自动清除页脚「登录已过期」提示并恢复阅读时长上报。  
  After a successful re-login, the "login expired" footer hint is cleared and reading-time reporting resumes automatically.
- 二维码登录无需扫码即可用 Back 取消、Menu 退出 KOReader。  
  QR login can be cancelled with Back or quit with Menu without scanning.
- 服务端返回重复 Set-Cookie 头时不再误判续期状态。  
  Renewal state is no longer misjudged when the server sends repeated Set-Cookie headers.
