# 拼音切换（中/英）

**[下载最新安装包](https://github.com/bailigebai/pinyinqiehuan.koplugin/releases/latest)** · [v1.0.0 发布页](https://github.com/bailigebai/pinyinqiehuan.koplugin/releases/tag/v1.0.0)

请下载 Release 中的 `pinyinqiehuan.koplugin-v1.0.0.zip`。GitHub 自动生成的 Source code 压缩包不包含两个大型 SQLite 词库，不能代替完整安装包。

版本：v1.0.0。基于 [Merpyzf/pinyinime.koplugin](https://github.com/Merpyzf/pinyinime.koplugin) 的 v1.2.0 发布包改造。

保留原版拼音引擎、离线词库、候选栏、全拼/双拼、联想和学习功能。在简体中文与英文键盘上，将原来的地球键改为 **中/英**：点击立即在两种语言之间切换，不需要进入菜单，也不会轮到其他语言。

## 安装

1. 如果已安装原版“拼音输入法”，先在 KOReader 插件管理中停用原版。本插件与原版不能同时启用，因为二者接管同一输入框和候选栏。
2. 解压 `pinyinqiehuan.koplugin-v1.0.0.zip`，将整个 `pinyinqiehuan.koplugin` 文件夹复制到 `koreader/plugins/`。
3. 确认路径是 `koreader/plugins/pinyinqiehuan.koplugin/main.lua`，不要多套一层文件夹。
4. 重启 KOReader，在插件管理中启用“拼音切换（中/英）”。
5. 选择“简体中文”或“English”键盘。随后可以直接点击 **中/英** 切换，不要求先把两种语言都加入轮换列表。

离线词库完整保留，解压后约 170 MiB，建议预留至少 220 MiB 空间。

## 怎么用

| 操作 | 结果 |
| --- | --- |
| 点击中/英 | 中文与英文直接互换；小角标“中”/“EN”显示当前模式 |
| 中文模式输入 `nihao`，按空格或点候选 | 输入“你好” |
| 英文模式输入 `hello` | 直接输入 `hello`，没有拼音候选 |
| 英文模式点一下 Shift（上箭头），再输入字母 | 输入一个大写字母，然后自动回到小写 |
| 英文模式长按 Shift | 锁定大写，可以连续输入 `ABC`；再点 Shift 退出锁定 |
| 长按中/英 | 保留 KOReader 的原生键盘选择功能 |
| 中文模式长按空格 | 保留原版全拼/双拼方案选择 |

**切换规则：**如果输入了 `nihao`，尚未选中“你好”就点中/英，将保留字母 `nihao`，不会自动替你选词。每次中英文切换都会回到普通字母层，退出符号页和大写锁定。想输入中文，请先点候选或按空格，再切换。

密码框、数字专用输入框及其他语言键盘保持 KOReader 原生行为。密码框不接入拼音候选和本插件的中/英按钮。

设置入口：`设置 → 设备 → 键盘 → 拼音切换（中/英）`（菜单位置可能随 KOReader 版本变化）。

## 最简单的验收

打开搜索框或笔记输入框，依次：

1. 中文模式输入 `nihao`，按空格，得到“你好”。
2. 点中/英，输入 ` hello `。
3. 长按 Shift，输入 `ABC`，再点 Shift，输入一个空格。
4. 点中/英，输入 `shijie`，按空格。

最后应得到：`你好 hello ABC 世界`。

另外试一次：输入 `nihao` 后不选词，直接切英文，再输入 `ABC`，确认字母没有丢失；连续切换数次，确认没有重复候选栏或键盘高度累加。

## 数据、回滚与验证范围

- 本插件学习数据存放在 KOReader 设置目录的 `pinyinqiehuan.lua`，不改写原版 `chinesepinyin.lua`，不会自动迁移原版学习记录。
- 停用本插件并重启 KOReader，即可恢复原生键盘；需要回到原版时再启用原版。无需删除学习文件。
- 沿用原版的 KOReader 版本检测与回退逻辑；本次通过 KOReader v2026.07.1 源码进行无界面联调，未对所有支持版本逐一实测。
- 已验证真实键盘回调、原版拼音引擎、Shift、大写锁定、未选拼音保留、15 次往返切换、关闭“记住键盘布局”时的切换、候选展开时切换、输入框关闭及插件停用。屏幕/字体等原生组件在测试中被替代，尚未做阅读器真机显示、触摸及刷新速度验证。

## 来源与许可

原项目作者与词库贡献者的许可证、声明均保留，详见 `LICENSE`、各 `LICENSE.*` 和 `THIRD_PARTY_NOTICES.md`。原版说明保留在 `README_UPSTREAM.md`，原版支持说明保留在 `SUPPORT.md`；其中的项目名称、版本和链接指向原项目。

改造说明与上游发布包校验值见 `CHANGES.md`。新增代码遵循项目的 AGPL-3.0 许可；这是独立衍生版本，不是原作者发布的版本。
