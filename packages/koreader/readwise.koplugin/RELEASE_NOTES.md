# v1.14.0 · 2026-12-29

**Add web links to Reader while you read.**

Tap a web link in an article or book, and KOReader's link menu now also has:
- **Add to Reader**: saves the page to your default location in Reader.
- **Add to Reader Shortlist**: saves it and moves it to your Shortlist, also when it was already in Reader.

Offline, links are kept on the device and sent at the next sync. The buttons appear once your Readwise token is set.

A link that's already in Reader isn't added twice, but Reader moves it to your default location again. Shortlisted articles that this device knows about stay in the Shortlist.

To update: **Tools › Readwise › Check for updates**, or copy both `.koplugin` folders from the zip into `koreader/plugins/`. On Android, close and reopen KOReader afterwards.

# v1.13.0 · 2026-12-29

**Custom collections: combine tags and locations, like everything tagged both "tech" and "news" in your Shortlist.**

Under **Settings › Articles › KOReader collections › Custom collections** (just **Settings › KOReader collections** if you only have the Reader plugin):
- **New: choose tags and location**: tick the tags, choose a location, and tap **Create collection**.
- **New: type a query**: uses the syntax of Readwise's filtered views, such as `(tag:tech OR tag:ai) AND location:shortlist`.
- Or put one `name = query` per line in a text file named `readwise_collections.txt` and copy it to the device, handy for more than one device.

Collections show up as "Readwise · " and your name, and are updated after every sync and every archive or move. They hold only documents downloaded to the device, and appear once there's at least one.

Supported terms: `tag`, `location`, `type`, `title`, `author`, `domain`, `words`, `progress` and `has:tags`, with `AND`, `OR` and parentheses. Others, such as dates, are refused with a message. Your saved views in Readwise can't be copied automatically, because the API doesn't show them. See the README for details.

To update: **Tools › Readwise › Check for updates**, or copy both `.koplugin` folders from the zip into `koreader/plugins/`. On Android, close and reopen KOReader afterwards.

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
