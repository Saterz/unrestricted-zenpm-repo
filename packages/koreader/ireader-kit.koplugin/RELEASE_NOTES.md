# v0.1.0 · 2026-12-24

## iReader Kit v0.1.0

KOReader 掌阅（iReader）设备增强工具箱首个公开版本。

### 功能

- **封面同步**：将 KOReader 生成的封面同步为锁屏壁纸，只保留一张，相同内容不重复写入。
- **刷新动画**：翻页时通过掌阅 EPDC 接口触发 SmartOS 原生水波纹动效，支持慢 / 标准 / 快三档速度。
- **原生刷新适配**：将 KOReader 的 full / flash / partial / UI / fast / a2 刷新请求映射到掌阅 EPDC 模式，EPDC 不可用时自动回退：
  - full / flash → 98 FULL
  - partial / UI → 99 DEFAULT
  - 非滚动 fast → 135268 FAST
  - 滚动 / 拖动中的 fast → 69732 TOP_SPEED
  - a2 → 69732 TOP_SPEED

### 安装

下载 `ireader-kit.koplugin-v0.1.0.zip`，解压后将 `ireader-kit.koplugin` 目录放到 KOReader 的 `plugins/` 目录（Android 通常为 `/sdcard/koreader/plugins/`），重启 KOReader。

### 兼容性

- 仅支持 Android 版 KOReader
- 已在 iReader Air 3 Pro / SmartOS 4.1.0.214.0（`/dev/pix_fmt = 0x600`）实测
- 其他 iReader 机型未完整验证；FAST / TOP_SPEED 目前只在该机型上确认生效
- 不需要 root，不联网，不收集数据

### 许可证

GNU Affero General Public License v3.0 or later（AGPL-3.0-or-later）
