# v0.1.0 · 2026-11-28

## Acanthis KOReader Plugin `v0.1.0`

面向越狱 Kindle（如 Kindle Oasis 1）及其他 KOReader 设备的 Acanthis 轻量级同步与阅读插件（纯 LuaJIT 实现，零外置依赖）。

### 主要特性
- **工具菜单首位直达 & 手势动作**：参照 Readest 置顶至「工具（扳手图标）」一级菜单首位，并注册 Dispatcher 动作（打开我的书架 / 立即同步书架 / 同步当前书进度）支持绑定手势与快捷菜单。
- **按卷异步构建与墨水屏瘦身**：对接 `@acanthis-dec/api-server >= 1.5.0`，默认启用 `profile=eink`（单通道灰度 JPEG，限宽 1072px），通过 `Trapper` 无闪烁局部刷新流式下载至 `.epub.part` 并校验 ZIP 魔数后原子替换，保护 KO1 内存与存储。
- **离线优先与零打扰待同步队列**：本地持久化书架与单书卷目录快照，离线秒开已下载分卷；退书（`onCloseDocument`）与休眠（`onSuspend`）严禁弹窗请求开启 Wi-Fi，离线时静默入队待下次显式联网自动补传。
- **三端段落级阅读进度双向同步**：自动读取 Acanthis EPUB 内嵌 `OEBPS/acanthis-manifest.json` 并通过 `tag[k] ↔ b<N>` 反向映射兼容 CREngine DOM，向 `/v1/sync/state` 上报 `deviceKind = "ereader"`，拉取远端进度支持同卷精准跳段与跨卷引导。

### 安装说明
1. 下载下方附件 `acanthis.koplugin.zip`；
2. 解压得到 `acanthis.koplugin/` 目录，复制到设备的 `koreader/plugins/` 目录下（Kindle 为 `/mnt/us/koreader/plugins/acanthis.koplugin/`）；
3. 重启 KOReader，点顶部菜单 **扳手（工具）图标 → 第一行 `Acanthis` → 插件设置**，填写服务器地址与访问令牌即可使用。
