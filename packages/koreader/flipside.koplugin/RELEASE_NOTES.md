# v2.1.1 · 2026-12-19

## Bug Fixes

- Fixed global flashcard mode selection.
- Improved review mode persistence.
- Preserved Adaptive Dual Retrieval behavior.
- Preserved existing review history, statistics, and scheduling.

# v2.1.0 · 2026-12-06

New features

- Word Statistics: Tap the word at the top of any saved meaning to see your learning progress. Works with AI, dictionary and manual meanings.
- Review Comparison: Compare your results across four review modes.
- Learning Status: See which words you have learned, which are difficult and which need more practice.
- Longer review history: New 90-day and 365-day statistics.
- Study time sync: Share your study time between devices.
- What's new: Illustrated tutorials explaining the new features.

Completely redesigned Statistics

- Larger numbers and clearer text.
- New charts and progress indicators.
- Redesigned Card Status and word lists.
- Improved Review Calendar and daily review schedule.
- Statistics pop-ups that fit inside framed cards.

Bug fixes

- Improved review saving and Undo.
- Fixed Statistics filter inconsistencies.
- Improved review counts and calendar history.
- Improved cloud sync and CRAM progress recovery.
- Added safeguards against Bookshelf notification conflicts.
- Reduced unnecessary screen refreshes on e-ink devices.
- Improved compatibility with other KOReader plugins.

Updating

Back up your data, replace the flipside.koplugin folder and restart KOReader. Update both devices before syncing.

Automated tests have passed. Final physical device testing is still pending.

# v2.0.0 · 2026-12-04

# FlipSide 2.0.0 — release notes

A major update from 1.0.1, centered on AI-assisted vocabulary learning and a redesigned e-ink interface.

## Highlights
- Optional AI Define while reading, individual card generation, Auto AI Define and Batch AI Define; Quick, General, Contextual and Mixed modes.
- CEFR controls, definition and translation languages, examples, word details, configurable provider profiles, model discovery and optional ChatGPT Subscription integration (Kindle device login is experimental).
- Redesigned floating menu and Setup; independent interface/card font sizes, adjustable menu dimensions, white/gray backgrounds, improved framed layouts, pagination and gesture navigation.
- More precise dictionary selection handles, saved-meaning management and dictionary references for AI.

## Reliability
- Explicit flashcard deletion records, safer restoration, database validation and retained pre-sync backups.
- CRAM and calendar recovery safeguards, Undo/reset handling, conflict protection and coherent review data during merge.
- Improved handling of failed authentication renewal, AI subprocesses, cancelled timers, popup lifecycles and suspend/resume callbacks.
- Android `.nomedia` support, updated confirmation dialog typography and review counter visibility.

## Updating
Back up your settings and databases. Replace only `flipside.koplugin/`, use the same release on both devices and verify local data before syncing. Older clients may not recognize explicit deletion records; ambiguous conflicts can be blocked. Sync does not replace a backup.

## Validation status
The Stage 9 development host run reported 174/174 historical regression scripts and 173/173 targeted checks passing. The user subsequently reported passing the short Kindle/Android physical checklist, including Koofr synchronization. The later Delete ALL dialog change passed 48 simulated scenarios, and the maintainer subsequently confirmed its visual correction on the device. GitHub Actions and native LuaJIT validation are not part of the recorded acceptance. These results are not a guarantee of compatibility with every device or AI provider.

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
