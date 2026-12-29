# v0.5.4 · 2026-12-05

## 极速翻页 (fastpage) v0.5.4 — 屏幕中央下拉全刷

- 新增「屏幕中央下拉全刷」独立开关：开启后在屏幕中央（横向中间 50%、纵向 30%~70%）向下滑动（≥ 屏幕高度 15%），立即整屏全刷清除 FAST 残影
- 独立于主开关，随时可用；通过 InputContainer 手势区注册 swipe-down，覆盖 paging/rolling 的 swipe/pan/pan_release，避免下拉被当成翻页/滚动
- 相关：Menu → Tools → 极速翻页 子菜单新增该开关（带说明），README/_meta 同步更新

**安装**: 解压 zip 得 fastpage.koplugin/，放入 koreader/plugins/ 覆盖旧版，重启 KOReader。纯运行时包裹，不改系统文件。

### English
v0.5.4: adds an independent 'center pull-down full refresh' toggle — swipe down in the screen center (middle 50% width, 30%~70% height, >=15% of screen height) to immediately full-refresh and clear FAST ghosting. Works regardless of the master switch, via an InputContainer swipe-down zone overriding paging/rolling gestures.

# v0.5.3 · 2026-11-21

## 极速翻页 (fastpage) v0.5.3 — 修复菜单消失

- 修复 v0.5.2 起菜单整体消失：子菜单「关于」条目误用未加载的 gettext 全局 `_`（KOReader 全局环境里是数字），插件注册即崩（`failed to register widget`），主菜单项从未挂上
- 现改用插件内置双语函数 L()，注册恢复正常
- 顺带清理菜单排序表上的防重入标志字段（消除 menu id not found 警告）

**安装**: 解压 zip 得 fastpage.koplugin/，放入 koreader/plugins/ 覆盖旧版，重启 KOReader。纯运行时包裹，不改系统文件。

### English
v0.5.3: fix the menu disappearing since v0.5.2 — the About entry called the gettext global `_` without requiring it (it is a number in KOReader's global env), so the plugin failed to register and never showed up. Now uses the plugin's built-in bilingual helper; also drops a flag field that polluted the menu-sorter traversal.

# v0.5.1 · 2026-11-21

## 极速翻页 (fastpage) v0.5.1 — 菜单精简

- 菜单名精简为「极速翻页」
- 「启用」从二级菜单提到主菜单项：点左侧复选框直接开关（原先要 菜单→子菜单→勾选 三步），点文字仍进子菜单
- 子菜单只剩「全局（界面也极速）」一项
- 菜单从「更多工具」移到「工具」顶层 tab（与「更多工具」同层）：去掉 insert_menu.add 的 more_tools 硬编码，靠 sorting_hint=tools 归类

**安装**: 解压 zip 得 fastpage.koplugin/，放入 koreader/plugins/ 覆盖旧版，重启 KOReader。纯运行时包裹，不改系统文件。

### English
v0.5.1: menu streamlined - master toggle moved onto the top-level item (tap the checkbox, one tap instead of three), submenu now only holds 'Global', name shortened, and the item moved from More tools to the top-level Tools tab (insert_menu.add removed, sorting_hint=tools now honored). Pure runtime wrapper, no system files touched.

# v0.5.0 · 2026-11-21

## 极速翻页 (fastpage) v0.5.0 — 正式版

翻页/界面刷新降级为最快的 **FAST** 波形：无黑闪、无翻页动画、响应最快。
提取自 [Swipe_Animation issue #34](https://github.com/koplugin-swipe-animation/Swipe_Animation.koplugin/issues/34) 的极速模式，独立成插件。

**三个独立开关（实时生效，无需重启）**
- **启用（翻页极速）**：翻页周期内的 partial / ui / flashui / flashpartial / full 全部降级 FAST，翻页零闪烁
- **全局（界面也极速）**：文件管理器、菜单、弹窗也走 FAST；手动全刷/旋转/开关书等显式全刷保留，天然定期清残影
- **自动清残影**：FAST 限定局刷，每 N 页放行一次整页全刷（N=KOReader「全刷频率」，需 ≥2）

**实现**
- 纯运行时包裹（ReaderView.onPageUpdate / UIManager._refresh / _repaint），磁盘零改动、不打补丁，删目录即卸
- 入队时降级赶在 partial→full 周期性提升之前，`full_refresh_count=1` 也不会闪屏
- v0.5.0：启用成为主开关（关闭时全局失效且菜单置灰）；移除「自动清残影」选项
- v0.4.1 修复：全局模式下关菜单仍闪一次（`TouchMenu:onCloseWidget` 排的是整屏 flashui，现已纳入降级）
- 实测机型：Kindle PaperWhite 2 / PaperWhite 3（KOReader v2026.07）

**安装**: 解压 zip 得 `fastpage.koplugin/`，放入 `koreader/plugins/`，重启 KOReader。菜单：工具 → 更多工具 → 极速翻页。

### English
Instant page turns via the fastest FAST e-ink waveform: no flash, no animation. Standalone plugin
extracted from Swipe_Animation issue #34. Three independent toggles (page turns / global UI / auto
ghosting cleanup every N pages). Pure runtime wrapping — zero system file changes, delete the dir to
uninstall. v0.4.1 fixes the leftover flash on menu close (TouchMenu queues a full-screen flashui).
Tested on Kindle PW2/PW3, KOReader v2026.07.

# v0.4.1 · 2026-11-21

## 极速翻页 (fastpage) v0.4.1 — 正式版

翻页/界面刷新降级为最快的 **FAST** 波形：无黑闪、无翻页动画、响应最快。
提取自 [Swipe_Animation issue #34](https://github.com/koplugin-swipe-animation/Swipe_Animation.koplugin/issues/34) 的极速模式，独立成插件。

**三个独立开关（实时生效，无需重启）**
- **启用（翻页极速）**：翻页周期内的 partial / ui / flashui / flashpartial / full 全部降级 FAST，翻页零闪烁
- **全局（界面也极速）**：文件管理器、菜单、弹窗也走 FAST；手动全刷/旋转/开关书等显式全刷保留，天然定期清残影
- **自动清残影**：FAST 限定局刷，每 N 页放行一次整页全刷（N=KOReader「全刷频率」，需 ≥2）

**实现**
- 纯运行时包裹（ReaderView.onPageUpdate / UIManager._refresh / _repaint），磁盘零改动、不打补丁，删目录即卸
- 入队时降级赶在 partial→full 周期性提升之前，`full_refresh_count=1` 也不会闪屏
- v0.4.1 修复：全局模式下关菜单仍闪一次（`TouchMenu:onCloseWidget` 排的是整屏 flashui，现已纳入降级）
- 实测机型：Kindle PaperWhite 2 / PaperWhite 3（KOReader v2026.07）

**安装**: 解压 zip 得 `fastpage.koplugin/`，放入 `koreader/plugins/`，重启 KOReader。菜单：工具 → 更多工具 → 极速翻页。

### English
Instant page turns via the fastest FAST e-ink waveform: no flash, no animation. Standalone plugin
extracted from Swipe_Animation issue #34. Three independent toggles (page turns / global UI / auto
ghosting cleanup every N pages). Pure runtime wrapping — zero system file changes, delete the dir to
uninstall. v0.4.1 fixes the leftover flash on menu close (TouchMenu queues a full-screen flashui).
Tested on Kindle PW2/PW3, KOReader v2026.07.
