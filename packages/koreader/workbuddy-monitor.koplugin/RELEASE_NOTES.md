# 1.1.8 · 2026-10-17

WorkBuddy KOReader Monitor — 发布说明 v1.1.8
一个小而实用的调整，基于 v1.1.7。
过期提醒窗口：7 天 → 3 天
- 封面 EXPIRY 区的「未来7天到期 N 积分」改为「未来3天到期 N 积分」。
- 是真按 3 天算：只汇总 daysLeft <= 3 的过期积分；4~7 天内到期的积分不再计入这个数字（之前会算进去）。
- 断网时的 Lua 兜底板（EXPIRING 列表）同步改为只显示 3 天内到期的条目。
- 展示样式不变：仍是 EXPIRY 标题下的一行灰色小字，无反白横幅。
升级提示
1. 用本项目 workbuddy_monitor.koplugin.zip（版本 1.1.8）覆盖 KOReader 插件目录，彻底退出 KOReader 再重开。
2. PC 端：cover_gen.py 被桥进程加载，重启桥后新文案/新阈值才生效。

# 1.1.7 · 2026-10-15

WorkBuddy KOReader Monitor — 发布说明 v1.1.7
本版是 v1.1.5 之后的一次集中修复，涵盖三块：休眠卡屏定案（最重要）、7 天过期提示降噪、以及若干稳定性加固。相对 v1.1.5 的全部增量都在这里。
修复「唤醒后再睡就卡屏」（最重要）
现象：退出看板能正常到点休眠，但从休眠状态唤醒后再睡，到休眠点就会卡屏。
- 真因（看了 v1.1.5 的真实 crash.log 才定位）：设备上有一个每 3 分钟一次的刷新定时器，其回调里是同步网络请求（最坏 20 秒超时）。你按电源键要睡的瞬间，定时器如果刚好撞上挂起序列，就会把 UI 线程钉死；而此刻 KOReader 已经 Inhibiting user input 在等 powerd 真正休眠，UI 一死整个挂起卡住——撞上就死，撞不上没事，所以表现「迷惑」。
- 修复（v1.1.7）：在插件的 onSuspend() 里去取消这个定时器，确保任何真实休眠发生前它先停摆：
  function WorkBuddyMonitor:onSuspend()
    pcall(function() self:_cancelTimer() end)           -- 先杀定时器
    pcall(function() self:_setAwakeRuntime(false) end)  -- 再清运行时防休眠杠杆
end
  唤醒后由 onResume() 延迟 2 秒重新调度刷新，因此看板的「常驻」不受影响。
同系列的两个配套改动（v1.1.6 已落地，v1.1.7 一并包含）
- 恢复序列不再同步阻塞：onResume() 里原来同步调用 _updateLockFile()（无缓存时会退化成最多 20 秒的同步网络请求），发生在设备刚醒、WiFi 还在恢复的当口，会打乱 KOReader 的 resume/wifi 状态机。现已延后 6 秒再执行，不再嵌在恢复序列里。
- 运行时防休眠杠杆与写盘设置彻底分离：新增独立的 _setAwakeRuntime()，只切换运行时的 pause_auto_suspend / keepalive / preventScreenSaver 这类内存杠杆，绝不碰 auto_suspend_timeout_seconds 这种写盘设置——后者动错会覆盖你自己的休眠超时。
升级后请实测序列：开一次看板让它刷几次 → 退出 → 等 1 分钟 → 唤醒 → 立刻按电源睡 → 看是否还能正常睡；重复几次验证不再撞上。
7 天积分过期提示降噪
- 旧版「未来 7 天到期」是一条整幅反白横幅（墨水屏上全宽白块 + 红色大字），太抢眼。
- 现在渲染成 EXPIRY 标题下面一行灰色小字脚注：缩进、字号调小、去掉警示符，扫一眼能看到数字但不抢焦点。「0 积分」分支同样式。
- 仅视觉降噪，不影响任何数据逻辑。
稳定性加固
- 任务名偶发退化成「对话 / 对话压缩」：客户端写库瞬间的读锁冲突，已加 0.8 秒重试（沿用 v1.1.5 机制，本版保持不变）。
- 插件文件 main.lua 经纯 Python Lua 解析器语法校验（含反向测试），确保推送进 Kindle 的版本不会因语法错导致插件整体失效。
隐私 / 发布包
- 本发布包不含任何个人中继配置：真实仓库名（wb-board-...）、真实 token、真实 cookie 均不出现；publish.ini 仅留 *.example 占位。
- space_alias.json 已加入 .gitignore，你自己配的别名表不会被误提交。
- 插件 zip（Release 附件 workbuddy_monitor.koplugin.zip）版本号已升到 1.1.7，与源码一致。
升级提示
1. 用本项目 workbuddy_monitor.koplugin.zip 覆盖 KOReader 插件目录（koreader/plugins/）。
2. 彻底退出 KOReader 再重新打开（插件启动时才加载，不重启新逻辑不生效）。
3. PC 端桥（wb-bridge.py / fetch_credits.py / cover_gen.py / wb_sessions.py）用本包覆盖后，重启桥（或重启电脑）生效。
4. 远程模式用户：publish.ini 无需任何改动。
5. 局域网（LAN）模式用户：Kindle 上桥地址填 http://<PC局域网IP>:8765；如 raw.githubusercontent.com 及镜像在你的网络被墙，LAN 模式比远程模式更稳。

