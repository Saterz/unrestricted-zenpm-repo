# v1.0.0 · 2026-10-08

基于上游 DualTranslate（双译）的增强版本，在原有免 API 双引擎（Microsoft Edge 免费 / 系统翻译）基础上，重点新增：

## ✨ 本次新增

- **自定义大模型 API 翻译**：支持任意 OpenAI 兼容接口（OpenAI / DeepSeek / 通义千问 / Kimi / 本地 Ollama 等），填入 base_url + API Key 即可
- **内置提示词预设**：整书翻译提供多种 prompt 风格预设，一键切换，无需自己调教
- **术语表注入**：支持整份术语表智能注入，自动控制 prompt 膨胀
- **推理模型思维模式适配**：自动识别 DeepSeek-R1 / V4、Qwen-Thinking、OpenAI o 系列等推理模型，适配 thinking / reasoning_effort 参数

## 继承上游的完整能力

- 整书 / 逐章双语翻译，断点续跑
- 译文覆盖层方案，不修改原书文件
- 按书缓存（SQLite），译文样式独立设置

## 安装

下载附件解压，将 `yueyi.koplugin` 文件夹放入 KOReader 的 `plugins` 目录（各平台路径见 README），重启 KOReader 即可。
