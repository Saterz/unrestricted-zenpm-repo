# v0.3.1 · 2026-12-29

# MangaAlpha KOReader Plugin v0.3.1

官方通用 **KOReader** 插件 `v0.3.1` 版本，协同 **MangaAlpha `v4.11.0+`** 服务端新增电纸书阅读器「单页收藏」星标动作，并合入全仓地基稳定性清雷修复（HTTP `206` 断点续传防截断、左翻漫画方向注入、原生 EPUB 代理透传、进度回跳发件箱保护与进度序号防乱序）。

---

## 中文更新说明

### 新增功能

- **电纸书阅读器一键「收藏本页」（对接 MangaAlpha `v4.11.0+`）**
  - 阅读器顶栏右侧新增轻量的 **`☆ 收藏本页 / ★ 已收藏本页`** 按钮（黑白电纸书书架页保持极简零瀑布流、零内存增长），打开漫画时在非交互预拉车道静默同步当前卷已收藏页码，绝不阻塞首屏出图。
  - **单页 / 双页全场景适配**：单页模式点一下即可秒存当前页原图副本与缩略图至服务端（再点取消，失败自动回滚并防重复点击）；横屏双页并排展示两页不同漫画时，自动弹出纯黑白二选一弹窗「收藏左页 / 收藏右页」，严格遵循当前 RTL / LTR 阅读方向映射。
  - **老服务端优雅降级**：连接 `v4.10.0` 及更早版本服务端时，开书遇 `404` 静默降级不弹窗打扰正常看书；主动点击收藏按钮时弹出中英双语友好提示（需服务端 `v4.11.0+`）。
  - 独立新增轻量模块 `net/page_favorites_api.lua`，保持 `api_client.lua` 零膨胀并完整继承认证、代理、TLS 与零敏感头隔离策略。

### 稳定性与缺陷修复

- **HTTP `206` 断点续传防缺头损坏与临时文件清扫（`S18-F01`）**：`commitResume206` 对前缀 `.part` 缺失、长度不足、缺少或错位 `Content-Range`、受限中间分片及 `total == "*"` 统一 Fail-Closed 拒绝落盘；在途流式下载严格隔离为 `.<pid>.tmp`（异常/取消/僵尸收割全路径清理，仅中断合法前缀原子晋升为确定性 `.part`），并在启动与 EPUB 下载前自动清扫 `cache/epub_temp/` 陈旧孤儿文件（`AT-16`: `ORPHAN_PART_MAX_AGE_SEC = 3600`），防止吃光 `32 MiB` 磁盘安全余量。
- **左翻漫画阅读方向自动识别（`S18-F02`）**：`MangaReader:getEffectiveSettings` 自动注入服务端 `series.metadata.readingDirection` / `book.readingDirectionHint`（兼容 `DetailView` 包装分卷 `.raw` 解包，切卷后持续保留），同时保持用户显式系列/设备覆写优先，并统一 `ReaderChrome` 与 `RenderSlots` 的 RTL 判定逻辑。
- **原生 EPUB 专用客户端代理透传（`S18-F03`）**：在线 EPUB 移交宿主 `ReaderUI` 重建独立 `ApiClient` 时完整透传 `proxy_mode` / `proxy_url` / `proxy_username` / `proxy_password`，修复配置 SOCKS5/HTTP 代理设备在 EPUB 阅读期间进度同步与续读断网问题。
- **阅读器回跳进度发件箱防护与防乱序（`S18-F04` / `S18-F05`）**：显式回跳翻页 `flushProgressNow` 强制覆写离线发件箱旧高页码，全面收紧发件箱删除 CAS 为精确 `page` / `completed` / 单调 `write_seq` 比对（防同秒连跳 ABA 误删）；公开 `ApiClient:patchReadProgress` 自动附带单调递增 `X-FK115-Progress-Order` 防多子进程并发乱序覆盖。

---

## English Release Notes

### New Features

