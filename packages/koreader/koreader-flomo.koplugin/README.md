# flomo.koplugin · KOReader 的 flomo 同步插件

把 KOReader 的书摘/划线，以及你随手写的想法，通过 flomo 的 incoming webhook 发到 flomo。

- 导出本书 / 全部书的划线，可单条或整本合并
- 菜单里直接写多行 memo；发送失败自动存草稿，之后补发
- 按「正文+页码+时间」去重，重复导出不会刷屏
- 长地址免手打：只填 `/iwh/` 后缀，或从 flomo_api.txt 读取
- 独立实现，不依赖 KOReader 自带 exporter 插件
- 装了[月读](https://github.com/AnkioTomas/moon)时自动成为月读扩展：首页 flomo 卡片、快捷面板、查词「发到 flomo」、设置页

**独立实现**，不依赖 KOReader 自带 `exporter.koplugin` 的 `base`/`target`，也不使用 `contrib` 里那个已被官方标为弃用的 `provider-old-exporters.koplugin`。

## 目录结构

```
koreader-flomo/
├── README.md
├── LICENSE                   ← AGPL-3.0 许可证原文
├── spec/
│   └── plugin_spec.lua       ← 离线测试（luajit 跑，与设备无关）
└── flomo.koplugin/           ← 这个目录整个拷进 KOReader 的 plugins/
    ├── _meta.lua
    ├── main.lua
    └── moon_source.lua       ← 月读扩展描述（没装月读时不会被加载）
```

目录名必须是 `flomo.koplugin`：KOReader 用目录名作为插件名（`_meta.lua` 里的 `name` 字段已被上游忽略并会打警告，所以这里不写）。

## 安装

> ⚠️ 需要 KOReader **v2025.04 或更高版本**。建议使用 v2026.07.1（2026-08-01 发布），插件用到的 API 是按这个版本的源码核对的。
>
> 原因：插件调用了 `BookList.getDocSettings` 和 `BookList.hasBookBeenOpened`。这两个函数在 v2024.11 的源码里没有，v2025.04 起有（两者之间没有其他稳定版）。「导出所有书的划线」会调用它们，在更旧的版本上预计会报错（按源码推断，没有实测）。「导出本书划线」不调用这两个函数，但它在旧版本上是否可用我没有核对，所以下限仍按 v2025.04 写。
>
> 以上全部来自对照 KOReader 源码。**没有在任何版本、任何设备（Kindle / Kobo / Android / 桌面）上真机运行过**。

1. 确定 KOReader 的数据目录（存放 `settings/` 的那一层）：
   - Kindle：`/mnt/us/koreader`
   - Kobo：`.kobo/koreader`
   - Android：`Android/data/org.koreader.launcher/files`（或应用显示的目录）
   - macOS/Linux：`~/.config/koreader`
2. 把整个 `flomo.koplugin` 目录拷进 `<数据目录>/plugins/`。
3. 重启 KOReader（或「插件管理」里确认 `flomo` 已启用）。

## 配置

菜单：「工具 → flomo → API 地址」，填入 flomo 里的 incoming webhook 地址（flomo：我的 → 插件中心 / API），形如：

```
https://flomoapp.com/iwh/xxxxxxxxxxxx/xxxxxxxxxxxx/
```

注意两点（实测，2026-11）：

- 这条地址是**两段**路径 + **结尾斜杠**。写成单段的 `/iwh/<token>/` 现在会返回 `405 Method Not Allowed`。
- 地址/令牌无效时 flomo 仍返回 HTTP 200，但 body 是 `{"code":-1,"message":"API 地址验证失败"}`。插件会把它当失败处理，不会误报成功。

配置完成后可以先点「发送测试 memo」验证。

## 长地址怎么弄进设备（免手打）

flomo 的 API 地址很长，在电纸书上手打不现实。按省事程度排序：

### 1. 写文件让插件读（推荐，不用输入）

在下面任一位置建一个纯文本文件，**第一行**写地址（`#` 开头算注释，空行跳过）：

```
<数据目录>/flomo_api.txt
<数据目录>/settings/flomo_api.txt
```

然后菜单「工具 → flomo → 从文件导入 API 地址」。传文件可以用 USB 连线、KOReader 自带「云存储」（WebDAV / Dropbox / OneDrive / FTP）、calibre 无线连接，或任何你已经在用的同步方式。

### 2. 只填 `/iwh/` 后面那段

输入框里只贴 `xxxx/xxxx/` 就行，插件自动补成 `https://flomoapp.com/iwh/xxxx/xxxx/`。省掉 26 个字符。另外：

- 结尾斜杠可省
- 粘贴时带上的引号、尖括号、空格会自动清掉
- 也接受 `flomoapp.com/iwh/xxxx/xxxx/`（缺 https://）和 `/iwh/xxxx/xxxx/`（缺域名）

### 3. 键盘自带的剪贴板

KOReader 虚拟键盘**长按输入框**会弹出「剪贴板」对话框，里面有两个可用按钮：

- **Paste**：粘贴 KOReader 的剪贴板内容
- **图钉图标**：剪贴板片段（snippets）

但剪贴板的性质分设备（依据 `frontend/device/*/device.lua` 与 `frontend/ui/widget/inputtext.lua`）：

- **Android / 桌面版（SDL）**：接系统剪贴板，可以先在手机别的 app 里复制地址再 Paste
- **Kindle / Kobo**：只有 KOReader 进程内的剪贴板（`_internal_clipboard_text`），必须先在本机 KOReader 里复制过东西（比如选中文字→复制），Paste 才有内容

额外一条（源码可见、我没在设备上实测）：剪贴板片段存在 KOReader 设置的 `clipboard.snippets` 数组里，你可以直接把地址写进 `settings.reader.lua` 的 `clipboard = { snippets = { "https://flomoapp.com/iwh/…/" } }`，之后在图钉里选。

## 使用

| 菜单项 | 作用 |
|---|---|
| 导出本书划线 | 当前打开的书，逐条（或合并）发送 |
| 导出所有书的划线 | 遍历历史记录里所有带划线的书 |
| 发送测试 memo | 发一条固定文本，验证地址和网络 |
| 附加标签 | 每条 memo 末尾附加的标签，默认 `#koreader`，留空关闭 |
| 手写 memo 也附加这个标签 | 默认关；打开后手写的想法也带同一个标签 |
| 整本书合并为一条 memo | 一本书的划线合并成一条（超长时按 1800 字左右分块，每条 memo 上限为保守估计，非 flomo 官方数值） |
| 跳过此前已导出的划线 | 按「正文 + 页码 + 时间」的 md5 去重，记录在 `settings/flomo_exported.lua` |
| 写一条 memo | 多行输入框，写完直接发到 flomo |
| 从剪贴板写 memo | 用 KOReader 剪贴板里的内容预填多行输入框 |
| 重发草稿（N 条） | 发送失败/未配置地址时自动存草稿，之后从这里补发 |
| 最近发送的 memo | 本机发出的最近 50 条手写 memo（只记手写和草稿补发，不记划线导出） |
| 从文件导入 API 地址 | 从 `<数据目录>/flomo_api.txt`（或 `settings/flomo_api.txt`）读第一行有效内容 |
| 清空导出记录 | 删掉去重记录，下次会重发全部 |

单条格式：

```
划线正文

💬 你在 KOReader 里写的笔记（如果有）

——《书名》 作者 · 第 42 页
#koreader
```

导出过程中点屏幕可中止：会弹一个确认框，选「Abort」停止，选「Continue」继续。

## 报错 HTTP 405 怎么查

405 与令牌无关，只跟**地址形状**有关。实测（2026-11，全部为 POST + `{"content":"probe"}`）：

| 地址 | 结果 |
|---|---|
| `https://flomoapp.com/iwh/aaa/bbb/` | `200 {"code":-1,"message":"API 地址验证失败"}`（形状对、令牌错） |
| `https://flomoapp.com/iwh/aaa/bbb` | 同上，结尾斜杠可有可无 |
| `https://flomoapp.com/iwh/aaa/` | **405**（只有一段） |
| `https://flomoapp.com/iwh/aaa/bbb/ccc/` | **405**（三段） |
| `https://flomoapp.com/mine` | **405**（网页地址，不是 API 地址） |
| `https://flomoapp.com/` | **405** |

所以看到 405 就是：`/iwh/` 之后不是正好两段，或者压根没填 API 地址。
插件现在会在保存地址时检查形状并提示，405 时也会直接说明段数，而不是只抛裸状态行。

## 平时写想法（手写 memo）

不只导出划线，也可以直接从设备上写一条发到 flomo：

- 菜单「写一条 memo」→ 多行输入框（支持换行、滚动），写完点「发送」
- 菜单「从剪贴板写 memo」→ 用 KOReader 剪贴板内容预填，改完再发
- 菜单「手写 memo 也附加这个标签」→ 打开后手写的想法也带 `#koreader`（或你设的标签）

### 草稿兜底

手写内容是只有你有的东西，所以发不出去时不会丢：

- 没设置 API 地址，或发送失败 → 内容自动存成草稿，并提示「可用菜单『重发草稿』再发」
- 菜单项会显示条数：「重发草稿（2 条）」；逐条重发，成功的从草稿里删掉，失败的留下
- 重发时点屏幕可中止，未发的继续留在草稿里
- 草稿存在 `<数据目录>/settings/flomo_drafts.lua`

注意：手写 memo **不参与去重**，每点一次「发送」就发一条（划线导出的「跳过已导出」只作用于划线）。

## 在月读里用

同时装了[月读](https://github.com/AnkioTomas/moon)（book.koplugin）时，不用另装东西：月读会读取插件目录里的 `moon_source.lua`，把 flomo 当成一个月读扩展（`ext.flomo`）。月读接管桌面后，KOReader 的「工具 → flomo」菜单不好找，下面这些入口和它做的是同一件事、用的是同一份配置和草稿：

| 位置 | 内容 |
|---|---|
| 首页组件「flomo」 | 首页编辑态 → 添加组件 → 扩展。显示最近发出的 memo 和草稿数（未设置地址时提示），点一下写新 memo |
| 快捷面板 | 桌面和阅读页各有「写 memo」，阅读页另有「划线发到 flomo」（导出本书划线）。在月读的快捷面板设置里打开 |
| 查词面板 | 长按选词 / 划词后，操作行多一个「发到 flomo」：把选中的文字和「——《书名》 作者」带进写 memo 对话框，改完再发 |
| 设置 → 阅读 → flomo | 写 memo、剪贴板、重发草稿、最近发送、划线导出、API 地址、标签等，和 KOReader 菜单一致 |

说明：

- flomo 的 incoming webhook 只能写、不能读，所以首页卡片里的「最近 memo」是本机发出的记录，不是你 flomo 账号里的全部内容。
- 所有动作都转给当前 KOReader 插件实例执行；在「插件管理」里停用 flomo 后，月读入口只会提示插件未启用。
- 已对照月读 v0.8.2 + KOReader v2026.07.1 桌面版（Linux）实际跑过首页卡片、写 memo、设置页；查词按钮和快捷面板按月读扩展契约实现并有离线测试，没有在电纸书真机上跑过。

## 成功判定（重要）

一条 memo 算成功，必须同时满足：

1. HTTP 200；
2. 响应正文能解成 JSON 对象；
3. 该对象里没有非 0 的 `code` 字段。

也就是 `200 + 非 JSON`（例如公共 Wi-Fi 强制门户返回的 HTML）**算失败**，不会写去重记录。这条是刻意选的偏向：宁可下次重复发一条，也不要把没发出去的划线永久标记成「已导出」。

flomo 成功时返回什么，我没有令牌实测。第三方实现（`chatmcp/mcp-server-flomo`）按 `resp.json()` 读取并取 `memo.slug`，据此判断成功响应是 JSON。如果实际不是 JSON，你会看到「HTTP 200 但响应不是 JSON」，那就需要放宽这一条。

## 已知限制

- 只有图片、没有文字的划线（PDF 框选图）不会发送。
- 旧版 sidecar 的 `highlight` 格式只取正文，不合并 `bookmarks` 里的笔记；新版 `annotations` 格式正常。
- 合并模式里，单条划线本身超过 1800 字时不会被切开。
- 连续失败 3 次自动中止（避免令牌错/断网时把整本书都撞一遍）。已发送的部分每 10 条落盘一次，不会因为中止而全部重发。
- 笔记如果是 HTML 格式（`note_format = "html"`）会先转成纯文本再发；`md` 格式原样保留。
- flomo 的频率限制没有公开文档，一次发几百条时可能被限流，建议按书分批。

## 数据存放

- 配置：`G_reader_settings` 的 `flomo` 键（即 `settings.reader.lua`）。
- 去重记录（仅划线）：`<数据目录>/settings/flomo_exported.lua`。
- 手写 memo 草稿：`<数据目录>/settings/flomo_drafts.lua`。
- 最近发送记录（最多 50 条）：`<数据目录>/settings/flomo_history.lua`。

## 许可证

本项目代码采用 [GNU Affero General Public License v3.0](LICENSE)，SPDX 标识为 `AGPL-3.0-only`，与 KOReader 使用的许可证一致。

分发本项目或其修改版时，需要遵守 AGPL-3.0：附上许可证全文，保留原有的版权与许可证声明，修改版也必须以 AGPL-3.0 发布并提供源码。只在自己的设备上修改、自用而不分发，没有这些要求。

Copyright © 2026 koreader-flomo contributors.
