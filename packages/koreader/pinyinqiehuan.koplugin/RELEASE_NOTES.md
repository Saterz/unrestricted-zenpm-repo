# v1.0.0 · 2026-09-25

基于 Merpyzf/pinyinime.koplugin v1.2.0 改造的首个版本。

## 下载与安装
下载下方 **pinyinqiehuan.koplugin-v1.0.0.zip**（完整插件，内含离线词库）。GitHub 自动生成的 Source code ZIP 不含大型 SQLite 词库，不是安装包。

先停用原版“拼音输入法”，再将解压后的 pinyinqiehuan.koplugin 文件夹放进 koreader/plugins/，重启 KOReader 并启用“拼音切换（中/英）”。请勿同时启用原版和本插件。

## 功能
- 点击“中/英”直接切换拼音与英文。
- 英文点 Shift 输入单个大写，长按 Shift 锁定连续大写。
- 未选词的拼音切换时保留原始字母。
- 保留原版完整词库、候选栏、双拼、联想与学习功能。
- 独立设置文件，不改写原版学习数据。

## 验证
31 个 Lua 文件语法检查、7 项快捷切换测试及真实 KOReader v2026.07.1 键盘代码联调全部通过，独立审查通过。测试覆盖关闭布局记忆、15 次往返切换、候选展开、输入框关闭及停用恢复。尚未进行阅读器真机触摸、显示和墨水屏刷新测试。

验收示例：在同一输入框输入“你好 hello ABC 世界”。

来源、改动和许可见仓库 CHANGES.md、LICENSE 和 THIRD_PARTY_NOTICES.md。本版本为独立衍生版本，非上游作者发布。
