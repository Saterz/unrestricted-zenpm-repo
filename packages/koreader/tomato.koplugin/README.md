# 番茄小说 · Tomato for KOReader

面向 6–7 英寸墨水屏的番茄小说插件。支持扫码登录、书城搜索、书架同步、章节下载与离线阅读，沿用 KOReader 原生排版、字典、划线和笔记。

从 [Releases](https://github.com/finlater/tomato.koplugin/releases) 下载插件 ZIP，解压到 `koreader/plugins/` 后重启 KOReader。在「工具 → 番茄小说」打开，首次使用在「我的」中扫码登录。

在线更新：「我的 → 关于 → 检查更新」，支持 GitHub 代理和预发布版本，更新保留账号与阅读数据。开发发布：修改 `_meta.lua` 版本并推送 `main`，Actions 检查通过后自动发布 ZIP 与 SHA-256；同版本不会重复发布。

界面示意（KOReader 模拟器，使用演示数据）：

| 书架 | 书城 | 我的 |
| :---: | :---: | :---: |
| <img src="screenshots/shelf.png" alt="书架" width="260"> | <img src="screenshots/store.png" alt="书城" width="260"> | <img src="screenshots/me.png" alt="我的" width="260"> |
| 阅读 | 目录 | 排版菜单 |
| <img src="screenshots/reader.png" alt="阅读" width="260"> | <img src="screenshots/toc.png" alt="目录" width="260"> | <img src="screenshots/typography.png" alt="排版菜单" width="260"> |

作者：[finlater](https://github.com/finlater) · [GPL-3.0](LICENSE)
