# fanqie.koplugin-plus — 番茄小说 KOReader 插件（重制版）

[![release](https://img.shields.io/github/v/release/seaneasysaid/fanqie.koplugin-plus?label=release&labelColor=555555&color=007ec6)](https://github.com/seaneasysaid/fanqie.koplugin-plus/releases/latest)
[![downloads](https://img.shields.io/github/downloads/seaneasysaid/fanqie.koplugin-plus/total?label=downloads&labelColor=555555&color=dfb317)](https://github.com/seaneasysaid/fanqie.koplugin-plus/releases)
[![changelog](https://img.shields.io/badge/%E6%9B%B4%E6%96%B0%E6%97%A5%E5%BF%97-CHANGELOG-2ea44f?labelColor=555555)](CHANGELOG.md)

番茄小说 KOReader 插件重制版：**自绘三栏首页（书架 / 书城 / 设置）+ 自绘阅读页 + 微信「想法」式段评弹窗**。
书源为官方源（App 协议）与免配置备用源「番茄小说·全解锁」双通道；数据目录独立（`/mnt/us/fanqie-reader`），与旧版番茄插件并存、不共享设置。

## 界面预览

<table>
<tr>
<td align="center"><img src="docs/screenshots/01-shelf.png" width="260"><br>书架</td>
<td align="center"><img src="docs/screenshots/02-store.png" width="260"><br>书城</td>
<td align="center"><img src="docs/screenshots/03-settings.png" width="260"><br>设置</td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/04-review.png" width="260"><br>阅读页 · 段评</td>
<td align="center"><img src="docs/screenshots/05-typography.png" width="260"><br>阅读排版设置</td>
<td align="center"><img src="docs/screenshots/06-device-control.png" width="260"><br>阅读设备控制</td>
</tr>
</table>

## 功能

### 首页：书架 / 书城 / 设置

- **书架**：顶部「继续阅读」大卡（封面 + 章节角标 + 书名 / 作者 + 简介 +「继续阅读 ›」），下方 3:4 封面网格（4 列），每本带章节进度行（`已读完` / `331/361章` / 百分比 / `未开始`）与分页条；「刷新」走官方 App multi-detail 校正书名与封面。
- **书城**：推荐榜 / 完本榜 / 巅峰榜 / 口碑榜 × 男频 / 女频，热门分类标签，支持书名 / 作者搜索；4×3 封面网格 + 分页，30 分钟缓存，封面与书架缓存隔离。
- **设置**：账号与登录（扫码登录 / 退出登录）、阅读设置（段评显示、段评配图、下载正文图片、预下载章节数）、下载与缓存（缓存统计 + 清理全部缓存）、书源、关于（版本 / 数据目录 / 插件定位）、退出应用。

### 阅读页

- **自绘阅读视图**：不进出 KOReader 原生 ReaderUI，crengine 按章渲染，翻页 / 切章都在同一窗口内完成；章末自动预下载后续章节，翻到章末直接换入内存中的下一章。
- **章节标题**：顶部返回 + `第X章 章节名`；正文开头两行标题，`第X章` 为灰色。
- **排版设置**：首行缩进开关 + 字号 / 字重 / 行距 / 段间距 / 左右边距 / 上下边距六行滑块，字体、阅读状态栏、保存为默认排版、恢复默认排版。
- **设备控制**：屏幕方向（竖屏 / 逆时针 90° / 顺时针 90°，横屏仅正文，退出恢复竖屏）、全刷页数（1–20）、夜间模式、翻页动画（检测到 KOReader 翻页动画插件时显示）、段评、段评配图。
- **阅读进度**：自动记录续读位置，书架「继续阅读」直接打开上次章节；登录态下节流上报阅读进度。

### 段评

- 段落末尾显示评论数气泡，点击打开微信「想法」式弹窗：段落原文置顶、评论流滚动、左右半屏翻页、继续加载更多、二级回复可展开。
- 作者行带首字「伪头像」方框（中文取首字、英文取首字母大写），段评配图可单独关闭（关闭后只显示文字、过滤纯图评论）。

### 书源

- **官方源（主链路）**：番茄 App 阅读协议，正文与段评均可取；书架 / 目录需扫码登录。
- **备用源：番茄小说·全解锁[chaogei]**：免登录、免配置，支持段评；官方源失败或主节点异常时自动回退，独立设备身份与密钥。

### 手势直达（系统动作）

注册 3 个 KOReader 系统动作，可在手势管理器「通用」区或 bookshelf 快捷卡片里绑定：

- `番茄小说: 书架`
- `番茄小说: 书城`
- `番茄小说: 设置`

## 安装

1. 从 Release 下载 `fanqie.koplugin-alpha-0.1.0.zip` 并解压。
2. 将解压出的 `fanqie.koplugin` 文件夹复制到 KOReader 的 `plugins` 目录：
   - Kindle：`/koreader/plugins/`（即 `/mnt/us/koreader/plugins/`）
   - Kobo：`/.adds/koreader/plugins/`
3. 完全退出并重新启动 KOReader。

注意目录不要多套一层：

```
koreader/plugins/fanqie.koplugin/main.lua   ← 正确
koreader/plugins/fanqie.koplugin/fanqie.koplugin/main.lua   ← 错误
```

本插件是独立重制版：插件名为 `fanqie_reader`，数据目录默认 `/mnt/us/fanqie-reader`（可用环境变量 `FANQIE_READER_DIR` 覆盖），与旧版 `fanqie` 插件并存、不共享设置。

## 使用说明

- **首次使用**：首页 → 设置 → 账号与登录 → 扫码登录（用番茄小说 App 扫码）；登录后回书架点「刷新」。
- **阅读**：书城 / 书架点书，按续读位置打开对应章节；阅读页顶栏返回书架。
- **段评**：阅读页「设备控制」里打开「段评」；点段落末尾数字气泡读评论；「段评配图」控制是否显示图片。
- **排版**：阅读页底部「A」/ 排版设置调整字号、行距、边距等；「保存为默认排版」持久化。
- **翻页动画**：检测到 KOReader 翻页动画插件时在设备控制显示开关。
- **手势直达**：系统动作里绑定「番茄小说: 书架 / 书城 / 设置」。

## 常见问题

- **书架为空 / 刷新失败**：确认已扫码登录且网络正常；未登录时会提示先登录；网络失败会保留旧书架缓存，不会清空。
- **段评不显示**：设置 → 阅读设置 → 段评显示；阅读页设备控制里也有段评开关；旧缓存章节可重新拉取章节后再看。
- **书名 / 封面不对**：书架刷新时通过官方 App multi-detail 校正，封面缓存到数据目录；重新刷新即可。
- **清理缓存**：设置 → 下载与缓存 → 清理全部缓存（二次确认）。
- **和旧版番茄插件的关系**：本插件使用独立数据目录，不读写旧版 `fanqie` 的设置与缓存。

## 上游关系

- 本重制版：https://github.com/seaneasysaid/fanqie.koplugin-plus
- 上一代分支（历史版本保留在 Releases / git 历史）：https://github.com/seaneasysaid/fanqie.koplugin-fixed
- 上游项目：https://github.com/hesan1232/fanqie.koplugin
- 首页三栏 UI 排布参考同作者的 legadocomic.koplugin（MIT）。

本插件整体沿用上游的 **GPL-3.0-only** 许可（原因见[许可证](#许可证)）。

## 使用声明

本项目仅用于个人学习和技术研究，不代表上游项目及相关内容平台的官方立场。本项目不存储、不分发任何书籍内容，所有正文均通过用户自行配置的书源获取。使用者应自行确认适用的授权条件并自行承担风险，请尊重版权、支持正版阅读。如涉及侵权请联系删除。

## 许可证

本项目以 **GNU General Public License version 3 only（GPL-3.0-only）** 分发，
全文见仓库根目录 [LICENSE](LICENSE)，逐文件的第三方来源与归属见
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。

    fanqie.koplugin-plus — 番茄小说 KOReader 插件重制版
    Copyright (C) 2026 seaneasysaid (remake)

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, version 3 of the License.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <https://www.gnu.org/licenses/>.

### 为什么不是 MIT

重制版沿用 `fanqie.koplugin-fixed` 的 GPL-3.0-only 许可，原因不变：

- `fanqie_reader/reading/` 与 `fanqie_reader/reading.lua` 移植自**月读**
  （[AnkioTomas/moon](https://github.com/AnkioTomas/moon)）的 KOReader 插件
  `book.koplugin`，原作以 **GPLv3** 发布。GPLv3 是 copyleft 许可，
  包含其代码的整体必须以同一许可分发，MIT 与之冲突；
- 本插件运行在以 **AGPLv3** 发布的 KOReader 之内，单方面声明 MIT 本身也不成立；
- GPLv3 与 AGPLv3 相互兼容（AGPLv3 §13），故取 **GPL-3.0-only**。

### 这对使用者意味着什么

- **可以**自由使用、修改、再分发，包括商业使用；
- 再分发时须**保留版权与许可声明**，并**提供对应源码**
  （本仓库与每个发布包内均为完整 Lua 源码）；
- 不能将本项目改为闭源，或改用与 GPLv3 不兼容的许可。

## 项目推荐

同一个设备生态里的其他 KOReader 插件与工具，都出自本人维护：

| 项目 | 简介 |
|------|------|
| [legadocomic.koplugin](https://github.com/seaneasysaid/legadocomic.koplugin) | KOReader 漫画流式阅读插件：对接安卓「开源阅读」(Legado) WebService 的漫画书源，支持目录浏览、图片流式加载与阅读进度同步。 |
| [readingstats.koplugin](https://github.com/seaneasysaid/readingstats.koplugin) | 轻量阅读统计：日历式阅读足迹 + GitHub 风格热力图 + 阅读分析（含年度 / 月度书籍排行）。 |
| [leko-reader-fixed](https://github.com/seaneasysaid/leko-reader-fixed) | 全程本地运行的 KOReader 网络小说插件，兼容 Legado 书源，主打轻快流畅的阅读体验。 |
| [koreader-remote](https://github.com/seaneasysaid/koreader-remote) | 手机浏览器通过 Wi-Fi 无线遥控 KOReader 的网页工具。 |
