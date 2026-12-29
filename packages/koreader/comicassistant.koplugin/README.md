# 漫画助手 (comicassistant.koplugin)

[English](README_EN.md)

KOReader 漫画阅读辅助插件，纯运行时实现，不修改系统文件；删除插件目录即可完全卸载。

## 功能

- **实时自动灰度（黑场校正）**：按 KCC autolevel 算法逐页实时计算黑点（暗部众数与暗部 8% 分位取较大者），把发灰墨色拉成纯黑，强度可调。
- **实时锐化（线条增强）**：3×3 十字 unsharp，10 挡 50%–500%（默认 200%），C + NEON 原生加速，失败自动回落纯 Lua。
- **增强页缓存**：自动灰度/锐化后的页面直接以 tile 形式缓存进 KOReader DocCache，翻回已读页无需重算。
- **右侧上/下拉旋转**：右侧边缘下拉逆时针、上拉顺时针旋转屏幕。
- **横屏双指缩放**：记忆横屏缩放比例，切回竖屏恢复系统设置。
- **横屏单指拖动**：垂直拖动移动视图，拖动中不刷新，松手一次刷新。
- **捏合跨页拼接**：横屏拼接当前页与前一页，先渲染再扫描像素裁掉页边白边无缝合成，支持「从右往左（日漫）/从左往右」阅读顺序、翻页一次一对。
- **屏幕下方 1/5 下拉全刷**：清除墨水屏残影（兼容快滑 swipe 与慢滑 pan）。
- **总开关**：主菜单「工具 → 漫画助手」左侧复选框。

## 实机效果

Kobo Daylight (186) 实机效果对比（同一页 p72，左：关闭插件的原始渲染；右：开启实时自动灰度 + 锐化后）：

![开启前后对比](docs/compare_before_after.png)

捏合跨页拼接实机截图（顺时针旋转至横屏阅读方向）：

![跨页拼接效果](docs/screen_current.png)

## 安装

将 zip 解压到 `koreader/plugins/`（zip 内已含 `comicassistant.koplugin` 目录），重启 KOReader。

原生加速库已预编译三套 ABI：`lib/armv7_hardfp`（Kobo）、`lib/armv7_softfp`（Kindle）、`lib/x86_64`（模拟器），运行时按 ABI 自动选择；无匹配库时回落纯 Lua 实现。

## 兼容性

在 KOReader v2026.07.2 / Kobo Daylight (186, i.MX6 Cortex-A9, 8bpp) 实测。仅对 8bit 灰度 framebuffer 和分页文档（CBZ/PDF 等）生效，EPUB 等流式文档与彩色屏自动跳过。

## 从源码构建原生库

```bash
bash build_native.sh
```

自检：

```bash
luajit test_comicassistant.lua
```

## 许可

AGPL-3.0
