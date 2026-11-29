# v0.9.8 · 2026-10-08

**Bookbridge v0.9.8 -- series from your server, and quicker closing.** Includes v0.9.7.

- **Series come with books from Calibre-Web** (v0.9.7). A book downloaded from your server arrived without its series -- Calibre-Web's "embed metadata" stays off so Readest sees one copy of each book -- so *Heir to the Empire* said "N/A" while the server knew it as *Star Wars: The Thrawn Trilogy* #1. Bookbridge now puts the server's series, number and summary in KOReader's own record of the book (the file itself is untouched; nothing set by hand is replaced). For books you already have, long-press the book > **Refresh from Calibre-Web**.
- **Smoother opening and closing of books** (v0.9.8). The reader no longer listens for your phone all the time: it used to stop and restart its phone receiver (port 8090) on every book open and close, about 0.1 s on a Kindle each time. It now starts only for **Type on your phone** and **Set up another device**, and stops once their code has run out (or the reader sleeps).
- **Removed** (v0.9.8): sending text from a phone shortcut (`http://<reader>:8090/clip?text=...`) and the "Phone clipboard" line in Status & setup. **Type on your phone** does the same job when a text box is open.

Already on v0.6.0 or later? Bookbridge updates itself. New install: unzip `bookbridge.koplugin.zip` (below) into KOReader's `plugins/` -- on a Kindle, `/mnt/us/koreader/plugins/` -- and restart. Full notes in the [changelog](https://github.com/TheFactor1/koreader-bookbridge-plugin/blob/master/CHANGELOG.md).

Written 100% by an AI (Claude, by Anthropic), directed by Matt. Code from other projects stays theirs and is credited in the README. Read it before you trust it.

# v0.9.6 · 2026-10-07

**Bookbridge v0.9.6 -- the other sources at once.**

