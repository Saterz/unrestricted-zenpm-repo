# v0.1.3 · 2026-08-13

# X-Ray Plugin v0.1.3

> Commit: `efe0ee9`  
> Subject: fix: update action categories from general to reader in XRayPlugin

## What's Changed

fix: update action categories from general to reader in XRayPlugin

## Assets

- `xray.koplugin-v0.1.3.zip` - KOReader device-side plugin package (Lua only)

## Installation (Quick Start)

1. Download `xray.koplugin-v0.1.3.zip`.
2. Unzip into `koreader/plugins/`.
3. Restart KOReader.

<details>
<summary><strong>Full installation notes (KOReader + desktop generator)</strong></summary>

### 安装说明 / Installation

### KOReader 插件（设备端）
1. 下载 `xray.koplugin-v0.1.3.zip`
2. 解压到 `koreader/plugins/`，解压后目录结构如下：
   ```
   koreader/plugins/
   └── xray.koplugin/
       ├── _meta.lua
       ├── cachemanager.lua
       ├── chapteranalyzer.lua
       ├── characternotes.lua
       ├── localization_xray.lua
       ├── main.lua
       ├── sync.lua
       ├── xray_receiver.lua
       ├── LICENSE
       └── languages/
   ```
3. 重启 KOReader

### 电脑端生成器（从源码运行）

```bash
git clone https://github.com/Cusanity/xray.koplugin.git
cd xray.koplugin
python -m venv .venv
# Windows Git Bash:
source .venv/Scripts/activate
pip install -r requirements.txt
python generator_gui.py
```

Linux/macOS 激活虚拟环境：

```bash
source .venv/bin/activate
```

Windows PowerShell 激活虚拟环境：

```powershell
.\.venv\Scripts\Activate.ps1
```

</details>

## Verify After Install

- KOReader menu shows `X-Ray` entry.
- Opening `X-Ray` displays entities for already-read content.
- Optional: push or sync `xray_data.json` from desktop tooling.

# v0.1.2 · 2026-07-31

# X-Ray Plugin v0.1.2

> Commit: `41d0c9a`  
> Subject: release: v0.1.2

## What's Changed

release: v0.1.2

Stabilize and enrich GitHub release-note generation for v0.1.2.

Changes included in this release:
- Replace fragile inline heredoc in release workflow with a file-based markdown template append flow to avoid CI parsing failures.
- Keep release-note contract as: commit message first, then installation documentation.
- Add richer release formatting (title, commit metadata, changelog section, assets, quick-start, collapsible detailed install notes, post-install verification).
- Introduce .github/release_notes_installation.md as the static installation-note source of truth.
- Update AGENTS guidance so future agents preserve the release-note structure and avoid long inline shell heredocs.
- Clarify release.sh output that the HEAD commit message becomes the lead section of GitHub release notes.

This recommit documents the release workflow hardening and formatting improvements applied for v0.1.2.

## Assets

- `xray.koplugin-v0.1.2.zip` - KOReader device-side plugin package (Lua only)

## Installation (Quick Start)

1. Download `xray.koplugin-v0.1.2.zip`.
2. Unzip into `koreader/plugins/`.
3. Restart KOReader.

<details>
<summary><strong>Full installation notes (KOReader + desktop generator)</strong></summary>

### 安装说明 / Installation

### KOReader 插件（设备端）
1. 下载 `xray.koplugin-v0.1.2.zip`
2. 解压到 `koreader/plugins/`，解压后目录结构如下：
   ```
   koreader/plugins/
   └── xray.koplugin/
       ├── _meta.lua
       ├── cachemanager.lua
       ├── chapteranalyzer.lua
       ├── characternotes.lua
       ├── localization_xray.lua
       ├── main.lua
       ├── sync.lua
       ├── xray_receiver.lua
       ├── LICENSE
       └── languages/
   ```
3. 重启 KOReader

### 电脑端生成器（从源码运行）

```bash
git clone https://github.com/Cusanity/xray.koplugin.git
cd xray.koplugin
python -m venv .venv
# Windows Git Bash:
source .venv/Scripts/activate
pip install -r requirements.txt
python generator_gui.py
```

Linux/macOS 激活虚拟环境：

```bash
source .venv/bin/activate
```

Windows PowerShell 激活虚拟环境：

```powershell
.\.venv\Scripts\Activate.ps1
```

</details>

## Verify After Install

- KOReader menu shows `X-Ray` entry.
- Opening `X-Ray` displays entities for already-read content.
- Optional: push or sync `xray_data.json` from desktop tooling.

# v0.1.1 · 2026-07-30

## 安装说明 / Installation

### KOReader 插件（设备端）
1. 下载 `xray.koplugin-*.zip`
2. 解压到 `koreader/plugins/`，解压后目录结构如下：
   ```
   koreader/plugins/
   └── xray.koplugin/
       ├── _meta.lua
       ├── cachemanager.lua
       ├── chapteranalyzer.lua
       ├── characternotes.lua
       ├── localization_xray.lua
       ├── main.lua
       ├── sync.lua
       ├── xray_receiver.lua
       ├── LICENSE
       └── languages/
   ```
3. 重启 KOReader

### 电脑端生成器（从源码运行）

```bash
git clone https://github.com/Cusanity/xray.koplugin.git
cd xray.koplugin
python -m venv .venv
# Windows Git Bash:
source .venv/Scripts/activate
pip install -r requirements.txt
python generator_gui.py
```

Linux/macOS 激活虚拟环境：

```bash
source .venv/bin/activate
```

Windows PowerShell 激活虚拟环境：

```powershell
.\.venv\Scripts\Activate.ps1
```

# v0.1.0 · 2026-07-25

## 安装说明 / Installation

### KOReader 插件（设备端）
1. 下载 `xray.koplugin-*.zip`
2. 解压到 `koreader/plugins/`，解压后目录结构如下：
   ```
   koreader/plugins/
   └── xray.koplugin/
       ├── _meta.lua
       ├── aihelper.lua
       ├── cachemanager.lua
       ├── chapteranalyzer.lua
       ├── characternotes.lua
       ├── config.lua.example
       ├── generator.lua
       ├── localization_xray.lua
       ├── main.lua
       ├── sync.lua
       ├── xray_receiver.lua
       ├── LICENSE
       ├── languages/
       └── prompts/
   ```
3. 重启 KOReader

### 电脑端生成器（从源码运行）

```bash
git clone https://github.com/Cusanity/xray.koplugin.git
cd xray.koplugin
python -m venv .venv
# Windows Git Bash:
source .venv/Scripts/activate
pip install -r requirements.txt
python generator_gui.py
```

Linux/macOS 激活虚拟环境：

```bash
source .venv/bin/activate
```

Windows PowerShell 激活虚拟环境：

```powershell
.\.venv\Scripts\Activate.ps1
```
