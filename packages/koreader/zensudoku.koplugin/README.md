# Zen Sudoku for KOReader

A calm, e-ink friendly sudoku plugin for [KOReader](https://github.com/koreader/koreader) (Kindle, Kobo, PocketBook…).

<img src="screenshot.png" width="420" alt="Sudoku on a Kindle">

- **Digit first:** pick a number at the bottom, then tap every cell where it goes
- **Highlight:** the selected digit is highlighted everywhere on the board, notes included
- **Pen / Notes switch** for pencil marks; placing a digit clears it from notes in its row, column and box
- **3 difficulties, 180 built-in puzzles**, each with a unique solution, rated by the techniques needed
- **5 hearts** (a wrong digit costs one) and **5 hints** per puzzle
- **Your own backgrounds:** a random image from a folder for every new game
- Progress is saved after every move

## Install

1. Download `zensudoku.koplugin.zip` from [Releases](../../releases/latest) and unzip it.
2. Connect the device over USB and copy the `zensudoku.koplugin` folder into `koreader/plugins/`.
3. Restart KOReader (menu → Exit → Restart KOReader).
4. Open it: top menu → 🔧 **Tools** → **Zen Sudoku** (at the end of the list, maybe on page 2).

## Backgrounds

Put any `.jpg` / `.png` images into `koreader/sudoku-backgrounds/` (the folder is created on first launch).
Each new game picks a random one; ⚙ → *Next background* switches it. Portrait images around
the screen size (1072×1448 on a Kindle Paperwhite/Basic 2024) look and load best. No images → plain white.

## Controls

| | |
|---|---|
| tap a digit | select it (tap again to deselect) |
| tap a cell | place the selected digit (Pen) or toggle it as a note (Notes) |
| ★ / Change difficulty | new game: Easy, Medium, Hard |
| ⚙ | new game, restart puzzle, next background |
| ⌂ | close |

## Compatibility

- Tested on a Kindle Basic 2024 (11th gen, firmware 5.20.2) with KOReader 2026.07.1
- Needs a touch screen; no network needed; only tested on a black & white screen
- Layout is computed from the screen size; designed for portrait orientation

## Development

```sh
luajit test_logic.lua          # game rules + puzzle bank check
python3 gen_puzzles.py 60      # regenerate puzzles.lua (60 per difficulty)
```

`logic.lua` has no KOReader dependencies; `main.lua` draws the whole screen onto the framebuffer.

---

## По-русски

Zen Sudoku для KOReader. Установка: скачай `zensudoku.koplugin.zip` из [Releases](../../releases/latest),
распакуй, скопируй папку `zensudoku.koplugin` в `koreader/plugins/`, перезапусти KOReader.
Игра в меню **Инструменты (🔧) → Zen Sudoku**. Свои фоны клади в `koreader/sudoku-backgrounds/`.

MIT License
