# v2026.11.17.1 · 2026-11-17

## Download Borges

Download **borges.koplugin.zip** below. Extract `borges.koplugin` into `koreader/plugins/` and restart KOReader.
[Installation guide](https://github.com/totokatz/borges.koplugin#install-in-three-steps) · [Español](https://github.com/totokatz/borges.koplugin/blob/main/docs/README.es.md)

**Updating an earlier installation:** close KOReader, rename the existing Borges plugin folder to `borges.koplugin`, then copy the new files over it. Keep your local configuration and leave only one copy of the plugin.

**Borges for Xteink X4:** [download and installation](https://github.com/totokatz/borges.koplugin/blob/main/docs/FIRMWARE.md).
GitHub's **Source code** archives are not installation packages.

## Changes

- New: Borges > Library > Time per chapter. It shows how long each chapter of the open book took you, from KOReader's own reading statistics, and next to it the time KOReader estimated when you started that chapter (the same "⤻" figure of the status bar). Tap a chapter to see the details. It works without Wi-Fi.
- The web shows the same list in "How you read this book", for your whole reading history. For that, the reader sends the table of contents of the book once, when it changes. Only chapter titles and pages, never the text.

# v2026.11.15.1 · 2026-11-15

## Download Borges

Download **borges.koplugin.zip** below. Extract `borges.koplugin` into `koreader/plugins/` and restart KOReader.
[Installation guide](https://github.com/totokatz/borges.koplugin#install-in-three-steps) · [Español](https://github.com/totokatz/borges.koplugin/blob/main/docs/README.es.md)

**Updating an earlier installation:** close KOReader, rename the existing Borges plugin folder to `borges.koplugin`, then copy the new files over it. Keep your local configuration and leave only one copy of the plugin.

**Borges for Xteink X4:** [download and installation](https://github.com/totokatz/borges.koplugin/blob/main/docs/FIRMWARE.md).
GitHub's **Source code** archives are not installation packages.

## Changes

- Putting the reader to sleep is faster. It sends your position and reading time first, in one short step, and anything left over goes out later in the background instead of holding the screen.
- Borges now measures your reading in words. Your reading diary on the web shows your real reading speed, how much time is left in each book and where you slowed down. Only counts and positions are sent, never the text of the book.
- The status bar can show how much time is left in the book, based on how fast you actually read it. Turn on "External content" in the status bar settings to see it.
- Reading time on the web no longer counts a reader left open on the table. Borges notes how each page was reached, when you last touched the screen and how the reader went to sleep.
- Your other readers and the web can open the same paragraph where you stopped, even with another font or another file of the same book. Borges keeps the first words of that screen for this, and overwrites them every time you move.
- Two books that KOReader identifies with the same code no longer mix their highlights or their positions.
- Renaming a book file no longer sends all of its old highlights again.
- Each new capture has its own switch in Advanced, on by default.

# v2026.11.14.1 · 2026-11-14

## Download Borges

Download **borges.koplugin.zip** below. Extract `borges.koplugin` into `koreader/plugins/` and restart KOReader.
[Installation guide](https://github.com/totokatz/borges.koplugin#install-in-three-steps) · [Español](https://github.com/totokatz/borges.koplugin/blob/main/docs/README.es.md)

**Updating an earlier installation:** close KOReader, rename the existing Borges plugin folder to `borges.koplugin`, then copy the new files over it. Keep your local configuration and leave only one copy of the plugin.

**Borges for Xteink X4:** [download and installation](https://github.com/totokatz/borges.koplugin/blob/main/docs/FIRMWARE.md).
GitHub's **Source code** archives are not installation packages.

## Changes

- Turning Wi-Fi off by hand while reading no longer leaves the reader unresponsive. A status message meant for the sleep screen was being drawn over the book, and it swallowed every touch until the reader was put to sleep and woken up again.

# v2026.11.11.5 · 2026-11-11

## Download Borges

Download **borges.koplugin.zip** below. Extract `borges.koplugin` into `koreader/plugins/` and restart KOReader.
[Installation guide](https://github.com/totokatz/borges.koplugin#install-in-three-steps) · [Español](https://github.com/totokatz/borges.koplugin/blob/main/docs/README.es.md)

**Updating an earlier installation:** close KOReader, rename the existing Borges plugin folder to `borges.koplugin`, then copy the new files over it. Keep your local configuration and leave only one copy of the plugin.

**Borges for Xteink X4:** [download and installation](https://github.com/totokatz/borges.koplugin/blob/main/docs/FIRMWARE.md).
GitHub's **Source code** archives are not installation packages.

## Changes

- A reader whose syncing had stopped for good after an earlier version saved one change twice now starts syncing again on its own. The stuck change is sent as a new one, and nothing already saved in your account is touched.

# v2026.11.11.4 · 2026-11-11

## Download Borges

Download **borges.koplugin.zip** below. Extract `borges.koplugin` into `koreader/plugins/` and restart KOReader.
[Installation guide](https://github.com/totokatz/borges.koplugin#install-in-three-steps) · [Español](https://github.com/totokatz/borges.koplugin/blob/main/docs/README.es.md)

**Updating an earlier installation:** close KOReader, rename the existing Borges plugin folder to `borges.koplugin`, then copy the new files over it. Keep your local configuration and leave only one copy of the plugin.

**Borges for Xteink X4:** [download and installation](https://github.com/totokatz/borges.koplugin/blob/main/docs/FIRMWARE.md).
GitHub's **Source code** archives are not installation packages.

## Changes

- A highlight made on the web or on another reader now appears on the page you are looking at. It was being saved in the book but stayed invisible until you closed the book and opened it again.
