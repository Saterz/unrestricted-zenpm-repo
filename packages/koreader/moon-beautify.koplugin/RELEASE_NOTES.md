# v0.6.3 · 2026-12-06

## 月华美化 v0.6.3

安装：解压 `moon-beautify-0.6.3.zip`，把 `moon-beautify.koplugin` 放进 KOReader 插件目录（与 `book.koplugin` 同级），重启月读后在「拓展」里启用。

### 更新内容

- :bookmark: (docs): 版本号写成 0.6.3
- :white_check_mark: (theme): 补锁屏应用、后台导入和九宫格的回归
- :lipstick: (theme): 全局应用列表固定行高
- :bug: (online): 后台导入可取消，并删掉已下完的压缩包
- :zap: (theme): 未改动的主题不再读图，解包改到后台
- :bug: (lockscreen): 应用时清掉主题没有的旧项，换图会重合成
- :zap: (slice): 九宫格缩放改走 MuPDF，缓存按内存淘汰
- :recycle: refactor(rows): 并排组合改用月读 home_rows，两边共享并保留半宽贴纸
- :bug: fix(settings): 月读停用壁纸/锁屏功能后不再显示对应入口
- :bug: (rows): 组合排版尊重「占满剩余」高度

### 完整对比

https://github.com/1gqz/moon-beautify/compare/v0.6.2...v0.6.3

# v0.6.2 · 2026-12-04

## 月华美化 v0.6.2

安装：解压 `moon-beautify-0.6.2.zip`，把 `moon-beautify.koplugin` 放进 KOReader 插件目录（与 `book.koplugin` 同级），重启月读后在「拓展」里启用。

### 更新内容

- :bookmark: (docs): 版本号写成 0.6.2
- :bug: (settings): 开关只能开不能关（and nil or 恒取后值）

### 完整对比

https://github.com/1gqz/moon-beautify/compare/v0.6.1...v0.6.2

# v0.6.1 · 2026-12-03

## 月华美化 v0.6.1

安装：解压 `moon-beautify-0.6.1.zip`，把 `moon-beautify.koplugin` 放进 KOReader 插件目录（与 `book.koplugin` 同级），重启月读后在「拓展」里启用。

### 更新内容

- :bookmark: (docs): 版本号写成 0.6.1
- :lipstick: (web): 主题页改成订阅同款表格，并链到主题站
- :bug: (night): 宽键夜间只压暗一次，避免二次反色

### 完整对比

https://github.com/1gqz/moon-beautify/compare/v0.6.0...v0.6.1

# v0.6.0 · 2026-12-03

## 月华美化 v0.6.0

安装：解压 `moon-beautify-0.6.0.zip`，把 `moon-beautify.koplugin` 放进 KOReader 插件目录（与 `book.koplugin` 同级），重启月读后在「拓展」里启用。

### 更新内容

- :white_check_mark: test: moon_check 用例跟上月读 0.8.6 门禁
- :memo: (skills): 更新壁纸绘制规范
- :bookmark: (docs): 版本号写成 0.6.0，月读门禁升到 0.8.6
- :sparkles: feat(theme): 内置月读默认主题与设置入口
- :zap: perf(theme): 图片内容键改为头中尾采样，首次应用不再整文件 md5
- :zap: perf(yuehua): 圆角边框、开关、滑块拇指改用月读 Box.paintRounded/paintRing，去掉逐像素绘制

### 完整对比

https://github.com/1gqz/moon-beautify/compare/v0.5.0...v0.6.0

# v0.5.0 · 2026-12-03

## 月华美化 v0.5.0

安装：解压 `moon-beautify-0.5.0.zip`，把 `moon-beautify.koplugin` 放进 KOReader 插件目录（与 `book.koplugin` 同级），重启月读后在「拓展」里启用。

### 更新内容

- :bookmark: (docs): 版本号写成 0.5.0
- :sparkles: (themes): 在线主题支持更新，商店版本更新时提示并可一键更新
- :memo: (skills): 主题规范补充壁纸抠透明、圆形徽章和相框

### 完整对比

https://github.com/1gqz/moon-beautify/compare/v0.4.0...v0.5.0
