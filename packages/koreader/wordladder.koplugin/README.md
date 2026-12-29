# wordladder.koplugin

[![Release](https://github.com/ko-toolbox/wordladder.koplugin/actions/workflows/release.yml/badge.svg)](https://github.com/ko-toolbox/wordladder.koplugin/actions/workflows/release.yml) [![Latest release](https://img.shields.io/github/v/release/ko-toolbox/wordladder.koplugin?label=version)](https://github.com/ko-toolbox/wordladder.koplugin/releases/latest) [![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

A Word Ladder plugin for [KOReader](https://github.com/koreader/koreader).

## Screenshot

![Screenshot](images/wordladder.png)

## Rules

Transform the start word into the target word by changing exactly one letter per step, with every intermediate step a valid word of the same length. Reach the target word in as few steps as possible.

## Concept

Classic word-ladder puzzles: change one word into another, one letter at a time.

## Features

- **Configurable word length**
- **Three difficulty levels**, set by the fewest steps the ladder needs:
  Easy 2–3, Medium 4–5, Hard 6–9 (closest possible when a word length has
  no such ladder)
- **Hint** — reveals a valid next word
- **Undo**
- **Win tracking** — counts solved puzzles per session
- **Auto-save** — in-progress game restored on next launch

## Controls

| Action | How |
|--------|-----|
| Submit a word | Type it and confirm |
| Request a hint | Tap **Hint** |
| Undo last word | Tap **Undo** |
| New puzzle | Tap **New game** |
| Change word length / difficulty | Tap **Length** / **Difficulty** |

## Installation

1. Download `wordladder.koplugin.zip` from the [latest release](../../releases/latest).
2. Extract into the `plugins/` folder of your KOReader data directory.
3. Restart KOReader.
4. Open the menu → **Tools** → **Word Ladder**.

## License

GPL-3.0 — see [LICENSE](LICENSE).
