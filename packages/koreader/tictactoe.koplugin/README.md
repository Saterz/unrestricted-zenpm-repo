# tictactoe.koplugin

[![Release](https://github.com/ko-toolbox/tictactoe.koplugin/actions/workflows/release.yml/badge.svg)](https://github.com/ko-toolbox/tictactoe.koplugin/actions/workflows/release.yml) [![Latest release](https://img.shields.io/github/v/release/ko-toolbox/tictactoe.koplugin?label=version)](https://github.com/ko-toolbox/tictactoe.koplugin/releases/latest) [![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

A Tic-Tac-Toe plugin for [KOReader](https://github.com/koreader/koreader), with the classic
3×3 game and the ultimate one: nine small boards inside a big one.

## Screenshot

![Screenshot](images/tictactoe.png)

## Rules

**Classic.** X and O take turns on a 3×3 board. Three in a row, a column or a diagonal win; a
full board with no line is a draw.

**Ultimate.** Nine small boards make one big board.

- The cell you play in a small board sends your opponent to the small board in the same
  position. The boards where you may play are framed.
- If that board is already won or full, your opponent may play in any open board.
- Three in a row in a small board wins it: it closes and shows a large mark. A full small board
  with no line counts for nobody.
- Three won boards in a row win the game. If no line is possible any more, the game is a draw.

X always moves first.

## Features

- **Two games** — Classic (3×3) and Ultimate (9 boards), switched from the menu
- **1 or 2 players** — against the computer, playing X or O, or with a friend on the same reader
- **Computer, three levels** — in Classic, Hard never loses, Medium blocks your threes but
  slips up, Easy plays at random but takes a win; in Ultimate, a Monte Carlo search (at most
  ~2 s per move on an e-reader at Hard) that always takes a winning move and, from Medium up,
  never hands you one
- **Undo** — against the computer, takes back your move and its reply
- **Statistics** — won, lost and drawn games against the computer, per game and level
- **Auto-save** — the game in progress is restored on next launch

## Installation

1. Download `tictactoe.koplugin.zip` from the [latest release](../../releases/latest).
2. Extract into the `plugins/` folder of your KOReader data directory.
3. Restart KOReader.
4. Open the menu → **Tools** → **Games** → **Tic-Tac-Toe**.

## Controls

| Action | How |
|--------|-----|
| Play | Tap a cell |
| Undo | Tap **Undo** |
| Classic or Ultimate, players, level | ☰ menu |
| Show rules | ☰ menu → **Rules** |

## License

GPL-3.0 — see [LICENSE](LICENSE).
