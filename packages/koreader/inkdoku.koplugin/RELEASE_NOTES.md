# v1.1.1 · 2026-09-17

## Changes
- Larger digits on the board: 72% of the cell instead of 62%.
- Given digits use the same regular weight as your entries; they are told apart by color (black vs gray).
- Digits follow KOReader's UI font, so they match the rest of the screen when ZenOS or a UI font patch changes it.

Install: download Source code (zip), rename the folder to `inkdoku.koplugin`, copy it into `koreader/plugins/` and restart KOReader.

# v1.1.0 · 2026-09-16

## New
- Choose the mistake limit from the pause screen: 3, 5 or unlimited.

## Fixes
- The grid no longer shows through after closing a dialog.

Install: download Source code (zip), rename the folder to `inkdoku.koplugin`, copy it into `koreader/plugins/` and restart KOReader.

# v1.0.0 · 2026-09-16

First release of Inkdoku, a Sudoku plugin for KOReader tuned for e-ink touch screens.

## Features
- 6 difficulty levels: Easy, Medium and Hard are generated on the device with a unique solution; Expert, Master and Extreme come from 900 bundled rated puzzles.
- Pencil notes, undo, erase, 3 hints, 3-mistake limit.
- A correct entry locks the cell and clears that digit from notes in its row, column and box.
- Digits placed in all 9 cells are dimmed on the number pad.
- Same-digit outlines and a brief frame around a finished row, column or box.
- Autosave, auto-pause on sleep, portrait lock while playing.
- Partial refresh to reduce e-ink flicker.
- English and Vietnamese, following KOReader's language.

## Install
Download `Source code (zip)`, rename the extracted folder to `inkdoku.koplugin`, copy it into `koreader/plugins/` and restart KOReader. Sudoku appears under **More tools**. It can be installed alongside sudoku.koplugin.
