# v1.1.0 · 2026-10-09

AutoWords **v1.1.0** adds a status-bar icon: while AutoWords is running, a small
badge (a circled "A" by default) appears in the status bar and disappears the
moment you stop it.

### Added

- **Status-bar icon** — shown by default in the **top status bar** (KOReader's
  *Alt status bar*), and also available in the bottom one. Since crengine draws
  the top bar right-aligned, the icon lands at the left end of the right-hand
  block, right before the page number. Switch between **Top / Bottom / Both /
  Hidden** under *More settings → Icon position*.
- **Selectable icon character** — `Ⓐ ⓐ (A) [A] A ●`. If your font lacks the
  circled glyph and you see an empty box, pick a plain ASCII one.
- **Diagnostics dialog** — dumps the plugin state and both status bars, for when
  something does not show up.
- **Offline test suite** — 203 checks, no device or KOReader needed:
  `python -m pip install lupa && python tests/run_tests.py`
- **Chinese README** (`README_zh-CN.md`) alongside the English one.

### Notes

- The icon is **not clickable** on purpose: KOReader gives its own status-bar
  taps higher priority (top = open menu, bottom = cycle the status-bar mode), so
  a plugin cannot reliably win that. Open the settings from the menu, or bind
  `AutoWords: settings` to a gesture.
- The top status bar requires KOReader's **Alt status bar** to be enabled, and
  it only exists in paged mode.
- The default is *top bar only*, so the bottom status bar is left completely
  untouched: KOReader's `addAdditionalFooterContent()` recomputes the bar mode
  on first use, and the plugin saves and restores it around the call.

### Upgrading

Replace the plugin directory and restart KOReader completely. All existing
settings (speed, counting mode, delays …) are kept; the old
*Status bar icon on/off* setting is migrated to the new *Icon position*.

### Known limitations

- PDF / DJVU are not supported (text cannot be measured cheaply); the plugin
  detects them and refuses to start.
- The count covers the visible area; in two-column mode that is both columns.
- The timer/page-turn loop is covered by the offline tests but has not been
  exercised end-to-end on a physical device.

---

AutoWords **v1.1.0** 加入了**状态栏图标**：插件运行时状态栏上会出现一个小小的「圈 A」，
点「停止」后立即消失。

### 新增

- **状态栏图标** —— 默认显示在**顶部状态栏**（KOReader 的 *Alt status bar*），
  也可以放到**底部状态栏**。因为 crengine 把顶部状态栏的文字**右对齐**绘制，
  图标正好落在右侧页码区的最左端、页码之前。
  在「更多设置 → 图标位置」里可切换 **顶部 / 底部 / 两者 / 不显示**。
- **图标字符可选** —— `Ⓐ ⓐ (A) [A] A ●`。如果字体缺少圈字字形、显示成空心方框，
  换成纯 ASCII 的那个即可。
- **诊断信息** —— 一个对话框列出插件和两条状态栏的全部关键状态，图标不显示时用它排查。
- **离线测试套件** —— 203 项检查，不需要设备、不需要 KOReader：
  `python -m pip install lupa && python tests/run_tests.py`
- **中文 README**（`README_zh-CN.md`），与英文版同步维护。

### 说明

- 图标**不能点击**（有意为之）：KOReader 自己的状态栏点击优先级更高
  （顶部＝打开菜单，底部＝切换状态栏模式），插件无法可靠抢占。
  打开设置请走 菜单 → 导航 → AutoWords，或把 `AutoWords: settings` 绑到手势。
- 顶部状态栏需要先在 KOReader 里启用 **Alt status bar**，且它只在**分页模式**下存在。
- 默认**只用顶部栏**，这样底部状态栏完全不受影响：KOReader 的
  `addAdditionalFooterContent()` 首次调用时会重算状态栏模式，插件会在调用前后保存并恢复它。

### 升级

替换插件目录并**完全重启** KOReader 即可。所有既有设置（阅读速度、计数方式、各种延迟……）
都会保留；旧版的「状态栏图标 开/关」会自动迁移成新的「图标位置」。

### 已知限制

- 不支持 PDF / DJVU（那里的文字无法低成本统计），插件会识别并拒绝启动。
- 统计范围是屏幕可见区域；双栏模式下是两栏之和。
- 计时与翻页主循环由离线测试覆盖，尚未在真机上完整跑过端到端流程。

# v1.0.0 · 2026-10-08

KOReader 插件：根据页面文字数量自动翻页，阅读速度可校准

设定一个阅读速度（XX字/分钟），插件根据当前页面显示的文字数量，来适配翻页的时间

不支持 PDF / DJVU / 图片型文档
