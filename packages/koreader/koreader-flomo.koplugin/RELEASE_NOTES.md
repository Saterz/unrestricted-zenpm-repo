# v0.1.0 · 2026-11-30

首个版本。

## 功能

- 导出本书 / 全部书的划线到 flomo，可单条发送或整本合并
- 菜单里直接写多行 memo；发送失败自动存草稿，之后补发
- 按「正文 + 页码 + 时间」去重，重复导出不会刷屏
- API 地址可以只填 `/iwh/` 之后那段，或从 `flomo_api.txt` 读取

## 版本要求

需要 KOReader **v2025.04 或更高版本**，建议 v2026.07.1。版本要求是对照 KOReader 源码得出的，还没有在真机上运行过。

## 安装

1. 下载下面的 `flomo.koplugin-v0.1.0.zip` 并解压，得到 `flomo.koplugin` 文件夹
2. 把整个文件夹拷进 KOReader 数据目录下的 `plugins/`
3. 重启 KOReader，在「工具 → flomo → API 地址」里填入 flomo 的 API 地址

详细说明见 [README](https://github.com/terrenceee/koreader-flomo#readme)。

SHA-256（flomo.koplugin-v0.1.0.zip）：`8bcb1733da2d751b3ebe64a29efee83717f9f1d8f87024396df449f8ac23e19d`
