# v1.0.1 · 2026-11-24

# FlipSide 1.0.1

This maintenance release improves live review queue updates while FlipSide remains open.

## Bug fixes

- Scheduled reviews: cards that become due after a completed review session now appear automatically without closing and reopening FlipSide.
- Cloud synchronization: the active flashcard screen now refreshes from the database after synchronization, including changes to cards reviewed on another device. Refreshes wait until the interface is safe to update.
- Review session consistency: unchanged synchronized card data preserves the current session; a changed catalog starts a fresh session rather than reusing stale Undo records.

No changes to the review intervals, scheduling algorithm, visual design, or cloud folder configuration are intended.

## Installation

Back up FlipSide settings and vocabulary before updating. Extract the installation ZIP into `koreader/plugins/`, replacing the existing `flipside.koplugin/` directory, then restart KOReader.

The live scheduled-review refresh was confirmed by the maintainer on Android. A short delay after unlocking a sleeping device may occur. Kindle behavior and full cross-device synchronization still require physical-device verification.

License: AGPL-3.0; see COPYING and NOTICE.txt.

# v1.0.0 · 2026-11-24

# FlipSide 1.0.0

This stable release focuses on review reliability, calendar synchronization, and saved dictionary meanings.

## Bug fixes and improvements

- Review queue: improved handling of cards that become due while a session is open, without rebuilding the current card or resetting Undo and Cram progress.
- Calendar sync: added a separate cloud folder setting for the Study Calendar, including WebDAV; the Statistics folder remains the fallback until a Calendar folder is configured.
- Saved meanings: closing the dictionary opened from Meaning Options now returns to that menu.
- Saved meaning popup: keeps the underlying flashcard and its frame visible instead of covering the card; other popups retain their existing behavior.
- Saved definitions: improved recovery of definitions saved under the selected word form, avoiding duplicates and respecting deleted entries.
- Sentence context: improved recognition of complete preceding sentences that begin with quotation marks.

## Installation

Back up your FlipSide settings and vocabulary before updating. Extract the release installer into `koreader/plugins/`, replacing the existing `flipside.koplugin/` directory, then restart KOReader.

Device behavior may vary with KOReader versions. Automated checks do not replace Android and Kindle testing, particularly for cloud synchronization and e-ink rendering.

License: AGPL-3.0; see COPYING and NOTICE.txt.
