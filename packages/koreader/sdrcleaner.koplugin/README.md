# SDR Cleaner for KOReader

A KOReader plugin that scans for orphaned `.sdr` directories and lets you safely clean them up or relocate them.

## Why?

KOReader stores per-book metadata (reading progress, bookmarks, highlights, notes, cover thumbnails) in `.sdr` directories. These directories are **not** deleted automatically when you remove or move the book file from outside KOReader (e.g. using a file manager). Over time, these orphaned `.sdr` folders accumulate and waste storage.

Special Note: "We track most file operations (renaming, copying, moving, deleting) within the Document Browser and keep all metadata and history records up to date. Except in the following case: metadata is stored in ./docsettings – you have renamed a folder that contains several books. Their metadata will not be updated."

This plugin scans your document settings directory, identifies `.sdr` folders whose book file no longer exists, and lets you:

- View what bookmarks/highlights/notes each orphaned folder contains before deciding
- Safely delete confirmed orphans (batch or one-by-one)
- Relocate a `.sdr` folder to match a book you moved to a different directory

## Features

- **Scan** the docsettings directory recursively for `.sdr` folders
- **Detect orphans**: reconstruct the expected book path from the `.sdr` path and metadata file extension, check whether the book file still exists
- **Content inspection**: parse `metadata.*.lua` to extract bookmarks, highlights, notes, reading progress
- **Safety classification**: items with no user data are marked `[safe]` and listed first; items with bookmarks/notes are marked `[data: ...]`
- **Per-item actions**: tap any entry to view details, move, delete, or select it
- **Move support**: relocate a `.sdr` folder and automatically rewrite book paths inside its metadata files
- **Delete confirmation**: every deletion asks for confirmation and lists what will be removed
- **Custom scan directory**: defaults to KOReader's `docsettings/`, configurable in settings

## Installation

1. Download the latest `sdrcleaner.koplugin.zip` from the releases page
2. Extract it so you have a folder named `sdrcleaner.koplugin/`
3. Copy the folder into your KOReader `plugins/` directory:
   - Android: `<KOReader data dir>/plugins/`
4. Restart KOReader

## Usage

1. Open KOReader's main menu (top-left menu icon)
2. Find **SDR Cleaner**
3. Choose **Scan for orphaned .sdr directories**
4. The list shows all orphaned `.sdr` folders:
   - `[safe]` = no bookmarks/notes, safe to delete
   - `[data: N bk, M files]` = contains user data, review before deleting
5. Tap an entry to open its action menu:
   - **View details** — read bookmarks/highlights/notes content
   - **Move** — relocate the `.sdr` to a new directory
   - **Delete** — delete this single folder
   - **Select / Deselect** — mark it for batch deletion
6. Use the top buttons for batch operations(Not recommended):
   - **Select all safe** — mark all `[safe]` items at once
   - **Invert selection**
   - **Delete selected (N)** — delete all marked items (with confirmation)

### Moving a `.sdr`

If you moved a book to a different folder, you can move its `.sdr` to match:

1. Tap the orphaned `.sdr` entry
2. Tap **Move**
3. The input box is pre-filled with the current parent directory
4. Enter the new parent directory and tap **Move**
5. The plugin automatically:
   - Checks that no same-named `.sdr` already exists at the target
   - Rewrites old book paths inside `metadata.*.lua` and `metadata.*.lua.old`
   - Moves the directory

## How it works

- KOReader supports two `.sdr` layouts:
  - **Centralized**: `.sdr` folders live under `<koreader>/docsettings/` mirroring the book's absolute path
  - **Sidecar**: `.sdr` folders sit next to the book file
- The plugin reconstructs the expected book path by:
  1. Stripping the scan root and `.sdr` suffix
  2. Extracting the file extension from `metadata.<ext>.lua`
  3. Re-appending the extension
- If the reconstructed book file does not exist, the `.sdr` is reported as orphaned

## Safety

- Only `.sdr` directories are ever deleted — no other files are touched
- Books whose files still exist are never listed as orphans
- Deletion always requires explicit confirmation
- Move operations refuse to overwrite existing targets
- Failed operations show an error message

## Logging

A `sdrcleaner.log` file is created inside the plugin directory. It is cleared at the start of each scan and records scan counts, move operations, and errors.

## License

AGPL v3 — same as KOReader. See [LICENSE](LICENSE) for details.
