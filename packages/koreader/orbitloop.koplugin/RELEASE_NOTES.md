# v1.6.1 · 2026-12-05

- Downloads now go straight into your KOReader home folder as "Title - Author.epub", with no BookOrbit folder or author subfolders. Books already in the old BookOrbit folders move there once, keeping reading progress.
- New schedules: Daily, Weekly and Monthly at as many set times as you like, weekly on chosen days, monthly on a day or the last day.
- Reorganised menu: What to loop, When to loop, Folders, Account, Clean-up.
- Full README with setup steps, every setting and menu pictures.

# v1.5.1 · 2026-12-05

- New: progress messages show roughly how long is left.
- New: Tools → OrbitLoop → Only unfinished books (into KOReader and/or into BookOrbit).
- Fix: 1.4.1 and 1.4.2 shipped with an empty _meta.lua. Restored, and releases now refuse to build if it's broken.
- Automatic loops run in the background and never lock up KOReader.

# v1.4.2 · 2026-12-05

Fixes KOReader freezing on start with automatic loops.

- Automatic loops run in the background, so KOReader stays usable.
- OrbitLoop remembers which titles BookOrbit already has, so loops after the first are quick.
- Progress is saved as the loop goes, so closing the app doesn't make it start over.
- If a loop didn't finish last time, the next start-up loop is skipped and you get a note.

# v1.4.0 · 2026-12-05

Load your API key from a file instead of typing it. Put `orbitloop-key.txt` (key on the first line) in the koreader or Download folder. OrbitLoop picks it up on start, before each loop, or from Tools → OrbitLoop → Load key from a file, then deletes it. The file can also hold server, username and password to set up the whole login at once.

# v1.3.0 · 2026-12-05

New setting: Tools → OrbitLoop → When the same book is on both sides.

- Leave both as they are (default)
- Match BookOrbit: renames the book on your device to BookOrbit's title and author
- Match this device: updates BookOrbit's title, authors and series to match your device
- Merge the best of both: keeps BookOrbit's details unless they look like a file name, and fills in anything missing on either side

Renames keep reading progress, history and collections with the book. Updating BookOrbit needs an API key that can edit metadata.
