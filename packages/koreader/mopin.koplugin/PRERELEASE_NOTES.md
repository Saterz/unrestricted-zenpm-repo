# v0.1.1 · 2026-12-31

修复点选小说词库或人物志中的完整候选词后，墨拼报错并退回原生键盘的问题。部分选词仍会保留剩余拼音。基于 [Pinyin IME v1.2.0](https://github.com/Merpyzf/pinyinime.koplugin/releases/tag/v1.2.0) 改造。

**请下载 MoPin-0.1.1.zip**。GitHub 自动生成的 Source code 不含完整词库。

- 支持连拼、双行候选、部分选词和按书保存的小说词库。
- 退出 KOReader，将压缩包内的 pinyinime.koplugin 文件夹放入 koreader/plugins/，重启后切换到简体中文键盘。
- 若已安装旧版墨拼或上游插件，请先将同名文件夹备份到电脑并移出插件目录。

已在 Kindle Paperwhite 4 的 KOReader v2026.07.1 环境中用独立 LuaJIT 验证了 saixier、sai'xi'er 和 sxe 三种输入方式，选中「塞西尔」后均可继续输入。实际触摸、刷新及长篇小说分析性能仍待测试。

SHA-256  6f3129ee6f3f3823b7eea24f501e6d0649ac2cd114cf455d52c5aee4a417d6ac

# v0.1.0 · 2026-12-31

墨拼首个公开试用版，基于 [Pinyin IME v1.2.0](https://github.com/Merpyzf/pinyinime.koplugin/releases/tag/v1.2.0) 改造。

**请下载 MoPin-0.1.0.zip**。GitHub 自动生成的 Source code 不含完整词库。

- 支持连拼、双行候选、部分选词和按书保存的小说词库。
- 退出 KOReader，将压缩包内的 pinyinime.koplugin 文件夹放入 koreader/plugins/，重启后切换到简体中文键盘。
- 若已安装上游插件，请先将同名文件夹备份到电脑并移出插件目录。

已在 Kindle Paperwhite 4 的 KOReader v2026.07.1 环境中用独立 LuaJIT 验证连拼。实际触摸、刷新及长篇小说分析性能仍待测试。

SHA-256  bcefd4747e5bc813e51a2fd575677d12cade45460b3d7e197253442c48435836
