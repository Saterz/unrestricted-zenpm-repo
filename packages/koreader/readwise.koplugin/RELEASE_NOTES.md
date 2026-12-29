# v1.12.0 · 2026-12-29

**Get the EPUBs you haven't finished from your Readwise account, wherever they are.**

New setting, off by default: **Settings › Articles › Download unfinished EPUBs from any location** (just **Settings** if you only have the Reader plugin). When it's on, each sync that includes articles also downloads EPUBs you haven't started or are still reading, including ones uploaded in Readwise Books, even from locations you don't sync.
- Left out: archived books, books read to the end, and books on your Finished or Did not finish shelf in Readwise Books.
- The newest ones are downloaded, up to your **Documents per location** setting.
- A book you've started opens at your position in Readwise.
- They stay on the device until you archive them.
- A few uploads can't be downloaded this way, because Readwise provides no file for them.

Also: a book whose original is on the device isn't downloaded again if the plugin found it in Readwise already, not only if it uploaded it.

To update: **Tools › Readwise › Check for updates**, or copy both `.koplugin` folders from the zip into `koreader/plugins/`. On Android, close and reopen KOReader afterwards.

# v1.11.0 · 2026-12-27

**One menu and one sync, and highlights from your EPUBs.**

**Menu:** if you have both plugins, they're now together under **Tools › Readwise**.
- **Sync now** syncs books, then articles, and shows one summary. If one fails, the other still goes on.
- **Sync articles only** and **Sync books only** do just one.
- Settings are split into **Articles** and **Books**.
- The gesture "Readwise: sync now" now syncs both. "Readwise: sync articles only" is new, and the Books gesture is now called "Readwise: sync books only".

**Highlights:** highlights and notes you make in your own EPUBs can be sent to Readwise.
- **Sync now** asks once, on each device. After that, new ones are sent when you close the book, around sleep, and at **Sync now**. You can change it in **Settings › Books**.
- They're added to the book's file in your Readwise account if it has one. Otherwise, or if the passage isn't found there, they go in as normal highlights under the book's title.
- Highlights you delete in KOReader aren't deleted in Readwise.

To update: **Tools › Readwise Reader › Check for updates** (from v1.8.0), or copy both `.koplugin` folders from the zip into `koreader/plugins/`.

# v1.10.0 · 2026-12-25

**The EPUB you're reading can now be uploaded to Readwise automatically**, without tapping Sync now.

- It's uploaded in the background once you've read for about a minute with Wi-Fi on, or right after you close the book. A short message tells you when it's done.
- It asks first, once per device, even if you already agreed to uploading with **Sync now**. You can change it in **Readwise Books › Settings**.
- The same books as before are left out: copy-protected EPUBs, files over 100 MB, books that are finished, on hold or not synced, EPUBs that came from Readwise, and books that already have a file there.
- An upload that breaks off (say, because the device went to sleep) is tried again later, and no longer counts as one of the two tries.

It doesn't turn Wi-Fi on, and on a new device it starts after your first **Sync now** in Readwise Books.

To update: **Tools › Readwise Reader › Check for updates** (from v1.8.0), or copy both `.koplugin` folders from the zip into `koreader/plugins/`.

# v1.9.3 · 2026-12-24

**Sync now makes sure your place in uploaded books sticks.** A Readwise app that was already running could keep a book's old place, or put it back.

- **Sync now** in Readwise Books checks the position of each matched EPUB you've opened in the last 30 days, and sets it again if needed. If you've read further in Readwise Reader, that position is left alone.
- The summary names the books whose position was updated.
- The syncs around sleep can now update a book's position without a full sync first, if the book was uploaded or already had a file in Readwise.

If an app still opens a book at the old place, close the app completely and reopen it.

To update: **Tools › Readwise Reader › Check for updates** (from v1.8.0), or copy both `.koplugin` folders from the zip into `koreader/plugins/`.

# v1.9.2 · 2026-12-24

**Uploaded books open where you are in KOReader.** Readwise Books showed the right progress for a book, but opening it in the app started at the beginning. The position of the book's file in your Readwise account is now updated too.

- Books you've already synced are caught up at the first **Sync now**.
- If you've read further in the Readwise apps, that position is left alone.
- The file is found by its title; if two files have the same title, neither is changed.

To update: **Tools › Readwise Reader › Check for updates** (from v1.8.0), or copy both `.koplugin` folders from the zip into `koreader/plugins/`.
