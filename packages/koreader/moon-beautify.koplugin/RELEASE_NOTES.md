# v0.1.4 · 2026-11-27

0.1.4：
新增了按照部件类型区分，不同主题的部件可以进行组合使用，每个部件单独删除。
增加了预览。
增加了输入法背景。
输入法背景/界面壁纸/锁屏壁纸可以打包进主题包。O(∩_∩)O

# v0.1.3 · 2026-11-22

## 新功能

- 相框组件（相框 / 相框 2 两个实例）：单图铺满，或多图堆叠成扇形——中间彩色大图，四周灰度小图做透视倾斜（一侧近一侧远），左右滑动翻页。
- 取景选区：吧唧 / 单图相框 / 组件背景 / 组件花边都能全屏拖拽框选，框内拖动、拉四角改大小、底部按钮缩放；没图也能先设比例。
- 统一「填满裁边」取景渲染，兼容旧九宫格锚点配置。

## 优化

- 组件背景 / 花边设置时弹窗不再跳回设置页，选完图停在原组件小窗；选图项直接显示当前图片文件名。

# v0.1.2 · 2026-11-19

## 新功能

- **主题包**：设置 → 外观 → 主题。当前整套配置连图片存成主题，可导出 zip 分享、导入直接用；应用后整体切换。
- **自动更新**：设置 → 检查更新。对比 GitHub 最新 Release，弹窗带更新日志，下载后就地替换并重启；启动后每天静默检查一次。
- **组件背景增强**：填充方式（拉伸 / 填满 / 居中 / 平铺）、逐组件内边距、内容提亮。
- **吧唧动图**：支持 GIF / 动态 WebP（0.8s 一帧，帧数自动限缓存）。

## 修复

- 花边素材不含 alpha 通道时被解码为 BB8，读取 `px.alpha` 抛 `struct Color8 has no member named 'alpha'`，现改为先探针再分支。
- 主题「应用中（有修改）」误报：原实现按「内容 → 文件名」归一化，assets 内存在同内容多副本时文件名不确定，刚应用完即误判为有修改；改为两侧统一按内容身份键（大小 + 哈希）比对，并附差异诊断日志。

## 安装

下载 `moon-beautify-0.1.2.zip`，解压后把 `moon-beautify.koplugin/` 覆盖到 `/mnt/us/koreader/plugins/`，重启月读。配置存于 `.moon/settings/`，覆盖升级不丢配置。

# v0.1.1 · 2026-11-17

0.1.1

- badge widget: shape circle/round/square, size s/m/l, gloss, spin, effects (glitter/rain/stars), overlay art, 8-slot grid, ring
- home appearance: tab icons, widget background, widget lace (Deco), side-by-side rows

Install: download the zip, extract, put moon-beautify.koplugin into the KOReader plugins dir (same level as book.koplugin), restart Moon, enable in Extensions.
