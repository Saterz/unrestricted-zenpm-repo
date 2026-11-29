# v0.2.5 · 2026-09-10

## Book Receipt / 阅读小票 v0.2.5

本版聚焦「无书场景兜底 + 书库手势 + 锁屏唤醒修复」，真机 9 样式验证全部通过。

### 新增 / 修复
- **公共模块 `lib/lastread.lua`（查最近阅读）**：单书票与胶片样式现在都能在无打开书籍时，从阅读统计库取最近一本的真实数据，锁屏不再空白
- **胶片样式无书也能唤出**：解除 `film.lua` 硬性早退，无文档时走最近阅读兜底（封面 / 书名 / 进度）
- **无书时「本章进度」占位保持高度**：维持票面布局不塌陷
- **书库界面（FileManager）手势唤出（方案 D）**：Dispatcher 增加 `filemanager = true` + `FileManager:onQuickLook`（pcall + 幂等守卫）
- **修复锁屏唤醒后小票不消失**：接管 `Screensaver.show` 后补 `Device.screen_saver_mode = true`，Kindle 唤醒时据此正确关闭屏保
- 屏保诊断日志（`[锁屏诊断]`）保留

### 安装
下载 `book-receipt.koplugin-v0.2.5.tar.gz`，解压后把 `book-receipt.koplugin` 整个目录复制到 KOReader 的 `plugins/` 下，重启 KOReader 即可。

# v0.2.4 · 2026-09-08

## Book Receipt / 阅读小票 v0.2.4

本次合并两个此前只在 G 盘改动、未升版的热修复，真机验证通过后一并发版。

### 修复：单书行程票显示成上一本书

- 有用户反馈（KPW4）手势唤出后生成的不是当前书籍，要过一阵子才变成当前书
- 根因：KOReader 官方统计插件要**攒满 50 次翻页才写一次库**，新书刚翻开时库里查不到，单书票匹配失败后**静默回退成「库里最新一条」＝ 上一本书**，整张票全画成旧书
- 改为 **md5 → 书名精确 → 子串** 三级匹配，**删掉「回退到最新一条」**
- 三轮都落空时：票面显示当前书名 +「本书暂无阅读记录」，时长/次数显示「—」，绝不再显示别人的书

### 修复：站台样式按钮点了没反应

- 根因：回调里调用 `require("frontend/ui/utils")`，而 KOReader 前端**根本没有这个模块**，错误又被 `pcall` 静默吞掉，所以点了只是关掉小票，crash.log 里一点线索都没有
- 新增插件私有开书模块 `lib/open_book.lua`：目标就是当前书则直接返回（不重载），否则在 `UIManager:nextTick` 里优先 `FileManager:openFile`、退回官方 `ReaderUI:showReader`，失败写日志（标签 `[BookReceipt]`）并弹提示
- 「继续阅读」与「正在阅读」改为跟随**真实当前在读的书**，不再受统计库落库时机影响
- 新增书名→路径的 **md5 兜底反查**，解决书名对不上导致拿不到文件路径的问题

### 真机验证（crash.log 取证）

- `openBook: 目标即当前书，跳过重载` → 新代码确实执行，且取到的是真实当前书
- 完整换书流程走通、零报错；无 `openBook 失败`、无 `该书无可用路径`
- 库内书名「噩梦使者」与文件名「噩梦使徒.epub」不一致时 **md5 仍命中**

### 安装

下载下方 `book-receipt.koplugin-v0.2.4.tar.gz`，解压后把 `book-receipt.koplugin` 整个目录复制到 KOReader 的 `plugins/` 目录，重启 KOReader 即可。

# v0.2.3 · 2026-09-07

## 本次更新（v0.2.3）

- 修复月票日期数字被书籍封面遮挡的问题
- 一天读 2 本及以上时，封面整体下移让出顶部日期条，日期数字完整露出
- 单本时仍保持封面铺满格子（尺寸不变，75×104）
- 日期白底小牌加大并随位数自适应，数字位置与无阅读日完全一致

## 上一版改动（v0.2.2 · 月票封面日历）

- 月票日历改为「封面即格子」：1 本铺满、2 本左右并排、3 本及以上扇形叠放并带 `+N` 角标
- 取消原跨天跨度条，连读的书在每一天各放一张同封面
- 新增共享封面模块：书籍元数据封面 → Kindle 原生侧车缩略图 → 书名占位牌，三级回退
- 封面按需抽取（每轮限 3 本，结果持久化到 BookInfoManager，避免首次渲染卡顿）

## 上上版改动（v0.2.1）

- 单书行程票超长书名改为最多两行显示（按真实渲染宽度切行，不再与右侧元素重叠）
- 单书行程票封面改为从书籍元数据获取，缺失时回退 Kindle 自生成封面
- 阅读时长统一改为以小时为单位（如「18.8小时」），修复多位数挤占右方文本的问题
- 字体优先级：优先使用用户当前阅读 / UI 字体，系统字体仅作兜底

## 安装

下载下方 `book-receipt.koplugin-v0.2.3.tar.gz`，解压后把 `book-receipt.koplugin`
整个目录复制到 KOReader 的 `plugins/` 目录下，重启 KOReader 即可生效。

如需从源码安装，也可直接下载 GitHub 自动生成的 Source code (zip / tar.gz)。

完整说明见 [README](https://github.com/ksaMask123/book-receipt.koplugin/blob/master/README.md)，
逐次修改时间线见 `audit/book-receipt-plugin_changelog.html`。

已在 Kindle PaperWhite 3（KPW3 / kindlea9）真机验证通过。

# v0.2.0 · 2026-09-06

## 版本说明

- 十种样式统一纳入轮换池
- 字体优先级优化（用户字体 > 系统字体）
- 修复墨痕/留台单渲染失败问题
- 补充站台样式和菜单样式

## 安装方法

解压后将 `book-receipt.koplugin` 目录复制到 KOReader 的 plugins 目录即可。

## 下载地址

- [tar.gz](https://github.com/ksaMask123/book-receipt.koplugin/archive/refs/tags/v0.2.0.tar.gz)
- [zip](https://github.com/ksaMask123/book-receipt.koplugin/archive/refs/tags/v0.2.0.zip)

## 完整说明

详见 [README.md](https://github.com/ksaMask123/book-receipt.koplugin/blob/master/README.md)