# 1.1.5 · 2026-10-11

WorkBuddy KOReader Monitor — 发布说明 v1.1.5
本次是修复为主的版本，重点解决三类长期困扰的问题：假性「登录失效」、看板卡死、任务名显示难看。
修复假性「登录已失效」（重要）
- 旧版请求头里的 UA（QuarkPC/... 结尾）会被 workbuddy.cn 网关直接拒绝（401）——即使你的登录 cookie 完全有效。实测 A/B 对照：同一份 cookie，浏览器 UA 全部 200，旧 UA 全部 401。
- 现已改为与浏览器一致的 UA。如果你之前看板一直显示 EXPIRED / 积分不变，但网页端明明正常，升级本版即可痊愈，无需再频繁复制 cookie。
修复看板卡死（单次渲染曾实测 345 秒）
- 旧版每个封面请求都同步调用服务器，超时上限 25 秒且失败不缓存——网络一卡，Kindle 端就长时间无响应。
- 现在：单请求超时 8 秒、失败结果负缓存 30 秒（最多每 30 秒重试一次）、用量分页循环加 25 秒总预算。正常请求 0.6~0.8 秒完成，网络再差也不会拖死看板。
积分显示语义更合理
- cookie 短暂失效时：显示最近一次真实余额 + 小灰字「缓存」，不再回退到离谱的样本值、也不再动辄尖叫 EXPIRED。
- 只有余额真的为 0 时才显示 EXPIRED。
任务名显示（空间别名）
- 客户端数据库没有独立的「空间名」字段，旧版直接拿工作目录的文件夹名当前缀，于是出现 my-project · 修复布局 这类英文噪音。
- 现在：英文目录名 + 中文任务名 → 自动去掉前缀；中文目录名照常显示。
- 想自定义前缀？把新增的 space_alias.json.example 另存为 space_alias.json 按注释填写即可，改完即生效、无需重启。
- 详见 README「任务名前面那一串是什么（空间别名）」一节。
Kindle 端修复
- 退出 KOReader 后设备可能永不休眠：若看板开着时直接关闭/杀掉 KOReader，固件级防挂起标记不会被复位。本版在插件 close() 里补上复位（带 _awake_armed 守卫，从没开过看板的设备不受影响）。
- 任务名偶发退化成「对话 / 对话压缩」：客户端写库瞬间的读锁冲突所致，已加 0.8 秒重试。
其他
- 示例封面图全部按新版渲染重新生成（中性示例数据）。
- README（中/英）新增「任务名前缀」说明；space_alias.json 已加入 .gitignore，你自己配的表不会被误提交。
升级提示
1. 用本项目 workbuddy_monitor.koplugin.zip 覆盖 KOReader 插件目录。
2. 彻底退出 KOReader 再重新打开（插件启动时才加载，不重启新逻辑不生效）。
3. PC 端桥（wb-bridge.py / fetch_credits.py / cover_gen.py / wb_sessions.py）直接用本包覆盖，重启桥（或重启电脑）后生效。
4. 远程模式用户：publish.ini 无需任何改动。

