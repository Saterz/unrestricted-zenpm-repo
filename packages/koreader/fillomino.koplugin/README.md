# fillomino.koplugin

[![Release](https://github.com/ko-toolbox/fillomino.koplugin/actions/workflows/release.yml/badge.svg)](https://github.com/ko-toolbox/fillomino.koplugin/actions/workflows/release.yml) [![Latest release](https://img.shields.io/github/v/release/ko-toolbox/fillomino.koplugin?label=version)](https://github.com/ko-toolbox/fillomino.koplugin/releases/latest) [![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

A Fillomino puzzle plugin for [KOReader](https://github.com/koreader/koreader).

## Screenshot

![Screenshot](images/fillomino.png)

## Rules

Fill every cell so that each group of orthogonally connected cells sharing the same number has exactly that many cells. Two same-number groups may not touch orthogonally. Given clue numbers are fixed.

## Features

- **Multiple grid sizes**
- **Three difficulty levels** — Easy (about half the cells given, a clue in every region), Medium, Hard (the fewest clues)
- **Logic only** — every puzzle has exactly one solution, reachable without guessing
- **Check** — highlights constraint violations
- **Hint** — two taps: the first says which cell is about to give, the second acts on it. A cell that contradicts the solution is always reported before a fresh one is revealed
- **Auto-save** — puzzle state saved and restored on next launch

## Installation

1. Download `fillomino.koplugin.zip` from the [latest release](../../releases/latest).
2. Extract into the `plugins/` folder of your KOReader data directory.
3. Restart KOReader.
4. Open the menu → **Tools** → **Fillomino**.

## Controls

| Action | How |
|--------|-----|
| Select a cell | Tap it |
| Enter a number | Tap the digit button |
| Erase a cell | Tap **Erase** |
| Check progress | Tap **Check** |
| New puzzle | Tap **New game** |
| Show rules | Tap **Rules** |

## License

GPL-3.0 — see [LICENSE](LICENSE).
