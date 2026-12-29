# 图书（tushu-kindle）

一套为**已越狱 Kindle（KOReader）**设计的极简中文阅读界面，以及配套的 **macOS「摘抄同步」应用**。

- **Kindle 端（`tushu.koplugin`）**：用「阅读 / 书库 / 沉浸正文」三层界面替代繁杂的文件管理器菜单，内置思源宋体/黑体排印、松手即划线的批注体验、局域网扫码无线传书，以及不连播的自定义锁屏壁纸轮换。
- **Mac 端（`摘抄同步.app`）**：USB 连接 Kindle 后自动发现设备，以纯只读方式解析 KOReader 原生侧车文件中的划线，自动去除脚注圆圈序号，并与你本地已有的 Markdown 摘抄文件增量比对与安全追加。

<p align="center">
  <img src="docs/images/01-home.png" width="23%" alt="阅读首页" />
  <img src="docs/images/02-shelf.png" width="23%" alt="书库与筛选" />
  <img src="docs/images/03-reader-chrome.png" width="23%" alt="正文与阅读工具栏" />
  <img src="docs/images/04-highlight-popover.png" width="23%" alt="松手划线与锚定气泡" />
</p>

## 前置条件

> **重要：Kindle 必须先完成越狱并安装 KOReader。**  
> 本项目是基于 KOReader 的插件与 macOS 伴侣工具，无法直接运行在未越狱的亚马逊原版 Kindle 系统上。

