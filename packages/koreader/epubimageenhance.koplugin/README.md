# EPUB Image Enhance（epubimageenhance.koplugin）

[![GitHub Release](https://img.shields.io/github/v/release/Exhen/EpubImageEnhance.koplugin)](https://github.com/Exhen/EpubImageEnhance.koplugin/releases)
[![Lua](https://img.shields.io/badge/Lua-%232C2D72.svg?logo=lua&logoColor=white)](#)

面向 [KOReader](https://koreader.rocks) 的漫画 / 图画类 **EPUB（CRE）** 插件：按页做图像增强，不整书重编码。

适用于网漫、扫描漫画等以整页 `<img>` 为主的 EPUB；对纯文字书一般无需开启。

当前版本见 [`_version.lua`](_version.lua)。

## 功能

### 图像色调（底栏「图片」图标）

| 选项 | 说明 |
|------|------|
| **Img Enhance** | 总开关 |
| **Apply to** | **this book**（仅本书）/ **all books**（全部书默认生效） |
| **Img Gamma** | 伽马 |
| **Img Contrast** | 对比度 |
| **White bleach** | 白色漂白（提亮纸白） |
| **Black deepen** | 黑字加深（压暗近黑） |
| **Saturation** | 饱和度（仅彩色屏） |
| **Derainbow** | 去彩虹纹（仅彩色屏，Native） |
| **Fit page img** | 等比例适配页面宽或高（contain，不拉伸） |

### Derainbow

- 与 [derainbowify.koplugin](https://github.com/Euphoriyy/derainbowify.koplugin) **相同引擎**：PFFFT + `color_detect` + `moire_filter`
- 在 CRE 页缓冲上原地处理；`Document.hintPage` 预渲染
- **弱 / 中 / 强** 三档（方案 2）：调 strength + 对角掩膜宽度；**三档同一次 FFT，性能相同**
  - 弱：接近 derainbowify 默认
  - 中：略加强衰减并略放宽掩膜（默认）
  - 强：满强度 + 更宽角度 / 更低频率门槛

### 更新

阅读界面：`顶部菜单 → 工具（扳手图标）→ EPUB Image Enhance → Check for updates`

- **Check for updates**：检查 [GitHub Releases](https://github.com/Exhen/EpubImageEnhance.koplugin/releases/latest)
- **Auto-update**：打开书后联网时自动检查并安装
- 安装前会备份到 `epubimageenhance.koplugin.previous`，完成后需**重启 KOReader**

## 安装

1. 从 [Releases](https://github.com/Exhen/EpubImageEnhance.koplugin/releases) 下载最新包  
2. 解压得到 `epubimageenhance.koplugin` 目录  
3. 放入设备的 `koreader/plugins/`  
4. 重启 KOReader  
5. 打开漫画 EPUB，在底栏找到自定义「图片」图标进行调节  

也可克隆本仓库后，将整个目录软链 / 复制到 `plugins/epubimageenhance.koplugin`。

## 使用建议

1. 打开目标 EPUB，打开 **Img Enhance**  
2. 按需调节伽马 / 对比度 / 漂白 / 加深  
3. 彩色墨水屏可再开饱和度、Derainbow  
4. 需要一图铺满可视区域时打开 **Fit page img**（等比例，不变形）  
5. 希望以后每本书自动套用同一套参数：将 **Apply to** 设为 **all books**  

## 作用范围说明

| Apply to | 行为 |
|----------|------|
| **this book** | 设置写入当前书 sidecar，只影响本书 |
| **all books** | 写入全局默认；之后打开的 CRE/EPUB 都会套用 |

## 兼容性

- 文档引擎：**CREngine（EPUB/CRE）**；不处理 CBZ/PDF 那套整页渲染路径  
- Derainbow / 饱和度：需要 `Device:hasColorScreen()`（如 Kaleido 彩色墨水屏、桌面 SDL 等）  
- 快速翻页时会暂时跳过增强，停翻约 0.25s 后再应用（Derainbow 仅在 settle 时运行）

## 项目结构

```
epubimageenhance.koplugin/
├── _meta.lua          # 插件元数据
├── _version.lua       # 版本号（须与 Release tag 一致）
├── main.lua           # 底栏选项、绘制钩子、作用域、菜单
├── pipeline.lua       # 色调 LUT / 饱和度
├── derainbow.lua      # 去彩虹（Native）
├── nativebridge.lua   # Lua <-> Native FFI 桥接（按设备自动加载）
├── native/            # C 源码与构建脚本
├── libs/              # 编译产物（按 koxtoolchain 设备名分子目录）
├── updater.lua        # GitHub Release 检查与安装
├── debuglog.lua       # 可选调试日志
├── icons/             # 底栏图标
└── styletweaks/       # 可选 CSS 参考
```

## 发布 Release（维护者）

1. 更新 `_version.lua`（例如 `"0.1.1"`）  
2. 编译并打包（含全部设备 native 库）：`./scripts/build_release.sh`  
3. 推送代码并在 GitHub 创建 Release，tag 使用 `v0.1.1`（与版本号对应）  
4. 上传 `dist/epubimageenhance.koplugin-v0.1.1.zip` 作为 asset；若无 asset，更新器会回退使用 source zipball  

## Native 编译（koxtoolchain）

1. 从 [koxtoolchain releases](https://github.com/koreader/koxtoolchain/releases) 下载并解压工具链  
2. 设置环境变量：`export KOXTC=/path/to/koxtoolchain-YYYY.MM/toolchains`  
3. 单设备编译：`./native/build_koxtoolchain.sh kindlehf`  
4. 全量编译：`./native/build_all_koxtoolchain.sh`  
5. 产物输出到 `libs/<device>/`：
   - `libepubimageenhance.so` — 色调 pipeline
   - `color_detect.so` + `moire_filter.so` — derainbowify 同款去彩虹（PFFFT）
6. 桌面调试：`make -C native`，产物在 `libs/desktop/`

运行时按 `Device:otaModel()` 自动选择 `libs/<device>/` 目录。

## 致谢

- **Derainbow** 实现来自 [derainbowify.koplugin](https://github.com/Euphoriyy/derainbowify.koplugin)（PFFFT 后端）
- 色调 pipeline 参考 [Kindle Comic Converter (KCC)](https://github.com/ciromattia/kcc)
- KOReader 与 CREngine 社区  

## License

未另行声明时，以仓库内 LICENSE 为准；若尚未添加许可证文件，使用前请与作者确认。
