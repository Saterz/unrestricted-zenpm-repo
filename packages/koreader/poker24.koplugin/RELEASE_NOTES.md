# v1.5.2 · 2026-08-10

## v1.5.2 换牌点击修复

修复「换牌」按钮需要多次点击才执行的问题。

### 根因
发牌节流误用 `os.clock()`，在 KOReader（墨水屏 / Linux）上返回的是**进程 CPU 时间**而非墙钟时间；
设备空闲时主线程阻塞于输入轮询，CPU 时间几乎不前进，导致 `(now - _last_deal_time) < 0.1`
在真实间隔数秒时也长期成立，把合法点击静默早退（crash.log 时间轴已实证：约 10 次点击仅 1 次真正发牌）。

### 修复
- 节流基准改用墙钟 `util.gettime()`（兜底 `os.time()`），仅保留 0.1s 电气防抖（去重触摸双击/抖动）
- 崩溃防护链（`pcall(_render)` + 操作锁 + 发牌后状态校验）全部保留，未回归 v1.5.1 的崩溃修复
- 版本 `1.5.1 → 1.5.2`

详细说明见插件内 `audit/poker24-redeal-clickfix_changelog.html`。

# v1.5.1 · 2026-08-10

# 🃏 Poker24 — 二十四点扑克牌游戏 v1.5.1

**游戏娱乐类插件 · Game & Entertainment Plugin for KOReader**

经典 24 点算术游戏，适配 Kindle / Kobo / PocketBook / Remarkable 等墨水屏阅读器。

## 📦 下载 / Download
- **poker24.koplugin.zip**（本发行版附件）：解压后得到 `poker24.koplugin/` 文件夹，复制到设备 `koreader/plugins/` 目录，重启 KOReader 即可游玩。
- Download the `poker24.koplugin.zip` asset attached to this release, extract it to get the `poker24.koplugin/` folder, copy it into your device's `koreader/plugins/` directory, then restart KOReader.

## ✨ 特色 / Features
- 🂴 明暗双发牌模式 / Face-up & face-down deal modes
- ⚙️ 简单 / 困难双难度 / Easy & Hard difficulty
- 🔍 智能求解器 + 分步解答 / Smart solver with step-by-step solutions
- ⏱️ 计时统计 · 10 国语言 / Timer & stats · 10 languages
- 👆 触摸 + 物理按键双输入 / Touch & physical-key input

## 🔒 v1.5.1 稳定性加固 / Stability Hardening
修复连续点击「换牌」触发 KOReader 原生崩溃（输入节流 + 操作锁 + 全链路 pcall 防御）；修复洞表 / 空索引 / 死锁陷阱。

详见仓库 README.md（含游戏截图）。
