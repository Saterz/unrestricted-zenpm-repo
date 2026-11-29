# v1.8.16 · 2026-10-19

生词注释（WordGloss）v1.8.16

详见仓库 README 的「版本变化」。

# v1.8.14 · 2026-10-15

生词注释（WordGloss）v1.8.14

详见仓库 README 的「版本变化」。

# v1.8.12 · 2026-10-15

生词注释（WordGloss）v1.8.12

详见仓库 README 的「版本变化」。

# v1.8.11 · 2026-09-29

WordGloss v1.8.11

「关于」里的版本 / 作者 / 小红书ID 三行点了各有各的反应。

## 改了什么

三行**样子还是普通菜单行**（没有勾选框），点完菜单留在屏幕上，各弹各的内容：

1. **点版本** → 这个版本改了什么
   更新说明内置在插件里（`wordgloss_changelog.lua`），**不联网**也能看。

2. **点作者** → 项目地址
   `https://github.com/GangYe293/wordgloss.koplugin`

3. **点小红书ID** → 提示
   「有问题可以去小红书给作者留言」

之前这三行只是纯文本：点了没反应，KOReader 还会把它们当普通勾选项，
三个能一起勾上。

## 安装

- `wordgloss-1.8.11.zip` — 完整包，含离线词典（约 3.1 MB）。第一次装、或词典缺失时用。
- `wordgloss-1.8.11-code.zip` — 仅代码（约 0.12 MB）。本地词典已在位时用。

解压到 KOReader 的 `plugins/` 目录，覆盖 `wordgloss.koplugin/`，重启 KOReader；
也可以在 KOReader 里「关于 → 检查更新」。已翻译的释义缓存不受影响。

# v1.8.10 · 2026-09-29

WordGloss v1.8.10

「关于」里的版本 / 作者 / 小红书ID 三行改成单选，点开各有各的内容。

## 改了什么

1. **三行不再能一起勾上**
   这三行之前只是纯文本，KOReader 会把它们当普通勾选项，三个可以同时选中。
   现在改成单选（点谁谁亮），并且各弹各的。

2. **点版本 → 这个版本改了什么**
   更新说明内置在插件里（`wordgloss_changelog.lua`），**不联网**也能看。
   `tools/release.py` 会检查新版本有没有写条目，漏了就在发布时拦下。

3. **点作者 → 项目地址**
   `https://github.com/GangYe293/wordgloss.koplugin`

4. **点小红书ID → 提示**
   「有问题可以去小红书给作者留言」

## 安装

- `wordgloss-1.8.10.zip` — 完整包，含离线词典（约 3.1 MB）。第一次装、或词典缺失时用。
- `wordgloss-1.8.10-code.zip` — 仅代码（约 0.12 MB）。本地词典已在位时用。

解压到 KOReader 的 `plugins/` 目录，覆盖 `wordgloss.koplugin/`，重启 KOReader；
也可以在 KOReader 里「关于 → 检查更新」。已翻译的释义缓存不受影响。
