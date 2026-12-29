# v0.2.9 · 2026-12-28

v0.2.9

- 阅读中静默预取：翻页/阅读期间不打断，等到屏保或空闲再拉新画报
- 非 Kindle 设备电源能力降级：没有 getPowerdState / toggleSuspend 的机型（Kobo、Android 等）不再因接口差异报错
- 版本 0.2.9

安装：下载下方 zip，解压出 paperframe.koplugin 文件夹，放进 KOReader 的 plugins/ 目录，重启 KOReader。
本插件需配套纸间（paperframe）服务端使用，单独安装不会有任何内容。

# v0.1.4 · 2026-12-22

修复：在「纸间设置」里保存出报间隔时 KOReader 闪退（Lua gsub 返回值误传给 tonumber 的问题）。其余功能不变。

# v0.1.3 · 2026-12-22

新增「设备配对码」：在插件「纸间设置」里填入 NAS 管理页设备管理中的配对码，这台设备就会收到自己绑定的画布与内容（相册 / 报纸 / 黄历 / AI 画报各不相关）；留空则显示默认画布。配套服务端建议 0.8.11。

# v0.1.2 · 2026-12-21

市场展示修复。

- 标题改为中文「纸间画报」：_meta.lua 的 fullname 改用裸字符串，避免市场后端解析不到 gettext 包装而回退成英文仓库名
- 补 moon-plugin / moon topic：现在同时归入「月读」和「KOReader」两类，默认搜索即可看到（此前只在 KOReader 常规分类下可见）
- 版本 0.1.2

安装：下载下方 zip，解压出 paperframe.koplugin 放进 KOReader/plugins/，重启后在「纸间设置」填服务端地址。需自建服务端，接口协议见 README。

# v0.1.1 · 2026-12-21

修复月读插件市场收录问题。

- 版本文件改用 _meta.lua（原 version.lua 与 KOReader 内置模块冲突，导致市场读不到版本、判定为无可安装包）
- 安装包改名含仓库名，符合市场资产匹配规则
- 新增「使用说明」菜单：配套服务端准备步骤、地址获取、常见问题

安装：下载下方 zip，解压出 paperframe.koplugin 放进 KOReader 的 plugins/，重启后在「纸间设置」填服务端地址。需自建服务端，接口协议见 README。
