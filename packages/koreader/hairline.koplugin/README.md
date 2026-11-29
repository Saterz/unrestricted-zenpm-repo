<div align="center">
  <h1>Hairline</h1>
  <p>A thin progress bar at the bottom edge.</p>
  <p>by <a href="https://sypian.ski/">Jakub Sypiański</a> · License: AGPL-3.0</p>
  <p>Version 0.1.0 · updated 24 July 2026</p>

  [![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
  ![Platform](https://img.shields.io/badge/platform-KOReader-brightgreen)
</div>

> **Part of the KOReader family.** Related apps:
> [Rosetta](https://github.com/sypianski/rosetta.koplugin), a translation under the book text;
> [KoTheme](https://github.com/sypianski/kotheme.koplugin), rounded corners and thinner borders;
> [Marjenoti](https://github.com/sypianski/marjenoti.koplugin), notes in the right margin;
> and others.

A [KOReader](https://github.com/koreader/koreader) plugin that reshapes the
reader's bottom progress bar into a minimal, full-width strip:

- **Stick the bar to the bottom screen edge** — eliminates the gap caused by
  the footer container's bottom padding *and* by the vertical centering inside
  the footer (the latter is what makes "Bottom margin: 0" alone insufficient
  when the bar is in *alongside* position).
- **Render the unread side fully transparent** — instead of painting a
  rectangle that competes with the page background (or shows as a visible
  outline in night/sepia mode), only the read portion, chapter tick marks,
  and the initial-position marker are drawn. The right side of the bar shows
  the page underneath it.
- **Adjustable bar height** — quick spinner for 1–30 px, separate from
  KOReader's deeper *Sizes and margins* submenu.

All three options live in *Status bar settings → Hairline*. Settings persist
in `settings/hairline.lua` next to your KOReader config.

## Install

Clone the repository (it is the plugin directory) into KOReader's `plugins/` folder under the name `hairline.koplugin`:

```sh
git clone https://github.com/sypianski/hairline.koplugin \
    ~/.config/koreader/plugins/hairline.koplugin
```

The path above is for native Linux. On other systems use the plugins folder of your KOReader:

| Platform | Plugins folder |
|---|---|
| Linux (native) | `~/.config/koreader/plugins/` |
| Linux (Flatpak) | `~/.var/app/rocks.koreader.KOReader/config/koreader/plugins/` |
| Kobo / Kindle / PocketBook | `koreader/plugins/` on the device |
| Android | `koreader/plugins/` in KOReader's storage folder |

Instead of cloning you can download the repository as a ZIP from GitHub and unpack it into the plugins folder; the folder must be named `hairline.koplugin`.

Restart KOReader. The new entry appears under *Tap centre top of screen > Settings > Status bar > Hairline*.

There are no prebuilt releases; the repository is the distribution.

## What it does

The three options live in *Status bar settings > Hairline*; settings persist in `settings/hairline.lua` next to your KOReader config. The description above lists what each does.

## Technical notes

**Origins.** Inspired by the **Crosspoint** firmware mode for the **xteink 4** e-reader, which renders its progress bar as a thin, flush-bottom strip, a look this plugin tries to reproduce on stock KOReader.

### How it works

The plugin monkey-patches three methods on
`apps/reader/modules/readerfooter.lua` at load time:

- **`updateFooterContainer`** — forces `self.bottom_padding = 0` before the
  container is rebuilt, then sets `horizontal_group.align = "bottom"` on the
  freshly created group so the progress bar drops to the bottom of its row
  instead of being vertically centred.
- **`init`** — re-applies the above plus the transparent `paintTo` on the
  progress bar instance for fresh book opens.
- **`addToMainMenu`** — injects our submenu into the existing
  `menu_items.status_bar.sub_item_table`, so the options appear inside the
  *Status bar* settings group rather than under *Tools → More tools*.

The transparent rendering is an instance-level override of
`ProgressWidget:paintTo` (only on the footer's `progress_bar`, not on every
progress widget in KOReader). It skips the background and border rectangles
entirely; only the filled fraction, chapter ticks, and initial-position
marker are painted. Chapter ticks remain drawn in the original
`bordercolor`, so they stay visible on top of the page underneath.

The plugin does *not* permanently mutate the user's
`progress_style_thin`/`progress_bar_position` settings. It only sets a few
fields on the existing footer instance per refresh; toggling either feature
off via the menu reverts the override on the next refresh.

### Compatibility

Tested on KOReader 2026.03 on Linux (Wayland / labwc, Raspberry Pi). The
plugin relies on `ReaderFooter`, `ProgressWidget`, and the `HorizontalGroup`
`align = "bottom"` mode — all stable KOReader APIs.

### Translations

User-facing strings use KOReader's central gettext domain (`koreader.mo`),
which means: if a translation for the exact English msgid happens to exist
upstream, you get it for free; otherwise the English source is shown. KOReader
does not provide per-plugin translation catalogues, so adding more languages
realistically means submitting the strings upstream once they stabilise. PRs
welcome either way.

## How this was made

Hairline was written largely by Claude, working from my specifications and
under my direction ("vibe coding"). I reviewed and tested the results, but
the code has not had an independent audit. Treat it as you would any young
project and report what you find.

## Feedback

Hairline is a young project. If something breaks, behaves oddly or is missing, tell me:

<!-- feedback-form: https://sypian.ski/uwagi/?app=hairline -->
- [Open an issue on GitHub](https://github.com/sypianski/hairline.koplugin/issues/new). Bug reports, ideas and questions are all fine there; include your KOReader version, your device and the version of Hairline (0.1.0).
- Or email jakub.sypianski@gmail.com.

## Support

Hairline is free. If it is useful to you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/sypianski).

## License and credits

Hairline is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0), see [LICENSE](LICENSE).

Hairline matches KOReader's license.

---

<p align="center">Hairline · <a href="https://sypian.ski/">Jakub Sypiański</a> · AGPL-3.0</p>
