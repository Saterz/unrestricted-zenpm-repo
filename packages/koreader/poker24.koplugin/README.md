# 🃏 Poker24 — 二十四点扑克牌游戏

<p align="center">
  <strong>经典 24 点算术游戏 · KOReader 墨水屏插件</strong><br>
  <em>Classic 24-Point Arithmetic Card Game · KOReader E-ink Plugin</em>
</p>

---

## 📖 简介 / About

**Poker24** 是一款为 [KOReader](https://github.com/koreader/koreader) 电子书阅读器开发的**游戏娱乐类插件**。从一副标准扑克牌中随机抽取 4 张牌，玩家需要使用加（`+`）、减（`-`）、乘（`×`）、除（`÷`）四则运算以及括号，将这 4 张牌的点数组合成一个结果等于 **24** 的数学表达式。

> **Poker24** is a **game & entertainment plugin** for the [KOReader](https://github.com/koreader/koreader) e-book reader. It randomly deals 4 cards from a standard deck, and players must use addition, subtraction, multiplication, division, and parentheses to form an arithmetic expression that equals **24**.

---

## ✨ 特色 / Features

| 功能 / Feature | 说明 / Description |
|---|---|
| 🎴 **双发牌模式** | 明牌（直接显示） / 暗牌（点击翻牌），两种体验 |
| ⚙️ **双难度等级** | 简单（A~10）/ 困难（A~K），适合不同水平 |
| 🔍 **智能求解器** | 一键提示可行解；长按展示本局全部解法 |
| 📊 **分步解答** | 自动拆解表达式计算步骤，直观理解运算过程 |
| ⏱️ **计时统计** | 实时计时 + 胜负记录 + 最佳用时追踪 |
| 🌐 **多语言** | 内置 10 种语言（中文、英语、德语、法语等） |
| 👆 **双输入支持** | 触摸屏 + 物理按键完整操作 |
| 🛡️ **稳定加固** | v1.5.1 全面防御性编程，杜绝崩溃与死锁 |

| Feature | Description |
|---|---|
| 🎴 **Dual Deal Modes** | Face-up (visible) / Face-down (tap to flip), two experiences |
| ⚙️ **Two Difficulty Levels** | Easy (A~10) / Hard (A~K), suitable for all skill levels |
| 🔍 **Smart Solver** | One-tap hint for a valid solution; long-press to show all solutions |
| 📊 **Step-by-Step Solutions** | Auto-breakdown of expression calculation steps |
| ⏱️ **Timer & Stats** | Real-time timer + win/loss record + best time tracking |
| 🌐 **Multilingual** | Built-in 10 languages (Chinese, English, German, French, etc.) |
| 👆 **Dual Input** | Full touchscreen + physical key support |
| 🛡️ **Stability Hardened** | v1.5.1 comprehensive defensive programming |

---

## 🎮 游戏截图 / Screenshots

### 暗牌模式（需点击翻牌） / Face-Down Mode (Tap to Flip)

4 张牌初始背面朝上，点击翻开后才能看到点数——增加悬念感。

<img src="screenshots/dark-mode.png" alt="暗牌模式" width="420">

Cards start face-down. Tap each card to reveal its rank — adds suspense and challenge.

---

### 明牌模式 / Face-Up Mode

4 张牌直接明示，专注算式构建。

<img src="screenshots/face-up-mode.png" alt="明牌模式" width="420">

All 4 cards are visible from the start. Focus on building your expression.

---

### 算式求解 / Expression Solving

输入表达式后点击「计算」，系统自动校验并给出判定。

<img src="screenshots/expression-solving.png" alt="算式求解" width="420">

Enter your expression and tap "Calculate". The system validates and judges automatically.

---

### 解法展示 / Solution Display

长按「解答」按钮可查看本局全部可行解法，已发现的解法会特别标注。

<img src="screenshots/solution-display.png" alt="解法展示" width="420">

Long-press "Solution" to see all valid solutions for the current round. Discovered solutions are highlighted.

---

### 困难模式 / Hard Mode

切换至困难难度后，牌面范围扩展为 A~K（含 J/Q/K 花牌），计算复杂度显著提升。

<img src="screenshots/hard-mode.png" alt="困难模式" width="420">

In Hard mode, card ranks range from A to K (including face cards J, Q, K), significantly increasing calculation complexity.

---

## 📦 安装 / Installation

### 方法一：从 Release 下载（推荐） / Method 1: Download from Release (Recommended)

1. 前往 [Releases](https://github.com/ksaMask123/poker24.koplugin/releases) 页面下载最新版 `.zip` 文件。
2. 将解压后的 `poker24.koplugin` 文件夹复制到设备的 `koreader/plugins/` 目录下。
3. 重启 KOReader，在主菜单 → 插件 中找到「二十四点」即可开始游戏。

> 1. Go to [Releases](https://github.com/ksaMask123/poker24.koplugin/releases) and download the latest `.zip`.
> 2. Extract `poker24.koplugin` folder to `koreader/plugins/` on your device.
> 3. Restart KOReader → Main Menu → Plugins → "二十四点" (Poker24).

### 方法二：手动安装 / Method 2: Manual Install

```bash
# 克隆仓库到本地 plugins 目录
cd koreader/plugins/
git clone https://github.com/ksaMask123/poker24.koplugin.git
```

---

## 🕹️ 操作说明 / How to Play

| 操作 / Action | 触摸屏 / Touchscreen | 物理按键 / Physical Keys |
|---|---|---|
| 输入数字 / Input number | 点击牌面或数字按钮 | 方向键选择，回车确认 |
| 输入运算符 / Input operator | 点击 `+ − × ÷ ( ) { }` 按钮 | 对应快捷键 |
| 计算结果 / Calculate | 点击「计算」按钮 | 按 Enter |
| 查看提示 / Get hint | 点击「解答」按钮 | 按 H |
| 发新牌 / New deal | 点击「换牌」按钮 | 按 N |
| 切换难度 / Change difficulty | 点击「难度」按钮 | 按 D |

---

## 📜 游戏规则 / Game Rules

**目标**：用系统发到的 4 张牌的点数，通过加、减、乘、除四则运算与括号，组合出一个结果等于 **24** 的算式。

**牌面数值**：

| 牌面 / Card | A | 2–10 | J | Q | K |
|---|---|---|---|---|---|
| 数值 / Value | 1 | 牌面数字 | 11 | 12 | 13 |

**基本规则**：

1. 4 张牌**必须全部使用，且每张只能用一次**。
2. 仅可使用四则运算 `+  −  ×  ÷` 与三种括号 `( )  [ ]  { }`。
3. 括号按嵌套深度分配层级：内层 `( )`、中层 `[ ]`、外层 `{ }`，三者须各自配对、不可交叉嵌套。
4. 系统**保证每局发牌都有解**；「暗牌」模式下未翻开的牌对应数字按钮显示 `？` 且不可点击，翻开后才可用。

> **Goal**: Use all 4 dealt cards exactly once with `+ − × ÷` and brackets to build an expression equal to **24**.
> Cards A/J/Q/K equal 1/11/12/13. All brackets must be paired by nesting level: `( )` inner, `[ ]` middle, `{ }` outer. Every deal is guaranteed solvable.

---

## 🔘 按键功能详解 / Button Reference

### 📱 屏幕按钮 / On-Screen Buttons

| 按钮 / Button | 位置 / Position | 作用 / Function |
|---|---|---|
| **☰ 菜单** | 顶部状态栏左侧 | 打开菜单：游戏规则、对局历史、重置比分、清空历史 |
| **卡片 1–4** | 中间牌面区 | 暗牌模式下点击翻牌；翻牌后点击将对应点数插入算式 |
| **发牌** | 左侧按钮列 | 切换「明牌 / 暗牌」发牌模式（不影响当前牌局） |
| **换牌** | 左侧按钮列 | 重新发 4 张牌开始新一局（会丢失当前进度，有二次确认） |
| **难度** | 左侧按钮列 | 切换「简单 A~10 / 困难 A~K」两种难度（切换即重新发牌） |
| **退出** | 左侧按钮列 | 关闭游戏返回 KOReader |
| **暂停 / 继续** | 右侧按钮列 | 暂停或恢复本局计时（局终时自动禁用） |
| **+ − × ÷** | 算式键盘 | 向算式追加对应运算符 |
| **( ) [ ] { }** | 算式键盘 | 向算式追加括号（用于控制运算顺序） |
| **删除** | 算式键盘 | 删除算式末尾一个字符 |
| **清空** | 算式键盘 | 清空整条算式 |
| **计算** | 算式键盘 | 校验当前算式：等于 24 判胜，否则提示错误（不判负） |
| **解答** | 算式键盘 | **点击**：给出一种可行解并分步讲解；**长按**：直接展示本局全部解法汇总 |

| Button | Position | Function |
|---|---|---|
| **☰ Menu** | Top-left status bar | Open menu: Rules, History, Reset Score, Clear History |
| **Card 1–4** | Center card area | Face-down: tap to flip; after flip: tap to insert its number |
| **Deal** | Left column | Toggle face-up / face-down deal mode |
| **Redeal** | Left column | Deal 4 new cards (loses current progress, with confirm) |
| **Difficulty** | Left column | Toggle Easy (A–10) / Hard (A–K); re-deals on switch |
| **Exit** | Left column | Close the game and return to KOReader |
| **Pause / Resume** | Right column | Pause or resume the round timer |
| **+ − × ÷** | Keypad | Append the operator to the expression |
| **( ) [ ] { }** | Keypad | Append brackets to control evaluation order |
| **Backspace** | Keypad | Delete the last character of the expression |
| **Clear** | Keypad | Clear the entire expression |
| **Calculate** | Keypad | Validate: =24 wins; otherwise shows an error (no loss) |
| **Solution** | Keypad | **Tap**: one solution with steps; **Long-press**: all solutions summary |

### 📋 菜单项 / Menu Items

| 菜单项 / Item | 作用 / Function |
|---|---|
| **游戏规则** | 弹出完整规则与括号用法说明 |
| **对局历史** | 查看以往各局记录（牌面、用时、胜负） |
| **重置比分** | 清零顶部胜负局数与最佳用时（保留历史记录） |
| **清空历史** | 删除全部对局历史并归零统计（不可恢复，二次确认） |

---

## 🏗️ 项目结构 / Project Structure

```
poker24.koplugin/
├── main.lua              # 插件入口（PluginLoader 加载点）
├── _meta.lua             # 元数据（名称、版本、依赖）
├── poker24ui.lua         # UI 层：界面构建、交互逻辑、渲染
├── poker24game.lua       # 逻辑层：发牌、求解器、表达式校验
├── poker24_i18n.lua      # 国际化辅助模块
├── resources/            # 扑克牌图片素材（PNG）
│   ├── Background.png    # 牌背图案
│   ├── Spade*.png        # ♠ 黑桃花色 A~K
│   ├── Heart*.png        # ♥ 红心花色 A~K
│   ├── Diamond*.png      # ♦ 方块花色 A~K
│   └── Club*.png         # ♣ 梅花花色 A~K
└── locales/              # 多语言翻译文件（.po 格式）
    ├── zh_CN.po          # 简体中文
    ├── en.po             # English
    └── ...               # 其他 8 种语言
```

---

## 📋 版本历史 / Changelog

### v1.5.1 (2026-08-10) — 稳定性加固 / Stability Hardening

- 🔒 **修复连续点击「换牌」触发 KOReader 原生崩溃**（CRITICAL）：`ImageWidget:_render()` PNG 解码异常未捕获导致进程被杀
- 🚫 新增输入节流（0.25s）+ 操作锁防重入
- 🛡️ 全链路 pcall 防御 + 发牌后状态校验 (`isValid()`)
- 🐛 修复洞表缺陷（`getCurrentNumbers`）、空索引崩溃、操作锁死锁陷阱
- ✅ 15 项逻辑自测全绿通过

<details>
<summary>📜 完整版本历史 / Full Version History</summary>

| Version | Date | Changes |
|---------|------|---------|
| v1.5.0 | 2026-08-06 | 负数操作数分步修复；长按解答直达全部解法汇总 |
| v1.4.0 | 2026-08-06 | 等价解法合并（括号类型无关化 []{}()） |
| v1.3.0 | 2026-08-06 | 无括号表达式按优先级分步展示 |
| v1.2.1 | 2026-08-06 | 解答分步顺序展示；获胜解法完整收录 |
| v1.2.0 | 2026-08-05 | safeEval 白名单收紧；formatTime 防御 |
| v1.1.0 | 2026-08-04 | 获胜解法整合进解答列表并标注 |
| v1.0.0 | 2026-08-02 | 初版实现 |

</details>

---

## 🛠️ 技术栈 / Tech Stack

- **运行环境**：[KOReader](https://github.com/koreader/koreader) v2024.07+（基于 LuaJIT）
- **适配设备**：Kindle 全系（含 KPW3）、Kobo、PocketBook、Remarkable、Android 电纸书
- **UI 框架**：KOReader 内置 Widget 系统（InputContainer / FrameContainer / ButtonTable 等）
- **求解算法**：递归归约法（毫秒级，保证有解）

---

## 📄 许可证 / License

本项目采用 [MIT License](LICENSE) 开源协议。

---

## 🙏 致谢 / Acknowledgments

- [KOReader](https://github.com/koreader/koreader) — 出色的开源电子书阅读器平台
- 扑克牌素材来源于开源项目
