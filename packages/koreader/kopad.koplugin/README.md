<div align="center">
  <h1>kopad</h1>
  <p>A gamepad as a reading remote.</p>
  <p>by <a href="https://sypian.ski/">Jakub Sypiański</a> · License: AGPL-3.0</p>
  <p>Updated 13 October 2026</p>

  [![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
  ![Platform](https://img.shields.io/badge/platform-KOReader%202026.07%2B-brightgreen)
</div>

> **Part of the KOReader family.** Related apps:
> [Rosetta](https://github.com/sypianski/rosetta.koplugin), a translation under the book text;
> [Hairline](https://github.com/sypianski/hairline.koplugin), a thin progress bar at the bottom edge;
> [KoTheme](https://github.com/sypianski/kotheme.koplugin), rounded corners and thinner borders;
> and others.

A [KOReader](https://github.com/koreader/koreader) plugin that turns a connected **gamepad** into a reading controller — page-turning, menu navigation, and selecting words or sentences for highlight / dictionary / AI lookup.

> *Kopad* — KO(Reader) + (game)pad.

E-readers and reading-mode laptops often sit far from your hands. A gamepad is more relaxed than a keyboard, easier to use one-handed in a recliner or in bed. *Kopad* maps the standard SDL3 gamepad layout to reading actions and adds a word/sentence selector you can drive entirely with the D-pad and the face buttons.

## Install

**KOReader 2026.07 or newer** (stock, e.g. the Flatpak release) works as is: it has built-in gamepad support and kopad takes over its `GamepadButtonDown` / `GamepadAxisMotion` events. No patch, no userpatch.

Older KOReader builds need SDL3 gamepad support from a separate patch: `sdl3_gamepad.patch` (button/axis key events) plus the `1-lstick-keys.lua` userpatch (separate L-stick keys). Those builds are still supported through key events, but the patch and userpatch are obsolete on 2026.07+. The patch files are not part of this repository.

Copy the files of this repository into a folder named `kopad.koplugin/` (the name must end in `.koplugin`) inside KOReader's `plugins/` directory:

| Platform | Path |
|---|---|
| Linux (native) | `~/.config/koreader/plugins/` |
| Linux (Flatpak) | `~/.var/app/rocks.koreader.KOReader/config/koreader/plugins/` |
| Other | `koreader/plugins/` on the device |

Restart KOReader, plug in a gamepad and enable the plugin under *menu > more tools > kopad > Enable kopad*.

## What it does

On KOReader 2026.07+ the plugin takes over the gamepad events and maps them to reading actions. The full description of the controls (reading, the quick-action wheel, menus and dialogs, point from-to, the selection, PDF / DjVu, text fields and dictation, input paths) lives in one place: **[CONTROLS.md](CONTROLS.md)**. The same map is available on-device under *menu > kopad > Button cheat sheet*.

Written for a Steam Deck / DualSense (via Steam Input) on stock KOReader 2026.07+. LT/RT are the lower trigger buttons under the index fingers; LB/RB the bumpers above them. The most important controls:

| Button | Action |
|---|---|
| **RT** / **LT**, **RB** / **LB**, **D-pad** | next / previous page |
| **Select** / **Start** | top menu / bottom menu (font, margins, contrast) |
| hold **A** / **Y** + D-pad; tap **A** | select words / sentences; point from-to labels |
| hold **B** + D-pad; tap **B** | font size and margins (PDF: zoom / fit); back to the previous location |
| **R-stick**; hold **X** + D-pad | quick-action wheel; menu / footer / history / files |

See [CONTROLS.md](CONTROLS.md) for everything else, including the menu and dialog controls and the PDF / DjVu scope.

### Button remapping (gamepad layouts)

Button names in this README and in [CONTROLS.md](CONTROLS.md) are Xbox-style **roles** (A = bottom face button, etc.). On KOReader 2026.07+ you can tell kopad which physical button plays which role, per known pad layout:

- **menu → kopad → Gamepad layout (this device)** picks the layout of the pad used on *this* device. The choice is stored in `settings/kopad_device.lua`, which koligilo never syncs, so a Steam Deck and a reader can use different pads. Layouts (a closed list; `xbox` is the default):

  | Menu entry | Layout id | Default mapping |
  |---|---|---|
  | *Xbox / generic* | `xbox` | identity: A/B/X/Y by position (default) |
  | *PlayStation (DualShock / DualSense)* | `playstation` | identity: same positions as Xbox, only the symbols differ |
  | *Nintendo (A/B and X/Y swapped)* | `nintendo` | A↔B and X↔Y swapped, so "press A" means the A-labelled key (printed A is on the right) |
  | *Valve (Steam Deck / Steam Controller)* | `valve` | identity: same positions as Xbox (A/B/X/Y); only the printed labels differ — *View* is Select, *Menu* is Start, L1/R1 are the bumpers (LB/RB), L2/R2 the triggers (LT/RT) |

  Known limitation: the Steam Deck back paddles (L4/L5/R4/R5, SDL button ids 16+) are not remappable. KOReader 2026.07+ does not pass them on (no stock mapping, and Steam Input usually does not expose them), so kopad never sees them and they have no entry in the layout vocabulary.
- Per-layout overrides live in `settings/kopad.lua` under `padmap` (shared; koligilo syncs and edits it):

```lua
["padmap"] = {
    ["version"] = 1,
    ["layouts"] = {
        ["nintendo"] = { ["south"] = "a", ["east"] = "b" },   -- keep A/B by position
        ["xbox"]     = { ["ltrigger"] = "rt", ["rtrigger"] = "lt" },
    },
    ["actions"] = { ["rb"] = "top_menu", ["select"] = "next_page" },   -- optional, see below
    ["quick"] = { ["reading"] = { ["up"] = "toc", ["left"] = "back_location" } },   -- optional
},
```

Keys are physical controls by position — `south east west north back start lshoulder rshoulder ltrigger rtrigger` — and values are roles — `a b x y select start lb rb lt rt`. A button may take a trigger role and vice versa. Controls not listed keep the layout's default. Anything malformed (other `version`, unknown names, wrong types) is skipped with a log warning; with no data kopad behaves exactly as without remapping. The D-pad, sticks, Guide/L3/R3 and the older patched-build key path are not remappable, and when kopad passes an event through to KOReader (kopad off, a dialog on top), KOReader sees the physical button. The pure logic is `padmap.lua`, tested by `lua tests/padmap_test.lua`.

**Changing what a role does.** `actions` goes one step further: it says what a *role* does while you are plainly reading, e.g. RB opening the top menu (where KOReader's settings live) instead of turning the page. It is keyed by role, not by physical button, so it is shared by every layout and survives switching pads. Values (a closed list, grouped as in the koligilo panel): pages — `next_page prev_page pages_forward_10 pages_back_10 next_chapter prev_chapter first_page last_page back_location forward_location goto_page skim`; menus — `top_menu footer_menu config_menu`; book — `toc bookmarks toggle_bookmark next_bookmark prev_bookmark book_map page_browser fulltext_search book_status book_info reading_progress`; library — `history file_browser last_book favorites collections`; selection and dictionary — `sentence_select highlights word_walk crosshair dict_lookup` (`crosshair` is kept for older koligilo data and now opens the word level, like `word_walk`); display — `font_bigger font_smaller zoom_in zoom_out zoom_fit_width zoom_fit_page night_mode rotate full_refresh frontlight_toggle frontlight_up frontlight_down`; other — `screenshot cheat_sheet x_modifier none`. Most of them send the same KOReader event its own gestures and profiles use, so an action KOReader has no handler for on this device or document (frontlight on a desktop, font size in a PDF, zoom in an EPUB, `reading_progress` without the statistics plugin) does nothing. Defaults: A `sentence_select`, X `x_modifier`, Y `highlights`, LB/LT `prev_page`, RB/RT `next_page`, Select `top_menu`, Start `config_menu` (until kopad TASK-13: `footer_menu`; the footer mode toggle stays on **X** + D-pad ↓); B has no default action id; it goes back to the previous location, like `back_location`. Roles not listed keep their default.

An override applies only in the idle reading context: the book itself is on top (no menu, list, dialog, dictionary popup or selection) and no X combo is pending. Everywhere else the role keeps what it does today (RB still closes a selection and turns the page, and switches menu categories, LT/RT still turn menu pages, X + D-pad / X + LB / X + RB still reach the menus, TOC and bookmarks), and in the file browser buttons act as before. `sentence_select`, `word_walk` and `crosshair` need the selector (EPUB and other reflowable documents); in a PDF the press is swallowed. `highlights` works in a PDF too. The cheat sheet in the menu lists the roles you changed. kopad versions without this stage ignore the `actions` key and read `layouts` as before. koligilo edits it in the panel under *Wtyczki → Ustawienia wtyczek → Gamepad (KOPad): akcje w czytaniu*.

**The quick-action wheel.** `quick` (optional, PC-021) holds the two sets of the R-stick wheel: `reading` (EPUB and PDF) and `files` (the file browser). A set maps a stick direction — `up up_right right down_right down down_left left up_left` — to an action from the list above. A set you give **replaces** the built-in one whole: a direction it does not name is empty (`none` too), and an empty set means the R-stick does nothing there. `x_modifier` is never allowed, and `files` takes only actions that work without a book: `history favorites collections last_book top_menu file_browser night_mode rotate full_refresh frontlight_toggle frontlight_up frontlight_down screenshot cheat_sheet`. Bad entries are skipped with a warning; a missing set is the built-in one. kopad versions without the wheel ignore the key. koligilo edits it in the same card, tab *Koło szybkich akcji*.

## Technical notes

### How it works

- **padmap.lua** — pure (KOReader-free) remapping layer: physical SDL button/trigger → logical role, per layout (see Button remapping).
- **padnav.lua** — gamepad event handler. Maps buttons + axes (`Gamepad*` events on KOReader 2026.07+, key events on older patched builds) to KOReader events.
- **kopad_hints.lua** — pure (KOReader-free) labels of point from-to: the eight pad symbols placed by position at the sentences, and the pointer that turns the pressed symbols into a sentence and its first visible word (B). Knows no document type: EPUB and PDF hand it word boxes and sentences as word-index ranges.
- **selector.lua** — the selection overlay: sentence, word, highlight and point from-to modes, ranges, page crossing. Pulls visible word positions and sentences from the bundled `paginmapo.lua` (Ido for "page-map"); in PDF / DjVu its `PagedOverlay` takes them from `pdfwords.lua`.
- **pdfwords.lua** — pure word source for PDF / DjVu: KOReader's `getTextBoxes` lines turned into the overlay's word list (page boxes, sentence ends, lines), sentences grouped by `paginmapo.lua`, words in reading order.
- **pdfpara.lua** — pure paragraph detection for PDF / DjVu pages from the text-line rectangles (one or two columns; line pitch, first-line indent, short last line, list markers). Gives the paragraph numbers behind **LT / RT** and ↑ / ↓ in a PDF.
- **wheel.lua** — turns plain `ButtonDialog`s into a radial menu (wraps `ButtonDialog.init`, replaces only the dialog's content, so button callbacks keep working); glyphs come from KOReader's bundled Nerd Font symbols.
- **keyhints.lua** — while kopad is on, hides KOReader's keyboard-shortcut letter labels (q w e r t y…) on file browser covers/lists; restored verbatim when kopad is switched off (nothing is persisted).
- **focushand.lua** — a `☞` on the menu item the pad has focused (the top menu, the file browser in list and cover view, history, the table of contents, …), kopad's own and independent of keyreader. It sits in the square KOReader reserves for the shortcut letter (the check mark slot in the top menu), so no layout changes.
- **padconfirm.lua** — puts the pad letters on the buttons of confirmation and value dialogs (wraps the dialogs' `init` once, prefixes `ok_text` / `cancel_text` / `choice*_text`; circled letters when a bundled font has them) and presses the labelled button for **A** / **B** / **X** / **Y**.
- **padopen.lua** — opens every connected gamepad: KOReader itself opens only the first one, so a second pad (e.g. an 8BitDo next to the Steam Deck's own controller) sent nothing.
- **kopad_trace.lua** — optional flag-file-gated diagnostic trace (see Diagnostics).
- **main.lua** — glues the two together as a `WidgetContainer` and relays the `Gamepad*` broadcasts to `padnav.lua`.

### Working with other plugins

kopad is the only plugin in the family that reads the gamepad. Another plugin that wants pad control publishes the actions it can do through `pluginaro` (the shared opt-in registry, `pluginaro.lua`, vendored here) and kopad calls them; the plugin does not read the pad itself. Every such integration is off by default, is switched on in the *host* plugin's menu, and does nothing if either side is missing. Visel is the only one today. The rules, the visel contract and a checklist for adding another are in [`CLAUDE.md`](CLAUDE.md); to propose one, open an issue.

### Diagnostics

If kopad seems to do nothing on a device (and KOReader gives you no log), switch on the on-device trace by creating an empty flag file in KOReader's settings directory:

```sh
touch ~/.var/app/rocks.koreader.KOReader/config/koreader/settings/kopad-trace   # Flatpak
# native Linux: ~/.config/koreader/settings/kopad-trace ; other devices: koreader/settings/kopad-trace
```

From then on (no restart needed, the flag is re-checked every ~2 s) `kopad-trace.log` next to it collects timestamped lines: the mtimes of `main.lua` / `padnav.lua` / `keyhints.lua` (which code actually loaded), the result of loading each sub-module, the `enabled` state, every `Gamepad*` event reaching kopad and why `padnav.lua` passed it through or which handler consumed it. Remove the flag file to stop; without it nothing is written. The log is capped (~256 KB, then only the newest ~64 KB are kept) and rate-limited (~20 lines/s, repeated stick events are collapsed). Implemented in `kopad_trace.lua`; the plugin works without that file.

### Bundled `paginmapo.lua`

This plugin vendors `paginmapo.lua` — a 411-line CRengine helper that extracts visible words with screen positions and xpointer anchors. It is also used by sibling plugins keyreader, marjenoti, and assistant. Each ships its own copy so they remain runtime-independent.

If you maintain a fork or copy and edit `paginmapo.lua` here, keep it identical to the upstream copies in those plugins.

### Compatibility

Targets stock KOReader 2026.07+ (the `Gamepad*` event interface was taken from the 2026.07.1 Flatpak sources; the new handlers are unit-tested against mocks, not yet confirmed on the Steam Deck). Earlier tested with a generic Bluetooth gamepad on KOReader 2026.03 desktop Linux with the patched SDL3 backend, which keeps working through key events.

### Tests

The automated tests: the remapping layer (`padmap.lua`), the pad wiring in `padnav.lua` (action overrides, contexts, the selection in an EPUB, dialogs, letter holds), the wheel's sectors, pages, stick directions, titles, taps, glyphs and controller (`wheel.lua`), and the selection overlay (`selector.lua`):

```bash
lua tests/padmap_test.lua              # padmap.lua (pure remapping)
lua tests/padnav_test.lua              # padnav.lua wiring, with KOReader stubs
lua tests/padnav_lifecycle_test.lua    # polled holds end, suppressed keys restored
lua tests/padconfirm_test.lua
lua tests/padopen_test.lua
lua tests/wheel_test.lua
lua tests/selector_test.lua
lua tests/kopad_hints_test.lua
lua tests/pdfwords_test.lua
lua tests/pdfpara_test.lua
lua tests/sentence_end_test.lua        # one sentence-end rule for PDF, agrees with paginmapo
```

There are also `pdfhl_test`, `pdftext_test`, `statusbar_test`, `vkb_test`, `keyhints_test` and `focushand_test`. Run them all from the repo root: `for t in tests/*_test.lua; do lua $t || echo FAIL $t; done`.

`selector_test.lua` drives the selection overlay (`selector.lua`) on a fake three-page document: sentence, paragraph, word and line moves, page crossing, ranges (RT held: by word and line; right after a label by whole sentences, and what ends that phase), level switches, highlights, point from-to (label -> words, B back to the labels). `kopad_hints_test.lua` checks the labels of point from-to (`kopad_hints.lua`): placement by position, two symbols, unique, at most 56, the prefix filter, **B**, a label = its sentence's first visible word, RTL.

## How this was made

kopad was written largely by Claude, working from my specifications and
under my direction ("vibe coding"). I reviewed and tested the results, but
the code has not had an independent audit. Treat it as you would any young
project and report what you find.

## Feedback

kopad is a young project. If something breaks, behaves oddly or is missing, tell me:

<!-- feedback-form: https://sypian.ski/uwagi/?app=kopad -->
- [Open an issue on GitHub](https://github.com/sypianski/kopad.koplugin/issues/new). Bug reports, ideas and questions are all fine there; include your KOReader version and your gamepad model.
- Or email jakub.sypianski@gmail.com.

## Support

kopad is free. If it is useful to you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/sypianski).

## License and credits

kopad is licensed under the GNU Affero General Public License v3.0 (AGPL-3.0), see [LICENSE](LICENSE).

kopad matches KOReader's license. It vendors `paginmapo.lua`, a CRengine word-extraction helper that is shared with the sibling plugins (see Technical notes).

---

<p align="center">kopad · <a href="https://sypian.ski/">Jakub Sypiański</a> · AGPL-3.0</p>
