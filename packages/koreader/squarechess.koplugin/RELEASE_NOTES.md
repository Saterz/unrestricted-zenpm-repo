# v1.0.0 · 2026-11-22

Offline chess for e-ink readers: Fairy-Stockfish at ten levels, two players on one device, 10,000 Lichess puzzles and a chess clock. Everything runs on the device.

## Install

Unzip `squarechess.koplugin-1.0.0.zip` into KOReader's `plugins` folder, so that you get `plugins/squarechess.koplugin/`:

- Kindle: `koreader/plugins/`
- Kobo: `.adds/koreader/plugins/`
- Others: the `plugins` folder beside KOReader's `reader.lua`

Then restart KOReader and open **Tools → Square Chess**.

On a jailbroken Kindle you can instead type `;kpm install squarechess` in the home screen search bar. `squarechess_1.0.0_kindleany.kpkg` is that package.

## What's in it

- Play the computer at ten levels, as White, Black or a random colour, or two players on one device
- Time controls from 1+0 to 30+0, with a clock bar you tap to pause
- Hints drawn on the board, and optional evaluation labelling every move
- Review a game move by move, and carry on playing from any position
- 10,000 Lichess puzzles with adaptive training, themes, two-step hints and spaced review
- A chess clock for games on a real board
- Open and save PGN files
- Moves by tap, drag or typing, with pen input treated the same as touch

Tested on KOReader v2026.07.1, on a Kindle Paperwhite 11th generation and in the emulator at Kindle Scribe, Paperwhite and landscape sizes. The engine binaries cover 32-bit ARM, 64-bit ARM and x86-64; the plugin picks the one that matches the device.
