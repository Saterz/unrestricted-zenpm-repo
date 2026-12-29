# v0.2 · 2026-12-18

Fixes for problems found after the first real run (100 books).

**Fixed**
- **Library sort order no longer changes.** Opening a book updates its "last read" date, which KOReader uses to sort by last read date. The plugin now saves each book's dates before the run and puts them back afterwards, for the file browser and Collections.
- **History is left as it was.** New books are removed from History, and books that were already there get their original position and date back.
- **The per-book notice no longer covers the opening panel.** It now shows in the top third of the screen, clear of KOReader's and Simple UI's "Opening…" panels.
- **The end-of-run summary scrolls.** It opens in a paginated viewer, with failed books listed first, so long runs no longer overflow the screen.
- **Kindle sleep works after a run.** The plugin now keeps the device awake the same way KOReader's Keep alive plugin does. Before, KOReader's auto-suspend could conflict with the Kindle's power manager and leave the device unable to sleep. Any leftover lock is released when KOReader starts.

**New**
- **Tools → Pre-render books → Restore sleep settings** re-enables sleep and the screensaver if they were left off, for example after a crash. It is also available as a gesture action.

**Upgrading from v0.1**
- If your Kindle won't sleep, install this version, then restart KOReader or tap **Restore sleep settings**.
- History and sort order already changed by a v0.1 run can't be restored, because v0.1 didn't save them. Runs from this version on leave them untouched.

**Install:** copy the `prerender.koplugin` folder from the zip into `koreader/plugins/` (replacing the old one) and restart KOReader.

# v0.1 · 2026-12-18

First release. Copy the prerender.koplugin folder from the zip into koreader/plugins/ and restart KOReader. Untested on device so far; feedback welcome.
