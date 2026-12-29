# v0.1.2 · 2026-12-17

## 更新亮点（v0.1.2）

### 1. GIF 显示画质全面升级
- **告别“黑块/丢细节”**：默认「智能网点」模式采用 **32×32 蓝噪有序抖动 + 锐化 + 色度感知对比度**，浅粉、浅灰、纹理与阴影都能在墨水屏上细腻还原，同时保持纯白背景干净无杂点、静止区域零闪烁。
- **物理分辨率 1:1 直出**：直接按屏幕物理像素（如 Libra Colour `1264×1680`）解码渲染，消除二次缩放导致的锯齿与摩尔纹；支持小尺寸动图最高 6× 放大、缩小抗锯齿与透明边缘平滑混合。
- **修复短循环动图卡死**：双帧短延迟动图不再因降帧率被吞掉第 2 帧；单帧静态图自动以高清 `GL16` 显示。

### 2. 新增 3 种 GIF 显示效果切换
在「牛马设置 → GIF 动图」中可随时切换：
- **智能网点**（默认）：`A2` 极速刷新 + 蓝噪抖动，兼顾流畅度与灰阶层次。
- **高清彩色 / 高清灰阶**：使用 `GL16` 细腻刷新；彩色墨水屏设备（如 Kobo Libra Colour / Clara Colour）自动开启彩色增强输出，黑白设备输出 16 阶纯正灰度。
- **锐利黑白**：`A2` 极速刷新 + 锐化高对比二值阈值，适合纯黑白线条漫画与文字动图。

### 3. 显著改善掉帧与残影
- **MediaTek 机型直调 `HWTCON` 内核接口**：省去每帧启动 `fbink` 子进程的开销，并依据硬件实测波形周期匹配步调，解决高帧率碰撞导致的大幅掉帧与卡顿。
- **帧间最小脏区局刷**：仅刷新前后两帧真正发生变化的矩形区域，减少像素拷贝与 EPDC 刷新面积，静止背景更稳、残影更少。

### 4. 全系列 Kobo 自动适配
- 自动读取设备平台（`MTK` / `Sunxi` / `NXP`）、彩色面板与 32bpp `RGBA/BGRA` 像素序，自动匹配不同 Kobo 机型的最优刷新上限与波形策略，并在设置页顶部显示当前识别的设备名称。

---

## 下载与安装说明
- **KOReader 用户**：下载 `inkbuddy.koplugin.zip`，解压后将 `inkbuddy.koplugin` 放入 `.adds/koreader/plugins/` 目录并重启 KOReader（若正在运行 InkBuddy，请先退出后再重新打开）。
- **NickelMenu 用户**：下载 `KoboRoot.tgz`，放入设备 `.kobo/` 目录后安全弹出重启即可完成覆盖更新。

# v0.1.1 · 2026-12-17

# InkBuddy v0.1.1

本次更新重点带来**多机型自适应渲染**、**牛马模式自定义 GIF 动图**与**手机扫码局域网上传**，并彻底修复了 **KOReader 插件无触控响应**、**Kobo MTK 机型热重启掉 NickelMenu / 蓝牙失效** 以及 **USBMS 占用无法卸载** 等关键问题。

## ✨ 新功能与改进

- **多机型自适应渲染与触控**：启动时自动读取 `/dev/fb0` 的分辨率、色深、行宽及触控方向参数，按实际物理分辨率直接栅格化输出（兼容 Kobo Nia `758×1024` 8bpp、Kobo Libra Colour `1264×1680` 32bpp RGBA 等机型）。
- **牛马模式重构 & 自定义 GIF 动图**：支持将 `.gif` 放入 `/mnt/onboard/.adds/alpine/gifs/`，自动转换为高对比 1-bit 黑白帧并按机型能力匹配局刷上限（Kobo Nia 5 fps / Libra Colour 12 fps / 其余机型 4 fps），每 60 帧自动 GC16 清残影；同时支持倒计时与实时日薪主视图切换、暗语防窥全屏健康提醒。
- **手机扫码局域网传输**：内置轻量级 HTTP 服务（端口 `18080`），在「牛马设置 → 手机传输」扫码即可用手机直接上传 `.gif`（最大 12 MB，自动选中）或输入中文标题与说明添加自定义提醒。

## 🐛 问题修复

- **修复 KOReader 插件启动后无触控响应**：启动 InkBuddy 前主动释放 KOReader 对 evdev 输入设备的 `EVIOCGRAB` 独占锁，退出后清空事件缓冲并恢复接管。
- **修复 Kobo MTK 机型热重启掉菜单、蓝牙失效与 USBMS 占用**：
  - 退出重启 Nickel 前等待 NickelMenu 的 `libnm.so.failsafe` 保护窗口结束，避免误触发 failsafe 导致菜单消失；
  - 对 MTK 无线芯片通过 `/dev/wmtWifi` 温和关闭射频，不再强行卸载 `wlan_drv_gen4m` 内核模块；
  - 随 `KoboRoot.tgz` 内置 `libkobo-wmt-handoff-v2.so` 与 `mtk-bt-rebind.sh`，实现退出返回 Nickel 时的 WMT / 蓝牙安全热交接；
  - 将 `libkobo-wmt-handoff-v2.so` 复制到 `/tmp/` 加载并清理重复的 `LD_PRELOAD` 路径，避免长期占用 `/mnt/onboard` 导致 KOReader 的 USB 大容量存储（USBMS）无法正常卸载挂载。

