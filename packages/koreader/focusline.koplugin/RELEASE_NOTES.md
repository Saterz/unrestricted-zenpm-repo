# v0.3.1 · 2026-11-29

## Hardening

- Focusline's `lib/` and `ui/` modules now live under their own `focusline/` subfolder inside the plugin (e.g. `focusline/lib/settings.lua` instead of `lib/settings.lua`), and every internal `require(...)` was updated to match. KOReader puts every enabled plugin's folder on one shared Lua module search path, so a bare name like `lib/settings` could in principle collide with an identically-named file from another installed plugin and load the wrong one. This closes that latent risk for Focusline.
- This is a defensive change, not a confirmed fix for a specific bug: it was made while investigating a report of Focusline's "Focusline reading marker" entry disappearing from the Typeset menu after updating the plugin through a community plugin-manager. The investigation did not reproduce a module collision, and on the affected device simply **restarting KOReader** made the menu entry reappear, which points at KOReader (or the plugin-manager) not re-scanning the plugin list until a full restart, rather than at Focusline itself.
- **If the "Focusline reading marker" entry is missing from Typeset after installing or updating via a plugin manager, try fully restarting KOReader first** - that alone has resolved it for at least one reporter.

See [CHANGES.md](https://github.com/MRHRTZ/focusline.koplugin/blob/main/CHANGES.md) for the full changelog.

# v0.3.0 · 2026-11-29

Adds persistent highlights, a real visual custom color picker, and ten new edge-image pictures.

## What's new

- **Persistent highlights**: a new **Lock** button on the marker popup freezes the marker's current look into a brand new, independent highlight right where it is standing. The live marker keeps moving as usual; keep as many persistent highlights as you like, each with its own note, style and color, unaffected by the marker or by turning Focusline off. Tap one for its own popup (colors, Note, Style, **Delete**, More).
- **Custom color**: the last swatch is now Custom color, opening a real visual hue/saturation/value picker instead of a fixed color, applied as soon as you tap Apply.
- **Style/Edge Image submenu**: the popup's Style button now opens a small chooser for either the style picker or the edge-image picker.
- **Edge image None row**: turn the decorative picture off from the picker itself, no separate toggle needed.
- **Ten new edge-image pictures**: two cats, a cat head, a chick, two fish, two stars, an onigiri and an autumn leaf.

Full instructions and screenshots are in the [README](https://github.com/MRHRTZ/focusline.koplugin#readme). Full history in [CHANGES.md](https://github.com/MRHRTZ/focusline.koplugin/blob/main/CHANGES.md).

focusline.koplugin.zip and focusline.koplugin.v0.3.0.zip are the same file.

# v0.2.0 · 2026-11-25

Adds auto-advance modes, a persistent marker, two new styles, and seven decorative underlines.

## What's new

- Two new styles: **Border** (like Box, but outline only, no fill) and **Pinned** (a pale tinted band with a text-selection-style handle at the very start and very end of the marked text).
- Seven ornamental underlines modeled on decorative page dividers: diamonds, flourish, leaves, scroll, flower, bow and quill. 17 styles in total.
- "Lighten" was removed since it looked the same as Box on screen. Books that still have an old "Lighten" marker keep working; it is shown as Box instead.
- **Auto-advance** now has two modes: **Manual** (a fixed interval you set, as before) and **Auto** (the time is worked out from the sentence's word count and a reading speed you set, so long sentences get more time than short ones).
- **Persistent marker**, on by default: turning pages yourself no longer moves the marker off its sentence. A new **Move marker to this page** action brings it to the page you are looking at when you want that. Turn this off to get the old jump-to-top behavior back.
- The default quick-style cycle list now includes Border and Pinned; existing custom cycle lists are left untouched.
- Style previews, including all the new ones, invert correctly in night mode.

Full instructions and screenshots are in the [README](https://github.com/MRHRTZ/focusline.koplugin#readme). Full history in [CHANGES.md](https://github.com/MRHRTZ/focusline.koplugin/blob/main/CHANGES.md).

`focusline.koplugin.zip` and `focusline.koplugin.v0.2.0.zip` are the same file.

# v0.1.0 · 2026-11-25

First release of Focusline, a reading marker for KOReader that highlights the sentence or word you are reading and moves with you.

## Install

1. Download `focusline.koplugin.zip` below and unzip it.
2. Copy the `focusline.koplugin` folder into KOReader's `plugins` folder on your device.
3. Restart KOReader, open a book, tap the page icon in the top menu, then **Focusline reading marker** → **Enable for this book**.

Full instructions with pictures are in the [README](https://github.com/MRHRTZ/focusline.koplugin#readme).

## What's in it

- Marks one sentence or one word at a time. Chapter titles and paragraphs are kept apart.
- Six styles: Box, Lighten, Underline, Strikethrough, Invert, Underline (wavy).
- Eight colors, each labelled with its name.
- Optional small picture beside the marked line (Flower, Star, Leaf, Arrow, or your own PNG/SVG).
- Page-turn buttons and Bluetooth page turners move the marker; the page turns by itself at the end. On by default.
- The marker is on the same sentence when you reopen the book. On by default.
- Auto-advance at a speed you set.
- Tap the marker to change its color or style, add a note, or adjust it.
- Works in day and night mode, in EPUB, FB2, MOBI, TXT, HTML, and in PDF/DJVU files that contain real text.

`focusline.koplugin.zip` and `focusline.koplugin.v0.1.0.zip` are the same file.
