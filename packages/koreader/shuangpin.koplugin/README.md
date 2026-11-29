# Shuangpin.koplugin — 小鹤双拼 for KOReader

A [KOReader](https://github.com/koreader/koreader) plugin that adds a **小鹤双拼
(Flypy double-pinyin)** input keyboard, without touching the input engine or the
key layout — see [原理](#原理) below.

## 这是什么

KOReader 自带全拼输入，但没有双拼。这个插件加了一个**小鹤双拼**键盘：

- **键盘面完全不变**——还是标准 26 键 QWERTY,不显性展示韵母。你脑子里记着小鹤
  映射,打两个字母,程序负责把它还原成对应读音。
- **只做小鹤双拼(音码)**,不做小鹤音形(形码)——形码要拆字辅助码+独立码表,是
  另一套引擎,不在这个插件范围内。
- **和全拼共存**,可以随时切换,互不影响。

## 原理

不改 KOReader 的输入法引擎(`generic_ime.lua`),也不改键盘布局按键。唯一的活是
**运行时**把全拼词典(`zh_pinyin_data.lua`,6548+ 词条)按小鹤规则重新切分、编码
成小鹤 2 键码,喂给同一套引擎——引擎对码表结构不可知,只做前缀/精确匹配,所以
双拼词条(`vh` → 张,`nihc` → 你好)和全拼一样能连打、能出候选,不需要改一行引擎
代码。

## 安装

1. 先装好 [KOReader](https://github.com/koreader/koreader)。
2. 把这个仓库整个拷贝(或者只拷贝下面「运行时依赖」列出的 6 个文件)进 KOReader
   的 `plugins/` 目录,文件夹名保持 `Shuangpin.koplugin`。
3. 重启 KOReader。
4. `Settings → Keyboard → Keyboard layout` 里应该会出现「小鹤双拼」,勾选启用。
5. 打开任意输入框,切换到该键盘,打 `vh` 试试有没有候选「张」。

**运行时依赖(只需要这几个文件,其余是开发/测试用的)**:

```
_meta.lua
main.lua
shuangpin_flypy_map.lua
shuangpin_segmenter.lua
shuangpin_rekey.lua
shuangpin_layout.lua
```

首次打开小鹤键盘会有一次全词典重编码,耗时视设备而定(桌面约 0.4 秒,墨水屏可能
数秒);之后就是缓存好的,不会重复算。没有生成任何缓存文件——每次启动都是一次
新鲜的运行时计算,永远和你 KOReader 里的全拼词典保持同步。

## 试试这些

| 打的双拼码 | 对应候选 |
|---|---|
| `vh` | 张 |
| `nihc` | 你好 |
| `fhan` | 方案 |
| `fjgj` | 反感 |
| `xian` | 西安(注意和「先」`xm` 不是一个码) |
| `an` | 安(零声母,按 [flypy.cc 官方规则](https://flypy.cc/help/#/up),双字母韵母写全拼) |

## 开发与验证

这个插件的每一步——映射表、切分器、rekey、插件接线——都有对应的验证脚本,而且
**证明是针对真正出货的 Lua 模块跑的**(用 [LuaJIT](https://luajit.org/),不是只
测一份 Python 镜像),覆盖 KOReader 自带全拼词典的全部 38998+ 词条。

```bash
brew install luajit   # 一次性,KOReader 本身也是 LuaJIT/5.1

python3 tools/verify_flypy_map.py        # T1:小鹤映射表(对 RIME flypy algebra 交叉验证)
luajit  tools/run_segmenter_luajit.lua   # T2:切分器,真模块跑全词典
python3 tools/verify_segmenter.py        # T2:Python 镜像交叉验证
luajit  tools/run_rekey_luajit.lua       # T3:rekey,真模块跑全词典
python3 tools/verify_encoder_parity.py   # 出货 Lua 映射表 == 已证 Python 表
luajit  tools/run_plugin_smoke_luajit.lua # T4:插件接线(桩测 KOReader 模块)
```

全绿(`RESULT: PASS`)才算改动没破坏东西。改任何映射表/切分逻辑/rekey 逻辑之后
务必重跑。

## 已知限制

- 只做小鹤**双拼(音码)**,不做小鹤**音形(形码)**。
- 首次打开小鹤键盘有一次性重编码耗时(见上文安装说明)。

## 致谢

- 小鹤双拼映射表的 ground truth 取自 [RIME](https://github.com/rime/home) 的
  `double_pinyin_flypy.schema.yaml`(机器可读、可交叉验证,优于凭记忆抄键位图),
  并用 [flypy.cc](https://flypy.cc/) 官方零声母规则核对修正。
- 全拼词典数据来自 [rime/rime-pinyin-simp](https://github.com/rime/rime-pinyin-simp)
  (Apache-2.0),经 [KOReader](https://github.com/koreader/koreader) 转换收录。
- 全拼→双拼这个 monkeypatch 集成思路,参考了同类插件
  [pinyin_enhancement.koplugin](https://github.com/gytwo/pinyin_enhancement.koplugin)
  (作者 weijiuqiao,也是 KOReader 全拼输入 [PR #9843](https://github.com/koreader/koreader/pull/9843)
  的作者)。

## 许可证

原创代码(`main.lua`、`_meta.lua`、`shuangpin_*.lua`、`tools/*.py`、`tools/*.lua`
等)采用 [MIT](LICENSE)。`reference/` 目录下是未修改的第三方文件本地副本(供测试
脚本独立运行/开发阅读用,运行时插件不依赖它们),各自许可证见
[`reference/NOTICE.md`](reference/NOTICE.md)。