# 1.1.4 · 2026-10-09

# WorkBuddy KOReader Monitor — 发布说明 v1.1.4

## 封面个性化

- 积分区右侧新增 Claude Code `/buddy` 风格 **ASCII 终端宠物**（20 款物种），按本地 WorkBuddy 账号 UID 确定性分配，每台设备稳定不重样。
- 页眉问候语支持自定义称呼：取自 `~/.workbuddy/USER.md` 的「WorkBuddy 对你的称呼」，没填就只显示随机祝福语，**绝不回退成 ID**。
- `publish.ini` 的 `display_name` / `user_id` 已退役，身份全自动来自本地账号。

## 稳定性

- 全链路 `pcall` 加固刷新 / 下载 / 退出路径，解决此前「卡死只能重启」的问题。

## 看板常驻体验

- 新增 `auto_exit_stale=0` 可彻底关闭「15 分钟无刷新自动退出看板」：之后看板只在你手动退出（菜单「✕ 退出常驻看板」或按翻页/返回键）时才关，刷新失败也只会停在最后一帧好图上、绝不自动锁屏。
- **修复 Kindle 固件级自动挂起（回退锁屏）**：此前即使把 KOReader「自动待机」设成 59 分钟，设备仍每隔约 15 分钟自动挂起回锁屏——因为那是 **Kindle 固件自己的 T1 待机定时器**，不在 KOReader 设置范围内（KOReader 在本机上并不去喂固件 T1 看门狗）。本版本在看板显示时通过 powerd 的 `lipc-set-prop com.lab126.powerd preventScreenSaver 1` 直接压住固件 T1，关闭看板时复位为 `0`。该机制与 KOReader 自带「保持活动状态（KeepAlive）」插件完全相同，因此**无需另行开启该插件**。

## 升级提示

1. 用本项目 `workbuddy_monitor.koplugin.zip` 覆盖 KOReader 插件目录。
2. **彻底退出 KOReader 再重新打开**（插件启动时才加载，不重启新逻辑不生效）。
3. 如设置了 `auto_exit_stale=0`，修改后同样需重启 KOReader。
4. 远程模式用户：在 PC 端 `publish.ini` 保持 `interval`（如 300 秒 = 5 分钟）即可。

# 1.1.3 · 2026-10-08

## 修复

- **按键机（Kindle 3 / Keyboard 等无触屏设备）无法退出看板**：之前退出键绑定格式有误，导致任何物理按键都无响应、看似死机。现在进入看板后按任意物理键（翻页键 / 五向键 / Back 等）即可退出。
- **修改桥地址保存不生效 / 硬重启后丢失**：`config.txt` 现在是最高优先级（之前会被全局设置覆盖，手改永远无效）；插件内对话框保存地址时会同步立即写入 `config.txt` 落盘，硬重启也不再丢。
- **中国大陆远程模式「网络不通」**：`raw.githubusercontent.com` 在大陆被墙导致远程看板拉不到图、退回文字看板。文档已改为推荐 ghproxy.net 镜像（jsDelivr 作备选，注明其偶发超时）。
- **网络抖动时刷新卡屏**：远程刷新在 KOReader UI 线程上同步阻塞下载，网络差时单次最长冻结可达 45 秒、屏幕点不动。现已把远程超时/重试从 15s×3 下调为 8s×2，连续失败按 20/40 秒退避，大幅减少冻结。

## 新增

- **超时自动退出**：超过 15 分钟未收到新的成功刷新（桥宕机 / 断网 / CDN 不可达）时，看板自动退出并提示，不再卡在过期的旧画面上。可在插件 `config.txt` 加一行 `auto_exit_stale=秒数` 自定义阈值。

## 文档

- README（中/英）新增「远程模式 width/height 按机型填写」对照表，并更正小屏设备查看远程快照的显示行为说明（默认尺寸不匹配时为居中裁切，非整图缩放）。
- 新增「保存地址姿势」说明：改完地址建议从 KOReader 菜单正常退出后再关机，避免运行中硬重启。

## 升级方式

USB 拷贝 zip 解压到 `koreader/plugins/` 覆盖旧版，重启 KOReader 生效。
