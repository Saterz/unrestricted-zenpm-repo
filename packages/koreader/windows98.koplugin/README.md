# Windows 98 for KOReader

A silver Windows 98 shell for KOReader and SimpleUI, with navy title bars,
two-stage bevels, gold folders, classic shell icons and crisp UI fonts.

- Storefront installation and `Update All` support
- Built-in GitHub Release OTA updates
- 103 KOReader icons and 34 SimpleUI icons
- `Windows98UI` regular and bold fonts with automatic CJK fallback
- WeChat reward code bundled in the About dialog

[Download the latest release](https://github.com/hytaoist/windows98.koplugin/releases/latest)

![Windows 98 for KOReader](preview/windows98-ui.png)

## Requirements

- KOReader installed; the current tested version is `v2026.07.2`
- SimpleUI `3.0` is optional and not required by the theme
- Other KOReader versions may work, but have not been fully verified

The theme does not modify KOReader core Lua files. Installed files are backed up
and can be restored from the plugin menu.

## Features

- Windows 98 silver windows, dark active title bars and white bold titles
- Two-stage raised and sunken bevels with 1 px black outlines and hard shadows
- Gold folders, CRT computer, four-color Windows emblem and shell-style icons
- `Windows98UI` and `Windows98UI-Bold` pixel-outline fonts
- Square buttons, sunken address fields, classic blue selection and menu rules

<details>
<summary>View the complete icon sets</summary>

![KOReader icons](preview/icon-sheet.png)

![SimpleUI icons](preview/simpleui-icon-sheet.png)

</details>

## Installation

### Storefront (recommended)

1. Open **Storefront** in KOReader.
2. Search for **Windows 98 for KOReader**, or use the repository
   `hytaoist/windows98.koplugin`.
3. Fully quit and reopen KOReader after installation.

Use **Storefront → Update All** for future updates.

### Manual installation

Download `windows98-v*.koplugin.zip` and extract it into `koreader/plugins/`.
The final directory should be:

```text
koreader/plugins/windows98.koplugin/
```

If the project source is available locally, install it with:

```bash
./install.sh /path/to/koreader
```

Fully quit and reopen KOReader after installation. If the theme does not appear,
make sure KOReader was completely terminated rather than only sent to the
system home screen.

## Updates

- Storefront users: **Storefront → Update All**
- Manual installs: **Tools → Windows 98 for KOReader → Check for updates**
- Installing a newer ZIP over the current plugin also works

OTA reads the latest release from `hytaoist/windows98.koplugin` and prefers the
`.koplugin.zip` asset. The download runs in a background process, so KOReader
stays usable while it is in progress. Restart KOReader when prompted.

## Plugin menu

Open **Tools → Windows 98 for KOReader** to:

- Reinstall or repair theme files
- Check for GitHub Release updates
- Disable the theme and restore the original files
- View version and About information

The theme files are only copied again when the plugin version changes or when
you repair them from the menu, so a normal start stays fast. The same applies
to the SimpleUI icon pack: it is applied once per plugin version, which means
icon choices you make in SimpleUI are kept until the theme is updated.

## Sponsor

![About and WeChat reward](preview/windows98-about.png)

If this theme is useful to you, you can support its maintenance by scanning the
built-in WeChat reward code:

**Tools → Windows 98 for KOReader → About → Sponsor this project → Show WeChat reward code**

The reward image is bundled with the plugin and works fully offline.

## Restore and uninstall

First run:

**Tools → Windows 98 for KOReader → Disable and restore original files**

Then remove the plugin from Storefront or `koreader/plugins/`. You can also run:

```bash
./uninstall.sh /path/to/koreader
```

## Development

Build instructions, deployment layout, testing and release steps are documented
in [DEVELOPMENT.md](DEVELOPMENT.md).

This is an unofficial fan theme and is not affiliated with Microsoft or the
KOReader project. The code is MIT licensed, generated icons are CC0, and the
`Windows98UI` fonts are derived from Liberation Sans under the SIL Open Font
License 1.1. See `assets/fonts/LICENSE-Windows98UI.txt`.

<details>
<summary><strong>中文说明 / Chinese</strong></summary>

## 中文说明

这是一个面向 KOReader 与 SimpleUI 的 Windows 98 主题，包含银灰窗口、深蓝活动
标题栏、双层次立体边框、金色文件夹、经典外壳图标和清晰的 UI 字体。

- 支持 Storefront 安装与 `Update All`
- 支持 GitHub Release 内置 OTA 更新
- 包含 103 个 KOReader 图标和 34 个 SimpleUI 图标
- 提供 `Windows98UI` 常规/粗体字体，中文自动回退
- 关于页内置微信赞赏码

### 使用要求

- 已安装 KOReader；当前验证版本为 `v2026.07.2`
- SimpleUI `3.0` 为可选增强，不是运行主题的必需条件
- 其他 KOReader 版本可能可用，但尚未完整验证

主题不会修改 KOReader 核心 Lua 文件；安装的文件都有备份，可从插件菜单恢复。

### 安装

Storefront 中搜索 **Windows 98 for KOReader**，或使用仓库
`hytaoist/windows98.koplugin`。也可以下载 `windows98-v*.koplugin.zip`，解压到
`koreader/plugins/`，最终目录应为：

```text
koreader/plugins/windows98.koplugin/
```

从源码安装时运行：

```bash
./install.sh /path/to/koreader
```

安装后请完全退出并重新打开 KOReader。如果主题没有出现，请确认 KOReader 已完全
退出，而不是只返回系统主界面。

### 更新

- Storefront 用户：**Storefront → Update All**
- 手动安装：**工具 → Windows 98 for KOReader → Check for updates**
- 也可以直接安装新版 ZIP 覆盖

OTA 会读取 `hytaoist/windows98.koplugin` 的最新 GitHub Release，并优先下载
`.koplugin.zip` 资产。下载在后台进程中完成，期间 KOReader 依然可用。更新后按提示
重启 KOReader。

### 插件菜单

在 **工具 → Windows 98 for KOReader** 中可以重新安装主题文件、检查更新、停用
主题并恢复原文件，以及查看版本和关于信息。

主题文件只在插件版本变化或从菜单手动修复时才会重新复制，因此正常启动更快。
SimpleUI 图标包同理，每个插件版本只应用一次，也就是说你在 SimpleUI 里做的图标
调整会一直保留，直到主题更新。

### 赞助

如果这个主题对你有帮助，可以扫码支持后续维护：

**工具 → Windows 98 for KOReader → About → Sponsor this project → Show WeChat reward code**

赞赏码已随插件离线打包，不需要联网即可全屏显示。

### 恢复与卸载

推荐先执行：

**工具 → Windows 98 for KOReader → Disable and restore original files**

然后从 Storefront 或 `koreader/plugins/` 中删除插件，也可以运行：

```bash
./uninstall.sh /path/to/koreader
```

### 许可

这是非官方粉丝主题，与 Microsoft 或 KOReader 项目没有隶属关系。代码使用 MIT
许可，生成图标使用 CC0；`Windows98UI` 字体由 Liberation Sans 生成，使用 SIL
Open Font License 1.1，详见 `assets/fonts/LICENSE-Windows98UI.txt`。

</details>
