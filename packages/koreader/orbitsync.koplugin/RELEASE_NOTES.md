# v1.1.2 · 2026-12-28

Fixes BookOrbit shelves going blank after a restart or while Wi-Fi is off. Includes the 1.1.1 fixes, which had no release of their own.

- BookOrbit shelves no longer start blank when KOReader restarts.
- A sync now refreshes every BookOrbit shelf, not only the one on screen, and keeps the old list if a fetch fails.
- OrbitShelf's saved lists are kept for 90 days instead of 6 hours.

**Update:** download `orbitsync.koplugin.zip` below (not the "Source code" files), replace the `orbitsync.koplugin` folder in KOReader's `plugins` folder and restart KOReader. Then run **BookOrbit: sync now** once to refill the shelves.

Use that action instead of OrbitShelf's own **Sync** icon, which still deletes the saved lists.

# v1.1.0 · 2026-12-28

First release on GitHub.

- **BookOrbit: sync now** refreshes the OrbitShelf shelves and runs BookOrbit's full library sync.
- **BookOrbit: sync + download new books** downloads the books this device doesn't have first, then syncs.

**Install:** download `orbitsync.koplugin.zip` below (not the "Source code" files), unzip it into KOReader's `plugins` folder and restart KOReader.

**Before downloading:** the download action covers every library your BookOrbit account can access, and asks first only when more than 25 books are missing. See the [README](https://github.com/xawen/orbitsync.koplugin#before-you-download).
