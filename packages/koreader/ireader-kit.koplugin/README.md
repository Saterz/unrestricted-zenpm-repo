# ireader-kit.koplugin

掌阅（iReader）设备的 KOReader 插件 **iReader Kit**，当前版本 `0.1.0`。

菜单入口：**工具（Tools）→ iReader Kit（掌阅工具箱）**

## 功能

1. **封面同步**
   - 监听 KOReader 内置 Cover image 输出并同步到 `/data/zhangyue/logo/koreader_cover_<时间戳>.<扩展名>`
   - 只保留一张；相同内容复用，不重复写入或广播
   - 支持启用开关、立即同步到锁屏、恢复系统默认锁屏

2. **刷新动画**
   - 翻页时通过掌阅 EPDC 接口触发 SmartOS 原生水波纹动效
   - 支持慢 / 标准 / 快三档速度

3. **原生刷新适配**
   - 接管 KOReader 刷新入口，保留原绘制逻辑，在送显前映射 iReader EPDC 刷新模式：
     - full / flash → 98 (FULL)
     - partial / UI → 99 (DEFAULT)
     - 非滚动 fast → 135268 (FAST)
     - 滚动/拖动中的 fast → 69732 (TOP_SPEED)
     - a2 → 69732 (TOP_SPEED)

## 用户菜单

```
工具（Tools）
└── iReader Kit（掌阅工具箱）
    ├── 封面同步
    │   ├── 启用锁屏封面同步
    │   ├── 立即同步到锁屏
    │   └── 恢复系统默认锁屏
    ├── 刷新动画
    │   ├── 启用刷新动画
    │   └── 翻页动画速度（慢 / 标准 / 快）
    └── 原生刷新适配
        ├── 启用原生墨水屏刷新适配
        └── 立即全刷一次
```

测试动效、测试刷新模式、查看状态、重置 EPDC 检测、关于封面同步等开发诊断项默认隐藏。排查时可在 `settings.reader.lua` 中加入：

```lua
["kit_show_diagnostics"] = true,
```

## 设置项

- `kit_cover_sync`：封面同步开关（默认开启）
- `kit_refresh_anim`：刷新动画开关（默认开启）
- `kit_refresh_speed`：刷新动画速度（`slow` / `standard` / `fast`）
- `kit_native_refresh`：原生刷新适配开关（默认开启）
- `kit_show_diagnostics`：隐藏诊断菜单开关（默认关闭）

## 安装

- **Release 安装**：从 [Releases](https://github.com/dro-sauce/ireader-kit.koplugin/releases) 下载 `ireader-kit.koplugin-v<版本>.zip`，解压后把整个 `ireader-kit.koplugin` 目录放到 KOReader 的 `plugins/` 目录（Android 通常为 `/sdcard/koreader/plugins/`），重启 KOReader。
- **源码安装**：仓库根目录就是插件目录内容，将其放入 `plugins/ireader-kit.koplugin/` 即可（例如 `git clone https://github.com/dro-sauce/ireader-kit.koplugin.git plugins/ireader-kit.koplugin`）。
- **卸载**：删除 `plugins/ireader-kit.koplugin/` 并重启 KOReader。

## 兼容性

- 支持 Android 版 KOReader
- 已在 iReader Air 3 Pro / SmartOS 4.1.0.214.0（`/dev/pix_fmt = 0x600`）上测试
- 其他 iReader 机型及非 `0x600` 波形未验证
- 刷新动画和原生刷新适配依赖 `android.eink.EPDCDevice`；EPDC 不可用时自动回退
- 封面同步读写本地封面文件和 `/data/zhangyue/logo`，并向系统 UI 发送壁纸更新广播

## 测试

需要本机有 `luajit` 与 `bash`：

```bash
./scripts/test.sh
```

## 开发部署（需要 ADB）

设备序列号通过参数或环境变量 `KOREADER_DEVICE` 传入；未指定时仅当恰好连接一台已授权设备才自动选择：

```bash
./scripts/deploy.sh <设备序列号>
# 或
KOREADER_DEVICE=<设备序列号> ./scripts/deploy.sh
```

部署脚本只操作 `ireader-kit.koplugin` 自身目录及临时暂存/备份目录：先上传并校验暂存目录，再切换目标目录，失败自动恢复旧版本。

## License

本项目基于 [GNU Affero General Public License v3.0 or later](LICENSE) 发布。  
Copyright (C) 2026 [dro-sauce](https://github.com/dro-sauce)。
