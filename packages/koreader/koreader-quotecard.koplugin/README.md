# 书摘卡 · KOReader 插件

把书里划选的一段话，做成一张能存的**书摘卡**图片。

> **这个插件是 AI 写的。** 版式、Lua 代码、这份 README 都是 AI（DeepSeek 模型跑在 DSH 里）写的，
> 提需求和看效果的才是人。它是个人的自用小工具，不是要长期维护的开源项目：
> **除非哪天在真机上坏掉了，不会专门更新功能，也大概率不会回 issue 和 PR。**
> 想要什么改动，直接 fork 自己改更省事。

![三种样式](screenshots/A.png)

KOReader 自带的「导出高亮」出来是纯文本，网上那些书摘插件排版也比较随意。这个插件专注一件事：
**排得好看**——书名眉标、章节标签、装饰引号、出处底签、页码，按 1080×1440 的版式算好坐标，
再用 KOReader 自己的截图功能出 PNG，所以不挑设备、不额外装字体渲染库。

## 三种样式

| A 素页 | B 暗夜 | C 书页 |
| --- | --- | --- |
| ![A](screenshots/A.png) | ![B](screenshots/B.png) | ![C](screenshots/C.png) |
| 米白纸感 · 左对齐 | 深底暗金 · 居中 | 书页米黄 · 上下双线 |

真机（6 寸墨水屏 1072×1448）上出的卡：

![真机](screenshots/device.jpg)

## 安装

**最快的方式**：到 [Releases](https://github.com/Stream-L/koreader-quotecard/releases) 下载
`quotecard.koplugin.zip`，解压出来的 `quotecard.koplugin` 文件夹直接放进设备的 `plugins/` 目录：

- Android：`/sdcard/koreader/plugins/`
- Kobo / Kindle / PocketBook：`koreader/plugins/`

**或者**手动拷仓库里的 `quotecard.koplugin/` 文件夹，效果一样。

放好后重启 KOReader，打开一本书，长按划选一段文字，松手后菜单里会多出一个 **书摘卡**。

## 用法

**推荐**：正文里长按拖选一段 → 松手 → 点 **书摘卡** → 出卡，存到 `koreader/cards/`。

也可以从菜单走：**工具 → 书摘卡 → 做一张卡片…** → 在批注列表里点一条。

出卡后会弹一个对话框，可以「查看」这张图或者「删除」。

### 设置（工具 → 书摘卡）

| 项目 | 说明 |
| --- | --- |
| 卡片样式 | `A 素页` / `B 暗夜` / `C 引号` 三选一 |
| 显示元素 | 五个开关：书名眉标、章节标签、装饰引号、出处底签、页码 |
| 字体 | 默认跟正文一样；可以从设备上的字体里选，也可以直接挑一个 `.ttf/.otf/.ttc` |
| 保存位置 | 默认 `koreader/cards/`，可以换目录 |

想要 `A 素页` 那种宋体质感，把 `NotoSerifSC-Regular.otf` 之类的字体丢进
`koreader/fonts/`，再在「字体」里选它就行。

## 关于墨水屏

`Screen:shot()` 截的是 framebuffer，而墨水屏是 8bpp 灰阶，所以：

- 在墨水屏上卡片是**黑白灰**的：`A 素页` 的米白会折成浅灰，`B 暗夜` 会折成深底浅字；
- 彩色屏（手机/平板）上跑，才是上面那三张彩色稿。

插件按主题色的亮度折算灰阶（`blitbuffer.Color8`），深色主题不会变成一张白卡。
装饰引号在墨水屏上太细会糊，所以字号和浓度都比预览稿重一些。

## 字号是怎么定的

不是固定档位，而是**按可用面积反推 + 二分查找**：

1. 字少（≤24 字）允许放大到 1.9 倍、≤40 字允许 1.5 倍，其余最多 1 倍；
2. 在 `[32, 上限]` 之间二分，找「高度放得下、行数不超 12」的最大字号；
3. 再往下退最多 15%，避开中文断行常见的**孤行**（最后一行只剩一两个字）；
4. 连 32px 都放不下时，截到 12 行，末行最后一个字换成 `…`。

粗略估计是 `s ≈ sqrt(可用宽 × 可用高 / (字数 × 行距))`（汉字近似方块），二分从实测结果收敛。
`textFit` 这类库用的也是二分拟合的思路。

## 它怎么画出来的

```
layout.lua    版式引擎：断行（含避头尾）、字号拟合、每个块的坐标。纯 Lua，零依赖
cardview.lua  按坐标摆 TextWidget / 画矩形，铺满一屏
main.lua      菜单、划选菜单按钮、批注列表、截图、保存
                    ↓
              Screen:shot()   KOReader 自带的截图，直接吐 PNG
```

没有自己写字体排版和 PNG 编码：字形、字宽、截图都用 KOReader 现成的
`Font` / `TextWidget` / `Screen:shot`，所以设备上能用的字体它都能用。

## 本地开发（不用设备）

`layout.lua` 是纯 Lua、零依赖，所以可以在电脑上直接跑：

```powershell
# 渲染预览图：坐标直接取自 layout.lua，等于插件真正画出来的样子
python cardlab\preview.py --theme A
python cardlab\preview.py --theme A --mono     # 灰阶版，墨水屏截图就长这样
python cardlab\preview.py --theme B --quote "随便换一段话试试"

# 版式单测：不超宽、不超行、不压底签、孤行、截断、组件开关
python cardlab\test_layout.py
```

`cardlab/demo.html` 是一个单文件离线演示页，左边改文案/样式/组件开关，右边实时出图，
可以导出 PNG，改版式时用它最快。

## 已知的坑（改代码时别踩回去）

1. **`Font:getFace(font, size)` 内部还会乘一次 `Screen:scaleBySize`**（高 DPI 设备上 1.79 倍）。
   版式算的是真实像素，所以要先把这层除回去，否则字大一圈、整张卡溢出屏幕。
2. **`Screen:shot()` 在 Android 上常常不返值**，写完文件就返回 `nil`，
   判断成功与否要看 `util.pathExists(filename)`。
3. **gettext 的 `_` 不能当循环变量**：写了 `for _, item in ipairs(...)` 之后再调 `_("...")`，
   会变成 `attempt to call local '_' (a number value)` 并把 KOReader 崩掉。
4. 划选菜单的按钮用 `self.ui.highlight:addToHighlightDialog(key, fn)` 挂；
   单字长按走的是词典弹窗，要**拖选一段**才会出现这个两列菜单。

## 许可

MIT，见 [LICENSE](LICENSE)。
