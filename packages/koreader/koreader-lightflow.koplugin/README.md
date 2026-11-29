# LightFlow — KOReader 边缘连续调光插件

一个 KOReader 插件：在屏幕左右边缘上下滑动时，前光亮度**跟随手指连续实时变化**（上滑变亮、下滑变暗，像 Kobo 原生系统），取代 KOReader 原生"滑完松手才跳变"的体验。

适用于所有搭载 KOReader 的触屏设备（Kobo、墨水屏安卓等；设备需有前光）。

> 插件显示名为 **LightFlow**；目录名与设置键保持 `frontlight_edge_swipe`（与现有安装兼容，升级安装不会丢设置）。

## 下载

安装包：[frontlight_edge_swipe.koplugin.zip](frontlight_edge_swipe.koplugin.zip)（v1.5，解压后把 `frontlight_edge_swipe.koplugin` 文件夹放进 KOReader 的 `plugins/`）。

## 安装

把 `frontlight_edge_swipe.koplugin` 文件夹复制到 KOReader 的 `plugins/` 目录，重启 KOReader。

## 功能与设置

详细说明见 [frontlight_edge_swipe.koplugin/README.md](frontlight_edge_swipe.koplugin/README.md)。

设置入口：阅读界面或主页的菜单 → **边缘连续调光（Frontlight edge swipe）**。

- 连续模式只看手势**起点**是否在边缘带内，之后只跟 Y 轴（手指漂出边缘也不中断）
- 亮度用浮点累加器精确跟随：滑满整条边缘 = 恰好"灵敏度"对应的变化量，与触摸事件频率无关
- 到顶/到底后反向滑动立刻响应，无越界"还债"区
- 左右边缘独立开关 + 一键搞定设置（同时写入阅读界面与主页两个手势分区，可还原）
- 灵敏度 5 档（点按选择、长按改值），更新间隔 25/40/80/120/200ms

## 设计文档与测试

- 设计文档：[docs/edge-brightness-plugin-design.md](docs/edge-brightness-plugin-design.md)
- 逻辑自测：[test/test_plugin.lua](test/test_plugin.lua)（LuaJIT + lupa 桩测试，覆盖激活判定、连续调光数学、节流不丢位移、边界、主页 FileChooser 注册、一键配置等）

## 已知限制

- 只接管"手势距离"亮度变体（gestures.lua 中存为 `{increase_frontlight = 0}` / `{decrease_frontlight = 0}`）；固定增量、多动作绑定保持原生。
- 无前光设备不会加载。
