# v1.0.7-test.3 · 2027-01-01

## Private RSSHub instance configuration (pre-release)

- Separate instance address and optional path access key; edit saved instances, keep the default selection and local reachability settings, and test the connection manually.
- Mask configured path keys in the instance list, refresh details and shared diagnostic reports.
- Limit concurrent private HTTPS refreshes to two, then one after a connection reset. Try a bounded TLS 1.2 reconnect on transient resets, without retrying HTTP errors.
- Retain the 15-day configurable cache, image caching and subscription consistency improvements. No cache reset required.

44 unit/data checks, 53 simulated integration checks and 75 Lua syntax checks passed. Physical BOOX network verification is pending.

# v1.0.7-test.2 · 2026-12-29

## Cache write safety (pre-release)

- Check temporary index writes, flush, close, supported file/directory sync and atomic replacement before removing older bodies or images.
- Keep previous body revisions until a new index commits; preserve favorites and shared media, recover a valid legacy backup, and refuse to overwrite an unreadable cache.
- Retains test.1 image caching and adjustable 15-day retention. No subscription reset or cache clearing required.

75 Lua files syntax checked; 39 unit and 52 simulated integration checks passed. Physical BOOX testing remains pending. Back up existing ReadRSS data before updating. Stable v1.0.6 is unchanged.

SHA-256: `dd07982666afc75a74f47444d3df1b1f0700b2fa950d90eacbd64cbe33a1deac`

# v1.0.7-test.1 · 2026-12-28

## Image cache and retention
- Reuse covers and inline images from local disk, with independent background downloads and targeted image retries.
- Default rolling retention: 15 days, configurable in Settings → Cache management. No per-source article cap; favorites remain exempt.
- Clean expired article bodies and unreferenced images after a successful index save. Preserve memory and pixel safety limits.
- 73 Lua files checked; 36 unit and 52 simulated integration checks passed. BOOX hardware testing pending.

Back up local ReadRSS data first if older non-starred articles matter. This is a pre-release; stable v1.0.6 remains unchanged.

SHA-256: `b11f57346ca66c76a9a4a73fd63a22f0ad3c0329eae6fbbf783ede9afafd8b03`

# v1.0.5-test.5 · 2026-12-26

## 主菜单层级修复 / Menu stack fix

- 保留原 ReadRSS 弹窗：退出刷新结果、订阅管理和设置直接回到原菜单，点击弹窗外才关闭。
- 取消刷新范围选择返回原菜单；实际开始刷新或重试才关闭。
- No changes to subscriptions, network, caches or reading layout.
- 70 Lua files checked; 31 unit and 49 simulated integration checks passed. Physical BOOX verification pending.

完全退出 KOReader 后覆盖插件目录，保留现有 readrss 数据目录。

# v1.0.5-test.4 · 2026-12-26

## Changes
- First-use parameter configuration for supported RSSHub routes; save or reuse non-secret values locally before adding a subscription.
- Restore official server configuration requirements, optional/required variables, setup descriptions and browser dependencies; offline metadata covers legacy catalogs. Credentials remain on the RSSHub server.
- Closing subscriptions, settings or refresh results returns to the dismissible ReadRSS menu.

## 中文
- B 站 UID 等常用参数第一次进入也可直接设置，仍仅保存于 KOReader 本机。
- 恢复官方服务端配置要求和方式，不在插件里存储 Cookie 等凭据。
- 退出订阅管理、设置和刷新结果回到 ReadRSS 原弹窗。

70 Lua files checked; 31 unit and 49 simulated integration checks passed. BOOX real-device verification pending. Install by replacing the plugin directory while retaining the readrss data directory. Stable v1.0.4 remains unchanged.
