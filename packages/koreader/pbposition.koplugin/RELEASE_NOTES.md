# v0.1.0 · 2026-10-29

First release. A KOReader plugin for PocketBook e-readers that keeps the firmware's library in step with KOReader for EPUBs: on book close, sleep and settings flush it writes the reading position PBReader opens at (an EPUB CFI) together with the progress fields (page, page count, finished, last opened) into the library database, so the home screen shows the right progress and PBReader continues where KOReader left off. When a book is opened in KOReader and PBReader has a newer position, a dialog offers to go there; nothing jumps silently.

It **replaces the library-progress sync of pocketbooktools.koplugin** and does not depend on it. pocketbooktools' `REPLACE INTO` deletes the row on every write and wipes `position`, so remove or disable pocketbooktools when installing this plugin.

Verified on a PocketBook Era Lite (PB710, firmware U710.6.11.2124, KOReader v2026.07.2) on 2026-10-29. Other devices and firmware generations are untested.

**Install:** unzip into `koreader/plugins/` so that `koreader/plugins/pbposition.koplugin/main.lua` exists (on a PocketBook that is `applications/koreader/plugins/`), remove `pocketbooktools.koplugin` if present, restart KOReader. The menu is under Tools → PBReader position. Before its first write the plugin backs the database up once to `explorer-3.db.before-pbposition`.

EPUB only; PocketBook only.
