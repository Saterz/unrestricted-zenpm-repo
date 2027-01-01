# v2.0.1 · 2027-01-01

## 漫画助手 v2.0.1

### 新增：兼容漫画格式（comicbridge/）
- **AZW/AZW3/EPUB/MOBI 纯图漫画用 PDF/CBZ 引擎打开**：图片提取为缓存 CBZ 交给 MuPDF，对比度、白色阈值、去水印等分页文档操作全部可用
- **支持出版方 KF8 混排书**：按全书文字密度判定漫画；目录、版权、推荐语等文字页用 crengine 排版成图片页插回原位置；NCX 章节目录映射到页码，KOReader 目录可正常跳转
- 缓存保存于 `cache/comicassistant/bridge`，删书后自动清理；Kindle 上优先写内核 vfat 视图（`/mnt/base-us`）提速
- 长按「打开方式」可对单本书强制转换

### 菜单调整
- 手势选项收进「漫画手势选项」子菜单
- 新增「分屏系数设定」：最小分屏系数 25-75%（默认 50%）、最大分屏系数 100-300%（默认 125%）

### 安装
下载 zip 解压到 `koreader/plugins/`（保持 `comicassistant.koplugin/` 目录名）

# v1.2.3 · 2026-12-31

- CREngine (AZW3) comic support: spread stitching, direct pixel enhancement, page-turn pairing for pure-comic AZW3 documents
- Fix PDF pinch-spread white screen (restore doc:drawPage fallback drawing)
- Fix portrait-not-fullscreen after two rotations (zooming.rotation unit confusion)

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
