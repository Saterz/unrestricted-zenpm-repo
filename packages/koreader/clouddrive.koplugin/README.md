**中文** | [English](README.en.md)

# clouddrive.koplugin

KOReader 多网盘插件，支持百度网盘、坚果云、Google Drive、OneDrive、Dropbox 与 WebDAV。

| 网盘入口 | 书架视图 |
| :---: | :---: |
| <img src="docs/entry.png" width="320" alt="网盘入口" /> | <img src="docs/shelf.png" width="320" alt="书架视图" /> |

## 支持网盘

- **百度网盘** — 扫码登录，支持下载与上传
- **坚果云** — 邮箱与应用密码登录
- **Google Drive** — 浏览器授权登录
- **OneDrive** — 扫码或浏览器授权登录
- **Dropbox** — 手机扫码授权登录
- **WebDAV** — 地址与账号密码连接，支持多账号与上传

## 安装

1. 根据设备从 [Releases](../../releases) 下载对应平台安装包并解压：
   - **macOS (Apple Silicon)**：`clouddrive.koplugin-macos-arm64.zip`
   - **macOS (Intel)**：`clouddrive.koplugin-macos-x86_64.zip`
   - **Android（手机 / 文石 BOOX 等）**：`clouddrive.koplugin-android-arm64.zip`
   - **Linux ARM64**：`clouddrive.koplugin-linux-arm64.zip`
   - **Kobo / Kindle / Linux ARMv7**：`clouddrive.koplugin-linux-armv7.zip`
   - **Linux x86_64**：`clouddrive.koplugin-linux-x86_64.zip`
2. 将解压后的 `clouddrive.koplugin` 放入 KOReader 的 `plugins/` 目录。
3. 完全退出并重启 KOReader。

> 开发者如需从源码自行构建，请参阅 [engine/src/BUILD.md](engine/src/BUILD.md)。

## 许可

本项目采用 **GPL-3.0** 协议开源。
