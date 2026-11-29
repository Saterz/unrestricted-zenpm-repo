# v1.1.6 · 2026-11-23

## v1.1.6 更新 / What's new

**根治「锁屏后解锁不了、需按电源键硬重启」**

crash.log 证据：服务运行期（08:48–09:27）密集出现 suspend/resume 震荡（间隔 25s/43s/36s/11s…），服务关闭后震荡完全消失。元凶是 v1.1.0 引入的「活动常亮」写 powerd `preventScreenSaver`：传输时置 1 顶住挂起，v1.1.4 又把释放推迟到解锁后，若某次挂起未走到解锁则标记永久残留 → 锁屏卡死。

修复：**彻底移除 wake/sleep 活动常亮机制** —— 插件不再写 preventScreenSaver，删除 `wake`/`sleep` 子命令与相关状态/常量，屏幕唤醒/息屏 100% 交还 KOReader 与系统；仅 `stop` 保留一次清 0 兜底（兼容 KUAL 混合启动，属释放、不顶住挂起）。判定逻辑（iptables 80 端口双向计数）与自动关闭逻辑不变。

传输保活依赖 KOReader 默认息屏策略（前台操作时通常不息屏，影响很小）。

---

**Fixed: can't unlock after locking the screen (hard reboot required)**

crash.log evidence: dense suspend/resume oscillation while the service ran (08:48–09:27, gaps of 25s/43s/36s/11s…) that vanished after it stopped. Culprit: the v1.1.0 "activity wake" writing powerd's `preventScreenSaver` (set to 1 during transfer, blocking suspend) with v1.1.4 deferring release to unlock, so a suspend that never reached unlock left the flag stuck.

Fix: **removed the wake/sleep mechanism entirely** — the plugin never writes preventScreenSaver, dropping the `wake`/`sleep` subcommands and related state/constants; waking/sleeping is 100% back to KOReader and the system. Only `stop` keeps one clear-to-0 safeguard (for mixed KUAL launches; a release, not a block). Detection (bidirectional iptables port-80 counters) and auto-close are unchanged.

## 安装 / Install

将 `kofb.koplugin.zip` 解压到 KOReader 的 `plugins` 目录，重启 KOReader。依赖「网页文件管理器 2」KUAL 包 v2.0.9+。

# v1.1.5 · 2026-11-22

## v1.1.5 更新 / What's new

**根治「看护轮询拖住 UI 线程导致的卡屏」**

结合两份 crash.log 与 aat 每 2 秒心跳定位：一次卡屏时事件循环停摆，恰好停在看护恢复之后。根因是自动关闭看护（每 10 秒）与网络恢复监听（每 3 秒）在 KOReader 主线程同步 `io.popen("sh fb_bridge.sh probe")`，而 probe 内含 iptables 全表遍历 + `ifconfig`×4 + `ps`，在低内存 PW4 上、叠加 Storefront 后台联网时可长时间阻塞 UI 线程。

修复：新增后台 `probe_file` 子命令，把「状态/IP/字节」三态原子写入缓存文件；看护与网络监听改为只读缓存（一次文件读，零 fork / 零阻塞），并后台刷新下一轮。缓存缺失时首轮回退一次同步探针。菜单/启动等低频即时查询仍用同步 probe，交互不受影响。判定逻辑（iptables 80 端口双向计数）保持不变。

---

**Fixed: screen freeze caused by the watcher stalling the UI thread**

Two crash logs plus the aat 2-second heartbeat pinpointed it: the event loop stalled right after the watcher restored. Root cause: the auto-close watcher (every 10s) and network watcher (every 3s) synchronously `io.popen("sh fb_bridge.sh probe")` on the main thread; probe walks the full iptables table, runs `ifconfig`×4 and `ps`, which on a low-memory PW4 with Storefront fetching in the background blocks the UI for a long time.

Fix: a new background `probe_file` subcommand atomically writes the three-state result to a cache file; the watchers only read the cache (one file read, zero fork / zero blocking) and trigger a background refresh for the next round. A one-time synchronous fallback covers a missing cache. Low-frequency user-triggered lookups keep the synchronous probe. Detection logic (bidirectional iptables port-80 counters) is unchanged.

## 安装 / Install

将 `kofb.koplugin.zip` 解压到 KOReader 的 `plugins` 目录，重启 KOReader。依赖「网页文件管理器 2」KUAL 包 v2.0.9+。

# v1.1.4 · 2026-11-22

## v1.1.4 更新 / What's new

**根治「服务运行中息屏导致卡死、需按电源键硬重启」**

