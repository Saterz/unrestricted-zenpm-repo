# HiPDA 论坛下载（hipda.koplugin）

KOReader 插件：登录 HiPDA（4D4Y）论坛，把**我的收藏帖**或**指定板块的帖子**批量下载为**排版精美的 EPUB**，专门为各类墨水屏（Kindle / Kobo / PocketBook / 文石 / 汉王等）优化。

参考实现：[asuplive/HiPDA-Eink](https://github.com/asuplive/HiPDA-Eink)（Android 客户端）的接口与解析逻辑。

---

## 一、安装

1. 下载 `hipda.koplugin.zip`。
2. 解压后得到 `hipda.koplugin` 文件夹，整体放入 KOReader 的插件目录：
   - Kindle / Kobo：`koreader/plugins/hipda.koplugin`
   - Android 版 KOReader：`Android/data/org.koreader.launcher/files/koreader/plugins/hipda.koplugin`
3. 重启 KOReader。
4. 打开任意书籍 → 顶部菜单 → **工具（Tools）→ HiPDA 论坛下载**。

> 插件全部为纯 Lua 实现（HTTP、HTML 解析、GBK 转码、EPUB 打包、MD5 均自带），
> 不依赖 lua-socket 之外的第三方库；有 iconv 时自动使用 iconv 转码，没有则用内置 GBK 码表。

---

## 二、首次使用

1. 进入 **账号 → 登录**，输入论坛用户名与密码（密码本地 MD5 后提交，与 Discuz 默认行为一致）。
2. 登录成功后，菜单顶部与「账号」子菜单会显示当前用户名（例如：账号：alpha）。
3. 若站点开启图形验证码 / Cloudflare 人机验证，自动登录会失败，此时改用：
   **账号 → 导入 Cookie**，在电脑浏览器登录论坛后，把整条 Cookie 复制粘贴进来。
4. 若默认服务器访问不了，可在 **账号 → 站点地址** 中改成自己的镜像（默认 `https://www.4d4y.com`）。

---

## 三、下载收藏帖

**菜单 → 我的收藏**

| 操作 | 说明 |
| --- | --- |
| 浏览收藏列表 | 分页列出全部收藏帖（标题 / 板块 / 楼层数），点按单篇即可下载 |
| 下载本页全部 | 把当前页的收藏逐篇导出 |
| 下载全部收藏 | 按「批量下载上限」设置批量导出（默认最多 20 篇，可选 5/10/20/50/100/不限） |

---

## 四、下载板块帖子

1. **菜单 → 选择板块**：从内置板块表勾选需要的板块（可多选），勾选结果用于「板块」菜单快捷入口。
2. **菜单 → 板块 → 选择要下载的板块**：进入板块帖子列表（标题 / 作者 / 回复数 / 楼层页数）。
3. 单篇点按下载，或用「下载本页全部」「下载整个板块（按上限）」批量导出。

> 板块列表抓取的页数由 **设置 → 板块帖子列表抓取页数** 决定（前 1/2/3/5/10 页，或全部最多 30 页）。

---

## 五、下载设置（菜单 → 下载设置）

| 设置项 | 可选值 | 默认 |
| --- | --- | --- |
| 每帖楼层页数 | 前 1 / 2 / 3 / 5 / 10 / 20 / 50 页、自定义页数、**全部帖子页面** | **前 3 页** |
| 板块帖子列表抓取页数 | 前 1 / 2 / 3 / 5 / 10 页、全部（最多 30 页） | 前 1 页 |
| 下载正文图片 | 开 / 关 | 开 |
| 下载发帖人头像 | 开 / 关 | 关 |
| 批量下载上限 | 5 / 10 / 20 / 50 / 100 / 不限 | 20 篇 |
| 修改下载目录 | 自定义（默认书库根目录下 `HiPDA`） | 书库/HiPDA |

- **每帖楼层页数**就是「这一帖下载第几页到第几页」：选「前 3 页」只抓 1~3 楼页；选「全部帖子页面」会把该帖所有楼层页都抓下来。
- 安全上限：单帖最多 500 个楼层页、单帖图片最多 600 张、头像最多 200 个、单张图片 6MB，
  防止超大帖把设备拖死。

### 显示内容（菜单 → 显示内容）

控制 EPUB 中每层楼是否显示这些信息，全部可独立开关：

| 开关 | 默认 | 说明 |
| --- | --- | --- |
| 显示 UID | 开 | 发帖人 UID |
| 显示积分 | 开 | 发帖人积分 |
| 显示发帖数 | 开 | 发帖人帖子数量 |
| 显示注册时间 | 开 | 发帖人注册日期 |
| 显示个性签名 | 开 | 楼层底部的签名区 |

头像单独由「下载发帖人头像」控制：关闭时不下载也不显示。

「显示内容」里还有一个子菜单 **「排版样式」**（1.0.11 新增），控制字体、字号、行距、缩进、对齐、楼层分隔线共 12 项，详见下面「六、EPUB 排版」。

---

## 六、EPUB 排版

排版是**可配置**的：菜单 →「显示内容」→「排版样式」。12 项均可单独设置，生成 EPUB 时写进 `style.css`；不改设置则用下表默认值（默认正文字号自 1.0.11 起为 112%）。

| 设置项 | 选项（加粗为默认） | 作用位置 |
| --- | --- | --- |
| 正文字体 | **跟随阅读器** / 设备字体列表前 20 个（中文族名优先，需先点「扫描设备字体…」） | `html, body` 的 `font-family` |
| 正文字号 | 小 90% / 标准 100% / **大 112%** / 更大 125% / 特大 140% | `body { font-size }` |
| 标题字号 | 1.25em / 1.42em / **1.50em** / 1.70em | `h1.book-title` 及章标题 |
| 标题字体 | **跟随正文** / 单独选择设备字体 | 标题 `font-family` |
| 标题样式 | **加粗** / 常规 / 加粗+居中 | `h1,h2,h3` |
| 发帖人字体 | **跟随正文** / 单独选择设备字体 | `span.author`、`p.author-info` |
| 发帖人样式 | **加粗** / 常规 / 加粗+斜体 | `span.author` |
| 发帖人信息色 | **深灰 #333** / 黑色 #000 / 中灰 #555 | `p.author-info` |
| 行距 | 紧凑 1.45 / **标准 1.62** / 宽松 1.85 | `html, body { line-height }` |
| 段首缩进 | 无 / **2em** | `p.tx { text-indent }` |
| 正文对齐 | **两端对齐** / 左对齐 | `body { text-align }` |
| 卡片边框 | **显示**（1px 纯黑描边 + 8px 圆角）/ 隐藏 | `div.post { border }`；隐藏后卡片仍靠 padding + 留白隔离 |

「跟随阅读器」表示 CSS 里不写 `font-family`，由 KOReader 自己的字体设置决定。字号全部用相对单位（%/em），所以在阅读器里整体放大缩小时排版比例不变。

> 字体列表默认是空的（只有「跟随阅读器」）：设备字体要在「排版样式」里点一次 **「扫描设备字体…」** 才会被列出来，扫描结果本次运行内缓存复用（v1.0.12 起改为懒加载，避免建菜单时同步扫描字体导致 Android 闪退）。

生成的 EPUB 还针对墨水屏做了这些固定处理：

- **封面页**：书名（帖子标题）、板块、楼主、楼层数、来源与导出时间，纯黑白细线框，无灰底。
- **正文分章**：每 40 楼一章（`1-40 楼`、`41-80 楼`…），目录可跳转，长帖不会卡顿。
- **每楼独立卡片**（v1.0.13 起）：整层楼包在一张 `div.post` 卡片里——1px 纯黑描边、8px 圆角、四周留白，卡片之间靠 1.15em 外边距隔离，不再用楼层分割线；白底黑字、无阴影、无渐变、无半透明。
- **楼层信息行**：`[头像] [楼层徽标] 作者 [UID 123456] 时间` 同一行，字号 0.82em、纯黑；信息条下方一条 1px 点线，把「谁 / 什么时候发」与正文分组隔开（UID 受「显示 UID」开关控制）。
- **右下角线条图标**：每张卡片末尾一个 36×28 透明底黑白线稿图标（`OEBPS/images/mark.png`，随书打包并在 manifest 登记），右对齐、宽 0.95em，作为楼层卡片的收尾标记。
- **作者资料行**：`帖子 890 · 积分 4567 · 注册 2005-1-1`，按开关拼装（UID 已上移到楼层信息行），#333 小字。
- **正文**：字体/字号/行距/缩进/对齐按「排版样式」设置生效（默认跟随阅读器、112%、行高 1.62、段首 2em、两端对齐），段间距固定 0.55em；引用块左侧竖线+缩进；代码块等宽字体+细边框。
- **图片**：行内显示并居中（不是块级，避免墨水瓶上偏移）、`max-width: 100%` 不超栏宽、图片单独包在段落里不参与首行缩进，避免"整体偏右/右侧溢出页边距"。
- **头像**：小尺寸行内图（2.6em），不参与居中放大。
- **签名**：细上边框 + 灰色小字，与正文视觉分离。
- **引用块**：左侧 1px 纯黑竖线 + 1em 缩进，引用内文字不首行缩进。
- 无彩色、无渐变、无阴影，兼容 Kindle/Kobo 的 MOBI/KEPUB 转换与各墨水屏阅读器。

---

## 七、文件与目录

```
hipda.koplugin/
├── main.lua            # 插件入口、菜单、登录、批量下载调度
├── _meta.lua           # 插件元信息
└── lib/
    ├── http.lua        # 极简 HTTP 客户端（Cookie 管理、重定向、GBK 解码）
    ├── html.lua        # 轻量 HTML 解析（DOM 树、class/id 选择）
    ├── discuz.lua      # Discuz 页面解析（登录、收藏、板块、楼层、作者信息）
    ├── downloader.lua  # 抓帖、图片/头像登记、EPUB 导出
    ├── epub.lua        # EPUB 3 打包与墨水屏排版样式
    ├── gbk.lua         # GBK/GB18030 与 UTF-8 互转（iconv 优先，内置码表兜底）
    ├── gbk_table.lua   # 内置 GBK 码表
    ├── md5.lua         # 登录密码 MD5
    └── util.lua        # 路径、文件名、字符串工具
```

导出的 EPUB 文件名统一为 **ASCII 安全名** `hipda-<帖子 tid>.epub`（v1.0.15 起），
同一目录下重名自动追加 `-2`、`-3`，不会覆盖已有文件；帖子标题仍完整写在 EPUB 的书名、封面和目录里。

---

## 八、常见问题

**1. 提示「Cloudflare 人机验证」或「HTTP 403」**
站点风控拦截了非浏览器请求。请先用电脑浏览器登录论坛，再走 **账号 → 导入 Cookie**；
若长期 403，可在 **账号 → 站点地址** 换成可访问的镜像域名。

**2. 提示「站点要求验证码」**
Discuz 开启了登录验证码，自动登录不可用，同样改用「导入 Cookie」。

**3. 登录成功但用户名显示为空**
插件会在进入时后台补拉一次账号信息；也可手动点 **账号 → 刷新账号信息**。

**4. 收藏/板块列表是空的**
确认 Cookie 未过期（重新导入），并检查「服务器地址」是否正确。

**5. 图片没下载下来**
图片 Host 与论坛域名不同（`img02.4d4y.com` 等），若被拦截会跳过该图但正文照常生成；
可在 **下载设置 → 下载正文图片** 关闭图片，只保留文字。

**6. 生成的 EPUB 在哪里**
默认在书库根目录的 `HiPDA` 文件夹，可直接在 KOReader 文件浏览器里打开；
路径可在 **下载设置 → 修改下载目录** 更改。

---

## 九、已知限制

- 需论坛账号才能下载收藏；公开板块可不登录浏览，但楼层作者信息可能不完整。
- 论坛若改版 HTML 结构，解析规则需同步更新。
- 附件下载（zip/rar/ebook 等）不在范围内，只下载正文中的图片。
- 站点开启登录验证码时无法自动登录，只能导入 Cookie。

---

## 十、更新日志

### 1.0.15（2026-11-30）修 Kindle 上「下载失败：无法创建文件：KO1.epub.part: No such file or directory」

**报错长这样**：弹窗提示「下载失败：无法创建文件：`/mnt/us/耳鼻喉电子书/HIPDA/KO1.epub.part: No such file or directory`」。
看着像文件名非法，其实**根因是目录压根没建成**：`util.makePath()` 旧实现无论 `lfs.mkdir` 成功失败都 `return true`，
上层以为目录好了就往下写文件，真正的失败被推迟到 `io.open(.part)`，于是 `ENOENT` 被包装成「无法创建文件」。
Kindle 的 `/mnt/us` 是 FAT 分区，中文目录名、只读挂载、路径不存在等情况都可能让 `mkdir` 直接失败。

- **目录创建不再静默失败**：`util.makePath()` 改为返回 `ok, failedPath, reason`，逐级 `mkdir` 后**再用 `dirExists` 回读确认目录真实存在**；任何一层没建出来立即返回失败的那一层路径（v1.0.15）。
- **写盘前先验目录**：`Epub:write()` 落笔前先确认目标目录存在且是目录，不成立就先建；仍失败则返回 **「无法创建目录：<路径>」**，不再把目录问题伪装成写文件失败。`newZip` 失败的错误文案也补上了具体路径与系统原因。
- **自定义目录不可用自动兜底**：`downloader.ensureOutputDir()` 在导出前校验输出目录（含板块子目录）；建不出来就自动改存到 `DataStorage:getDataDir().."/hipda"`（Android/Kindle 上 KOReader 自己的数据目录，一定可写），并在进度里明说「输出目录不可用：X，已改为保存到 Y」，完成时再提示一次实际落盘位置。兜底目录也建不出来时，报错会同时给出两个路径和卡住的那一层。
- **可写性探针（不只查「存在」）**：光看目录存在不够——Kindle 上「目录在但写不进去」（只读挂载、FAT 拒绝中文名写入）与「目录没建出来」对用户是同一句报错。`ensureOutputDir()` 现在会在目标目录里试写一个 `.hipda_write_probe` 再删掉，写不进去同样走兜底；兜底目录也写不进去时明确报「目录不可写：…（请检查存储空间或分区是否为只读）」。这样失败一律发生在下载开始前，不会等 ZIP 写完才炸。
- **文件名统一 ASCII**：EPUB 统一命名为 `hipda-<tid>.epub`（批量/板块导出可带 ASCII 前缀），不再用帖子标题拼中文名、也不再有「先写中文名→失败再换 ASCII 重试」的双重失败概率。标题照旧完整写进书名、封面、目录与元数据。
- **重名改 `-2`/`-3`**：同目录同名不再用带空格和括号的 `(2)`，统一 `-2`、`-3` 后缀（FAT/exFAT 与外置存储上更稳妥）。
- **设置里当场校验目录**：下载设置 → 修改下载目录，点确定时就调 `makePath` 并检查结果；建不出来直接提示「无法创建目录：<路径>」，并说明下载时会自动改存到数据目录，不再等下载到一半才失败。
- **验证**：全部 lua 用 `loadstring` 编译通过；lupa 桩测试覆盖 makePath 成功/失败返回、目录缺失时 `Epub:write` 报「无法创建目录」、自定义目录不可用自动兜底到数据目录、目录存在但不可写时同样兜底、ASCII 文件名、`-2`/`-3` 重名、中文板块子目录，共 **128 项断言全绿**。

### 1.0.14（2026-11-30）治「下载后打开 EPUB 闪退 / 点菜单偶发闪退」+ 下载提速 + 五阶段进度

**为什么没有 crash.log**：两条闪退路径都不经过 Lua 报错通道。① 打开残缺 `.epub` 时由 crengine/native 解析器直接 abort，进程被信号杀死，来不及写 `crash.log`；② 下载/打包把主线程占住十几秒，Android 判 ANR 后直接 kill，同样只有 `diag.log` 里的最后几行。所以这一版的办法是**把证据留在 diag.log，并且在崩溃发生前就不让残缺包进阅读器**。

- **打开前先验包**：新增 `Epub.checkEpub(path)`，检查文件存在、大小 ≥1KB、头 `PK\x03\x04`、尾 64KB 内有中央目录 `PK\x05\x06`。`showReadyDialog` 的「现在打开」与手动打开统一走它：校验不过直接提示「文件损坏，请重新下载」，**绝不再把半截包交给阅读器**（这是「下载完点打开就闪退」的主因）。
- **打开前先卸压**：校验通过后先 `UIManager:close` 关掉弹窗、跑两轮 `collectgarbage` 强制 GC、再用 `scheduleIn(0.2)` 延后一拍调 `ReaderUI:showReader`，全程 `pcall` 兜底；`showReader` 抛错就回落提示框，不穿透到宿主。
- **写盘改「.part + 原子改名」**：EPUB 先写 `xxx.epub.part`，全部写完 → flush → close → 用 `checkEpub` 自检 → `os.rename` 改名；任一步失败都删掉 `.part` 并回报错误。任何时刻被杀进程，留下的最多是一个 `.part`，不会出现「看起来是 epub、其实是半截 zip」的文件。
- **下载不再长时间占死主线程**：整条下载链（取信息 / 逐页正文 / 并发图片 / 打包封 ZIP）跑在 `lib/sched.lua` 的分片通道里，每片 0.25s 主动让出，让 KOReader 重绘界面并真正 sleep，避免 ANR 杀进程；打包阶段同样按时间片让出。
- **下载提速**：图片从「一张一张串行」改为**并发窗口 3~4 路**（`http:getManyBytes` 内部 select 多路复用），单张超时由 12s 收到 **6s**；连续失败时窗口逐级降到 3，避免图床限速时硬顶反被打死。DNS 结果做 TTL 缓存，同一批图不再重复解析域名。
- **启动更快**：`init` 增加本地缓存快路径——本地会话存在且 `hipda_last_session_check` 在有效期内就直接跳过启动期的同步 `fetchAccount`，不再每次进插件都卡一下；会话陈旧时也只调度 8s 后台校验。
- **菜单闪退加固**：修掉 `guardMenu` 被重复包装导致的「一次点击写出两条 menu click」；主入口展开也补一行 `menu open` 打点，方便区分「菜单没建出来就崩」和「建出来之后点某项崩」。
- **进度细化到五阶段**：① 取信息 → ② 下载正文（第 X/Y 页、已读到 N 楼）→ ③ 下载图片（N/M、成功/失败数、当前并发窗口）→ ④ 打包（写图片 / 写章节 / 封 ZIP）→ ⑤ 完成。阶段号变化立即刷新，不会被节流吞掉。
- **验证**：全部 lua 用 `loadstring` 编译通过；lupa 桩测试 **80 项断言全绿**（含 checkEpub 正常/截断/非 ZIP/缺失四态、`.part` 失败清理、分片让出、并发降窗、五阶段文案齐全、菜单打点不双写）。

### 1.0.13（2026-11-29）EPUB 改「墨水屏论坛卡片」风格：每楼独立卡片 + 右下角线条图标

**目标**：把生成的 EPUB 从「连续排版 + 楼层分隔线」改成论坛界面观感——每层楼是一张独立的黑白卡片。

- **卡片化**：`div.post` 改为 `border: 1px solid #000; border-radius: 8px; padding: 0.55em 0.7em 0.45em 0.7em; margin: 0 0 1.15em 0;`，去掉原来的 `border-bottom` 楼层分隔线；`border-radius` 在 crengine 下会退化为直角，卡片感由描边 + 内边距 + 卡片间留白保证。
- **信息条重构**：`p.post-head` 一行内依次为 头像（可选）→ 楼层徽标 → 用户名 → `UID 123456` → 时间，字号 0.82em、纯黑，下方 1px 点线分组；**UID 从 `p.author-info` 上移到信息条**（仍受「显示 UID」开关控制），`p.author-info` 只留 帖子数/积分/注册时间，字号 0.78em、#333。
- **右下角线条图标**：每张卡片末尾输出 `<p class="post-mark"><img src="../images/mark.png"/></p>`；图标是 36×28 透明底黑白线稿 PNG（圆角矩形 + 内部两条横线），以字节常量内嵌在 `lib/epub.lua`，写入 `OEBPS/images/mark.png` 并自动登记进 `content.opf` manifest，不依赖任何外部文件。
- **纯黑白**：`html, body` 显式 `background: #fff; color: #000`；封面色系改纯黑（书名下方 2px 实线、封面信息框 1px 实线）；`span.floor` 描边 1px 纯黑；引用块改 1px 纯黑竖线；签名上边框改 1px 点线 + #333 小字。灰阶只保留在时间 / UID / 签名这类次要信息上。
- **可配置项不失效**：12 项排版设置全部保留；`author_color` 默认值由 #555 改为 #333（菜单选项同步改为 #333/#000/#555）；「楼层分隔线」开关改名为「卡片边框」，关闭时卡片 `border: none`、留白照旧。
- **验证**：lua 5.5 编译通过；lupa 桩测试 47 项断言全绿（8px 圆角、1px 纯黑描边、无 box-shadow、`post_border=false` 时 border 为 none、每楼仅一个 `div.post` 且含 post-head / post-mark / quote、畸形 style 不抛错）；构造 6 楼样张（含引用、分隔线、签名，偶数楼无签名）导出 `hipda_卡片风格样例_v1.0.13.epub`，校验 zip 内 `OEBPS/images/mark.png` 存在且被 manifest 登记、`style.css` 为新样式、卡片与图标数量逐项对齐。

### 1.0.12（2026-11-29）修「进入插件菜单仍闪退」（字体扫描改懒加载）+ 全量菜单打点 + 版本号可见

**根因（v1.0.11 仍然闪退的那一处）：菜单构建阶段同步扫描设备字体。**
`HiPDA:fontChoices()` 在**建菜单的时候**直接 `require("fontlist"):getFontList()`。Android 版 KOReader 里这一步要遍历系统字体目录、逐个解析中文族名（走 native 的字体枚举），既慢（秒级卡住主线程）又容易在 native 层直接 abort——Lua 层的 `pcall` 拦不住 native 崩溃，所以表现就是「点开插件菜单 / 点开『排版样式』就直接闪退」，且 `crash.log` 里往往什么都没有。

修复：

- **字体列表改懒加载**：菜单构建阶段只读 `self._fontCache`，没有缓存时字体项只有「跟随阅读器」；新增独立菜单项 **「扫描设备字体…」**，点了才真正扫描（`deferCb` 延迟 0.2 秒 + `pcall` 包裹），结果缓存到 `self._fontCache`，扫完弹提示「已发现 N 个字体」并 `UIManager:setDirty` 就地刷新菜单，字体项立刻出现。`genStyleSettings()` 里正文/标题/发帖人三个字体组统一只读缓存。
- **版本号可见**：`main.lua` 顶部补上 `local VERSION = "1.0.12"`。之前这个变量从未定义，诊断日志的 `init:` 行永远输出 `plugin=?`，装没装上新版根本看不出来。
- **菜单操作全量打点**：`guardMenu()` 包装回调时写 `menu click: <文案>`，包装子菜单构造时写 `menu open: <父项文案>`（文案截断到 40 字）。下次再闪退，打开「诊断与日志 → 查看诊断日志」最后几行就能看到崩在哪个菜单/哪一次点击。
- **`fetchAccount` 分段打点**：`fetchAccount: begin` / `hop1 absorbed` / `hop1 parse done loggedIn=… uid=… noAuth=… challenge=…` / `done loggedIn=… name=…`。v1.0.11 的诊断日志里完全没有 `startup check:` 行，这组打点用来区分「没走到自检」与「走到了但卡死在抓账号页」（后者在真机上不会留下任何 Lua 异常）。
- **诊断日志上限 64KB → 128KB**：菜单打点后行数多了，64KB 会很快把崩溃前的关键上下文挤掉。
- **「诊断与日志」新增「查看崩溃日志（末尾 20 行）」**：直接读 `self:crashLogPath()`（`<数据目录>/crash.log`）末尾 20 行，配合原「查看诊断日志」使用，真机不用连电脑。两个日志查看项同时改用 `util.logTail()`：原先走 `util.safeText()` 会被截到 60 字（弹窗里只能看到两行），现在按行取末尾 20 行、不做字数截断（仅替换不可见控制字符，上限 8KB）。
- `_meta.lua` 版本号升到 `1.0.12`。

> 使用提示：升级后第一次进「排版样式」只会看到「跟随阅读器」。想用系统字体请点一次 **「扫描设备字体…」**，扫完缓存生效，本次运行内不再重复扫描。

### 1.0.11（2026-11-29）修「会话里没有 cdb_auth / 刷新账号显示成别人」+ 菜单闪退加固 + EPUB 排版可配置

**根因一：一次响应的多条 `Set-Cookie` 被覆盖，`cdb_auth` 从来没存下来。**
真机诊断日志里每次启动读到的 cookie 恒为 33 字节、罐里只有 `cdb_pmnum` + `cdb_sid`、`has_auth=false`。原因是 `lib/http.lua` 的 `parseHead` 用 `headers[k:lower()] = v` 存头，站点登录时一次响应连发 `cdb_cookietime` / `cdb_auth` / `cdb_loginuser` / `cdb_activationauth` / `cdb_pmnum` 五条 `Set-Cookie`，同名头被后来的覆盖，只剩最后一条 → `cdb_auth` 永远进不了 cookie 罐，会话全程靠 `cdb_sid` 在服务端苟活，sid 一失效就回落。

修复：`parseHead` 对同名头累积（`set-cookie` 攒成数组，其余头取最后一个兼容旧调用方）；`absorbCookies` 同时支持 string / table / `\n` 多行三种形态，逐条解析、跳过属性名、不再因某个属性出现就丢整条；重定向链每一跳都 absorb；`cdb_auth` 值里的 `%09`、URL 编码、引号完整保留；诊断日志增加每次响应的 `set_cookie_names=`（只记名不记值）与 `jar=[...] has_auth=`，登录成功立刻补一行 cookie 名。

**根因二：回落页面上别人的用户名被当成本人账号。**
`lib/discuz.lua` 的 `parseAccount` 原来有一条「整页扫描第一个 `space.php` 链接」的兜底，而首页的在线会员 / 版主 / 帖子作者都带 `space.php` 链接，判定条件又是 `name ~= "" or uid ~= "" or logout ~= nil`，于是会话失效回落到首页时把 `nicoster` 认成了当前账号（真机日志里 `refreshAccount user=nicoster loggedIn=true`）。

修复：删掉整页扫描兜底，用户名与 uid 只允许取自 `#umenu` 内的 `space.php?uid=` 链接；`loggedIn` 必须存在 `action=logout` 链接或 `#umenu` 内有 `space.php?uid=` 链接，两者皆无即未登录；解析出的名字与本地保存的账号不一致且页面无 `logout` 时**不覆盖**本地账号名（诊断日志记 `account name mismatch ignored`）；第二跳 `index.php?styleid=1` 只用于补 uid，不贡献用户名；空名空 uid 时显示「未登录」。

**菜单闪退加固（防御性，菜单结构不变）**

- 弹窗延迟一拍：`deferCb()` 把回调推迟 0.2 秒再执行，规避 Android 上「菜单关闭的同一帧里弹 ConfirmBox / InputDialog / InfoMessage」这一已知崩溃点（登录、输入下载页数、导入 Cookie 都属于此类）。
- nil 兜底：`init()` 末尾强制补齐 `self.account`；`accountLabel()` / `pageCountLabel()` / `genMainMenu()` 对 `account` / `forumList` / `G_reader_settings` 全部 nil 安全；`selectedFids()` 遇到被存成字符串的设置值回退默认 `{"2","6","7"}` 并写诊断日志。
- 菜单文字清洗：`util.safeText` 剥掉控制字符（`\0-\8\11\12\14-\31`）、单条超 60 字符截断加 `…`、非字符串返回占位空格（GBK 解码残留的非法字节会让 crengine 在 native 层直接 abort）。
- 超长分组：板块选择器条目超过 40 条时按分组折叠成二级子菜单，单页最多 40 项。
- 新增菜单「诊断与日志」（在「关于」上方）：显示 `hipda_diag.log` 末尾 20 行与 `crash.log` 绝对路径，方便回传。
- `addToMainMenu` 整体再包一层 pcall，最坏情况不注册菜单也不崩。

**EPUB 排版可配置（菜单 → 显示内容 → 排版样式）**，12 项全部可在真机上选，生成时写入 `style.css`：

| 设置项 | 选项（粗体为默认） | 作用位置 |
| --- | --- | --- |
| 正文字体 | **跟随阅读器** / 设备字体列表前 20 个（中文族名优先） | `html, body` 的 `font-family` |
| 正文字号 | 小 90% / 标准 100% / **大 112%** / 更大 125% / 特大 140% | `body { font-size }` |
| 标题字号 | 1.25em / 1.42em / **1.50em** / 1.70em | `h1.book-title` 及章标题 |
| 标题字体 | **跟随正文** / 单独选择设备字体 | 标题 `font-family` |
| 标题样式 | **加粗** / 常规 / 加粗+居中 | `h1,h2,h3` |
| 发帖人字体 | **跟随正文** / 单独选择设备字体 | `span.author`、`p.author-info` |
| 发帖人样式 | **加粗** / 常规 / 加粗+斜体 | `span.author` |
| 发帖人信息色 | **深灰 #333** / 黑色 #000 / 中灰 #555 | `p.author-info` |
| 行距 | 紧凑 1.45 / **标准 1.62** / 宽松 1.85 | `html, body { line-height }` |
| 段首缩进 | 无 / **2em** | `p.tx { text-indent }` |
| 正文对齐 | **两端对齐** / 左对齐 | `body { text-align }` |
| 卡片边框 | **显示**（1px 纯黑描边 + 8px 圆角）/ 隐藏 | `div.post { border }`；隐藏后卡片仍靠 padding + 留白隔离 |

实现要点：`lib/epub.lua` 的 CSS 改成 13 个占位符的模板 + `buildCss(style)`；「跟随阅读器」不输出 `font-family`（阅读器字体设置照常生效，不再写死 `serif`）；字号一律相对单位（%/em），仍可在阅读器里整体缩放；字体族名注入前用 `safeText` 清洗并转义双引号；单帖下载、批量下载、整板块下载三条路径都经 `styleOpts()` 注入。**默认正文字号由 100% 提到 112%**，老用户升级后不改设置也会直接大一档。

**验证**：lupa 桩测试（菜单各构建函数连跑 200 次、三种畸形状态不抛错、字体列表三种异常降级不崩、15 组排版组合断言占位符无残留）；真实站点端到端（真实账号登录后 cookie 罐含 `cdb_auth`，多条 `Set-Cookie` 一次性落盘；失效会话不再识别成 `nicoster`；同一个含 73 张图、10 处引用、50 层签名的帖子用默认设置与「特大 140% + 左对齐 + 无缩进 + 隐藏分隔线」各导出 EPUB，`style.css` 与设置逐项一致）。详见 `hipda插件测试报告_v1.0.11.md`。

**真机验证路径**：菜单 →「显示内容」→「排版样式」。若菜单闪退仍复现，请回传 `<数据目录>/hipda_diag.log` 与 KOReader 目录下的 `crash.log`。

### 1.0.10（2026-11-29）修「KOReader 重启后我的收藏 / 板块帖子列表全空」

现象：已登录的账号，**完全退出 KOReader 再打开**后，「我的收藏」与板块帖子列表都是空的；把账号退出重新登录一次，两个列表立刻恢复正常。

线上实测（真实账号，4D4Y）：带 `cdb_auth` 请求 `my.php?item=favorites&type=thread` 返回 15606 字节、解析出 10 条收藏；带 `cdb_auth` 请求 `forumdisplay.php?fid=2` 返回 68552 字节、75 个 tid。**匿名**请求同一地址，站点只给 5629~7068 字节的登录提示 / 人机验证页，解析结果为 0 条。也就是说：列表空 = 请求没带上有效 cookie，服务端会话并没过期。

根因在客户端，两处叠加：

1. **会话只存在 settings 一个通道**。KOReader 被完全退出（或被 Android 回收）时，最后一次 `saveSetting` 可能没落盘，下次启动就成了「有账号、没会话」，所有请求匿名，于是列表全空。
2. **有一条危险的清空路径**：`refreshAccount()` 一旦判定 `loggedIn == false` 就无条件 `setSetting("cookie","")`。任何一次网络抖动、403/503 或 Cloudflare 挑战页都会把可用会话永久删掉，之后只能重新登录——这正是用户看到的现象。

本次修复：

- **双通道持久化**：`saveSession()` 同时写入 settings（`hipda_cookie`）与文件 `<SettingsDir>/hipda/session.txt`；`init()` / `reloadClient()` 先读 settings，缺失或不含 `cdb_auth` 时回退读文件。空 cookie 永不覆盖落盘（要清就走 `clearSession()`）。
- **启动自检不再误清**：`init()` 后台静默 `fetchAccount` 校验，成功则把服务端新下发的 cookie 落盘；失败只标记 `sessionStale`，**绝不清 cookie**。`refreshAccount()` 改为只有在「确实拿到页面 + 页面明确要求登录 + 不是挑战页」时才认定失效，网络错误 / 超时 / 403 / 503 / 429 / 挑战页一律保留会话。
- **会话失效判定与空列表区分**：新增 `D.isSessionLost()`（无内容 / 页面过短且无列表结构 / `isNoAuth` 命中 / 人机验证页 → 失效）。`fetchFavorites` / `fetchForumThreads` 失效时返回错误码 `STALE`，不再返回空表冒充「暂无收藏」「该板块没有帖子」。
- **自动恢复登录**：新增 `tryAutoRelogin()`，用已保存的账号密码静默重登（60 秒冷却、单次会话最多 2 次、成功即清零），配合 `withSessionRetry()` 实现「失效 → 自动重登 → 自动重试原请求一次」。用户手动的「退出再登录」从此自动化；恢复失败只提示一次，不循环、不弹登录框。
- **诊断日志**：追加写 `<数据目录>/hipda_diag.log`（上限 64KB），记录启动时 cookie 长度 / 是否含 `cdb_auth` / 从哪个通道加载、每次收藏与板块请求的 HTTP code、响应字节数、解析条数、失效判定结果与自动重登结果。菜单「关于」页显示该日志路径。

验证：lupa 桩测试覆盖 settings 加载 / 文件回退 / 两处都空 / 无效 cookie 自动重登并重试成功 / 重登失败只提示一次 / 网络异常与 403 挑战页不清 cookie 共 6 组（42 项断言全通过）。

真实站点两轮验收（非桩）：
- **冷启动**：新建 Client，只喂入 settings 那一行 cookie 字符串（`cdb_auth` + `cdb_sid` + `cdb_cookietime`），不经过任何登录流程，`fetchFavorites` 返回 10 条、`fetchForumThreads("2")` 返回 75 条。
- **失效恢复**：把 `cdb_auth` 篡改成无效值后取收藏，返回 `STALE`（旧版这里会返回空表冒充「暂无收藏」）；随即用保存的账号走一次 `D.login` 真实重登，同一 Client 重试原请求即拿到 10 条收藏、75 个帖子，全程 cookie 未被清空。

**真机验证步骤**：确认已登录 → 完全退出 KOReader（后台任务也清掉）→ 重新打开 → 直接点「我的收藏」，应直接列出收藏；点板块也应直接列出帖子，无需重新登录。

### 1.0.9（2026-11-29）下载提速 + 下载完成可「现在打开」

**提速：连接复用（keep-alive）**
旧实现对每个请求（每个翻页、每张图片、每个头像）都重新做 DNS 解析 + TCP 建连 + TLS 握手。本站挂了 Cloudflare，
一次握手要 300ms 上下，一张图帖 30~50 个请求，光握手就白等十几秒。现在：

- 按 `scheme://host:port` 维护一个连接池，同一 host 的请求复用同一条 TLS 连接（`Connection: keep-alive`），
  用完放回池里给下一个请求用；服务端返回 `Connection: close` 或读取出错时不入池。
- DNS 解析结果做进程内缓存，101 张图的帖不再重复解析 101 次域名。
- 复用的连接若在发送阶段发现已被对端关掉（安卓上十分常见），`GET` 请求自动用新连接重试一次，用户无感。
- 响应体按 `Content-Length` 精确读取，不多等、不截断。

实测（真实站点，8 个连续请求）：老实现 8.38s → 复用连接 5.73s，**约 1.46 倍**，平均每个请求省 332ms 握手/DNS 开销；
请求越多（图片越多的帖子）优势越明显。本机网络条件有限，真机上按经验还会更好。

**提速：单张图片单独设时限**
图片请求原来的总时限沿用页面的 25s，一张慢图就能把整帖拖半分钟。现在图片单独 12s 到点即放弃，
失败图片照旧计入失败数、不影响其余图片与正文。

**新增：下载完成后「现在打开」**
- 单帖下载完成：弹窗显示标题、楼层数、体积与保存路径，按钮「现在打开」/「关闭」。
- 批量下载完成：弹窗显示成功/失败统计，按钮直接打开最后一篇成功的帖子。
- 打开走 `ReaderUI:showReader()`；若文件不存在或打开抛异常，不会崩，改为提示「打开失败」。
- 下载结束顺手清空连接池（`Client:closePool`），退出后不留悬挂 socket，
  避免下次下载复用一条早已被路由器/运营商掐断的死连接。

回归结果：11 个 Lua 文件语法 0 错误；连接池行为（复用、断线重试、大响应完整、chunked 解析、close 不入池、closePool 清空）
6 项全部通过；真实页面 + 真实图片端到端导出 EPUB 正常；「现在打开」弹窗在桩环境下验证了
单帖/批量两条路径与「打开失败」降级分支。

### 1.0.8（2026-11-29）真机前全链路回归：修 4 处实际缺陷

用真实账号与服务端页面（`viewthread.php` 第 1、2 页 + 真实附件原图）跑通了「解析 → 图片 → EPUB」全链路，修掉以下问题：

- **发帖时间解析错**（`lib/discuz.lua`）：帖子信息栏里第一个 `em` 是楼层号，旧实现把它当时间取，导致每层时间显示成 `1`、`2`、`3`。
  改为楼层号只从 `strong > em` 取、时间只从 `id="authorpostonXXXX"` 的 `em` 取。
- **正文混入模板占位文案**（`lib/discuz.lua`）：站点会把「下载 (123 KB)」这类附件占位文字混进正文段落，现在按正则过滤，不再进 EPUB。
- **无 Cookie 时崩溃**（`lib/discuz.lua`）：`accountFromCookie` 在 `cdb_uid` 缺失或 `client.cookies` 未初始化时 `index nil`，
  改为先取 `client.cookies` 或空表兜底（4d4y 实测只下发 `cdb_sid`/`cdb_auth`，没有 `cdb_uid`，这条路径必走）。
- **标题带全角符号时 EPUB 写不出来**（`lib/epub.lua` / `lib/downloader.lua`）：标题含 `【】`、表情等字符时，
  个别平台的文件系统接口会 `fopen` 失败（`Illegal byte sequence`），整篇内容白下载。
  现在会在写任何内容之前把文件名压成 ASCII 再试一次，并由 downloader 回显真正落盘的路径。

回归结果：11 个 Lua 文件语法 0 错误；EPUB 结构校验（CRC32、mimetype 首条、OPF/NCX 可解析、图片引用无失效）全部通过；
批量导出中单帖失败被 pcall 隔离，不影响同批其它帖子。

### 1.0.7（2026-11-29）修「TLS 握手失败：sslv3 alert handshake failure」

现象：1.0.6 之后不再报 `wantread`，改报 `登录失败：无法访问登录页：TLS握手失败：sslv3 alert handshake failure`。

根因：`www.4d4y.com` 现在挂在 Cloudflare 后面，服务端按 **SNI**（TLS 里的「我要访问哪个域名」）挑证书。
ClientHello 里没有 SNI 时，服务端找不到对应站点，直接回 `alert 40 / handshake failure`（同一个 alert 就是 `sslv3 alert handshake failure`）。
而 luasec 的客户端 SNI **不在 `ssl.wrap` 的参数里**——写成 `servername = host` 会被老版本 luasec 静默忽略，
必须在 wrap 之后、`dohandshake()` 之前显式调用 `wrapped:sni(host)`。旧代码少了这一步，握手必然被拒。

本地已验证：不带 SNI 连 `www.4d4y.com:443` 必现该 alert，带上 SNI 后 TLS1.2 / TLS1.3 均正常。

修复（`lib/http.lua`）：

- TLS 建连改为「一条连接一种组合」依次尝试，任一成功即返回：`tlsv1_2` → `any` → `any + DEFAULT ciphers` → `tlsv1_2 + DEFAULT@SECLEVEL=0`，
  兼容老 luasec / 老 OpenSSL 的协议与密码套件差异。
- 每次 wrap 之后先 `wrapped:sni(host)` 再握手；个别 luasec 版本没有 `sni` 方法时不再硬崩，改为记录原因继续尝试其它组合。
- 握手改为非阻塞推进：`wantread`/`wantsend`/`timeout` 时 `select` 等待 0.15 秒后继续，总时限 15 秒；
  不再出现「握手半途返回一个伪错误」。
- 错误文案中文化：alert/handshake failure 提示为「TLS 握手被站点拒绝（SNI/协议版本不匹配，详见 crash.log）」。
- 每次 TLS 建连的诊断（尝试的组合、luasec 版本、SNI 是否成功）写进插件目录 `crash.log`，
  登录失败时也会补一行 `login failed, tls: ...`，真机再出问题直接把这个文件发回即可定位。

### 1.0.6（2026-11-29）修「登录失败：无法访问登录页：wantread」

现象：Android 上点「登录」，弹窗提示 `登录失败：无法访问登录页：wantread`，怎么点都登不进去。截图里就是这个提示。

根因：`wantread` 是 luasocket 的底层标记（表示「这个 socket 现在读不到数据，等一会儿再来」），不是真正的错误。
老实现直接把 `socket.http.request` 的 pcall 错误文案返回给界面，于是非阻塞/建连未就绪时的一次正常等待被当成了致命错误，
登录在第一步（取登录页）就失败了。

修复：`lib/http.lua` 不再依赖 `socket.http`，改为自带传输层（`socket.tcp` + 手工收发）：

- 建连用 `settimeout(10)` 阻塞等待；收发阶段遇到 `wantread`/`wantsend` 时用 `socket.select` 等 0.15 秒再重试，直到 25 秒总时限，
  瞬态未就绪不再冒泡成错误。
- 自己解析状态行/响应头，支持 `Content-Length`、`Transfer-Encoding: chunked`、连接提前断开（有正文就照收）、HTTP/0.9、
  301/302/303/307/308 跟随（最多 5 跳），单响应上限 12MB。
- 请求统一带 `Host`、`Connection: close`、`Accept-Encoding: identity`（避免 gzip 又要解压），POST 自动补 `Content-Length`。
- 错误文案全部中文化：`wantread` → 「网络未就绪（请确认已连接 Wi-Fi 后重试）」、
  `timeout` → 「网络请求超时」、`refused` → 「连接被拒绝」、「no such host」→ 「域名解析失败」。
- 只有本机完全没有 `socket` 模块时才退回老的 `socket.http` 路径，且同样做错误中文化。

验证：以桩 socket 跑 17 项传输层用例（含“先 wantread 三次再给数据”“chunked”“重定向”“提前断开”“空响应”）+
7 项登录链路端到端用例（含 GBK 登录页取 formhash、MD5 密码提交、Cookie 入 jar、密码错误识别）全部通过；
菜单冒烟 97 项无异常。

### 1.0.2 → 1.0.5（2026-11-29）Android 下载/菜单闪退的连续修复

1.0.2 修掉了 `makeReporter` 返回函数值被索引导致的「登录内部错误」；此后围绕真机（KOReader Android / LuaJIT 2.1）的两类闪退继续加固：

**A. 「打开菜单 / 关于」就闪退**

- `init` 里 `self.ui` 可能为 nil（真机 crash.log：`main.lua:115: attempt to index field 'ui' (a nil value)`）。现在按 插件自带 ui → `ReaderUI.instance` → `FileManager.instance` 依次取，仍取不到就跳过菜单注册，绝不让 init 抛错。
- 菜单全量兜底：`sub_item_table_func` 构建失败降级为一条提示项；每个 `callback` / `checked_func` / `enabled_func` 都包 `pcall`，单项 bug 不再拖垮宿主。
- 菜单文字只清洗 `string`，`function` 延迟取文案时再清洗，`separator` 原样跳过，`nil` 补空格——不再把分隔符/函数项改写成占位文字而破坏菜单结构。
- `_meta.lua` 不再依赖全局 `_`（现代 KOReader 不注入），避免读元数据时 `attempt to call global '_'` 崩溃；`showAbout` 对元数据读取整体 pcall。

**B. 「下载收藏，到第 2 张图左右直接崩溃」**

- 图片改为**流式写盘**：解析一张 → 立刻写进 ZIP → 立刻释放引用，任何时刻内存里只有一张图；只接受 jpg/jpeg/png/gif（webp/bmp 直接丢弃，墨水屏阅读器普遍不支持），并按文件头嗅探真实类型改名。
- 单次响应体限 12MB，`MAX_TOTAL_IMAGE_BYTES` 兜总预算，超限的图跳过而不是把进程撑爆。
- **ZIP CRC32 自检**：把 `zlib`/`ffi/zl` 的 `crc32` 接入后，先用标准向量 `"123456789" → 0xCBF43926` 验证；对不上就退回纯 Lua 实现。以前「能返回一个数字」就采信，一旦某版本签名不同就会写出 CRC 全错的 ZIP——那种文件在阅读器里表现为「损坏 / 打开即闪退」。
- 大块图片写入后立即 `flush`，进程被系统回收时不会留下大小对不上的半截 ZIP。
- 每张图写完 `collectgarbage("step")`，批量时篇与篇之间 `scheduleIn` 让出事件循环并做全量 GC，避免长时间占满主线程被 Android 判 ANR 杀掉。
- **并发保护**：下载进行中再次触发下载会提示「已有下载任务在进行」，不再出现两条流程共用同一个 socket / ZIP 句柄。

### 1.0.1（2026-11-29）Android 点击登录后闪退的修复

现象：Android 版 KOReader（vivo / Android 16），在「登录账号」里输入完账号密码点登录后直接闪退，日志只有 3 帧 native 栈：

```
Fatal signal 6 (SIGABRT), code -1 (SI_QUEUE) in tid 24338 (Thread-114)
Abort message: 'Check failed: FindStackTop<stack_type>() > reinterpret_cast<void*>(GetStackEnd<stack_type>())'
    #00 libc.so (abort+138)
    #01 libart.so (art::Runtime::Abort(char const*)+1372)
```

没有任何 Lua 堆栈，说明是 native 层被压崩，不是 Lua 报错。

本次针对可能触发点的四处加固：

1. **HTML 遍历改为纯迭代 + 树深钳制**。Discuz 登录页/帖子页里未闭合的 `<font>`/`<span>`/`<td>` 会让解析器把 DOM 深度堆到上千层，旧的递归 `find`/`findAll`/`text` 在 32 位 Android 的小栈线程上会把 C 栈打穿，直接触发上述 ART 检查失败。现在遍历全部改用显式栈，且 `html.parse` 把最大深度限制在 96 层（超出的内容同级平铺，不丢正文）。
2. **登录不再在输入框回调栈里执行**。点「登录」后先 `UIManager:scheduleIn` 让出一拍，再发起网络请求与解析，避免在输入法事件处理栈上继续加深调用。
3. **登录全流程兜底**：`doLogin` 外层再包 `pcall`，任何未预期异常都转成提示框，不再穿透到宿主；登录前用 `NetworkMgr:beforeWifiAction` 确认网络，未联网直接提示而不是硬握手。
4. **禁止 Android 上走 FFI iconv**。Android 的 bionic 不带 iconv，某些机型即使带了同名 .so，用 FFI 按自定义原型调用也会踩坏 native 内存，同样以 ART abort 收场。现在 Android（以及设了 `ANDROID_ROOT` 的环境）一律走内置 GBK 码表，并给 iconv 的返回值做了范围钳制；单次响应体也加了 12MB 上限，超时由 25s 收紧到 15s。

如果 1.0.1 仍然闪退，请提供 `/data/tombstones/` 下对应时间的 tombstone 文件（或 logcat 里 `backtrace:` 之后的完整 10 帧以上），前 10 帧能直接指到是哪个 so 触发的。

