# 智能环境光

适用于 KOReader 的独立插件。当前安装包版本：**0.1.5**。

## 下载

[下载 smartambientlight.koplugin-v0.1.5.zip](downloads/smartambientlight.koplugin-v0.1.5.zip?raw=true)

打开下载页面后，若浏览器没有直接下载，请点击 GitHub 文件页的 **Download raw file**。推荐下载此安装包。GitHub 的 **Code → Download ZIP** 下载的是整个仓库，解压后还需找到其中的 **smartambientlight.koplugin** 文件夹。

## 功能

- 检测环境光，并按照可编辑的 20 档 lux / 前光曲线调整亮度。
- 支持立即检测、周期智能调光、独立前光与色温控制。
- 可查看传感器与最近采样状态，并关闭 Kindle 原生自动亮度。

## 解压安装

1. 先确认设备已经安装 KOReader，且能够正常启动。
2. 完全退出 KOReader。升级前，将旧插件和个人设置、存档备份到电脑。
3. 在电脑解压 **smartambientlight.koplugin-v0.1.5.zip**，找到完整的 **smartambientlight.koplugin** 文件夹。
4. 用数据线连接设备，把该文件夹复制到 **koreader/plugins/**。升级时替换对应的插件文件夹，保留设置和存档。
5. 确认最终路径为 **koreader/plugins/smartambientlight.koplugin/main.lua**；同一层应该还有 **_meta.lua**。不要把 ZIP 直接放进去，也不要多套一层文件夹。
6. 安全断开设备，重新启动 KOReader，在工具菜单打开 **智能环境光**。

本仓库不包含 Kindle 越狱或 KOReader 安装程序。若入口未出现，先核对文件层级、重启，再检查插件管理中是否启用；仍失败时保留 koreader/crash.log 排查。

## 使用方法

先打开插件查看传感器状态，点击立即检测确认能读取环境光，再按需要修改曲线和开启周期智能调光。周期调光默认关闭，默认检测间隔 30 秒。设备必须实际具有可用的传感器与接口。

## 注意事项

目标为 Kindle Paperwhite 6，固件 5.19.5；硬件接口需要真机验收。采样时原生 powerd 可能短暂改变前光。与支持协作的 WebDAV 漫画插件同时启用时，本插件接管相关亮度控制，避免重复定时调节。

## 文件与版本说明

- [smartambientlight.koplugin/](smartambientlight.koplugin/)：从本次安装包解压得到的插件文件。
- [完整使用说明](smartambientlight.koplugin/README.md)：随安装包提供的详细规则、功能和操作说明。
- [downloads/](downloads/)：原始安装 ZIP 和 SHA-256 校验文件。

本次整理依据安装包内容，并核对已有开发对话；未把对话中的未交付设想当作已实现功能。未修改插件运行代码。包内文档中的历史测试记录属于此前开发记录，本次仅检查文件完整性、安装结构与发布材料，不代表重新完成 Kindle 真机测试。

保留包内原有 LICENSE、NOTICE 和第三方说明（如有）。本次整理不新增或变更许可证；未明示许可的部分不因上传 GitHub 自动获得新的授权。