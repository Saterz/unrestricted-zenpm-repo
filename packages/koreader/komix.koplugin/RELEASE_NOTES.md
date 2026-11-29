# v1.0.7 · 2026-09-13

## [1.0.7] - 2026-09-13

### Added
- **Subscribe / unsubscribe straight from the catalog you are looking at**: the top-left menu
  (next to view mode and rows) now offers *Subscribe to this collection* / *this read list* /
  *this series* — and the matching *Unsubscribe from …* once you are subscribed. No need to go
  through the Subscriptions menu any more.
- **Series can be subscribed to**, like read lists and collections: a series subscription keeps
  every volume of that series downloaded as new ones come out.

# v1.0.6 · 2026-09-13

## [1.0.6] - 2026-09-13

### Added
- **Local files of comics removed from a subscription are no longer orphaned**: a sync now
  notices the comics that were in a subscribed read list or collection last time, are gone from
  the server now, and are still on the device. It asks once, listing the series and files, with
  **Delete** / **Keep**. Only the files of those comics are removed — a series folder is deleted
  only when it is left empty, and the other volumes are never touched.
- **"Don't ask again (always keep local files)"** checkbox in that dialog: ticking it and
  answering *Keep* turns the check off for good.
- **Subscriptions → "Offer to delete comics removed from subscriptions"** menu option, on by
  default. Turning it off disables the check entirely, so nothing is ever deleted locally by a
  sync. Removing a subscription forgets its comics instead of prompting about them.

### Notes
- The check only covers comics downloaded by a subscription; books downloaded by hand are never
  proposed for deletion. The set of comics each subscription holds is refreshed on every sync
  (also when the check is off), so re-enabling it never proposes deletions for books that
  disappeared long ago.

# v1.0.5 · 2026-09-13

## [1.0.5] - 2026-09-13

### Fixed
- **A minimized download window no longer pops back up**: hiding the window now keeps it hidden
  for the rest of the queue, so a subscription sync with dozens of books doesn't reopen it on
  every file. It comes back only when asked (**komix → Active downloads**), or on the next
  download started after the queue has drained.
- **Progress line off-centre**: the byte/percentage line was drawn at the offset of the previous
  (shorter) text, so it ended up pushed to the side as the numbers grew. The layout is now
  recomputed on every update, and the line uses the same font as the book name.

# v1.0.4 · 2026-09-13

## [1.0.4] - 2026-09-13

### Added
- **Downloads run in the background**: the transfer happens in a separate process, so KOReader
  stays usable while downloading (previously the UI froze until it finished).
- **Pause / Resume and Cancel** in the download window. Pause genuinely freezes the transfer
  (the server stops sending); Cancel removes the partial file and stops the whole queue,
  subscriptions included.
- **Hide**: the window closes but the download keeps going. **komix → Active downloads** brings
  it back (disabled when nothing is running).
- **Series name in the download window** (e.g. "Vagabond - 0003.cbz"), useful for bulk downloads
  where the file name alone doesn't say which series it belongs to.

### Changed
- **Search icon moved to the bottom-right corner**: it used to be centred in the bottom bar,
  next to the page arrows.

### Fixed
- **Download window not redrawn**: on close (download finished or cancelled) the window stayed
  on screen because the refresh was requested without a refresh mode.

# v1.0.3 · 2026-09-13

Initial public release.

`komix` is a merge of two existing KOReader plugins — `kokomga` (MIT) and `komga` (AGPL-3.0-or-later) — with read lists, one-shots, category subscriptions and metadata rules added on top.

**Heads up:** it is 100% vibe coded — written by an AI assistant (**DeepSeek Flash 4.1**, driven through the Claude Code CLI), directed and tested by a human. Verified on a real KOReader build in headless mode against a mock Komga server; not yet tested on physical devices.

Requires a Komga server; progress sync requires KOSync configured in KOReader.

Install: unzip `komix.koplugin.zip` into `koreader/plugins/`, or install via a community store (topic `koreader-plugin`).

License: AGPL-3.0-or-later (combined work, see LICENSE).
