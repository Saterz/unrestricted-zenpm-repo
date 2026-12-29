# v1.0.1 · 2026-12-10

Patch release with the presentation cleaned up.

* The 50-second demo GIF and both home-screen screenshots now live in
  `assets/` instead of the repository root.
* The demo shows KOReader following one light theme and three dark themes
  live — page, footer, file manager and icons repaint without a restart.
* Plugin code is unchanged; version metadata is bumped to 1.0.1.

**Install**

```bash
git clone https://github.com/Glitch-art/omarchy-koreader-theme
cd omarchy-koreader-theme
./install.sh
```

**Checksums**

```
ea3458fa2286b53d4d7bf2af7398c37abb27128a8ed0a0ef4252e67081bb63ee  omarchy-theme.koplugin.zip
```

# v1.0.0 · 2026-12-10

First public release.

**What it does**

* A native Omarchy `theme-set.d` hook turns `colors.toml` into a small JSON
  palette (`~/.config/koreader/omarchy-theme.json`) on every
  `omarchy theme set`.
* The bundled `omarchy-theme.koplugin` applies it to the book page, the
  interface and monochrome icons, and repaints live within a couple of seconds
  — no KOReader restart.
* Without the hook the plugin falls back to reading `colors.toml` directly, so
  AppStore installs keep working (the menu shows which source is active).

**Install**

```bash
git clone https://github.com/Glitch-art/omarchy-koreader-theme
cd omarchy-koreader-theme
./install.sh
```

Or grab `omarchy-theme.koplugin.zip` below and unzip it into
`~/.config/koreader/plugins/` (fallback mode, no hook).

**Notes**

* KOReader 2026.07 or newer; `jq` only for the hook.
* EPUB (crengine) is fully themed. PDF/DJVU/CBZ keep their own page rendering;
  the surrounding UI is still themed.
* The plugin switches KOReader's night mode off while active and restores your
  previous value on `./uninstall.sh`.
* No network access, no telemetry, no `sudo`. See `SECURITY.md`.

**Checksums**

```
f0c87e5c7b391667a292fb6b6a34c20b0743304bc934fcdbc0faecb4c6e2844a  omarchy-theme.koplugin.zip
```
