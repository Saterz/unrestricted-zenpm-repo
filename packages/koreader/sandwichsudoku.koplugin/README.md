# sandwichsudoku.koplugin

[![Release](https://github.com/ko-toolbox/sandwichsudoku.koplugin/actions/workflows/release.yml/badge.svg)](https://github.com/ko-toolbox/sandwichsudoku.koplugin/actions/workflows/release.yml) [![Latest release](https://img.shields.io/github/v/release/ko-toolbox/sandwichsudoku.koplugin?label=version)](https://github.com/ko-toolbox/sandwichsudoku.koplugin/releases/latest) [![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

A Sandwich Sudoku plugin for [KOReader](https://github.com/koreader/koreader).

## Screenshot

![Screenshot](images/sandwichsudoku.png)

## Rules

Standard 9×9 Sudoku rules plus **sandwich clues**: each row/column clue shows the sum of all digits sandwiched between the 1 and the 9 in that line. The 1 and 9 themselves are not included in the sum.

## Features

- **Four difficulty levels** — Easy, Medium, Hard and Expert, each guaranteeing the grid is solvable by pure deduction with no guessing
- **Sandwich clue display** — row and column clues shown at grid edges
- **Note mode** — pencil in candidate digits
- **Check** — highlights incorrect cells and sandwich sums
- **Hint** — reveals the next deduction in three taps: where to look, which technique and digit, then the value itself
- **Reveal solution** — shows the full solution
- **Undo** — step back through your moves
- **Auto-save** — game state saved and restored on next launch

## Installation

1. Download `sandwichsudoku.koplugin.zip` from the [latest release](../../releases/latest).
2. Extract into the `plugins/` folder of your KOReader data directory.
3. Restart KOReader.
4. Open the menu → **Tools** → **Sandwich Sudoku**.

## Controls

| Action | How |
|--------|-----|
| Select a cell | Tap it |
| Enter a digit | Tap the digit button |
| Erase a cell | Tap **Erase** |
| Toggle note mode | Tap **Note: Off / On** |
| Undo last move | Tap **Undo** |
| Check progress | Tap **Check** |
| Get a hint | Tap **Hint** (tap again to go deeper) |
| New game | Tap **New game** |
| Change difficulty | Tap **Difficulty** |
| Show rules | Tap **Rules** |

## License

GPL-3.0 — see [LICENSE](LICENSE).
