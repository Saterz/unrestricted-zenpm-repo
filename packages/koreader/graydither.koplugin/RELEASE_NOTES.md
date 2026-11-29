# v0.3.1 · 2026-10-08

## 刷新数字框与共享设置稳定性修复

下载 `graydither-0.3.1.zip`，完全退出 KOReader，将 `graydither.koplugin` 文件夹覆盖到 `koreader/plugins/`，保留 KOReader 设置，再重启确认版本0.3.1。

- 修复自动全刷间隔、黑白保持时长数字框被上层设置菜单遮挡，可以使用原生加减、长按和默认值按钮调整。
- 刷新次数1～50，默认5；保持时长0.10～1.00秒，默认0.30秒，保留已有参数。
- 保护父子窗口构造、显示、关闭、事件与保存异常；返回正文恢复原窗口状态，退出后的旧按钮不能重开设置。
- 图片处理算法及MangaWeb、WebDAV各自独立保存的开关沿用原行为，默认关闭。

**WebDAV书架E003还需更新WebDAV Manga 0.4.18。** 可直接下载其[完整修复套装](https://github.com/bailigebai/webdavmanga.koplugin/releases/tag/v0.4.18)，两个插件文件夹都要更新。

发布前最终安装包解压119项测试、10个产品Lua编译通过；包含固定官方UIManager和NumberPicker契约，WebDAV真实来源入口与正文联测693项通过。严格13文件清单、单根目录、CRC和源码逐文件一致性通过。

验收：将自动间隔5改4，确认后再次进入应显示4；检查默认5与保持时长0.30，反复调整、返回和关闭应能继续阅读。

**设备测试版，尚未安装本包进行 Kindle 真机复测。** 触控、刷新时序、驱动、内存与其他退出仍待设备验收。详细记录见仓库 `docs/settings-repair-verification.md`。

ZIP SHA256：`e02e48ea959080dcee14b3832160819bcf06c80d08f30f75e1871ce65839a5e9`；同名 `.sha256` 随附件提供。请下载安装ZIP，GitHub自动生成的“Source code”是源码包。

# v0.3.0 · 2026-10-08

# GrayDither v0.3.0 · 内置漫画阅读器灰度与全刷

MangaWeb和WebDAV漫画的内置图片阅读器现在能使用同一份灰度抖动与墨水屏刷新核心。两个阅读器在各自设置中分别开启或关闭灰度和自动全刷，**首次默认均关闭**，互不影响，也不继承普通书籍的全局开关。

请一起更新三个插件：

- GrayDither 0.3.0：本Release的graydither-0.3.0.zip。
- [MangaWeb 0.8.84](https://github.com/bailigebai/mangaweb.koplugin/releases/tag/v0.8.84)。
- [WebDAV漫画 0.4.16](https://github.com/bailigebai/webdavmanga.koplugin/releases/tag/v0.4.16)。

完全退出KOReader，备份旧插件与设置，把三个.koplugin文件夹复制至自己的plugins目录并保留缓存/用户数据，再启用插件并完全重启。MangaWeb原有授权流程保留。详见[三插件安装说明](https://github.com/bailigebai/graydither.koplugin/blob/main/docs/external-readers-install.md)。

MangaWeb在“设置 → 灰度与全刷”打开；WebDAV漫画点击正文中间，在阅读菜单打开“灰度抖动与墨水屏刷新”。灰度只处理最终缩放后的正文图像，保留原图和缓存。首次与同屏重绘不计数，成功显示不同正文屏后累计；短暂下载暂停并保留累计，设置/休眠/关闭取消旧任务。WebDAV接管期间临时停止原每页全刷与动画，关闭新功能后恢复原策略。

自动间隔1～50次，默认5。默认原生全刷，可选黑白辅助，各阶段保持0.10～1.00秒；立即全刷先返回正文。两项功能可独立使用。缺少、禁用或共享服务失败时，来源阅读器沿用原路径。

软件检查：GrayDither106项、MangaWeb40组、WebDAV193组及687项真实正文联测通过，包含最终解包产品检查和独立审查。重要边界包括透明背景、夜间、半像素居中、旧配置升级、分格平移缩放、长条跨图加载及关闭/休眠撤销。

这是设备测试版，尚未验证Kindle、Android、鸿蒙实机的画质、触控、波形、残影和性能。“256阶”表示256个输入亮度经软件抖动输出16级，不改变屏幕硬件。鸿蒙设备需先能运行KOReader；本项目不提供HarmonyOS NEXT原生HAP。

琪琪市场：联网“刷新缓存”，查找graydither并选择graydither-0.3.0.zip。graydither-test.cbz为测试漫画，sample-preview.png为预览，均不是插件安装包。旧公开版本保留。

# v0.2.0 · 2026-10-08

漫画灰度与墨水屏刷新首次独立发布，整合灰度抖动和墨水屏全刷。版本为设备测试版，尚未完成Kindle、Android或鸿蒙真机验收。

## 安装

- 琪琪市场：打开qiqi 应用商店 → 刷新缓存 → 搜索graydither → 发布版本v0.2.0 → 选择graydither-0.2.0.zip安装，完全退出并重启KOReader。
- 手动安装：解压graydither-0.2.0.zip，将graydither.koplugin文件夹放入实际KOReader数据目录的plugins，再重启。
- graydither-test.cbz是三页验收漫画，不能作为插件安装包。manifest.json记录附件字节数和SHA-256。

## 功能

- CBZ／CBR漫画的Floyd–Steinberg灰度抖动，全局及单书开关；256个输入亮度映射为16个输出灰阶，不代表屏幕具有原生256灰阶。
- 独立墨水屏刷新：手动全刷、每1～50次页面变化自动全刷，原生方式或黑白辅助。EPUB／PDF等阅读文档也可单独使用刷新。
- 灰度和自动刷新默认关闭。黑白两阶段保持时间分别为0.10～1.00秒，默认各0.30秒。

## 已验证与限制

68项本地检查通过，8个产品Lua文件编译通过；最终ZIP解压后使用相同完整套件验证。安装包仅包含插件及许可说明，没有测试fixture或额外原生库。

测试使用固定真实KOReader绘制及调度源码，Screen／时钟及文档解码为替身，原生C blitter关闭。画质、残影、耗电、性能、设备ABI及其他插件共存仍需真机对照。鸿蒙APK兼容设备与HarmonyOS NEXT原生环境需分别确认，没有提供HAP。

如果设备原来安装了2-eink-full-refresh.lua，先退出KOReader，再将旧补丁移出patches后使用整合版，避免两个自动流程同时触发。已有0.1.0插件可覆盖升级；具体支持条件、关闭和验收步骤见README。

自有代码AGPL-3.0-only。用户提供的原全刷补丁仅参考功能，未复制未授权代码或二维码，来源记录见THIRD_PARTY.md。
