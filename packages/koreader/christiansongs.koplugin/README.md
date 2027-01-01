# Christian Songs for KOReader

Search and read [Open Christian Songs](https://github.com/JebinMatthew25/open-christian-songs)
offline on an e-reader with KOReader (Kindle, Kobo, PocketBook, Android).
Type a title, any line, an author or a book number, in Tamil script or English letters:
`yesuvin naamam`, `இயேசுவின் நாமமே`, `JJ 123`, `OCS-00176`.

<p>
  <img src="screenshots/songs-albums.png" width="250" alt="The Songs page: albums, most songs first">
  <img src="screenshots/songs-favourites.png" width="250" alt="Favourites">
  <img src="screenshots/song-tamil.png" width="250" alt="A Tamil song with its romanized title">
</p>

## Install

1. Download `christian-songs-koreader.zip` from the latest release of this repo.
2. Connect the e-reader by USB and unzip it into the drive's top folder. It adds:
   - `koreader/plugins/christiansongs.koplugin/` — the plugin
   - `koreader/fonts/NotoSansTamil-ChristianSongs.ttf` — a Tamil font
   Check they land inside the `koreader` folder KOReader already uses (next to
   `reader.lua`), not in a new folder named after the zip.
3. Restart KOReader. Turn on the font once: **Settings → Device → Additional UI fallback
   fonts → Noto Sans Tamil**, and restart again.
4. Open **Search (magnifier) → Christian Songs → Check for updates** (needs Wi-Fi) to
   download the songs.

**No Wi-Fi?** Download `songs.zip` from the
[latest songs release](https://github.com/JebinMatthew25/open-christian-songs/releases/latest)
and copy it to `koreader/christiansongs/songs.zip`. The plugin picks it up on first use.

**Android:** install KOReader from [F-Droid](https://f-droid.org/en/packages/org.koreader.launcher.fdroid/)
or [KOReader's releases](https://github.com/koreader/koreader/releases), copy
`christiansongs.koplugin` into `koreader/plugins/` on the phone's internal storage, and
restart KOReader. Android has Tamil fonts already: enable one under **Additional UI
fallback fonts** instead of copying the bundled font.

**Kindle and the font:** KOReader on Kindle ignores any font file named exactly
`NotoSansTamil-Regular.ttf` (the Kindle's own system font has that name). Keep the
bundled file's name. Without the font Tamil still shows, in an older letter style.

## Use

- **Search songs**: title, first line, chorus, any line, then author. Spelling
  differences are ignored (`yesu` = `yaesu` = `iyesu`).
- **Book numbers**: `123`, `JJ 123` (book initials or the start of its name), `OCS-00176`.
- **A song** shows its title and, under it, its author. Verses are numbered; the chorus
  is indented. The **i** at the right of the title shows the song's details: other titles,
  all its songbooks and numbers, tune, song ID.
- **Buttons**: **Save** (favourite) · **தமிழ் / Aa / தமிழ் + Aa** (Tamil script, English
  letters, or both; tap to switch) · **Other versions** (when a song has them: its English
  original, its Tamil translation, or another wording) · **Repeats on/off** (off: a chorus
  sung again becomes "(chorus)" at the end of the line before it, for songs you know) ·
  **Close**.
- **The menu at the top left**: font size and, for the screen, **Brightness** and **Rotate
  screen** (KOReader's own gestures don't reach a song window, so these two are here).
- **Songs** (first in the Christian Songs menu): a page with the search box, **Update** and
  the tabs Favourites · Recent · All · Authors · Books · Albums · Topics (icons; the
  open one shows its name); search results show on the page. Authors, Books, Albums and
  Topics list their names with song counts, A–Z or most songs first (the button at the
  end of the row); songs without one are grouped last ("No author" and so on). A name
  shows its songs: a book's, and an album's, in songbook number order. With SimpleUI the
  page is also a quick action for the home screen.
- **Gestures**: Search songs, Favourites, Recently viewed and Check for updates can each be
  put on a gesture or in a Quick menu: Settings → Taps and gestures → Gesture manager →
  pick a gesture → General → "Christian Songs: …".
- **Check for updates** downloads new songs when there are any, and offers a newer
  version of the plugin, which installs itself (restart KOReader afterwards).
  Favourites and settings are kept.

Songs are stored in `koreader/christiansongs/`; the plugin folder holds only code.

## Cloud sync

Your favourites can be synced between devices (a Kindle and a phone, say) through
KOReader's own cloud sync, the one Statistics uses: a WebDAV or Dropbox folder.

1. Add the service once in Cloud storage (Menu → Tools → Cloud storage → Add service).
2. In the Christian Songs menu, **Cloud sync** → choose the same folder on each device.
3. **Sync now**, or **Sync** (a SimpleUI quick action, or a gesture: “Sync my data”).

The folder is shared by Simple Flashcards, Bible Companion and Christian Songs, and
**Sync** syncs all three. Each keeps its own file there (`christiansongs-favourites.lua`). Changes are merged
item by item: the newer edit wins, and what you delete on one device goes on the others.

## Typing in Tanglish (optional)

If you type with the **Ligature** swipe keyboard, a Tanglish word list made from the
songs is in [`ligature-tanglish/`](ligature-tanglish/): download
`ligature-tanglish.zip` from the latest release and unzip it into your `koreader`
folder. The plugin works without it.

## Development

```
luajit tests/run.lua path/to/songs.json      # needs lua-cjson
```

Get `songs.json` from open-christian-songs (`python -m tools.export dist/songs.json`) or
from `songs.zip` in its latest release.

| File | |
|---|---|
| `main.lua` | menus, search box, song viewer, update |
| `christiansongs_store.lua` | builds the local store from songs.json |
| `christiansongs_search.lua` | search and ranking |
| `christiansongs_keys.lua` | search keys for queries (same steps as the collection's tools) |
| `christiansongs_render.lua` | song text layout |

Code: MIT (`LICENSE`). Noto Sans Tamil: SIL Open Font License 1.1.
