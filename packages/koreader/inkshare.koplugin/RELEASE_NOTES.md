# v1.0.0 · 2026-10-11

# 墨享 · InkShare v1.0.0

墨享（InkShare）是一款为 KOReader 开发的局域网截图分享插件。通过手机扫描阅读器上的二维码，即可在浏览器中查看、预览和下载历史截图，无需连接电脑、使用云服务或安装额外 App。

## 主要功能

- **二维码分享**：手机扫码即可访问阅读器截图管理页面。
- **截图浏览**：缩略图展示历史截图，按时间倒序排列。
- **图片预览**：支持左右滑动切换截图。
- **单张下载**：保留原始 PNG 图片格式。
- **批量下载**：最多选择 10 张截图，打包为 ZIP 下载。
- **后台运行**：关闭二维码后仍可继续阅读和下载。
- **网络管理**：支持 Wi-Fi 断线恢复、休眠自动停止分享。
- **只读访问**：手机端无法修改或删除阅读器中的文件。
- **关于墨享**：展示项目及许可证信息，并推荐同作者项目「墨笺 · Inkfolio」。

## 兼容性

已在 Kobo Sage + iPhone Safari 上完成实机测试，核心功能及稳定性验收通过。

其他 Kobo、Kindle、PocketBook 等非 Android 平台尚未完成实机验证。Android 系统的 KOReader 阅读器不在当前支持范围内。

## 安装方法

1. 下载下方附件 `InkShare-v1.0.0-release-ready.zip`。
2. 解压后得到 `inkshare.koplugin` 文件夹。
3. 将整个文件夹复制到 KOReader 的 `plugins` 目录。
4. 完全退出并重新启动 KOReader。
5. 在「工具 → 更多工具 → 墨享（InkShare）」中开启截图分享。

Kobo 设备安装路径：`.adds/koreader/plugins/inkshare.koplugin/`

## 注意事项

插件使用无密码 HTTP 在局域网内分享截图。请仅在可信网络环境中使用，避免将分享端口暴露到互联网。

## 项目信息

- 开发者：**zacharykim88**
- 开源许可证：**AGPL-3.0-only**
- 源码仓库：https://github.com/zacharykim88/inkshare.koplugin
- 同作者项目「墨笺 · Inkfolio」：https://github.com/zacharykim88/Inkfolio
