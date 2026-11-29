# v0.8.0 · 2026-11-12

### New

- Report a problem… in the settings, and issue forms for problems and device reports
- **Install and updates**: The installer finds KOReader on a Kobo or a PocketBook too
- **Puzzles**: The stats page shows your rating over time

### Fixed

- **Install and updates**: After an update, Paperknight asks for the restart instead of opening a mode with old and new code mixed
- **Install and updates**: The in-app update checks GitHub's certificate, and never falls back to an unchecked download once it could
- **Install and updates**: The installer checks there is room before downloading anything
- In French, the side to move reads "Trait aux Blancs", as in chess books
- **Install and updates**: "up to date" also says when the download's certificate could not be checked

### Faster

- **Play**: Long games stay fast, the analysis board and puzzles too (the moves are kept, not replayed at each move)

[All changes since v0.7.0](https://github.com/corentingi/paperknight/compare/v0.7.0...v0.8.0)

### Install
Install or update on the Kindle (kterm or SSH):

    curl -fkL https://github.com/corentingi/paperknight/releases/latest/download/install.sh | sh

Or, from Paperknight v0.3.0 on, in the app: *Settings… → Check for updates…*.

Without a terminal: unzip `paperknight-v0.8.0-usb.zip` and copy its `koreader` folder onto the Kindle over USB. Stockfish (GPLv3) comes from [stockfish-sf_18](https://github.com/corentingi/paperknight/releases/tag/stockfish-sf_18), with its source; the puzzle pack from [puzzles-2026-11-03](https://github.com/corentingi/paperknight/releases/tag/puzzles-2026-11-03).

# v0.7.0 · 2026-11-12

### New

- A daily copy of your progress, restored from the settings or offered when the file is damaged
- Paperknight in French, following KOReader's language

### Fixed

- **Install and updates**: An update that loses the network gives up instead of hanging, and an unchecked download is said

[All changes since v0.6.2](https://github.com/corentingi/paperknight/compare/v0.6.2...v0.7.0)

### Install
Install or update on the Kindle (kterm or SSH):

    curl -fkL https://github.com/corentingi/paperknight/releases/latest/download/install.sh | sh

Or, from Paperknight v0.3.0 on, in the app: *Settings… → Check for updates…*.

Without a terminal: unzip `paperknight-v0.7.0-usb.zip` and copy its `koreader` folder onto the Kindle over USB. Stockfish (GPLv3) comes from [stockfish-sf_18](https://github.com/corentingi/paperknight/releases/tag/stockfish-sf_18), with its source; the puzzle pack from [puzzles-2026-11-03](https://github.com/corentingi/paperknight/releases/tag/puzzles-2026-11-03).

# v0.6.2 · 2026-11-11

### Fixed

- **Puzzles**: Missed and liked puzzles are kept when a new puzzle pack no longer has them

### Faster

- **Master games**: Guessing stays fast in long games (the game so far is kept, not replayed at each move)

[All changes since v0.6.1](https://github.com/corentingi/paperknight/compare/v0.6.1...v0.6.2)

### Install
Install or update on the Kindle (kterm or SSH):

    curl -fkL https://github.com/corentingi/paperknight/releases/latest/download/install.sh | sh

Or, from Paperknight v0.3.0 on, in the app: *Settings… → Check for updates…*.

Without a terminal: unzip `paperknight-v0.6.2-usb.zip` and copy its `koreader` folder onto the Kindle over USB. Stockfish (GPLv3) comes from [stockfish-sf_18](https://github.com/corentingi/paperknight/releases/tag/stockfish-sf_18), with its source; the puzzle pack from [puzzles-2026-11-03](https://github.com/corentingi/paperknight/releases/tag/puzzles-2026-11-03).

# puzzles-2026-11-03 · 2026-11-11

The Paperknight puzzle pack: 60776 puzzles from the Lichess puzzle database (CC0).

Source: https://database.lichess.org/lichess_db_puzzle.csv.zst (downloaded 2026-11-03)

This is the pack Paperknight v0.6.1 published, as a release of its own: plugin releases now offer the pack they name instead of building a new one each time. The Paperknight installer downloads it; puzzles under review and liked puzzles are kept on the device when the pack changes.

# v0.6.1 · 2026-11-03

### Fixed

- **Board**: Move badges and the mate disc invert in night mode, readable on the dark squares

[All changes since v0.6.0](https://github.com/corentingi/paperknight/compare/v0.6.0...v0.6.1)

### Install
Install or update on the Kindle (kterm or SSH):

    curl -fkL https://github.com/corentingi/paperknight/releases/latest/download/install.sh | sh

Or, from Paperknight v0.3.0 on, in the app: *Settings… → Check for updates…*.

Without a terminal: unzip `paperknight-v0.6.1-usb.zip` and copy its `koreader` folder onto the Kindle over USB. Stockfish (GPLv3) comes from [stockfish-sf_18](https://github.com/corentingi/paperknight/releases/tag/stockfish-sf_18), with its source.