- **Faster when Z-Library doesn't have the book.** The sources after the first are now asked at the same time instead of one after the other, so the list waits for the slowest of them, not all of them added up -- on Matt's Kindle, Anna's Archive and Shelfmark together took about 8 s instead of about 12. The first source (Z-Library by default) is still asked on its own: it answers in about a second, and when it has the exact book nothing else is asked. The list's **Also ask ...** row works the same way.
- Searches by words only (Find a book, the Reading Ledger's "Get it") leave Shelfmark out from the start, as before -- it only searches for a book picked in its catalogue.

Existing server setups are unchanged. If you run Calibre-Web-NextGen v4.1.43 behind Bookbridge, consider v4.1.45: v4.1.43 can refuse a second book uploaded while the first is still being written, and files it under processed_books/failed.

Already on v0.6.0 or later? Bookbridge updates itself. New install: unzip `bookbridge.koplugin.zip` (below) into KOReader's `plugins/` -- on a Kindle, `/mnt/us/koreader/plugins/` -- and restart. Full notes in the [changelog](https://github.com/TheFactor1/koreader-bookbridge-plugin/blob/master/CHANGELOG.md).

Written 100% by an AI (Claude, by Anthropic), directed by Matt. Code from other projects stays theirs and is credited in the README. Read it before you trust it.

# v0.9.5 · 2026-10-07

**Bookbridge v0.9.5 -- the right book, sooner, and smoother reading.**

Covers v0.9.2 to v0.9.5:

- **The right book comes first.** Titles are compared word for word -- a missing "The", a subtitle, an ISBN in brackets or a series prefix ("Silo 03 - Dust") no longer hide the book -- the author is checked in the release's own author field, and your language counts (the one Hardcover matching uses, English by default). Other-language editions, collections ("The Silo Series Collection: Wool, Shift, Dust..."), summaries and study guides go below the book itself; EPUB comes before MOBI before PDF.
- **The search stops at the first source that has the book.** Sources are asked in your order (Settings > Sources); the first one with the exact book -- title and author, your language, EPUB -- ends the search. Z-Library usually answers in about a second, so the list comes up at once instead of after every source. The list's **Also ask ...** row asks the rest; Settings > Sources > *Stop at the first source that has the exact book* turns it off.
- **Shelfmark searches are much faster** (about 35 s down to about 5): with Anna's Archive set up in Bookbridge, Shelfmark isn't made to search Anna's Archive again through its slow bot-check browser -- it asks its other sources (Prowlarr and the like).
- **Smoother reading with Readest's "upload books I read"**: a new book's fifth page turn took 1.6 s instead of 0.4 while the upload held the screen. The upload now starts a couple of seconds after the page is up, and the cover comes from the open book.
- **Sending text from your phone keeps working after you close a book.** The receiver could fail to restart while a background task still held its port, and stayed down until the next wake; it now tries again for a minute.

Existing server setups are unchanged.

Already on v0.6.0 or later? Bookbridge updates itself. New install: unzip `bookbridge.koplugin.zip` (below) into KOReader's `plugins/` -- on a Kindle, `/mnt/us/koreader/plugins/` -- and restart. Full notes in the [changelog](https://github.com/TheFactor1/koreader-bookbridge-plugin/blob/master/CHANGELOG.md).

Written 100% by an AI (Claude, by Anthropic), directed by Matt. Code from other projects stays theirs and is credited in the README. Read it before you trust it.

# v0.9.1 · 2026-10-07

**Bookbridge v0.9.1 -- bug fixes.**

A sweep through many setups (no server, sources only, a book server, offline, phone and Kindle screens) and the fixes it turned up:

- **A server that's down no longer says your password is wrong.** Shelfmark, Calibre-Web and Anna's Archive's helper server say they couldn't be reached; so do update checks and plugin installs while offline. Login problems say where to fix them (Bookbridge settings > Connections).
- **Searching your own book server works again**, and **Library** no longer closes KOReader when the download folder is missing. After a plugin updates itself, the restart prompt is back.
- **"Files from your sources"** no longer shows Shelfmark's raw error (it can't search by words; pick the book in Search & request instead), and no longer offers a plain request it would refuse.
- A source you haven't set up (no Anna's key, Z-Library not installed) is mentioned only when nothing was found -- not on every search that found books elsewhere. Sources say when Anna's key was rejected.
- **Readest sync**: no uploads while you're reading; books you deleted from the Readest cloud stay deleted; dictionaries and Amazon purchases aren't uploaded; a book already on the device isn't downloaded again; Readest's own download folder is left as you set it; "storage full" only when Readest says so.
- **With the Reading Ledger installed**, its setup (Readest, Z-Library, Anna's) is the welcome on a new install, not Bookbridge's status screen on top of it. A plugin in another plugins folder (desktop, Android) no longer shows as "v?".
- Pairing's import summary names the sources and the Ledger choices; an empty Import asks for the code.

Goes with [Reading Ledger v0.2.1](https://github.com/TheFactor1/koreader-reading-ledger/releases/tag/v0.2.1).

Already on v0.6.0 or later? Bookbridge updates itself. New install: unzip `bookbridge.koplugin.zip` (below) into KOReader's `plugins/` -- on a Kindle, `/mnt/us/koreader/plugins/` -- and restart. Full notes in the [changelog](https://github.com/TheFactor1/koreader-bookbridge-plugin/blob/master/CHANGELOG.md).

Written 100% by an AI (Claude, by Anthropic), directed by Matt. Code from other projects stays theirs and is credited in the README. Read it before you trust it.

# v0.9.0 · 2026-10-06

**Bookbridge v0.9.0 -- Readest first: your library and your reading, in step on every device.**

### Readest is the heart of it now
- **First everywhere**: the first line of *Start here*, the first row of Status & setup, the first step in the README. One tap does what's next: install the Readest plugin, restart, sign in (Readest's own box -- type it on your phone if you like; a free account at readest.com), and auto sync switches on by itself.
- **Your devices in step.** Readest's plugin only synced around an open book, so a Kindle that sleeps with Wi-Fi off or sits on the home screen never caught up. Bookbridge now syncs on wake, when Wi-Fi comes back, when the Reading Ledger opens, and before sleep -- **reading statistics both ways**, your **place** in every book, and the **library**: every book in your library folder goes to Readest's cloud (a few per sync, never while you're reading), and a book you're partway through on another device comes down. **Readest sync > Sync now** any time; **Cloud library** shows everything.
- Readest's free plan holds **500 MB** of books; when it's full, books stay on the device, Bookbridge says so once and tries again a day later.
- **Set up another device** also copies your Reading Ledger choices.

Goes with [Reading Ledger v0.2.0](https://github.com/TheFactor1/koreader-reading-ledger/releases/tag/v0.2.0), where the race is now the same on every device.

Already on v0.6.0 or later? Bookbridge updates itself. New install: unzip `bookbridge.koplugin.zip` (below) into KOReader's `plugins/` -- on a Kindle, `/mnt/us/koreader/plugins/` -- and restart. Full notes in the [changelog](https://github.com/TheFactor1/koreader-bookbridge-plugin/blob/master/CHANGELOG.md).

Written 100% by an AI (Claude, by Anthropic), directed and tested on real devices by Matt. Code from other projects stays theirs and is credited in the README. Read it before you trust it.
