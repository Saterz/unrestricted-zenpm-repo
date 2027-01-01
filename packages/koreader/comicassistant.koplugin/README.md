# 漫画助手 (comicassistant.koplugin)

[English](README_EN.md)

KOReader 漫画阅读辅助插件，纯运行时实现，不修改系统文件；删除插件目录即可完全卸载。

## 功能

- **兼容漫画格式**：AZW / AZW3 / EPUB / MOBI 的纯图漫画打开时自动提取图片转成缓存 CBZ，用 KOReader 的 PDF/CBZ 引擎（MuPDF）渲染——对比度、白色阈值、去水印、重排等分页文档的操作全部可用，拼页、分屏、画质增强也直接生效，不再受文字排版引擎留白/分页的局限。出版方漫画里夹带的文字页（目录、版权页、前情提要等）不会丢：AZW/AZW3 会把这些文字段用 KOReader 自带的 crengine 排成图片页，插回原来的位置，字号、字体跟随你的文字书设置。文字书自动回落原来的引擎；首次打开需转换（耗时与文件大小成正比，缓存在 `koreader/cache/comicassistant/bridge`，约为原书大小），之后秒开。默认开启，可在菜单关闭；对单本书要强制转换或排除，用文件浏览器的「打开方式」选择「漫画助手：兼容漫画」或原引擎。
- **长条漫自动检测分屏**：打开长条漫画（超高竖图、韩漫条漫）时自动检测，按白缝与行墨量动态规划切成整屏分段，翻页依次显示各段，不修改原文件；支持按书记忆、重新检测、末页提示，并预取下一段与 NEON 墨量扫描加速。
- **实时自动灰度（黑场校正）**：按 KCC autolevel 算法逐页实时计算黑点（暗部众数与暗部 8% 分位取较大者），把发灰墨色拉成纯黑，默认开启、强度默认 60%（100% 为完整黑场校正；数值设置较大可能会加剧残影）。
- **实时锐化（线条增强）**：3×3 十字 unsharp，10 挡 50%–500%，默认开启 200%，C + NEON 原生加速，失败自动回落纯 Lua；墨水屏上 150–250% 通常较合适。
- **增强页缓存**：自动灰度/锐化后的页面直接以 tile 形式缓存进 KOReader DocCache，翻回已读页无需重算。
- **极速翻页与抖动兼容**：分屏内翻段识别「极速翻页」(fastpage) 波形与软/硬抖动设置。
- **右侧上/下拉旋转**：右侧边缘下拉逆时针、上拉顺时针旋转屏幕，带最小位移阈值防误触；旋转时预置缩放比例、合并刷新以提速。
- **横屏双指缩放**：记忆横屏缩放比例，切回竖屏恢复系统设置。
- **横屏单指拖动**：垂直拖动移动视图，拖动中不刷新，松手一次刷新。
- **捏合跨页拼接**：捏合转横屏并拼接当前页与前一页（扫描像素裁掉页边白边无缝合成），支持「从右往左（日漫）/从左往右」阅读顺序、翻页一次一对；拼接态禁用边缘旋转手势以防误触，并跳过逐页自动裁边扫描、每页只渲染一次以加快翻页。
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

在 KOReader v2026.07.2 / Kobo Daylight (186, i.MX6 Cortex-A9, 8bpp) 实测。画质增强、手势与分屏仅对 8bit 灰度 framebuffer 和分页文档（CBZ/PDF 等）生效，流式文档与彩色屏自动跳过；「兼容漫画格式」则把 AZW/AZW3/EPUB/MOBI 纯图漫画转成 CBZ 后交给分页引擎，所以同样享受这些功能。KF8 提取依赖 KOReader 自带的 libarchive（读写 zip）与 MuPDF，混排书的文字页用自带的 crengine 与 LodePNG，无额外依赖。

## 从源码构建原生库

```bash
bash build_native.sh
```

自检：

```bash
luajit test_comicassistant.lua   # 桩环境，纯逻辑
```

「兼容漫画格式」自检需要真实的 KOReader 运行环境（模拟器或设备的 luajit，含 libarchive/MuPDF）：

```bash
cd <koreader 目录> && ./luajit <插件目录>/test_comicbridge.lua <fixtures 目录> <插件目录> <comic.epub 页数>
```

fixtures 目录需含 `comic.epub`（纯图漫画）、`novel.epub`（文字书）、`comic.azw3`、`comic.mobi`、`novel.azw3`、`novel.mobi`（可用 kindling-cli 从 `pages/001.jpg…` 生成）。

## 许可

AGPL-3.0。`comicbridge/kf8extractor.lua` 取自 [Darthagnon/azwreader-koreader](https://github.com/Darthagnon/azwreader-koreader)（GPL-3.0-or-later），改动处均以 `comicassistant patch` 注释标出。
