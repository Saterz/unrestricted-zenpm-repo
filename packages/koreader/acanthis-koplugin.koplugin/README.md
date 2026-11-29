# Acanthis KOReader Plugin (`acanthis.koplugin`)

面向越狱 **Kindle Oasis 1（KO1）+ KOReader** 的 Acanthis 轻量级同步与阅读插件（纯 LuaJIT 实现，零外置依赖）。

## 核心特性

- **按卷异步打包与墨水屏瘦身**：按卷触发服务端异步构建（支持 `eink` 灰度压缩预设），通过 `Trapper` 实时展示构建与流式下载进度，流式写入 `.epub.part` 并校验后原子覆盖，保护 KO1 512MB 内存与 4GB 存储。
- **离线优先与零打扰队列**：
  - 书架与卷目录自动保存本地快照，离线可秒开已下载分卷；
  - 退书（`onCloseDocument`）与休眠（`onSuspend`）严禁弹 Wi-Fi 请求框，离线时静默落盘待同步队列（按 `platform:novelId` LWW 合并），待下次显式联网操作时自动补传。
- **三端段落级阅读进度双向同步**：
  - 自动解析 Acanthis EPUB 内置的 `OEBPS/acanthis-manifest.json` 与段落锚点 `id="b<N>"`（普通非 Acanthis 书籍零开销忽略）；
  - 上报 `deviceKind = "ereader"` 至 `/v1/sync/state`；拉取远端更新时支持同卷精准跳段与跨卷弹窗引导。
- **实体翻页键友好**：纯列表无封面墙 `Menu`，长按分卷支持打开、强制刷新重下或删除本地文件释放空间。

## 安装方法

1. 运行打包脚本生成发布压缩包：
   ```powershell
   .\scripts\package.ps1
   ```
   生成产物：`dist/acanthis.koplugin.zip`（顶层目录为 `acanthis.koplugin/`）。
2. 将 `acanthis.koplugin/` 整个目录解压复制到设备的 `koreader/plugins/` 目录下（Kindle 上通常为 `/mnt/us/koreader/plugins/acanthis.koplugin/`）。
3. 重启 KOReader，在主菜单中打开 **Acanthis → 插件设置**，填写：
   - **服务器地址**：例如 `https://acanthis.example.com`
   - **访问令牌**：服务端配置的 `AUTH_TOKEN`（若未开启鉴权可留空）
   - **下载目录**：Kindle 默认 `/mnt/us/documents/Acanthis`
   - **图片模式**：推荐 `eink`（黑白灰度压缩，单卷约 1~3MB）
   - **设备名称**：默认 `Kindle Oasis 1`

## 目录结构

```text
acanthis.koplugin/
├── _meta.lua           # 插件元信息
├── main.lua            # WidgetContainer 入口、菜单挂载、阅读器生命周期钩子
├── settings.lua        # LuaSettings 持久化、离线快照与待同步进度队列
├── api_client.lua      # HTTP(S) Bearer 客户端与流式下载封装
├── storage_mgr.lua     # FAT32 文件名清理、.epub.part 原子提交、.acanthis.json 侧车管理
├── epub_manifest.lua   # OEBPS/acanthis-manifest.json 解析与缓存
├── sync_bridge.lua     # XPointer ↔ (volumeId, chapterId, paragraphIndex) 双向同步桥
└── ui_bookshelf.lua    # 纯列表书架/卷列表 UI 与 Trapper 异步构建下载流程
```