- **E-Ink Reader One-Tap "Save Page" Favorites (with MangaAlpha `v4.11.0+`)**
  - Added a compact **`☆ Save Page / ★ Saved`** toggle button to the reader top bar (keeping the e-ink bookshelf strictly waterfall-free with zero extra gallery memory footprint). Opening a volume fetches existing book favorites asynchronously on the non-interactive prefetch lane without blocking first-page rendering.
  - **Single-Page & Dual-Page Spread Support**: Tapping toggles the current 1-based page immediately with optimistic UI update, rollback on failure, and duplicate-tap protection. On two-page spreads, a crisp monochrome two-choice dialog (`Save Left` / `Save Right`) maps pages strictly according to the active RTL/LTR reading direction.
  - **Graceful Legacy Server Degradation**: Against MangaAlpha `v4.10.0` and older servers, initial `404` checks degrade silently with zero popup interruption, and tapping the star displays a clear localized notice (`Server v4.11.0+ required for page favorites`).
  - Implemented in standalone module `net/page_favorites_api.lua`, inheriting authentication, proxy/TLS settings, and zero forbidden CSRF headers.

### Reliability & Bug Fixes

- **Fail-Closed HTTP `206` Resume & Orphan Temp Cleanup (`S18-F01`)**: Enforced strict `Content-Range` start/length/total validation and Fail-Closed rejection when `.part` is missing or truncated; isolated in-flight downloads to `.<pid>.tmp` with full cancel/reap cleanup and atomic promotion of valid interrupted prefixes to deterministic `.part`; added automatic `cache/epub_temp/` orphan sweeping on startup and before EPUB downloads (`ORPHAN_PART_MAX_AGE_SEC = 3600`).
- **Server LTR `readingDirection` Injection (`S18-F02`)**: Automatically propagates server `readingDirection` / `readingDirectionHint` (including unwrapped `.raw` volume items across `switchVolume`) while preserving explicit per-series/device overrides and unifying `ReaderChrome` RTL checks with `RenderSlots`.
- **Native EPUB Proxy Forwarding (`S18-F03`)**: Forwarded full `proxy_mode`, `proxy_url`, `proxy_username`, and `proxy_password` when rebuilding the dedicated EPUB `ApiClient`.
- **Progress Outbox Backward-Jump CAS & Monotonic Ordering (`S18-F04` / `S18-F05`)**: Force-overwrites stale higher outbox pages on explicit backward jumps with exact `page`/`completed`/`write_seq` CAS guards, and emits monotonic `X-FK115-Progress-Order` on public `ApiClient:patchReadProgress`.

---

## 兼容要求 / Compatibility

- **Server**: MangaAlpha `v4.11.0+` unlocks single-page favorites (`GET/POST/DELETE /api/v1/.../page-favorites`); fully backward compatible with `v4.10.0` / `v4.9.0` / `v4.8.0` (legacy servers gracefully disable page favorites on `404`).
- **Client**: KOReader `v2025+` / `v2026+`.

## 安装与升级 / Install & Upgrade

1. 下载 **`mangaalpha.koplugin.zip`**（或同内容版本归档 `mangaalpha.koplugin-v0.3.1.zip`）、**`SHA256SUMS`** 与 **`SHA256SUMS.sig`**。
2. 校验完整性：`sha256sum -c SHA256SUMS`。
3. 解压覆盖设备 `koreader/plugins/mangaalpha.koplugin/` 目录后重启 KOReader（无缝保留历史配置与离线发件箱）。

