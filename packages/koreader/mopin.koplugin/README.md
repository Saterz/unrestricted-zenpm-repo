# 墨拼 MoPin · KOReader 中文输入法

**v0.1.1 试用版**。面向墨水屏的离线拼音输入法，基于 [Merpyzf 的 Pinyin IME v1.2.0](https://github.com/Merpyzf/pinyinime.koplugin/releases/tag/v1.2.0) 修改。

输入 `nihaoshijie` 可以直接选「你好世界」，也可以先点「你好」，留下 `shijie` 继续选词。双行候选栏支持点选和展开。简体中文键盘生效时，可用于搜索、笔记等标准输入框。

### v0.1.1 修复内容

修复点选人物志或本书词库中的完整候选词后，输入法报错并切回原生键盘的问题。部分选词仍会保留剩余拼音。升级后请完整重启 KOReader。

### 安装

1. 下载 [MoPin-0.1.1.zip](https://github.com/EkkoTi/mopin.koplugin/releases/download/v0.1.1/MoPin-0.1.1.zip)。GitHub 自动生成的 Source code 缺少完整词库。
2. 完全退出 KOReader。若已安装 Pinyin IME，请先把旧版文件夹备份到电脑并移出插件目录。两者使用相同的插件名。
3. 解压并复制到设备，确认路径为 `koreader/plugins/pinyinime.koplugin/main.lua`。
4. 重启 KOReader，在设置 → 设备 → 键盘中启用并切换到简体中文。更多操作见[使用说明](pinyinime.koplugin/MOPIN.md)。

### 小说词库

默认收录启用后实际浏览的页面。可在阅读时打开「拼音输入法 → 墨拼 · 本书词库」切换到整本分析，可能提前看到后文人物。支持读取人物志的姓名、别名和阵营。词库按书保存，自动提取依赖上下文规则，可能误收、漏收或读错多音字。

### 测试状态

Kindle Paperwhite 4、KOReader v2026.07.1 上已通过独立 LuaJIT 语法检查和「你好世界」连拼测试。v0.1.1 还在该设备上验证了用全拼、带分隔符的拼音和简拼选中「塞西尔」后继续输入。双行候选栏已做模拟点击测试。实际键盘触摸、刷新和长篇小说分析性能仍待验证。

### 从源码打包

使用 Node.js 18+ 和支持 ZIP 的 bsdtar（Windows 可用系统 tar.exe），运行 `node build.cjs`。脚本下载并核对上游固定版本，只取未修改的词库和模型。也可运行 `node build.cjs 上游压缩包路径` 离线打包。测试命令为 `npm install`、`npx fengari syntax.lua` 和 `npx fengari ui-test.lua`。

### 许可

程序按 [AGPL-3.0](LICENSE) 发布。插件目录保留上游文档、许可证及[第三方材料说明](pinyinime.koplugin/THIRD_PARTY_NOTICES.md)。墨拼改动包括键盘布局、候选栏、部分选词和按书收录词汇。
