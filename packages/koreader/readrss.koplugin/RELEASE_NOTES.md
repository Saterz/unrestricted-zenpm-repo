# v1.0.7 · 2027-01-02

## 正式版 / Stable release

基于已通过文石 Leaf5 真机验证的 test.7，仅更新正式版本号与发布说明。

### 更新内容
- 新增可选 Android arm64 HTTP/3 网络助手，私有 HTTPS RSSHub 自动使用 HTTP/3，必要时回退普通 HTTPS；无需开启全局代理。
- 本地 RSSHub 可达时优先使用；自定义实例支持独立填写地址与可选密钥，支持编辑及连接检测。
- 默认保留 15 天文章，可在设置中调整；图片本地缓存、缺失图片独立重试；订阅和收藏数据保留。
- 优化网络日志，密钥脱敏，限制并发和内存占用。

### 验证
- BOOX Leaf5 / Android 13，关闭 Clash：公网 HTTP/3 19/19，28 秒；内网自动选择 19/19，18 秒。
- test.7 自动化检查 100 项通过；正式版 ZIP 已与候选包逐项核对，功能代码无改动。

### 安装
- `readrss.koplugin-v1.0.7.zip`：更新 KOReader 插件，保留现有 ReadRSS 数据。
- `readrss-http3-arm64-v1.0.7.apk`：可选 Android 10+ ARM64 助手，和 test.7 已验证的 APK 完全相同，已安装者无需重装。若文石自动冻结新应用，请在应用管理中解除此助手冻结。

HTTP/3 仍取决于当前网络和服务器是否支持。

English: This stable release promotes the verified test.7 candidate without functional changes. It includes optional authenticated Android HTTP/3 transport, local RSSHub priority, editable custom instances with optional masked keys, configurable retention, persistent image caching, and diagnostic improvements. The companion is byte-identical to test.7.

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
