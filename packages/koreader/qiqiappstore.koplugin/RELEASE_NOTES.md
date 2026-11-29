# v0.1.7 · 2026-10-08

修复下载安装包遇到 Cannot assign requested address、Connection reset by peer、closed 后立即失败的问题，改为在同一版本官方入口间有限恢复；单来源最多重连一次，共用300秒预算。保留镜像选择、残包清理及大小/SHA256校验，连接错误提示显示原因和入口。

请手动解压覆盖 qiqiappstore.koplugin，完全退出并重启 KOReader，再刷新并下载安装 ZIP。

验证：Lua5.1/LuaJIT2.1共38套回归、真实Net异常链路和包完整性检查通过；11个项目已核对，现有7个Release ZIP在线校验通过。未完成阅读器真机网络验收。详情见仓库 docs/v0.1.7-verification.md。

# v0.1.6 · 2026-10-08

安装包下载覆盖真实Release路线：同项目固定提交raw ZIP优先，官方附件API备用，下载后核对同版本大小和SHA256。组合包只安装当前仓库目标插件，保护伴随插件与原配置。GitHub限流时读取本仓库公开插件索引，按账号及.koplugin后缀生成，小时Actions维护。

38项双引擎回归、确定性安装包与真实五个ZIP下载/识别通过，独立审计通过。未完成阅读器原生TLS和真机安装验收。历史版本列表与compare在API限流时仍无备用数据。

旧商店刷新失败也可手动下载本ZIP：解压覆盖到koreader/plugins/qiqiappstore.koplugin，完全退出并重启KOReader，无需删除已安装插件或配置。

# v0.1.5 · 2026-10-08

修复仓库检查失败后详情页不再重试、安装按钮一直消失的问题。新增重试检查按钮，区分 API 超时、授权失效、限流和仓库身份不符合规则。保留安装前实时校验。

26 项 Lua 5.1 / LuaJIT 回归测试通过；安装包可重复构建。电脑已核实 Legado、WebDAVManga、MangaWeb 为本账号公开仓库。设备首次连接失败原因仍待新版错误提示确认，未完成阅读器真机下载验收。

安装：解压 ZIP，将 qiqiappstore.koplugin 文件夹覆盖到 koreader/plugins/，完全退出并重启 KOReader。无需清空缓存。

# v0.1.3 · 2026-10-07

处理下载安装包时的 wantread、wantwrite、timeout。文件下载单次连接等待从 15 秒延长至 45 秒，临时连接超时自动重试一次；两次尝试共享 300 秒预算，重试重新创建文件，保留失败清理。HTTP、证书错误和 sink timeout 不自动重试。

下载 ZIP，完全退出 KOReader 后覆盖 koreader/plugins/qiqiappstore.koplugin，保留自己的配置，重启后再下载 Legado 或其他插件。

Lua 5.1、LuaJIT 2.1 共 20 组测试通过；包内语法、模块、凭据排除和可重复打包通过。未在用户 Kindle 上完成真机验证；持续不可达仍可能失败，可检查 Wi-Fi 或手动选择自己可用的下载来源。

SHA256：563066595e8621cd9f48a892509d35c77a6b797f408f0e299d2de6e5414a552d

# v0.1.2 · 2026-10-07

修复较慢网络下载 Legado、WebDAV 漫画等较大仓库时的 sink timeout。文件下载总时限由 60 秒延长至 300 秒，保留单次网络等待超时和失败文件清理。

下载 ZIP，完全退出 KOReader 后，将解压得到的 qiqiappstore.koplugin 文件夹覆盖到 koreader/plugins/，保留个人配置，重启后再试。

Lua 5.1、LuaJIT 2.1 共 18 组测试通过；可重复打包和包内语法/模块检查通过。未完成 Kindle 真机网络验收，超过 5 分钟或持续断网仍可能失败。

SHA256：dac9b1bac21539089438958bd60b29a6f131e68feb2c6e6e2cb95cca0efc2039