## 📦 附件说明与安装方式

前提：设备已安装 **KOReader**（默认路径 `/mnt/onboard/.adds/koreader`，用于提供 `fbink` 与 Noto CJK 字体）。

- **`inkbuddy.koplugin.zip`（推荐，KOReader 插件直装）**：解压出 `inkbuddy.koplugin` 文件夹放入 `.adds/koreader/plugins/`，重启 KOReader 后在「工具 → InkBuddy 墨捏牛」启动（无需重启设备）。
- **`KoboRoot.tgz`（原生系统 NickelMenu 一键包）**：不要解压，直接放入设备 `.kobo/KoboRoot.tgz` 后安全弹出并重启即可完成安装/升级（内置 MTK 热交接组件，保留原有配置与统计数据）。

## 🔐 文件校验（SHA-256）

| 文件名 | 大小 | SHA-256 |
| --- | --- | --- |
| `inkbuddy.koplugin.zip` | 1,316,700 bytes | `ef8a0cb8dde49e888627b7b095872d69b747d8809239917a5151c3d41ac41def` |
| `KoboRoot.tgz` | 1,318,739 bytes | `19318710af98b218ee4462bd1b6b2e63b78c7a87b12783cb8b7bfd0b15515795` |

# v0.1.0 · 2026-12-01

## InkBuddy · 墨捏牛 v0.1.0

专为 **Kobo 墨水屏阅读器**（默认适配 `758×1024`，已在 Kobo Nia 实机验证）打造的纯 Rust 桌面天气看板、极简时钟与趣味「牛马模式」木鱼桌宠伴侣。

---

### ✨ 核心功能

- **墨水屏高对比天气看板**
  - 实时气温、体感温度、湿度、风速、降水概率、UV 指数、日出/日落与电量显示
  - 24 小时平滑贝塞尔气温趋势图与降水概率柱状图 + 5 日天气预报
  - 支持 **IP 自动定位**、热门城市快捷切换、207 KB 本地中国省市县拼音检索与全球搜索（内置 QWERTY 触控虚拟键盘）
- **桌面时钟 & 「牛马模式」**
  - 支持「下班倒计时 / 进度条（含四分刻度）」与「今日已赚实时日薪」主视图一键切换
  - **木鱼互动桌宠**：内置「牛马」「小猫」「水豚」3 种独立矢量桌宠，支持手动连敲（`×N` 连击气泡）与定时自动敲击，自定义词条与累计统计
  - **健康与下班提醒**：支持提肛（含 10 点打卡）、起来走走、喝水、护眼远眺、下班庆祝战报，以及「暗语防社死」全屏/横幅提醒
- **E-Ink 专属性能与续航优化**
  - Framebuffer 自适应 **8bpp / 16bpp / 32bpp** 与横竖屏，支持按需动态休眠与 `DU` / `GL16` / `GC16` 分级局刷
  - 配置/缓存/统计采用原子写盘与节流落盘，保护设备闪存寿命

---

### 📦 安装包说明（按需二选一）

| 发行包 | 适用场景 | 启动入口 | 是否重启设备 |
| --- | --- | --- | --- |
| **`inkbuddy.koplugin.zip`**（推荐） | 已安装 **KOReader**，阅读中随时切出看天气/敲木鱼 | KOReader「工具 → InkBuddy 墨捏牛」 | 仅重启 KOReader（免重启设备） |
| **`KoboRoot.tgz`** | 习惯从 **Nickel** 原生主界面打开 | NickelMenu「InkBuddy 墨捏牛」 | 需要 |

#### 方式一：KOReader 插件直装（`inkbuddy.koplugin.zip`）
1. 下载 `inkbuddy.koplugin.zip`（已内置 `bin/inkbuddy` 可执行文件）。
2. 解压到设备 `.adds/koreader/plugins/`，确保目录为 `.adds/koreader/plugins/inkbuddy.koplugin/`（内含 `_meta.lua`、`main.lua`、`bin/inkbuddy`）。
3. 重启 KOReader 后在顶部菜单「**工具 → InkBuddy 墨捏牛**」打开；退出时无缝回到当前书页（不中断 KOReader Wi-Fi）。

#### 方式二：原生 NickelMenu 安装（`KoboRoot.tgz`）
1. 确保设备已安装 **KOReader**（提供 `fbink` 与中文字体）及 **NickelMenu**。
2. 下载 `KoboRoot.tgz`（**不要在电脑上解压**），放入设备根目录下的 `.kobo/KoboRoot.tgz`。
3. 安全弹出设备，Kobo 自动重启完成安装，主界面 NickelMenu 会出现「`InkBuddy 墨捏牛`」入口。

---

### 🔐 文件校验（SHA256）

```text
0D423A4EB713214DD3EC292BB420A3B87C7F10AE2C15992419BD3378F73169CA  inkbuddy.koplugin.zip
2A265B00A530BFBDF8F47C932716C00D5D160FBABEE551C2C7712F06D81A7402  KoboRoot.tgz
```
