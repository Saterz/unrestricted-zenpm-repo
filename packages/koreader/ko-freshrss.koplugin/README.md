# KO FreshInk

A KOReader plugin that reads FreshRSS articles offline and syncs read and
favorite states. It works on any touch device that runs KOReader, including a
jailbroken Kindle.

It was called KO FreshRSS. It is an independent project, not part of FreshRSS. The
folder is still `kofreshrss.koplugin`, so updates keep your settings and articles.

| Small photographs | Large photographs | Article | Options |
| :---: | :---: | :---: | :---: |
| <img src="docs/list.png" width="200" alt="Article list with small photographs"> | <img src="docs/large.png" width="200" alt="Article list with large photographs"> | <img src="docs/article.png" width="200" alt="Article open in KOReader"> | <img src="docs/menu.png" width="200" alt="Options menu"> |

<sub>Photographs: NASA Earth Observatory; NASA; X-ray NASA/CXC/SAO and ESA/XMM-Newton, infrared ESA/Webb, NASA, CSA, T. Megeath, M. Zamani, processing L. Frattare (Orion A); ESA/Webb, NASA, CSA, P. Zeidler, E. Sabbi, A. Nota (NGC 602).</sub>

On an Android e-reader, phone or tablet you can also use
[FreshInk](https://github.com/xjrcode/freshink), an app made for e-ink
that syncs with the same FreshRSS account.

## Install

### With ZenPM

[ZenPM](https://github.com/xZenLabs/zen-pm) is a package manager for KOReader. It
installs the plugin on the device and offers each new version.

1. Open **ZenPM → Sources** and add a repository with this address:

   ```
   https://raw.githubusercontent.com/xjrcode/ko-freshink/main/
   ```

2. Refresh the sources, find **KO FreshInk** and install it.
3. Restart KOReader.

From a terminal on the device:

```sh
zenpm repo add ko-freshrss https://raw.githubusercontent.com/xjrcode/ko-freshink/main/
zenpm repo refresh
zenpm install kofreshrss
```

> [!TIP]
> **Please star this repository ⭐** The official ZenPM catalog only lists plugins with
> at least 5 stars. Once it gets there, nobody will need to add the address by hand.

### By hand

Copy `kofreshrss.koplugin` into the `plugins` folder of KOReader and restart it.
On a Kindle connected by USB that folder is `koreader/plugins`.

## Connect

Open **Tools → KO FreshInk → Connect to FreshRSS** and enter the server address,
the username and the API password set in FreshRSS. The password is never saved.
The session token is kept only if you accept, and it is stored **unencrypted**,
because KOReader has no protected storage.

Use HTTPS if you can. A server at an `http://` address also works, after a warning:
the password and the session travel unencrypted, so do it only on a network you trust.
Photographs and original pages still need HTTPS.

If typing the password on the device is a problem, sign in from the computer.
Connect the device by USB and run `python3 connect.py`. It sends the same
request as the plugin, reports what FreshRSS answers, and stores the unencrypted
session token on the device. The password is not saved or shown. Without
a device connected it only checks the credentials.

To open the list with a gesture, assign **General → KO FreshInk** in
**Taps and gestures**.

## Use

- Swipe or press the page buttons to turn the list. Each page holds whole
  stories, and the ones you leave behind are marked as read. The option
  **Mark as read when turning the page** turns this off.
- Tap a story to read it, or hold it to change its state or get its full text.
- Many feeds only send the first lines. **Full text**, below the article, fetches its
  page, keeps only the article and saves it for offline reading. **Feed text** goes back.
  On sites that link to others, it follows the link to the original story.
  It does not work on every site: some block it or need JavaScript or a subscription.
- The icons above an article switch between the full text and the feed text, open the
  original page, add it to the favorites, and mark it as unread and go back to the list.
- Tap the title to choose a feed or folder. The menu on the left has the options.
- To go back to the same place in the list, tap the top left corner of any page,
  where the first page shows **‹ Back to the list**, or page back from the first page.
  Paging past the end of an article offers the next one or the list.
- **Sync** uploads pending changes, then downloads up to 200 articles.
  Changes made offline are sent the next time. Read stories outside the 200 newest are
  removed from the device unless they are favorites.

## Options

They are in the menu on the left of the list, and most of them also in **Tools → KO FreshInk**.

| Option | What it does | At first |
| --- | --- | --- |
| **Excerpt lines** | Lines of text under each title, from none to 4. | 2 |
| **Photographs in the list** | Hides them or shows them small or large. | Hidden |
| **Mark as read when turning the page** | Marks the stories you leave behind in the list. | On |
| **Download images when opening** | Puts the images in the article. | Off |
| **Open articles with the full text** | Gets the whole article from its page each time you open a story. The text of the feed opens if there is nothing more or no connection. | Off |
| **Feed logo in the articles** | Shows the logo of the feed beside its name and the date. | Off |
| **Language** | English, Spanish or Catalan. | Same as KOReader |
| **Save the session unencrypted** | Keeps you signed in. Only in **Tools → KO FreshInk**. | You choose when connecting |

Articles are converted to EPUB, so KOReader fonts, margins and dictionaries apply.
The photographs in the list are downloaded from their original sites when
syncing, for up to 100 unread or favorite stories each time.

Local feeds, OPML and buttons-only devices are not supported.

## Test

```sh
luajit test/run.lua
```

## Release

1. Raise `version` in `kofreshrss.koplugin/_meta.lua`.
2. Run `python3 tools/package.py`. It writes the ZIP, `manifest.json` and `versions.json`.
3. Create the GitHub release `v<version>` with `build/kofreshrss.koplugin.zip`, then
   push the commit with the two JSON files. ZenPM offers the update after refreshing.

## Support

If the plugin is useful to you, you can [buy me a coffee](https://buymeacoffee.com/xjrcode) ☕

## License

[Apache 2.0](LICENSE)
