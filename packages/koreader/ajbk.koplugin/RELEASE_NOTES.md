# v0.3.0 · 2026-12-05

## 安装

1. 下载 `AJBK.koplugin-v0.3.0.zip` 并解压
2. 把整个 `AJBK.koplugin` 目录放进 `koreader/plugins/`
3. 重启 KOReader

配置在 `koreader/settings/ajbk_config.lua`，升级不会覆盖它。

## 本次改动

- AJBK（AI 基百科）v0.3.0：默认低档思考与思考内容全形态过滤

# v0.2.2 · 2026-10-24

## 安装

1. 下载 `AJBK.koplugin-v0.2.2.zip` 并解压
2. 把整个 `AJBK.koplugin` 目录放进 `koreader/plugins/`
3. 重启 KOReader

配置在 `koreader/settings/ajbk_config.lua`，升级不会覆盖它。

## 本次改动

- Release 正文改用真实说明，不再只给 Full Changelog 链接
- 改成词典排版提示词：一段一读音、段内列义项

# v0.2.1 · 2026-10-24

## 安装

1. 下载 `AJBK.koplugin-v0.2.1.zip` 并解压
2. 把整个 `AJBK.koplugin` 目录放进 `koreader/plugins/`
3. 重启 KOReader

配置在 `koreader/settings/ajbk_config.lua`（首次启动会把插件目录里的旧配置自动搬过去）。

## 本次改动

- 新增：查询时带上书籍、作者、章节、前后文与选区，模型据此判断语境取义
- 新增：选区自检——只选中一个字或半个词时，先解释该片段再解释它所在的词
- 新增：自定义提示词支持 22 个占位符，模板里没有值的行会自动省略
- 新增：目标语言设置（中文 / 英文 / 自定义），提示词里用 `{{target_language}}`
- 修复：API 地址是 `http://` 的本机服务（Ollama、LM Studio）连不上
- 修复：API Key 输入框明文显示（`input_type` → `text_type`）
- 修复：配置文件放在插件目录里，覆盖升级即丢（改存设置目录并自动迁移）
- 修复：多行与嵌套的 `<think>` 思考块剥不掉、首行 Markdown 标题剥不掉
- 修复：子进程没有返回时静默无反应（现在提示"未知错误"）
- 修复：服务端拒绝 `max_tokens`/`temperature` 时（OpenAI o 系、gpt-5）自动去掉重试一次
- 修复：网关 5xx 的 HTML 错误页被误报成"响应解析失败"
- 修复：菜单里改完 Key、地址、模型名后父菜单不刷新；未映射思考参数的提供商也能选档位
- 测试：34 → 84 项，新增配置迁移、选区类型判定、地址规范化等用例

# v0.1.0 · 2026-09-30

**Full Changelog**: https://github.com/dmscode/AJBK.koplugin/commits/v0.1.0
