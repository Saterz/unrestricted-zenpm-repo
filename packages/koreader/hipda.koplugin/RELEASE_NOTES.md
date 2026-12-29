# v1.0.15 · 2026-11-30

KOReader 论坛插件 hipda.koplugin v1.0.15（站点 4D4Y / Discuz! 7.2）

## 本版修复
- 下载报「无法创建文件：xxx.epub.part: No such file or directory」：根因是 makePath 建目录失败被静默忽略
- util.makePath 改为返回成功/失败，写盘前校验目标目录真实存在，失败直接提示「无法创建目录」
- 新增目录可写性探针，区分「目录没建出来」与「目录存在但写不进」（只读挂载、FAT 拒中文名）
- 自定义下载目录建不出或不可写时，自动兜底到数据目录下的 hipda，并在提示中说明实际保存位置
- EPUB 文件名统一为 ASCII 安全名 hipda-<帖子ID>.epub，不再依赖中文名失败后重试；真实标题写入书名与目录
- 同目录同名文件自动加 -2 / -3 序号

安装：将 hipda.koplugin_v1.0.15.zip 解压到 KOReader 的 plugins/ 目录，重启 KOReader。

# v1.0.14 · 2026-11-29

KOReader 论坛插件 hipda.koplugin v1.0.14（站点 4D4Y / Discuz! 7.2）

## 本版修复
- 打开生成 EPUB 闪退：EPUB 改为 .part 临时文件原子写入，落盘后校验（mimetype 首条目、ZIP 可读），失败自动清理残包
- 点击插件菜单闪退：init 走快路径，网络请求分片让出主线程，避免被系统判为无响应而杀进程
- 下载提速：图片并发下载；进度分五阶段显示

安装：将 hipda.koplugin_v1.0.14.zip 解压到 KOReader 的 plugins/ 目录，重启 KOReader。
