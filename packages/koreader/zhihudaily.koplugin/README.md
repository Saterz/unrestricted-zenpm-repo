# zhihudaily.koplugin

在 KOReader 上阅读[知乎日报](https://daily.zhihu.com)（每日精选问答与文章）。

通过知乎日报的公开（非官方）JSON 接口抓取内容，在本地构建 EPUB 后用 KOReader
自带阅读器打开：正文、图片、封面内嵌，支持离线重读已缓存内容。

## 安装

把整个 `zhihudaily.koplugin` 目录放到 KOReader 的 `plugins/` 下，重启 KOReader。
入口在**顶部菜单 → 工具（Tools）标签 → 知乎日报**（书架与书内均可进入）。

## 功能

| 功能 | 说明 |
|------|------|
| 今日日报 | 下载当天全部文章与图片，构建一本 EPUB（每篇一章 + 目录 + 封面）并打开；当天尚未发布时提示并引导打开最新一期 |
| 往期日报 | 最近 7 天列表 + 日期选择器，选定后直接下载打开该期 |
| 已缓存内容 | 离线打开之前下载过的整期，长按可删除 |
| 设置 | 「下载文章图片」开关（省流量）、清理缓存 |
| 手势绑定 | Dispatcher 注册了 `zhihudaily_show`（打开插件菜单）与 `zhihudaily_today`（直接下载今日日报）两个动作 |

## 数据与缓存

- 内容缓存在 KOReader 数据目录下的 `zhihudaily/`（`epub/` 存放构建好的 EPUB，
  `images/` 存放正文图片，`settings.lua` 保存设置）。
- 同一张图片按 URL 哈希去重缓存，跨期复用；清理缓存放开设置页。
- 图片下载失败只跳过该图，不影响文章阅读；全部文章抓取失败才报错。

## 开发

```bash
luacheck .            # 静态检查
busted spec/          # 单元测试（离线，使用固化的真实接口样例）
luajit scripts/e2e.lua  # 端到端：真实接口 → 下载图片 → 构建 EPUB（需要网络）
```

结构：

```
_meta.lua                插件元数据
main.lua                 菜单 / UI 流程 / 缓存管理
zhihudaily/client.lua    网络层（socket.http / ssl.https，UA + Referer 防盗链）
zhihudaily/parser.lua    API 响应解析 + 正文 HTML → XHTML（htmlparser 定位 div.content）
zhihudaily/epub_builder.lua  EPUB3 组装（自写 zip writer，STORE 无压缩）
zhihudaily/image_cache.lua  图片下载与缓存（URL 哈希命名）
zhihudaily/settings.lua     LuaSettings 持久化
```

## 声明

本插件使用知乎日报的非官方公开接口，仅供个人学习使用，请遵守知乎的服务条款与相关法律法规。
