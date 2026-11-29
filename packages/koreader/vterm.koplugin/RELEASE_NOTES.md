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

# v1.5.5 · 2026-11-21

v1.5.5 — fix white screen on keyboard layout switch + disconnect notice + keepalive

- White screen when switching keyboard layouts (zh/ja/en): native
  setKeyboardLayout triggers InputDialog:reinit when the keyboard row count
  changes. Reinit rebuilds the input widget but never reattached vt/screen/pty
  to the new VTermView (only the keyboard-toggle and font-resize paths did).
  paintTo then painted a white background and early-returned -> blank grid;
  a title-bar full refresh brought the stale view back. Now the dialog's
  onKeyboardHeightChanged is hooked to reattach the terminal state after reinit,
  plus a guard so a view without screen paints nothing.
- dbclient keepalive (-K 10): sleep/WiFi drops left a half-open TCP that looked
  alive (typing went nowhere, screen frozen); dead sessions now close with a
  'connection lost' notice instead of silently freezing.
- VISUAL selection gray lightened by 1/3 toward white; passthrough preview
  limited to printable ASCII so multibyte kana cannot corrupt preedit.

安装: 解压 zip 得 vterm.koplugin/, 放入 koreader/plugins/ 覆盖旧版, 重启 KOReader。
需配合 imebar.koplugin v0.6.4+ 使用完整候选条体验; 未装辣条时行为不变。
vim :help 文档仍走单独的 vimruntime.zip 资产。

# v1.5.4 · 2026-11-21

v1.5.4 — fix cell.s FFI crash (tmux 'tp') + background rendering off, selection whitelisted

Two follow-ups to v1.5.3's background rework, driven by real-device use:

- v1.5.3's bce fix read cell.s on the FFI VTermScreenCell struct - there is no
  such member (chars[] uint32 codepoints; the s seen in render code is a local
  conversion). Any app emitting dark backgrounds (tmux status line, e.g. via
  an alias like 'tp') crashed KOReader on the spot. Blank detection now uses
  chars[0] == 0/32 with chars[1] == 0.
- Background rendering is disabled entirely per user preference: gray
  backgrounds from tmux/pi panels and status lines are pure noise on e-ink.
  Only the local vim VISUAL selection (indexed 248 light gray) is whitelisted
  so touch selection keeps its visual feedback; reverse (black-on-white) is
  text semantics and stays. Restores white background everywhere else - the
  bce gray blocks from v1.5.3's report are gone by construction.

安装: 解压 zip 得 vterm.koplugin/, 放入 koreader/plugins/ 覆盖旧版, 重启 KOReader。
需配合 imebar.koplugin v0.6.3+ 使用完整候选条体验; 未装辣条时行为不变。
vim :help 文档仍走单独的 vimruntime.zip 资产。