crash.log 显示两次强制重启都发生在等待自动关闭期间息屏、且日志无任何退出记录。根因：`onSuspend` 在 suspend 电源关键路径中同步 `io.popen` fork shell 并对 powerd 的 `preventScreenSaver` 做 LIPC 写，与系统息屏流程竞争而挂死在挂起中途。

修复：挂起时只改内存状态——**零 fork / 零 LIPC / 零阻塞**；状态复查、常亮清理、看护恢复全部延迟到解锁后（电源关键路径之外）执行。挂起冻结期间服务进程不耗电。

另：无传输关闭提示精简为「长时间无数据传输，已关闭网页文件管理器」，去掉易误解的具体分钟数（英文：Web File Browser closed after a period of inactivity.）。

---

**Fixed: freeze when locking the screen while the service runs (required a hard reboot)**

Both forced reboots in crash.log happened while locking during the auto-close wait, with no exit record at all. Root cause: `onSuspend` synchronously `io.popen`-forked a shell and did an LIPC write to powerd's `preventScreenSaver` inside the suspend power-critical path, racing with the system's sleep flow and hanging mid-suspend.

Fix: on suspend it now only touches in-memory state — **zero fork / zero LIPC / zero blocking**. Status rechecks, awake-flag cleanup and watcher restoration are all deferred until after unlock (outside the power-critical path). The frozen service consumes no power.

Also: the idle-close notice is simplified, dropping the potentially misleading minute count.

## 安装 / Install

将 `kofb.koplugin.zip` 解压到 KOReader 的 `plugins` 目录，重启 KOReader。依赖「网页文件管理器 2」KUAL 包 v2.0.9+。

# v1.1.3 · 2026-11-20

网页文件管理器 2 · KOReader 快捷方式 v1.1.3

修复「正在传输大文件到 5 分钟被误判无传输而自动关闭」：
- 根因：v1.1.1 把判定源改为 filebrowser 进程 IO（rchar+wchar），但 Go HTTP 服务下载/上传走 sendfile(2) 零拷贝，数据不经用户态 read/write，字节不涨，于是真实传输被误判为无传输。
- 修复：判定源改回内核层 iptables 80 端口双向累计字节——只统计访问本服务的包（剔除 Storefront 等其它程序联网），sendfile 同样经过 netfilter 被如实计数。
- 关键补充：新增出站 spt:80 计数，纯下载（出站流量）不再被漏判；INPUT dpt:80 + OUTPUT spt:80 一条 iptables -L 取全，仅 1 次 fork。
- 两端同步：KUAL 包 v2.0.9 的 idle.sh/start.sh 同样修复，判定逻辑一致。无数据 5 分钟仍会正常自动关闭。

v1.1.3 fixes 'real transfer misjudged as idle and auto-closed after 5 min':
- Root cause: since v1.1.1 the activity source was the filebrowser process IO (rchar+wchar), but Go's HTTP server uses sendfile(2) zero-copy for downloads/uploads — data bypasses userspace read/write, so the counter never grows and a real transfer looks idle.
- Fix: detect activity from kernel-level iptables bidirectional byte counters on port 80 — only this service's traffic counts (other apps excluded), and sendfile is counted by netfilter.
- Key addition: an outbound spt:80 counter so download-only traffic is no longer missed; INPUT dpt:80 + OUTPUT spt:80 read in one iptables -L, single fork.
- Both sides synced: KUAL package v2.0.9 applies the same fix; 5-minute idle auto-close still works.

# v1.1.2 · 2026-11-18

网页文件管理器 2 · KOReader 快捷方式 v1.1.2

可观测性优化（不改变功能逻辑）：
- 为关键事件增加结构化日志，统一 kofb: 前缀：插件加载、启动成功/失败、关闭、自动关闭（含原因）、挂起/恢复（含防抖作废）、网络恢复。
- 排查时可在 KOReader 的 crash.log 中执行 grep kofb: 快速定位插件行为，无需再靠猜测——此前版本在日志中完全没有痕迹。
- 仅在离散事件记录，轮询热路径（每 10 秒看护 / 每 3 秒网络监听）不打日志，不增加低内存设备的日志膨胀与开销。
- README 新增更新日志（Changelog）章节，汇总各版本演进。

v1.1.2 observability update (no functional changes):
- Structured logs for key events with a unified kofb: prefix: load, start success/failure, stop, auto-close (with reason), suspend/resume (incl. debounce cancellation), network recovery.
- Grep 'kofb:' in KOReader's crash.log to trace plugin behavior — earlier versions left no trace in logs at all.
- Discrete events only; the polling hot path (10s watchdog / 3s network watcher) stays silent, so no log bloat or cost on low-memory devices.
- README gains a Changelog section summarizing version history.
