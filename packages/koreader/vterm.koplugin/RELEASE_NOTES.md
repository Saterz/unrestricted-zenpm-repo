# v1.5.11 · 2026-12-01

## VTerm 增强终端 v1.5.11

### 本版改动
- **代码重构**：单体 main.lua (4351 行) / vterm_view.lua (2045 行) 按职责拆成 8 个模块（终端运行时、UI、双语、IME 条带、输入沙箱、手势、共享常量）；对外方法集合与行为完全不变。
- **启动提速**：2840 行自动化测试套件改为按需加载，正常启动零开销。
- **修复**：提示符宽度学习未剥离 CSI 私有参数（`\27[?2004h`），导致输入命令被推到提示符右侧很远（大空格）；模拟器缺 `ls_utf8.sh` 时报「没有那个文件或目录」——现跳过注入。

### 安装
下载 `vterm.koplugin-v1.5.11.zip`，解压后把整个 `vterm.koplugin/` 放入 KOReader 插件目录（Kindle 为 `koreader/plugins/`），重启 KOReader。

`:help` 文档未打进 zip（控制体积），需要时下载 `vimruntime.zip` 解压到插件目录。

### 测试
模拟器全模块语法 + 冒烟测试 10 项全绿；219 Voyage 实机启动无报错。

### English
Refactored the 4351-line monolith into focused modules with no behavior change; test suites now load on demand. Fixed command text appearing far right of the prompt (CSI private params in prompt-width learning) and a missing-file error on systems without `ls_utf8.sh`.

# v1.5.10 · 2026-12-01

v1.5.10 — fix candidate band overlapping keyboard function keys on repeated zh/en layout switches

- Repeatedly switching Chinese/English keyboard layouts could make the pinyin
  candidate band slide down over the soft keyboard's special function keys /
  vterm's Esc-⇄ button bar. Root cause: every VirtualKeyboard:setKeyboardLayout
  rebuilds the key layout (addKeys) and resets kb.dimen.y to 0 until the next
  paint; the live imebar anchor provider is queried at exactly that moment, so
  the keyboard clamp and button-bar scan were skipped and the band bottom was
  over-computed by one inner padding (+22px on a Voyage), pushing the band into
  the function-key row.
- The band bottom now falls back to (screen height - keyboard height) when
  kb.dimen.y is not yet valid, so the rect stays identical during a switch.
- Added a liveness guard so a stale VTermView left behind by
  InputDialog:reinit can no longer re-register or unregister the live view's
  global imebar anchor from late retry timers.
- Regression: suite14 A2d asserts the band bottom is unchanged with kb.dimen.y=0.

安装: 解压 zip 得 vterm.koplugin/, 放入 koreader/plugins/ 覆盖旧版, 重启 KOReader。
配合 imebar.koplugin v0.6.12+; 未装辣条时行为不变。
vim :help 文档仍走单独的 vimruntime.zip 资产。

# v1.5.9 · 2026-11-29

v1.5.9 — IME preedit visible on reverse-video TUI inputs (pi agent)

- Fixed pinyin preedit being invisible in reverse-video TUI input boxes (termux
  pi agent): the input box is drawn black-background/white-text by libvterm
  (reverse=1), but the on-canvas pinyin code was painted black-on-black, so the
  composing letters could not be seen. The preedit now paints a white background
  strip before the black text, so it stays legible on any host background.
- Cursor block stays at the end of the composing code, unchanged.

安装: 解压 zip 得 vterm.koplugin/, 放入 koreader/plugins/ 覆盖旧版, 重启 KOReader。
需配合 imebar.koplugin v0.6.12+ for the candidate-band residual-image fix; 未装辣条时行为不变。
vim :help 文档仍走单独的 vimruntime.zip 资产。

# v1.5.8 · 2026-11-29

v1.5.8 — KOReader crash fix: candidate band region must be a Geom

- Fixed a KOReader restart during vterm IME use: _vtImeBandRect() returned a plain
  Lua table {x,y,w,h}, which the deferred band-wash setDirty() enqueued into
  UIManager._refresh_stack. The next refresh called region:openIntersectWith() ->
  rect_b:area() on that table and crashed (geometry.lua:217), restarting KOReader.
  The rect provider now returns Geom:new{...}, so every consumer is safe.
- No behavior change to the band wash itself (still one fast refresh 0.5s after
  committing a word, letting A2 settle on the final content).

安装: 解压 zip 得 vterm.koplugin/, 放入 koreader/plugins/ 覆盖旧版, 重启 KOReader。
需配合 imebar.koplugin v0.6.12+ for the candidate-band residual-image fix; 未装辣条时行为不变。
vim :help 文档仍走单独的 vimruntime.zip 资产。

# v1.5.7 · 2026-11-28

v1.5.7 — IME band geometry guard, net-grow candidate commit, seamless preedit

Three real-device input fixes on top of the v1.5.6-line anchor integration:

- IME candidate band no longer pins over the terminal body: entering the terminal
  with a zh keyboard used to register a bogus band rect (computed while the view was
  still unpositioned, dimen.y=0) that covered the cursor until the next layout switch.
  The rect provider now returns nil until the view is positioned, letting the retry
  schedule land the correct geometry (band flush to the button row).
- space/digit selection of a candidate LONGER than the pinyin code now commits on the
  first keypress (mm → 莫名其妙). Previously the net-grow diff was misread as a
  mid-composition write, so the word only appeared after a second space — glued with
  an extra trailing space — and backspace desynced. Net-grow <= 1 ASCII char
  (custom-code continuation like k8s) is still not misfired.
- seamless preedit commit on slow-echo sessions (SSH): the on-canvas pinyin code now
  stays painted (snapshot repaint) until the remote echo's damage overwrites the same
  line, so the code becomes 你好 in one refresh instead of flashing a phantom backspace.
  0.5s fallback clears it if the remote never echoes. Byte-stream probe (echo.dbg.on)
  proved the flash was the local preedit clear and the echo landing in two separate
  e-ink refreshes — zero PTY backspace bytes involved.
- PTY byte-stream probe upgrade: W/R logging is now unconditional (both local and SSH
  sessions) with millisecond timestamps, still behind the echo.dbg.on switch.
- VTERM_AUTOTEST=17: boundary regression suite for the net-grow commit path.

安装: 解压 zip 得 vterm.koplugin/, 放入 koreader/plugins/ 覆盖旧版, 重启 KOReader。
需配合 imebar.koplugin v0.6.5+ 使用完整候选条体验; 未装辣条时行为不变。
vim :help 文档仍走单独的 vimruntime.zip 资产。
