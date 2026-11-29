# v1.2.4.1.3 · 2026-10-03

# v1.2.4.1.3 - 静读天下 EPUB 精确定位预览版

本预览版为 Syncery 简体中文 fork 增加 Moon+ Reader EPUB 阅读进度导入的精确定位支持。

## 改进
- 优先使用 Moon+ `.epub.po` 中的零基书脊索引和文字偏移。
- 映射为当前 KOReader EPUB 的 CRengine xpointer，长文不再受 1% 百分比粒度限制。
- 映射无法验证时自动回退到百分比定位，并保留原有跳转确认。

## 安全边界
- 仅手动、单向、只读导入本地 `.epub.po`。
- 不写入、移动、删除或上传 Moon+ 文件。
- 不导入 Moon+ 书签、笔记或高亮。
- 不支持从 WebDAV 远程读取 Moon+ 文件。

## 实验性限制
精确定位要求 Moon+ 与 KOReader 使用同一制作版本的 EPUB，并依赖较新的 CRengine DOM（至少 `20240114`）。任何章节、偏移、DOM 或 API 校验失败都会回退到百分比。

## 验证状态
已在 Android KOReader + Moon+ Reader 上验证章节和长文内部文字位置匹配。仍建议在自己的设备上测试关闭重开图书以及随后 WebDAV/Syncthing 同步。
