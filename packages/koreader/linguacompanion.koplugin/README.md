# 原文伴读 · Lingua Companion

KOReader 多语言阅读与学习插件：保留原文，通过提示、精读、追问、听读和复习卡辅助学习。可与 AIReadingAssistant 独立共存。

## 安装

1. 从 [Releases](https://github.com/HarrySuen626/linguacompanion.koplugin/releases) 下载 `linguacompanion-0.2.0.zip`。
2. 将压缩包内的 `linguacompanion.koplugin` 文件夹放入 KOReader 的 `plugins` 目录。
3. 完全退出并重启 KOReader，选中句段后点击「原文伴读」。

## 功能

- 自动识别原文语言；识别不确定时手动确认。
- 分语言保存学习水平；地区变体共用基础语言档案。
- 提示、解释、精读、理解/造句反馈、测验与追问。
- Android 指定引擎内自动匹配已安装的高质量离线音色；正常/慢速朗读与停止。
- 缺少语音时打开引擎下载页；下载后再次朗读会重新匹配。
- 本地复习卡、简单间隔复习、Markdown 导出。
- LCD 轻动画；电子墨水屏禁用动画。

## AI 与隐私

需要自行配置兼容 OpenAI Chat Completions 的 HTTPS API，或只读使用已有 AIReadingAssistant 配置。API 费用由服务商决定，ChatGPT 网页订阅不等于 API 额度。

自动识别默认开启：打开伴读会向已配置服务发送最多 4 KB 所选原文，可在菜单关闭。点击解释/追问等会发送所选原文和当前会话上下文。没有整书后台上传。

设置、卡片和独立配置的 API 密钥保存在本机；密钥为明文，不应分享设置文件。不自动跨设备同步。

## 兼容性与限制

实机验证：KOReader v2026.07.1 / v2026.07.2，Android 三星平板与小米手机；Google 引擎德语、英语本地朗读通过，德语/英语/日语自动识别通过。

Linux 提供语音后端适配但未实机验证；未验证 Windows KOReader。不能保证每种语言的识别、讲解和自然语音质量。语音下载可能需要用户确认；不保证静默下载或自动安装新引擎。没有录音评分、逐词对齐或整书连续朗读。

完整操作、数据路径、卸载及限制见 [插件说明](linguacompanion.koplugin/README.md)。

## 开发验证

```sh
python -m pip install -r requirements-dev.txt
python tests/test_local.py
python tests/test_language.py
```

测试包含 LuaJIT 语法、复习调度、TLS 主机名校验、旧助手配置读取隔离、语音排序、语言档案迁移与识别结果校验。此测试集不替代 KOReader/Android 实机测试。

## 许可证

GPL-3.0，详见 [LICENSE](LICENSE)。部分语音与异步后端改编自 [VoiceCompanion](https://github.com/imanedr/voicecompanion.koplugin)，见 [NOTICE.md](NOTICE.md)。不分发 AIReadingAssistant、Google TTS 或 eSpeak 应用及其语音包。