完整文档 / Documentation: **[malpha.cc/clients/koreader](https://malpha.cc/clients/koreader)**

# v0.3.0 · 2026-12-27

# MangaAlpha KOReader Plugin v0.3.0

官方通用 **KOReader** 插件 `v0.3.0` 正式版本！全面协同 **MangaAlpha `v4.10.0+`** 服务端，带来三端统一自适应抗摩尔纹与服务端 16 阶抖动四维可控管线、新老服务端双向防糊与软硬抖动互斥、纯插件级零宿主污染中英双语切换、墨水屏双端共同项统一 UI 对齐以及全套稳定性与边界缺陷清零。

## 核心亮点

- **协同 `v4.10.0+`：自适应抗摩尔纹 + 服务端 16 阶抖动四维可控（`eink_offload_v1` `pipeline_rev = 2`）**
  - 在书架「设置 → 显示」与阅读器 3-Tab 抽屉「色彩滤镜」顶部同步开放四维卸载控制：**算力卸载档位**（`自动 / 锐利黑白 / 平衡 / 极速 / 关`）、**抗摩尔纹**（`智能自适应 / 纯净重采样 / 强力去网 / 关`）、**服务端抖动**（`Floyd / Atkinson / Bayer / 关`，黑白屏默认开启 16 阶无损误差扩散抖动）与**线条锐化**（`标准 / 柔和 / 增强 / 关`），完整兼容 `v0.2.0` 旧存档无缝迁移。
  - **新老服务端双向防糊（`3A`）**：连接未升级的老 `v4.9.0` 服务端（`pipeline_rev < 2`）时自动启用兼容防糊模式，对 `auto` / `pure` / `off` 注入 `descreen=0` 彻底绕开老服务端小字发灰问题，并将不支持的 `atkinson16` 自动优雅降级为 `floyd16`；连接 `v4.10.0+` 时启用降采样倍率自适应抗撞网（近 1:1 自动归零零模糊）。
  - **软硬抖动唯一职责互斥**：服务端已完成 16 阶抖动的帧在全刷、局刷与退出放大全路径强制关闭硬件二次抖动，彻底消除 Mk7/MTK 双重抖动干涉；本机渲染、`/raw` 放大或省流 JPEG 帧在支持硬件抖动的设备上全程补齐硬件抖动，同时保证 `mtk_p2sw` 高速扫页中间帧零抖动传染。
- **纯插件级中英双语切换（零宿主污染）**
  - 全新独立 `ui/i18n.lua` + `ui/i18n_en.lua` 多语言内核（绕开 KOReader 上游 `gettext` 可调用表陷阱），在「设置 → 显示」末尾新增母语自命名入口 **`语言 / Language`（`跟随系统 / 简体中文 / English`）**，仅落盘于插件本机设备配置，绝不修改 KOReader 宿主全局语言。
  - 点击切换即刻原地重绘顶栏、6-Tab 底栏、设置页并重挂书架封面，触发一次全刷干净生效；针对 `600×800` 6 寸窄屏与 `1404×1872 @ 300 DPI` 超大字号（`1.30x`）专项精简英文标签与弹窗自适应宽度，零截断零溢出。
- **墨水屏双端共同项统一 UI 对齐**
  - 与 MangaAlpha 安卓原生墨水屏客户端（标准版内置电纸书模式 & 独立专版）全面对齐书架设置与阅读器 3-Tab 设置抽屉的共同项分组位置、相对顺序与统一命名（`双页首页单放`、`全刷消残影频率`、Tab 3 `色彩滤镜` 置顶四维卸载块）。
- **边界稳定性清零（`R1..R5` + 审查加固）**
  - 修复管理员「设为作品封面」误传卸载灰图问题（强制拉取无卸载原图）；修复漫画反色模式或卸载帧下锁屏封面异常（自动回退正像缩略图）；修复横屏双页冷书宽页懒探测反向翻页跳页与半宽兄弟页缓存滞留；补齐外部远程相对旋屏事件（`IterateRotation` 含 `ccw` / `SwapRotation` / `InvertRotation`）及多页抽屉/弹窗防越权旋屏保护；修复黑夜模式全屏包装偶现白底闪屏、含空格设备名配置键清洗、`SettingsView` 从阅读器返回/云同步后重载防覆写及休眠定时器退订。
- **双语项目首页**：新增完整英文 [README_EN.md](../../README_EN.md)，中文 [README.md](../../README.md) 首行置顶中英切换栏。

## 兼容要求

- **服务端**：
  - 连接 **MangaAlpha `v4.10.0+`**：完整解锁 `pipeline_rev = 2` 自适应抗摩尔纹、`Atkinson` 16 阶抖动、`Spline36`/`Bilinear` 6 核重采样及 `koreader.*` 云同步；
  - 连接 **MangaAlpha `v4.9.0`**：自动触发兼容防糊模式，彻底消除 1px 小字发灰；
  - 连接 **MangaAlpha `v4.8.0` 及更老版本**：100% 向下兼容，白天/黑夜、中英切换、代理与远程翻页立即可用，卸载与云同步无感降级。
- **客户端**：KOReader `v2025+` / `v2026+`。

## 安装与升级方法

1. 下载资产中的 **`mangaalpha.koplugin.zip`**（或同内容版本归档 `mangaalpha.koplugin-v0.3.0.zip`）与 **`SHA256SUMS`**。
2. 校验完整性：`sha256sum -c SHA256SUMS`。
3. 解压覆盖设备 `koreader/plugins/mangaalpha.koplugin/` 目录后重启 KOReader（无缝保留历史配置与离线进度发件箱）。

完整配置教程请访问官方文档站：**[malpha.cc/clients/koreader](https://malpha.cc/clients/koreader)**。

# v0.2.0 · 2026-12-23

# MangaAlpha KOReader Plugin v0.2.0

官方通用 **KOReader** 插件 `v0.2.0` 正式版本！全面协同 **MangaAlpha `v4.9.0+`** 服务端，带来全界面白天/黑夜模式、纯 Lua HTTP/SOCKS5 网络代理与自动回退、服务端墨水屏算力卸载（`eink_offload_v1`）、`koreader.*` 三层配置跨设备云同步及可选外部远程翻页/遥控支持，并保持对 `v4.8.0` 及更老服务端的 100% 向下兼容与无缝降级。

## 核心亮点

- **全界面白天 / 黑夜模式（防硬件双反 + 零拷贝反底片补偿）**
  - 「设置 → 显示」新增界面主题三档切换：**跟随宿主（默认） / 白天 / 黑夜**，覆盖书架主壳、顶部状态栏、作品详情、内嵌设置、首次配对页、弹窗抽屉与阅读器全套界面。
  - 完整适配 KOReader 宿主夜间模式（`Screen.night_mode`）：UI 色板采用异或极性防双反状态机，杜绝开启系统夜间模式后负负得正变回刺眼白屏；书架封面、详情大封面及漫画阅读器（单页 / 切半 / 双页 / 长条分段 / 四象限看大图）全部采用上屏后零拷贝原地 `invertRect` 反底片补偿，与用户手动「漫画反色」完全解耦且切换黑夜时不清空已解码缓存。
  - 黑夜模式下使用 `smart_ghost` 智能全刷时自动参考宿主 `night_full_refresh_count` 降低夜间全刷白闪频率。
- **纯 Lua HTTP / SOCKS5 网络代理与多网络自动回退**
  - 原生纯 Lua 实现 **HTTP 明文代理**、**HTTP `CONNECT` + TLS** 与 **`SOCKS5` / `SOCKS5H`（强制远端域名解析 + RFC 1929 账密认证）**，零新增外部二进制依赖，同时对宿主 `socket.http.PROXY` 与 HTTP `30x` 重定向实行物理隔离，防止代理绕过与凭据直连泄漏。
  - 全连接池统一收口（书架、详情、阅读、封面、锁屏与保活流量零旁路），支持 **关（默认） / 自动 / 始终** 三档模式：
    - **自动模式**：通过零凭据 `/health` 强指纹探活（强验 `service == "mangaalpha"`，免疫公共网络登录页假 200 响应），局域网直连可用时直连、不可达或网络切换时自动无感回退至网络代理；
    - **始终模式**：强制经代理通信，代理不可用时严格报错闭锁绝不静默回退直连。
  - 同步支持在首次配对页、「设置 → 账户」及 `mangaalpha.txt`（`proxy_mode` / `proxy_url` / `proxy_username` / `proxy_password`）配置并一键测试代理连通性；所有代理配置与账密永久仅存设备本地，严禁上云同步并在日志中大小写不敏感全量脱敏（含密码中携带 `@` 字符场景）。
- **协同 `v4.9.0+`：服务端墨水屏算力卸载（`eink_offload_v1`）与 `koreader.*` 云配置同步**
  - **算力卸载默认自动开启**：连接启用了 `eink_offload_v1` 的 `v4.9.0+` 服务端时，黑白墨水屏默认自动选用 **锐利黑白（`crisp_bw`）**（抗网点摩尔纹 + 16 级无损灰度 PNG 抖动），彩墨屏默认自动选用 **平衡（`balanced`）**（保色抗摩尔纹，彩墨屏支持开启去彩虹纹 `anti_rainbow`），亦可在「设置 → 显示」自由切换 `自动 / 锐利黑白 / 平衡 / 极速 / 关闭`；阅读器「色彩滤镜」抽屉顶部实时显示当前卸载生效状态。
  - **响应头唯一真相源与零二次裁剪**：严格依据实收 HTTP 响应头 `X-MA-Applied-Ops` 短路硬件预裁剪与重复裁剪/旋转，同时保留原图坐标供四象限 `/raw` 高清放大精准逆映射；遇到旧服务端、后台关闭卸载或回退响应头时 100% 无缝回退本机低内存渲染管线。
  - **三层配置跨设备云同步**：连上支持 `koreader_settings` 能力位的 `v4.9.0+` 服务端后，自动通过 `koreader.reader.global` / `series.<id>` / `device.<id>` 同步阅读与显示偏好，保护本地未推送脏改动与已删系列覆盖不丢失，并严格剥离 `api_key`、代理配置、`insecure_tls` 与 `remote_control_enabled` 等本机私密字段；旧版服务端继续保持 400 静默本地降级。
- **可选外部远程翻页 / 遥控支持（兼容 Hugo 翻页器，零暗启 `:8080`）**
  - 「设置 → 插件」新增本机开关「允许外部远程翻页 / 遥控」（**默认关闭**，永不上云），开启后响应标准 KOReader `GotoViewRel`（兼容 `GotoViewRel/0` 局域网探活零副作用）、`GotoView`、`GotoPage`、`FullRefresh`、`SetRotationMode` 事件，覆盖阅读器、书架、作品详情、内嵌设置与多页设置抽屉/弹窗（单页模态弹窗栈顶防穿透，多步遥控触达卷首/卷尾边界自动中止）。
  - 绝不自动启动 KOReader HTTP Inspector（`:8080`）或改写宿主 `httpinspector.autostart` 设置；插件设置页提供实时状态展示与手动 `[启动 / 停止 8080 远程服务]` 按钮。
- **稳定性与测试体系加固**
  - 修复阅读器清单加载态翻页误标已读完、多步遥控跨卷弹窗叠层、冷书宽图懒探测旋转重拉、单飞探活期取消队列死锁以及 `ui.theme` 双路径加载分裂等边界问题。
  - 通过完整 **Test Architecture v2.0** 验厂：桌面 5 档画像 + 封闭电纸书 5 栈铁笼（含 `160 MiB` 零 Swap 极限保命档与 Kobo/Kindle 三驱动 C 垫片）+ Android API 28/30 KVM + 三架构（`x86_64` / `armhf` / `softfp`）Fuzz/Soak + 原生 ARM64 Linux 云端 5 阶段重装验厂。

## 兼容要求

- **服务端**：
  - 连接 **MangaAlpha `v4.9.0+`**：解锁服务端墨水屏算力卸载（`eink_offload_v1`）与 `koreader.*` 云端三层配置同步；
  - 连接 **MangaAlpha `v4.8.0` 及更老版本**：100% 向下兼容，白天/黑夜模式、HTTP/SOCKS5 网络代理与外部远程翻页立即可用，卸载与云同步自动无感降级至本机模式。
- **客户端**：KOReader `v2025+` / `v2026+`。

## 安装与升级方法

1. 下载下方资产中的 **`mangaalpha.koplugin.zip`**（或归档命名同内容文件 `mangaalpha.koplugin-v0.2.0.zip`）。
2. 如需校验下载完整性，下载 `SHA256SUMS` 后在终端执行：
   ```bash
   sha256sum -c SHA256SUMS
   ```
3. 将压缩包解压得到 `mangaalpha.koplugin/` 目录，直接覆盖设备的 KOReader 插件目录（例如 Kobo 的 `.adds/koreader/plugins/`、Kindle 的 `koreader/plugins/` 或 Android 的 `/sdcard/koreader/plugins/`），重启 KOReader 即可（完整保留 `v0.1.0` 本地配置与进度发件箱）。

完整配置教程请访问官方文档站：**[malpha.cc/clients/koreader](https://malpha.cc/clients/koreader)**。

## 开源协议与致谢

- 本插件基于 **AGPL-3.0** 协议独立发布（详见包内 `LICENSE` 与 `NOTICE`），与 MIT 协议的 [MangaAlpha](https://github.com/xJogger/MangaAlpha) 服务端保持严格跨仓隔离，仅通过标准 HTTP API 通信。
- 衷心感谢 [KOReader](https://github.com/koreader/koreader) 开源社区以及 [hugo1120/opdsforcomic.koplugin](https://github.com/hugo1120/opdsforcomic.koplugin) 在电子墨水屏漫画阅读与低内存解码实践方面的启发与借鉴。

# v0.1.0 · 2026-12-22

# MangaAlpha KOReader Plugin v0.1.0

首个正式发布版本！官方通用 **KOReader** 插件，直连 **MangaAlpha `v4.8.0+`** 服务端，界面、交互与阅读体验 1:1 对齐 MangaAlpha 安卓电纸书专版，适配 6~10.3 寸黑白/彩墨屏及实体按键机。

## 核心亮点

- **1:1 墨水屏纯在线 6-Tab 书架与多版本详情**
  - 严格纯黑白直角零动画 UI，主屏采用精简顶栏系统状态栏（电量 / Wi-Fi / 时间）+ 按需显示子栏（多书库切换、4 档排序、合并同名开关与 `1/N` 快速跳页），并持久记忆上次浏览 Tab 与筛选状态。
  - 底置 **6-Tab** 导航（首页 / 书库 / 收藏 / 列表 / 历史 / 内嵌设置），内嵌设置收口 3 分页（账户 / 显示 / 插件）并直置「搜索漫画」与「退出 MangaAlpha」高频入口，支持本地设备偏好独立保存。
  - 作品详情页支持多版本下拉切换、完整简介弹窗、分卷阅读进度角标，以及冷封面虚线占位与脏区合并刷新（32 MiB 隐藏 LRU 磁盘缓存，清理临时缓存时自动保留当前休眠封面且绝不污染本地书库目录）。
- **免打字配对与一步直达入口**
  - **`mangaalpha.txt` 导入即焚**：通过 USB/MTP 放入两行文本（服务地址 + 个人 `X-API-Key`，自签内网 HTTPS 可附第 3 行 `insecure_tls=1`），首次打开自动导入并原子落盘后立即焚毁明文；亦支持手动输入 Key 或账号密码换签个人密钥。
  - **Kobo NickelMenu / Kindle KUAL 一键直达**：在 Kobo 原生主界面菜单直接一步进入 MangaAlpha 书架，退出默认返回 Kobo 原生桌面（插件设置内置一键安装与卸载）；同时支持 `MangaAlpha.mangaalpha` 文件列表直达。
- **低内存高性能漫画阅读引擎**
  - **纯子进程双通道非阻塞网络池与亮屏 Wi-Fi 保活**：支持高优交互 / 预取 / 下载三档优先级队列、64 KiB 流式写盘与纯内网 `NetworkMgr:runWhenConnected` 联网守卫；内置亮屏期 90 秒轻量 Wi-Fi 心跳保活（近期有请求自动跳过、休眠立即停表零唤醒），并在断网或页面加载失败时提供一键重连 / 重试面板。
  - **按魔数路由低内存图像管线与画幅优化**：原生 `libturbojpeg`（完整支持印刷级 Adobe APP14 YCCK/CMYK 彩色封面与正文，绕过 Kobo 32bpp BGR 下 KOReader 上游 MuPDF 越界崩溃）、直调 `libwebp` 与 Android 单体包 `ffi/webp` 兼容回退、安全 PNG 解码，支持内存预算内等比放大全屏、保守贴边自动裁白边、单页高清原图（`low_bw=0`）与冷门格式自动转 JPEG 兜底，按 512 MB / 1 GB 档位严守输出字节预算。
  - **全套墨水屏阅读模式**：单页适配、宽幅跨页自动切半（RTL/LTR）、10 寸横屏双页对开拼版（Cover First）、超长条漫 85% 屏高分段翻页，以及零拷贝四象限放大 + 按需 `/raw` 局部裁剪原图。
  - **256B LUT 净底色阶与清晰优先刷新默认值**：黑白屏强对比去灰底、彩墨屏亮度等比缩放保真色彩与反色；默认隐藏页码减少遮挡、默认 `every_1` 每页全刷清零残影且「分段刷新」默认关闭（可按需开启双路径无闪扫页 + `24×32` 空间残影感知智能全刷）；直调设备原生前光与实体翻页键/遥控器。
  - **插件内休眠漫画封面锁屏**：仅在 MangaAlpha 插件书架/阅读器及在线 EPUB 会话内休眠时临时展示当前漫画封面，通过独立 `state/screensaver_backup.lua` 真原子备份宿主屏保配置且绝不篡改宿主 `lastfile`；唤醒、关闭插件、退出应用或异常断电重启时自动精确还原宿主原设置。
  - **三层阅读配置空间**：采用 `koreader.reader.global` / `series.<id>` / `device.<id>` 三层独立配置空间（`v0.1.0` 本地真原子优先并对旧服务端 `400` 静默降级，后续版本无缝开启服务端云同步）。
- **在线流式 EPUB 移交与诊断上报**
  - 在线 EPUB 自动流式下载至隐藏缓存目录，无缝移交 KOReader 原生 `ReaderUI` 排版阅读，支持退出自动返回书架、卷末续读下一卷与防抖进度回写。
  - 内置强制大小写不敏感脱敏的内存环形日志与异常静默回传，并可在插件设置中一键手动上报诊断日志。

## 兼容要求

- **服务端**：MangaAlpha **`v4.8.0+`** 开箱即用（无需升级服务端即可完整使用 `v0.1.0` 全部功能）。
- **客户端**：KOReader `v2025+` / `v2026+`（已通过 5 档桌面墨水屏、Kobo 32-bit ARMv7 `mxcfb`、Android API 28/30/34 及原生 ARM64 Linux 零 Mock 全栈实测）。

## 安装方法

1. 下载下方资产中的 **`mangaalpha.koplugin.zip`**（或归档命名同内容文件 `mangaalpha.koplugin-v0.1.0.zip`）。
2. 如需校验下载完整性，下载 `SHA256SUMS` 后在终端执行：
   ```bash
   sha256sum -c SHA256SUMS
   ```
3. 将压缩包解压得到 `mangaalpha.koplugin/` 目录，放入设备的 KOReader 插件目录（例如 Kobo 的 `.adds/koreader/plugins/`、Kindle 的 `koreader/plugins/` 或 Android 的 `/sdcard/koreader/plugins/`），重启 KOReader 后在顶部菜单「工具 → MangaAlpha」中打开即可。

完整图文配置教程（含 `mangaalpha.txt` 免打字配对、Kobo NickelMenu 一键直达与全部设置项详解）请访问官方文档站：**[malpha.cc/clients/koreader](https://malpha.cc/clients/koreader)**。

## 开源协议与致谢

- 本插件基于 **AGPL-3.0** 协议独立发布（详见包内 `LICENSE` 与 `NOTICE`），与 MIT 协议的 [MangaAlpha](https://github.com/xJogger/MangaAlpha) 服务端保持严格跨仓隔离，仅通过标准 HTTP API 通信。
- 衷心感谢 [KOReader](https://github.com/koreader/koreader) 开源社区以及 [hugo1120/opdsforcomic.koplugin](https://github.com/hugo1120/opdsforcomic.koplugin) 在电子墨水屏漫画阅读与低内存解码实践方面的启发与借鉴。
