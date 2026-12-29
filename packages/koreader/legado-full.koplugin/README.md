# Legado Server for KOReader

将 Legado 书源解析、正文缓存和 EPUB 生成放在服务端完成，通过 KOReader 插件同步到已越狱的 Kindle 上阅读。

项目主要面向 Kindle Paperwhite 4，当前 Kindle 侧以文本书为主。

## 仓库组成（Monorepo）

| 目录 | 说明 | 技术栈 |
| --- | --- | --- |
| `server/` | Legado Server 服务端，内嵌 `server/web/` WebUI 静态前端构建；自包含 Gradle 单模块工程与 Docker 构建上下文 | Kotlin / Ktor / SQLite、Astro + React |
| `plugin/legado-server.koplugin/` | 运行在 Kindle KOReader 上的同步插件：配对、下载已上架 EPUB、双向阅读进度 | Lua（KOReader API） |
| `extensions/chrome/` | 浏览器 Cookie 同步扩展原型（**当前尚未适配服务端会话/CSRF 鉴权与完整书源 ID，暂不可用**，见目录内 README） | Chrome Extension Manifest V3 |
| `tools/backup-cli/` | Python 离线备份工具 `legado-backup`（包名 `legado_kindle`，基于早期设备端备份模型，独立于当前服务端主流程） | Python 标准库 |
| `docs/` | 文档（`backup-format.md` 为当前服务端 Android 备份导入边界；`md3-llms.txt` 为 UI 设计参考） | Markdown |
| `android-reference/` | 本地可选 clone 的 Android Legado 只读参照仓库（被 `.gitignore` 忽略，不参与构建） | — |

## 构建和安装 Kindle 插件

在 Linux 或 macOS 环境准备 `zip` 和 `gettext`（`msgfmt`），然后执行：

```bash
make plugin-server-zip
```

构建完成后生成 `dist/legado-server.koplugin.zip`。将 ZIP 复制到 Kindle 的 `/mnt/us/`，解压到 KOReader 的插件目录：

```bash
mkdir -p /mnt/us/koreader/plugins
unzip -o /mnt/us/legado-server.koplugin.zip -d /mnt/us/koreader/plugins
```

也可以直接将完整的 `plugin/legado-server.koplugin` 目录复制到 Kindle 的 `/mnt/us/koreader/plugins/legado-server.koplugin/`。重启 KOReader 后，在 Legado server 菜单中使用插件。

## 构建和运行服务端

### Docker Compose（推荐）

在私有环境文件（例如仓库根的 `.env`，已被 git 忽略，权限设为 `0600`）中设置至少 12 位的 `ENTRANCE_PASSWD`，然后执行：

```bash
# 构建并后台启动（发布端口见 server/compose.server.yml）
make server-rebuild

# 或使用 compose 直接命令
docker compose --env-file .env -f server/compose.server.yml up -d --build
```

从仓库根执行 `make server-reload` / `make server-reload-web` 可进行宿主机增量编译并热替换容器内的 JAR。

详细配置、环境变量、独立 JAR 打包与本地 `./gradlew` 运行方式见 [`server/README.md`](./server/README.md)。

### 本地 Gradle 构建（JDK 21）

```bash
cd server
./gradlew jar fatJar distZip
# 产物位于 server/build/libs/ 与 server/build/distributions/
```

## 使用流程

1. 在 WebUI 的 Kindle 设备页创建设备配对码。
2. 在 Kindle 的 KOReader 中打开 Legado server 菜单，完成配对。
3. 在 WebUI 将书加入书架，等待服务端全本缓存完成并自动上架。
4. Kindle 同步完成后，从我的书架打开书籍。

## 离线备份检查工具（tools/backup-cli）

`legado-backup` 是纯 Python 标准库实现的离线工具，与运行中的服务端和 KOReader 插件主流程相互独立。它基于早期「设备端五成员导入」模型：检查要求 5 个固定 JSON 成员齐全，`source-report` 统计的是 Python 参考引擎的子串规则能力（不执行规则，且把服务端实际支持的 XPath 和 JS 列为不支持），`materialize` 写出的本地状态目录当前也不被插件或服务端读取。当前服务端的备份导入规则见 [`docs/backup-format.md`](./docs/backup-format.md)。

```bash
python3 -m pip install --no-deps ./tools/backup-cli
legado-backup --help

# 或无需安装直接在 tools/backup-cli 目录运行
cd tools/backup-cli && python3 -m legado_kindle --help
```

## 来源与许可

服务端部分源自上游 [lukelzlz/legado-server](https://github.com/lukelzlz/legado-server)，遵循 `server/LICENSE`（GPLv3）及其原始版权声明。
