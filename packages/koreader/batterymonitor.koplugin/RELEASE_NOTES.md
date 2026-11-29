# v1.0.8 · 2026-08-11

# BatteryMonitor v1.0.8 — 修复插件无法加载（关键回归）

## 修复内容
- **修复插件初始化崩溃（关键）**：v1.0.7 引入的插件本地 `util.lua` 与 KOReader 核心 `frontend/util.lua` 同名，导致 `require("util")` 解析到核心模块、`SETTINGS_FILE` 为 nil、`LuaSettings:open(nil)` 崩溃、插件整体无法加载（crash.log: `frontend/luasettings.lua:29: bad argument #1 to 'attributes' (string expected, got nil)`）。已重命名为 `batterymonitor_util.lua` 并修正三处引用（batterygraph_ctrl / sleepwake_ctrl / graphwidget；sleepwake_ctrl 的 `require("ffi/util")` 核心引用保持不变）。版本 1.0.7 → 1.0.8。
- **已在 KPW3 真机验证**：加载恢复，菜单 / 电量曲线 / 休眠记录均正常（用户确认）。

## 安装
1. 下载 `batterymonitor.koplugin-v1.0.8.zip`
2. 解压得到 `batterymonitor.koplugin/` 文件夹
3. 放入 KOReader 的 `koreader/plugins/` 目录（覆盖旧版本）
4. 重启 KOReader

## 许可证
Apache 2.0，保留上游 BatteryGraph（by ura23）与 sleepwaketracker（by right9code）署名。

# v1.0.6 · 2026-08-10

电量监测（BatteryMonitor）v1.0.6

KOReader 插件，把「电量图表」与「休眠/唤醒追踪器」合二为一：连续电量曲线 + 休眠/唤醒分段电量统计与活跃/待机时长对比。面向 Kindle PaperWhite 3 等墨水屏，全程灰度、无 emoji、无 cfont 缺字形字符。

下载与安装（二选一）：
- 方式 A：解压 batterymonitor.koplugin.zip，把里面的 batterymonitor.koplugin/ 目录整个拷到 KOReader 的 plugins/ 目录，重启 KOReader。
- 方式 B：把 batterymonitor.koplugin.zip 直接改名为 batterymonitor.koplugin，放入 plugins/ 目录，重启 KOReader。
（KOReader 原生支持目录与 zip 两种形式，本插件两种均兼容。）

功能、特色、使用步骤与截图详见仓库 README。
