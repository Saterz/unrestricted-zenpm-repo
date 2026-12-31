# v1.2.2 · 2026-12-31

## v1.2.2 版本说明

- **旋转提速（预置缩放）**：在 `SetRotationMode` 派发前预置目标缩放模式与比例，原生 `setZoom` 一次算对（原两次），旋转过程 `setZoom` 2→1、`recalculate` 3→2、`setDirty` 5→3，仍保持单次全屏刷新；并合并重复 `full` 刷新、屏蔽旋转提示气泡、跳过旋转期间与横屏 manual 缩放的自动 bbox 扫描。
- **旋转边缘手势防误触**：右侧边缘上/下拉旋转增加最小垂直位移阈值（≥ 屏高 12% 且 ≥ 60dp，并要求垂直占优），短距离边缘滑动不再误触发横竖屏切换。
- **拼接模式禁用旋转手势**：跨页拼接状态（横竖屏均）下不再响应边缘上/下拉旋转；翻页与捏合/张开恢复单页不受影响。
- **拼接模式翻页提速**：拼接态关闭逐页自动裁白边 bbox 扫描，两页各只光栅化一次并复用增强 tile 直接贴屏；186 真机实测单次翻页 ~1.7s → ~1.02s（约 -40%）。

## v1.2.1 版本说明

- 竖屏→横屏旋转提速：合并整屏刷新、屏蔽旋转气泡、横屏 manual 缩放跳过自动 bbox 扫描。

## v1.2.0 版本说明

- 长条漫自动检测分屏（zip2cbz 白缝 DP + NEON 行墨量扫描 + 分段小位图缓存/预取，按书记忆、末页提示）。
- 自动灰度与锐化默认开启，自动灰度默认 60%；适配极速翻页与抖动脉冲。

# v1.2.1 · 2026-12-31

Faster portrait/landscape rotation: coalesce full refresh, suppress rotation toast, and skip auto-bbox scanning in manual zoom mode.

# v1.2.0 · 2026-12-30

长条漫自动检测分屏（白缝 DP + NEON 行墨量扫描 + 分段缓存/预取）、自动灰度与锐化默认开启（灰度默认 60%）、fastpage/抖动兼容、186 横屏拖动与末页提示修复。

# v1.1.0 · 2026-12-29

## 漫画助手 v1.1.0

- 修复 `activate_menu="swipe"`（顶部下滑呼出系统菜单）与插件全屏拖动手势的冲突：新增最高优先级 `comicassistant_menu_swipe` zone 直接调用原生 `ReaderMenu:onSwipeShowMenu`，并在 `onDragPan`/`onDragSwipe` 共用系统热区放行
- 菜单整理：实时自动灰度强度/实时锐化强度紧随各自开关；右侧上/下拉合并为「右侧上/下拉：旋转屏幕」；子菜单设 `max_per_page=12` 全部一页显示
- 阅读顺序菜单点击后保持打开（`keep_menu_open`）
- 保留 v1.0.0 全部功能：实时灰度+锐化（C/NEON）、增强页 DocCache 缓存、去白边跨页拼接、右旋/缩放/拖动/底部下拉全刷

### 安装
下载 `comicassistant.koplugin-v1.1.0.zip`，解压到 `koreader/plugins/`（zip 内已含 comicassistant.koplugin 目录，不含说明图片），重启 KOReader。

### English
Fixes top-swipe system menu conflict when `activate_menu="swipe"`, merges rotation toggle, single-page submenu layout, keep-menu-open reading order toggle. Extract into koreader/plugins/ and restart KOReader.

# v1.0.0 · 2026-12-29

## 漫画助手 v1.0.0

- 实时自动灰度（黑场校正，KCC autolevel + 暗部 8% 分位兜底），强度可调
- 实时锐化（3x3 十字 unsharp，10 挡 50%–500%，默认 200%），C + NEON 原生加速并自动回落 Lua
- 增强页直接缓存进 KOReader DocCache，翻回已读页免重算
- 右侧上/下拉旋转、横屏双指缩放记忆、横屏单指拖动、屏幕下方 1/5 下拉（或慢拖）全刷
- 捏合转横屏跨页拼接：逐像素扫描裁白边无缝合并，可选「从右往左（日漫）/从左往右」阅读顺序
- 主菜单「工具 → 漫画助手」左侧复选框为总开关

### 安装
下载 `comicassistant.koplugin-v1.0.0.zip`，解压到 `koreader/plugins/`（zip 内已含 comicassistant.koplugin 目录），重启 KOReader。

### 兼容
KOReader v2026.07.2，Kobo Daylight (186) 实测；预编译 armv7_hardfp / armv7_softfp / x86_64 三套 ABI 原生库，自动选择。纯运行时实现，不修改系统文件。

### English
KOReader manga assistant: real-time auto gray + sharpening (C/NEON), enhanced-page DocCache cache, rotation/zoom/drag gestures, margin-cropped cross-page stitching with RTL/LTR reading order. Extract the zip into koreader/plugins/ and restart KOReader.
