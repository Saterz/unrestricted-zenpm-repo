# nightly · 2026-12-18

墨栈 InkStack KOReader Nightly（0.1.8-nightly.20270102）

本次更新内容：
- 修复 Kavita 书源下云端未更新却持续提示「有更新」的问题：移除 `kbfingerprint.lua` 对 OPDS `<updated>` 的自动比对（Kavita 每次拉取都会返回当前时间）；升级后立即生效，无需清理本地数据。
- WebDAV 的 ETag / 精确字节数 / 服务端修改时间与 Kavita / OPDS 大小标签检测保持不变。

尝鲜版自动构建，可能不稳定。切回稳定通道不会降级；自 v0.1.7 起的稳定版采用单调递增时间码，当稳定版版本号（version_code）高于当前 Nightly 时会在检查更新时提示升级（需确认后安装，不会自动安装）。想立即回到当前稳定版，可手动用稳定版 zip 覆盖插件目录，设置与阅读数据不受影响。