- **Kindle 端**：
  - 已越狱并安装 [KOReader](https://github.com/koreader/koreader)（本项目不提供越狱教程，请先参考 Kindle 越狱社区文档与 KOReader 官方安装指南）。
  - 主力适配与真机验证机型：**Kindle Paperwhite 5（第 11 代，1236 × 1648，300 DPI）**；布局尺寸与字号按屏幕比例缩放，其他安装了 KOReader 的 E-Ink Kindle 理论上也可使用。
- **Mac 端（安装脚本与「摘抄同步」应用）**：
  - macOS 14.0+，已安装 Xcode Command Line Tools（`xcode-select --install`）和 `python3`。

## 系统设计

整个系统遵循**“零私有数据库、直接复用 KOReader 原生侧车”**的原则：所有阅读进度、书签、状态与划线都保存在 KOReader 标准的 `Books/<书名>.sdr/metadata.{epub,pdf}.lua` 中，随时可一键回滚到原版 KOReader，不绑架你的书库与笔记。

```text
┌──────────────────────────────────────────────────────────┐
│  Kindle（已越狱 + KOReader）                              │
│                                                          │
│  tushu.koplugin（「图书」界面）                           │
│  ├── 阅读首页 / 书库网格 / 沉浸正文 / Aa 排印 / 亮度色温  │
│  ├── 松手即划线 & 锚定删除气泡（直接写入原生 annotations） │
│  ├── 局域网扫码无线传书（集成 Book Drop 1.1.2，自动恢复 Wi-Fi）│
│  └── 锁屏壁纸钩子（最近 2 张不重复轮换，可选启用）          │
│                           │                              │
│                           ▼                              │
│        Books/<书名>.epub|.pdf + <书名>.sdr/metadata.*.lua │
└───────────────────────────┬──────────────────────────────┘
                            │ USB 连接（退出 KOReader 后）
                            ▼
┌──────────────────────────────────────────────────────────┐
│  macOS「摘抄同步.app」（SwiftUI，纯只读扫描 Kindle 卷）     │
│  ├── 严格 Lua 字面量解析器（不执行任何 Lua 代码）          │
│  ├── 自动跳过已删书籍残留的孤儿 .sdr & 清洗 ①–㊿ 注释符号  │
│  ├── 基于 partial_md5_checksum + 位置锚点稳定去重         │
│  └── 增量预览（新增 / 需核对 / 已有）→ 原子追加到 Markdown │
└──────────────────────────────────────────────────────────┘
```

### 核心设计取舍

1. **为 E-Ink 克制设计**：界面只使用五级灰阶、低刷新扰动（翻页与普通点按 `ui`/`fast` 局部刷新，重绘全屏按需刷新），正文区只保留简洁的底部阅读信息，点按中央才呼出顶/底栏。
2. **划线零摩擦**：在 EPUB 与 PDF 中长按拖选后松手即自动以浅灰底色保存划线，不弹出二次菜单；点按已有划线时才在选区附近锚定弹出「删除划线」气泡（重叠划线会列出条目分别删除）。
3. **只读安全同步**：Mac 端「摘抄同步」绝不修改 Kindle 上的任何文件。读取侧车时先复制到临时目录并二次校验字节一致（防止并发写入），再用自定义无代码执行风险的 `LuaLiteral` 解析器提取划线；写入本地 Markdown 时使用文件锁 + `NSFileCoordinator` + 原子替换与崩溃可恢复账本，严格保留你原文件的 UTF-8 BOM、CRLF/LF 换行及既有手写内容。
4. **个人文件完全解耦**：仓库不含任何个人书籍、个人笔记路径或私人锁屏照片；锁屏壁纸完全可选，按需放入你自己的图片即可。

## 快速上手

### 1. 打包并安装 Kindle 端

安装脚本会自动从上游下载并按 SHA-256 校验 [Book Drop 1.1.2](https://github.com/davydmaker/book_drop.koplugin) 与三款思源字体（`NotoSansCJKsc-Medium`、`NotoSerifCJKsc-Regular`、`NotoSerifCJKsc-SemiBold`），打包到 `dist/tushu-kindle.zip`。

1. （可选）如果你希望启用自定义锁屏壁纸，先把自己的图片放入 [`wallpapers/`](wallpapers/README.md)。
2. 打包 Kindle 组件：

   ```bash
   ./Scripts/package-kindle.sh
   ```

3. 在 Kindle 上**完全退出 KOReader**（回到 Kindle 原生界面），通过 USB 连接 Mac（确保挂载在 `/Volumes/Kindle`）。
4. 运行安装脚本：

   ```bash
   python3 Scripts/install-kindle.py /Volumes/Kindle
   ```

   如果打包时没放壁纸，也可以在安装时直接指定本地图片目录：

   ```bash
   python3 Scripts/install-kindle.py /Volumes/Kindle --wallpapers /path/to/your-wallpapers
   ```

5. 在 Finder 中**安全弹出** Kindle，然后在 Kindle 上打开 KOReader 即可进入「图书」界面。

> **安装安全与一键回滚**：
> - 首次安装前，脚本会自动把你原有的 `koreader/settings.reader.lua` 备份为 `koreader/settings.reader.lua.pre-tushu`，并对写入的插件、字体与配置做 SHA-256 读回校验和 Lua round-trip 校验。
> - 如需恢复原版 KOReader 界面，退出 KOReader 并连上 USB 后执行：
>
>   ```bash
>   python3 Scripts/install-kindle.py /Volumes/Kindle --rollback
>   ```
>
>   回滚不会改动你的任何书籍或划线记录。

### 2. 构建与安装 Mac 端「摘抄同步」

```bash
# 编译并签名到临时缓存目录（试运行）
./Scripts/build-mac.sh

# 编译、签名并安装到 /Applications/摘抄同步.app
./Scripts/build-mac.sh --install
```

使用流程：

1. 在 Kindle 上通过 **书库 → 右上角 `···` → 退出 KOReader** 退出阅读器（确保最新划线已落盘且不会并发冲突）。
2. 用 USB 连接 Mac，打开 **摘抄同步**，应用会自动识别已挂载的 Kindle（也可以按 `⌘O` 手动选择 Kindle 目录或其本地备份）。
3. 选中一本书，为它关联你平时维护的 Markdown 摘抄文件（支持 Obsidian 等本地 Markdown 笔记）。
4. 预览 **新增** 与 **需核对** 条目后点击 **追加所选**。已同步或人工确认过的条目会记入本地账本（`~/Library/Application Support/local.tushu.excerpts/`），不会重复写入。

## 日常使用小贴士

### 传书方式

- **无线传书**：进入 **书库 → 右上角 `+`**。如果 Wi-Fi 未开会自动触发开启，就绪后显示二维码与局域网地址；用手机或电脑浏览器扫码上传 EPUB / PDF，完成后点左上角 **完成**，书库自动刷新并将原本关闭的 Wi-Fi 恢复关闭。
  - *提示*：在开启 AP 隔离或需要网页认证的校园网 / 公共 Wi-Fi 下，局域网传书可能无法直连，建议让 Kindle 与手机/电脑临时接入同一个**个人热点**。
- **有线传书**：在 **书库 → `···` → 退出 KOReader** 退出阅读器，USB 连接电脑后将 EPUB / PDF 直接复制到 `Kindle/Books/`（支持子目录），安全弹出后重新打开 KOReader 即可。

### 自定义锁屏壁纸

本仓库不包含个人锁屏图片。如何准备尺寸、两种替换方式及不连播规则，请阅读 [`wallpapers/README.md`](wallpapers/README.md)。

### 临时回到原版 KOReader 界面

在 **书库 → 右上角 `···`** 中可以选择**退出 KOReader**（回到 Kindle 原生系统）或**打开 KOReader 文件管理器**；如需彻底停用插件请使用安装脚本的 `--rollback`。

## 目录结构

```text
.
├── Kindle/tushu.koplugin/   # KOReader 插件源码（「图书」界面、阅读器钩子、无线传书、壁纸轮换）
├── Mac/
│   ├── Core/                # 侧车读取、严格 Lua 解析、文本比对合并、原子同步账本
│   ├── App/                 # SwiftUI 界面与设备发现
│   ├── AppIcon.swift        # 程序化生成的 App 图标
│   └── Info.plist
├── Scripts/
│   ├── package-kindle.sh    # 下载校验依赖并打包 dist/tushu-kindle.zip
│   ├── install-kindle.py    # 真机安装、校验与 --rollback 回滚
│   ├── lua_settings.py      # settings.reader.lua 读写与 round-trip 校验
│   ├── build-mac.sh         # 编译签名「摘抄同步.app」
│   ├── test-mac.sh          # 运行 Mac 端 Swift 单元测试
│   └── emulator.sh          # 在 macOS 上以 PW5 分辨率运行 KOReader 桌面模拟器
├── Tests/                   # Swift 单元测试、模拟器 UI 回归流、无线传书端到端测试及公版测试样例
├── wallpapers/              # 自定义锁屏壁纸放置目录与说明（图片文件被 .gitignore 忽略）
└── docs/images/             # 预览截图
```

## 本地开发与测试

- **运行 Mac 端单元测试**（覆盖 Lua 解析、侧车读取、孤儿 `.sdr` 过滤、脚注清洗、合并比对与崩溃恢复账本）：

  ```bash
  ./Scripts/test-mac.sh
  ```

- **在 macOS 上启动 PW5 桌面模拟器**（自动下载并校验指定版本 KOReader macOS 版，按 `1236 × 1648 @ 300 DPI` 启动并加载公版样例书）：

  ```bash
  ./Scripts/emulator.sh
  ```

- **运行无头 UI 自动化回归流**：

  ```bash
  TUSHU_FLOW_PHASE=empty ./Scripts/emulator.sh --headless --no-seed --patch Tests/tushu_flows.lua
  ```

## 开源许可与第三方致谢

- 本仓库自有代码采用 [MIT License](LICENSE) 开源（`Copyright (c) 2026 Sunyi Xu`）。
- 打包或模拟器运行时会按固定版本与 SHA-256 从官方源自动下载以下第三方组件（均未直接提交至本仓库，各自遵循其原许可协议）：
  - [KOReader](https://github.com/koreader/koreader)（AGPL-3.0）
  - [Book Drop](https://github.com/davydmaker/book_drop.koplugin) `v1.1.2`（MIT）
  - [Noto CJK Fonts](https://github.com/notofonts/noto-cjk)（SIL OFL-1.1）
