# numberlink.koplugin

[![Release](https://github.com/ko-toolbox/numberlink.koplugin/actions/workflows/release.yml/badge.svg)](https://github.com/ko-toolbox/numberlink.koplugin/actions/workflows/release.yml) [![Latest release](https://img.shields.io/github/v/release/ko-toolbox/numberlink.koplugin?label=version)](https://github.com/ko-toolbox/numberlink.koplugin/releases/latest) [![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

A Numberlink plugin for [KOReader](https://github.com/koreader/koreader).


## Screenshot

![Screenshot](images/numberlink.png)

## Rules

Connect matching number pairs with continuous horizontal/vertical paths. Paths cannot cross or share cells. Every cell of the grid must be covered by exactly one path.

## Concept

Connect each pair of matching numbers on the grid with a continuous path.
Paths may not cross or branch, and every cell in the grid must be covered
by exactly one path.

## Features

- **Multiple grid sizes** — 5×5, 7×7, 9×9, 10×10
- **Hint** — two taps, working in a whole coloured path rather than cells
- **Three difficulty levels** — Easy (many short paths), Medium, Hard
  (fewest, longest paths, more reasoning)
- **No guessing** — every puzzle has exactly one solution and is checked by
  a solver that only uses reasoning a player can do
- **Path drawing** — drag or tap-to-extend to draw paths
- **Auto-clear** — drawing over an existing path segment removes it from that point
- **Check** — highlights uncovered cells and crossing paths
- **Reveal solution** — shows the full solution
- **Undo** — step back one path segment at a time
- **Auto-save** — game state saved and restored on next launch

## Controls

| Action | How |
|--------|-----|
| Start a path | Tap a numbered cell |
| Extend a path | Tap adjacent cells in sequence |
| Retract a path | Tap the last segment again |
| Clear a full path | Long-press any segment of that path |
| Undo last segment | Tap **Undo** |
| Check progress | Tap **Check** |
| New game | Tap **New game** |
| Change grid size | Tap **Size** |
| Change difficulty | Tap **Difficulty** |
| Show rules | Tap **Rules** |

## Why e-ink friendly?

Paths are rendered as thick lines between cell centres — static between taps,
requiring only a small screen region to be refreshed per interaction.

## License

GPL-3.0
