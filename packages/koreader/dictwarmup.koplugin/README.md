# Dictionary Warmup — KOReader Plugin

Eliminates the freeze on the first StarDict lookup after opening a book. Especially useful on older e-readers.
Dictionary Warmup pre-loads the dictionary in the background at startup, caches the dictionary list to skip repeated scans, and shows real-time warm-up status from the main menu.

## How it works

1. **Background warm-up** — at startup the plugin fires a lightweight `sdcv` query (`the`) in a background process. This forces the OS to load the dictionary data into the page cache, so the first real lookup is instant.
2. **Dictionary cache** — after the first full scan of available dictionaries, the plugin patches `ReaderDictionary` to return the cached list on every subsequent call, avoiding expensive repeated scans when switching books.
3. **Sentinel file** — a temporary file (`/tmp/dictwarmup_done`) is used to signal when the background process has finished, without blocking the UI.

## Features

- Automatic warm-up at KOReader startup (no interaction required)
- In-memory dictionary list cache (skips redundant scans)
- Real-time status popup from the main menu (running / warm ✓ / disabled)
- Persistent `data_dir` setting
- Advanced settings:
  - Manual warm-up action (useful mainly for debugging or edge cases where the automatic warm-up failed) (also assignable to a gesture)
  - Internal log (last 60 events), accessible from the Advanced submenu

## Installation

1. Copy the `dictwarmup.koplugin/` folder into your KOReader plugins directory (usually `koreader/plugins/`).
2. Restart KOReader.
3. The plugin activates automatically — no configuration needed.
The plugin appears in Main Menu → Tools → Dictionary Warmup

## Credits

Developed with the help of Claude
