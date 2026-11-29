<div align="center">

# Kropki Sudoku for KOReader

**A Sudoku variant with dots, made for e-ink. Every puzzle has exactly one solution.**

[![Latest release](https://img.shields.io/github/v/release/shyndaliu/kropkisudoku.koplugin?style=flat-square&label=release)](https://github.com/shyndaliu/kropkisudoku.koplugin/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/shyndaliu/kropkisudoku.koplugin/ci.yml?branch=master&style=flat-square&label=tests)](https://github.com/shyndaliu/kropkisudoku.koplugin/actions/workflows/ci.yml)
[![Downloads](https://img.shields.io/github/downloads/shyndaliu/kropkisudoku.koplugin/total?style=flat-square)](https://github.com/shyndaliu/kropkisudoku.koplugin/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

<img src="assets/board.png" alt="A Kropki Sudoku board with white and black dots between cells" width="420">

[**⬇ Download the latest release**](https://github.com/shyndaliu/kropkisudoku.koplugin/releases/latest/download/kropkisudoku.koplugin.zip)

</div>

---

## How to play

Fill the grid so that every **row**, **column** and **3×3 box** has the digits **1–9** exactly once. The dots between cells give the rest of the clues:

| Dot | Meaning | Examples |
| :-: | --- | --- |
| ○ **White** | The two digits are **consecutive** | 4 ○ 5 &nbsp;·&nbsp; 8 ○ 7 |
| ● **Black** | One digit is **double** the other | 3 ● 6 &nbsp;·&nbsp; 4 ● 2 |
| *(none)* | **Neither** of the above is true | 3 &nbsp; 8 &nbsp;·&nbsp; 9 &nbsp; 1 |

> [!TIP]
> **1 and 2** are both consecutive *and* in a 1:2 ratio, so either dot can appear between them. Because every dot is shown, a missing dot is a clue too. It rules out a lot of digits.

## Features

- 🎲 **Unlimited puzzles.** A new puzzle is generated on the device, and each one is checked to have a single solution.
- 📶 **Four difficulty levels.** Easy, Medium, Hard, and Expert. Expert starts from an empty grid, so the dots are the only clues.
- ✏️ **Pencil marks.** Turn on Notes mode to write candidates. When you place a digit, it is removed from the notes in the same row, column and box.
- ↩️ **Undo, Hint, and Check.** Undo steps back through your moves. Hint fills in one correct cell. Check highlights any wrong cells.
- 💾 **Saves your game.** Your progress is saved when you close the game and when the device goes to sleep.
- ⏱️ **Timer.** Your solve time is shown when you finish.
- 🖋️ **Made for e-ink.** High-contrast drawing that only redraws the parts of the screen that changed.

## Installation

1. Download **[`kropkisudoku.koplugin.zip`](https://github.com/shyndaliu/kropkisudoku.koplugin/releases/latest/download/kropkisudoku.koplugin.zip)** from the latest release.
2. Unzip it. You get a folder named `kropkisudoku.koplugin`.
3. Copy that folder into KOReader's `plugins/` directory:

   | Device | Path |
   | --- | --- |
   | Kobo | `.adds/koreader/plugins/` |
   | Kindle | `koreader/plugins/` |
   | PocketBook | `applications/koreader/plugins/` |
   | Android | `koreader/plugins/` (internal storage) |
   | Desktop (Linux/macOS) | `~/.config/koreader/plugins/` |

4. Restart KOReader.
5. Open **☰ Menu → 🛠 Tools → Kropki Sudoku**.

To **update**, replace the folder with the new version. Your saved game is kept in `settings/kropki.lua`, so updating doesn't lose it.

## Controls

| Action | How |
| --- | --- |
| Select a cell | Tap it (tap it again to deselect) |
| Enter a digit | Tap **1–9**. Tapping the same digit again clears the cell. |
| Pencil marks | Tap **Notes: off** to switch to Notes mode, then tap digits |
| Clear a cell | **Erase** |
| Undo the last move | **Undo** |
| Get help | **Hint** fills in the selected cell, or a random cell if none is selected |
| Find mistakes | **Check** |
| Start over | **Restart** (same puzzle) or **New game** (choose a difficulty) |
| Leave | **✕** in the title bar, or the Back key. Your game is saved. |

## Compatibility

- Needs a **recent KOReader** (the plugin uses the `TitleBar` widget, added in 2022). Any release from 2023 onwards should work.
- Designed for **touchscreen** devices. On devices without touch you can open and close the game, but you can't move between cells.

## Troubleshooting

<details>
<summary><b>The plugin doesn't appear in the Tools menu</b></summary>

- Check that the folder is named exactly `kropkisudoku.koplugin`. It must not be nested inside another folder: `plugins/kropkisudoku.koplugin/main.lua` should exist.
- Check that it isn't disabled under **Tools → More tools → Plugin management**.
- Restart KOReader fully.
</details>

<details>
<summary><b>KOReader crashes or shows an error</b></summary>

Open an [issue](https://github.com/shyndaliu/kropkisudoku.koplugin/issues/new?template=bug_report.yml). Include your device, your KOReader version, and the end of `crash.log` from the KOReader folder.
</details>

<details>
<summary><b>I want to start fresh</b></summary>

Delete `settings/kropki.lua` from the KOReader folder.
</details>

---

## Development

The puzzle engine (`kropki_puzzle.lua`) is plain Lua with no KOReader dependencies, so you can test it on any computer.

```text
kropkisudoku.koplugin/
├── _meta.lua            # Plugin name, description and version (single source of truth)
├── main.lua             # KOReader UI: board widget, game screen, menu entry, save/load
├── kropki_puzzle.lua    # Generator + solver (pure Lua, no KOReader imports)
├── tests/
│   └── puzzle_spec.lua  # Engine tests, run with LuaJIT
├── assets/board.svg     # README illustration
├── Makefile             # lint / test / dist / notes
└── .github/workflows/   # CI and release automation
```

### Requirements

- [LuaJIT](https://luajit.org/), which is what KOReader runs
- [luacheck](https://github.com/lunarmodules/luacheck) for linting
- `zip`

```sh
brew install luajit luacheck          # macOS
sudo apt install luajit lua-check zip # Debian/Ubuntu
```

### Common tasks

```sh
make            # lint + test
make test       # run engine tests
make lint       # luacheck
make dist       # build dist/kropkisudoku.koplugin.zip
make version    # print the version from _meta.lua
make notes      # print this version's CHANGELOG section
```

### Trying it on a device or the emulator

Copy or symlink the repository into KOReader's `plugins/` folder under the name `kropkisudoku.koplugin`. With the [KOReader desktop emulator](https://github.com/koreader/koreader/blob/master/doc/Building.md):

```sh
ln -s "$PWD" /path/to/koreader/plugins/kropkisudoku.koplugin
```

### How puzzles are generated

1. Fill a random valid 9×9 grid with a randomized backtracking solver.
2. Add a dot to every pair of neighbouring cells whose digits are consecutive (white) or in a 1:2 ratio (black). Pairs with neither get no dot.
3. Take digits out of the grid in random order. After each removal, run a solver that understands the dot rules (including the "no dot" rule). If the puzzle no longer has exactly one solution, put the digit back. Stop when the difficulty's target number of starting digits is reached.

The solver uses bitmasks to track candidates and always branches on the cell with the fewest candidates first. It also has a search limit, so generation never stalls on a slow e-reader.

## Releasing

Releases are automated. Pushing a version tag runs the tests, builds the zip, and publishes a GitHub Release using notes from `CHANGELOG.md`.

1. Update `version` in [`_meta.lua`](_meta.lua) (follow [SemVer](https://semver.org/)).
2. In [`CHANGELOG.md`](CHANGELOG.md), move the items under **Unreleased** into a new `## [x.y.z] - YYYY-MM-DD` section, and update the comparison links at the bottom.
3. Commit, then tag and push:

   ```sh
   git commit -am "Release vX.Y.Z"
   git tag vX.Y.Z
   git push origin master vX.Y.Z
   ```

The workflow stops with an error if the tag doesn't match the version in `_meta.lua`, or if the changelog has no section for that version.

## Contributing

Issues and pull requests are welcome. Before you open a PR:

- run `make` (lint and tests must pass)
- add a line under **Unreleased** in `CHANGELOG.md`
- keep `kropki_puzzle.lua` free of KOReader imports, so it stays testable

## License

[MIT](LICENSE) © shyndaliu
