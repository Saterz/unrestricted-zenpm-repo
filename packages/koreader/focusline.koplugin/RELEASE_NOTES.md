# v0.5.0 · 2026-12-23

## Edge position

- A new **Edge position** setting chooses where the edge image goes: beside every line of the marked text, or only its first or last line, on the left, the right or both sides. Until you choose, everything stays as it was: the left side of every line (the right side for the Arrow).
- Reachable from the Focusline menu, below **Edge image**, and from the marker and persistent-highlight popups, under **Style**. A persistent highlight keeps its own position, independent of the live marker.
- The edge image of a persistent highlight that starts or ends in the middle of a line no longer covers the words next to it.

## About and updates

- A new **About** entry at the end of the Focusline menu shows the installed version. Its **Check for updates** button looks for a newer release and, after asking, downloads and installs it. The download is checked before anything is replaced, and imported edge images are kept.

## Importing edge images

- A tap now picks a file. It used to take a long press, without saying so.
- An imported picture is used right away, instead of only being added to the end of the list.
- Two pictures with the same file name no longer overwrite each other. (Two that already did still share one file: delete both and import them again.)
- A file that is not a usable picture, or cannot be copied, now gives a message instead of an entry that shows nothing.
- Fixed a crash when long-pressing an imported picture to rename or delete it.
- Deleting a picture that is in use puts the marker back to the default one.

Updating from an older version: install this one by hand as usual. From here on, **About > Check for updates** does it for you.

See [CHANGES.md](https://github.com/MRHRTZ/focusline.koplugin/blob/main/CHANGES.md) for the full changelog.

# v0.4.1 · 2026-12-04

## Drawing notes

- The drawing canvas gained **Undo** and **Redo** buttons, next to Clear and Done. They step back and forward one stroke (or one Clear) at a time, a few steps deep, and gray out when there is nothing to undo or redo. History is per-session: closing and reopening the canvas starts fresh, same as before.
- Added a drawing-canvas screenshot to the README.

See [CHANGES.md](https://github.com/MRHRTZ/focusline.koplugin/blob/main/CHANGES.md) for the full changelog.

# v0.4.0 · 2026-12-04

## Granularity

- A new **Sentence (until comma)** granularity, alongside the existing Sentence and Word: it marks from one stop (sentence end or comma) to the next, so a long sentence can be read one clause at a time instead of all at once.

## Weight

- A new **Weight** option: **Thin**, **Medium** or **Bold**. It controls how thick the marker's lines are - the box/border outline, the pinned handle and bar, plain Underline, Strikethrough, every underline variant (including the dotted/dashed/wavy/zigzag ornament styles), and the connecting line under an ornament underline - independently of style and color. Medium is the original thickness and stays the default.
- Reachable from the Focusline menu (a new "Weight" row next to Style and Color) and from the marker and persistent-highlight popups, where tapping **Style** now offers a third option alongside Style and Edge Image.
- **Invert** draws no line, so it ignores weight; every other style's line gets thinner or thicker.
- A persistent highlight keeps its own weight, set at the time it was created or last changed, independent of the live marker or other persistent highlights.

## Drawing notes

- A highlight's **Note** button can now hold a freehand drawing as well as a typed note. The first time, it asks which to add: **Text** or **Drawing**. After that it opens straight into the one you last worked on.
- The drawing canvas is a white sheet you sketch on with a finger, a stylus or the mouse. **Clear** wipes it, **Done** saves it. Closing with Back or a tap outside saves it too.
- A small toolbar above the sheet controls the pen: **Color** (Black, Red, Blue, Green or a **Custom color** picked with the same hue/saturation dialog as the marker's own custom color), **Size** (Thin, Medium or Bold, each shown with a live preview dot), and **Eraser**, a toggle that paints white instead of ink, at a larger radius than the pen, until switched back. Choosing a color or size turns the eraser off again.
- The pen's last-used color and size are remembered and carried over to the next drawing, in any book - the same way the marker's own default color and style are.
- **Swap Drawing** (in the text editor) and **Swap Text** (on the canvas) switch between the two. A highlight keeps both; swapping deletes neither.
- Works the same for the moving marker and for persistent highlights. The marker's drawing travels with it as it moves, like its typed note does.
- Drawings are saved as PNG files in a `focusline_drawings` folder inside the book's `.sdr` folder, and removed when the highlight is deleted, the sheet is cleared, or the drawing is replaced.
- Known limits: no pressure or tilt, no undo (Clear only). A drawing is not shown on the page, in the bookmark list or in exports. If KOReader moves or copies a book, the `focusline_drawings` folder is not taken along. Not tested with a real stylus or on an e-ink screen.

See [CHANGES.md](https://github.com/MRHRTZ/focusline.koplugin/blob/main/CHANGES.md) for the full changelog.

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
