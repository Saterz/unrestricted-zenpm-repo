# Substack App for Kindle

Read your Substack feed on a jailbroken Kindle with **standard KOReader**. Scroll through articles and Notes, open a story as an EPUB, then tap **×** to return to the same place in the feed. Save articles for a flight or a commute without adding them to your usual book history.

**Already use KOReader?** Copy one plugin folder and restart KOReader. Keep your usual launcher, library and settings. ZenOS is optional.

**[Download the plugin ZIP · v0.3.0-alpha.5](https://github.com/amanattar/substack-kindle/releases/download/v0.3.0-alpha.5/substack-app-v0.3.0-alpha.5.zip)** · [Compatibility](#will-it-work-on-my-kindle) · [Install](#install-or-update) · [Try it offline](#try-it-offline) · [Sign in](#connect-an-account) · [Offline reading](#save-for-offline-reading) · [Troubleshooting](#troubleshooting)

| Home | Reading | Saved |
| :---: | :---: | :---: |
| [![Home with an illustrated article and a Note](assets/screenshots/home.png)](assets/screenshots/home.png) | [![The same article open in KOReader with the close button at the top left](assets/screenshots/reader.png)](assets/screenshots/reader.png) | [![Saved with two downloads and three account bookmarks](assets/screenshots/saved.png)](assets/screenshots/saved.png) |
| Swipe through articles, photos and Notes. | Use your usual fonts, dictionary and highlights. | See what you can read without Wi-Fi. |

*Tap any screenshot to enlarge it. All screenshots come from the plugin running in desktop KOReader with a simulated e-reader screen. The posts, authors and bookmarks shown here are fictional.*

## Will it work on my Kindle?

| What you have | What you need |
| --- | --- |
| A jailbroken touchscreen Kindle that already opens KOReader | [Install the plugin](#install-or-update). You can try it without an account or Wi-Fi. |
| KOReader launched through KUAL, KUALA or another shortcut | Start KOReader as usual. Open Substack App from its Tools menu. There is no separate launcher entry to install. |
| The older **Substack Reader** plugin | Both plugins can stay installed. They share a sign-in file and keep separate downloads. Choose **Substack App** in Tools. |
| A Kindle with only Amazon’s reading interface | This plugin runs inside [KOReader](https://github.com/koreader/koreader#installation). It cannot run directly from the Kindle home screen. |

The [photo gallery update](https://github.com/amanattar/substack-kindle/releases/tag/v0.3.0-alpha.5) passed offline tests in standard KOReader **2026.03** and **2026.07.1**. The minimum supported version has yet to be established. Touch input is needed for the feed. Button-only devices and older releases are unverified.

<details>
<summary>What the compatibility checks covered</summary>

| Check | Result |
| --- | --- |
| Photo gallery in v0.3.0-alpha.5 | Tested a seven-image Note on both versions using local images. Checked both thumbnail entry points, swipes, edge taps, zoom, missing images and closing during a download. |
| [KOReader 2026.03](https://github.com/koreader/koreader/releases/tag/v2026.03) and [2026.07.1](https://github.com/koreader/koreader/releases/tag/v2026.07.1) on Linux ARM64 | Installed the release ZIP in clean copies of both builds. Opened it through Tools, saved a demo article, opened its EPUB, tapped ×, returned to Saved and checked that the temporary EPUB was gone. Reopened the saved article after restarting KOReader. |
| Screen size | Tested the full demo flow at 1236 × 1648 on both builds and at 600 × 800 on 2026.07.1. |
| Shortcuts and account features | The KOReader gesture action opened the app on both builds. Sample Substack responses exercised Home, incoming bookmarks, article downloads and outgoing save confirmation. No live account was used for these tests. |
| Kindle packages | Checked the checksums and contents of the official 2026.07.1 Kindle, Kindle HF, Paperwhite 2 and Kindle Legacy archives. All 39 external Lua imports were present. Ten core files covering menus, plugin loading, the reader, history and navigation matched the tested desktop build. |

These tests used a desktop emulator and automated taps. Archive checks do not establish hardware support. E-ink refresh, real touch sensitivity, Kindle Wi-Fi and account access can vary. Substack’s unofficial endpoints can change independently of KOReader.

</details>

## Install or update

1. **[Download the install ZIP](https://github.com/amanattar/substack-kindle/releases/download/v0.3.0-alpha.5/substack-app-v0.3.0-alpha.5.zip)** on your computer. Choose `substack-app-v0.3.0-alpha.5.zip`. The files labeled **source** are for developers.
2. **Extract it** and open `koreader → plugins` inside the extracted folder. Find **`substackapp.koplugin`**.
3. **Exit KOReader** completely and connect the Kindle by USB. Open the existing `koreader/plugins/` folder on the Kindle.
4. **Copy just `substackapp.koplugin`** into that folder. For an update, move the previous copy of that one folder to your computer first. Keep the rest of `koreader/` intact, especially `settings/`.
5. **Eject and unplug.** Start KOReader as usual. In the file browser, tap the top edge and select **Tools** (crossed wrench and screwdriver). Look for **Substack App**. On both tested builds it was on **page 2**, just below **More tools**. Use the arrow beside the menu’s page number.

Check the folder layout before ejecting. The file named `main.lua` goes directly inside the plugin folder.

```text
Kindle/
└── koreader/
    ├── plugins/
    │   └── substackapp.koplugin/
    │       ├── _meta.lua
    │       ├── main.lua
    │       └── …other plugin files
    └── settings/
        └── substack_cookie.txt    (only needed for your account)
```

| 1 · Open Tools | 2 · Start without signing in | 3 · Save a sample |
| :---: | :---: | :---: |
| [![KOReader Tools, page 2 of 2, showing Substack App below More tools](assets/screenshots/tools.png)](assets/screenshots/tools.png) | [![First launch with Connect Substack and Try demo feed](assets/screenshots/welcome.png)](assets/screenshots/welcome.png) | [![Demo feed with a filled bookmark beside the first story](assets/screenshots/demo.png)](assets/screenshots/demo.png) |
| Choose **Substack App**. | Tap **Try demo feed**. | Tap the bookmark at the right. |

## Try it offline

This is the quickest way to check the installation before setting up an account.

1. Choose **Try demo feed** on first launch, or **☰ → Demo feed** inside the app. The demo repeats five fictional stories across 100 numbered cards so you can try scrolling.
2. Tap the bookmark beside **A walk before breakfast · 1**. Wait for it to fill in.
3. Tap **Saved** at the bottom right, then the story title. Tap the bottom edge of the page to open KOReader’s reading controls. Try changing the font size.
4. Tap the **×** in the upper-left corner. You should land back on the same row in Saved.
5. Leave Wi-Fi off and restart KOReader. Open **Tools → Substack App → Saved** and read the story again.

If that works, the plugin, EPUB reader and offline storage are ready. Demo saves stay on the Kindle.

### Open with a gesture

In the KOReader file browser, open **Settings (gear) → Taps and gestures → Gesture manager**. Pick an unused gesture, then choose **General → Substack App**. Test it from the file browser. KOReader keeps separate gesture assignments for the file browser and the book reader.

<details>
<summary>Optional shortcut for people who already use ZenOS</summary>

Use the same plugin ZIP. In **Zen Settings → Interface → Launcher → Buttons**, choose **Add → Action** and select **Substack App** under **General**. If you see both Substack plugins, check the full name. A manual USB install does not edit your shortcuts. See the [ZenOS action guide](https://github.com/xZenLabs/zen-os/blob/v4.4.2/docs/actions.md).

</details>

## Connect an account

If your previous Substack plugin already signs in, open **☰ → Connect Substack → Check connection** on Wi-Fi. Both plugins read the same file. If Home loads, setup is complete.

| App menu | Connect Substack | Reading preferences |
| :---: | :---: | :---: |
| [![Substack App menu with Connect Substack, Demo feed and Settings](assets/screenshots/options.png)](assets/screenshots/options.png) | [![Connect Substack dialog with Scan USB setup guide and Check connection](assets/screenshots/connect.png)](assets/screenshots/connect.png) | [![Settings with image, reading time and offline options](assets/screenshots/preferences.png)](assets/screenshots/preferences.png) |
| Tap **☰** at the top right. | **Check connection** tests your sign-in. | **Offline mode** must be off to sync. |

**First time connecting?** The plugin uses your existing Substack browser session. The QR code opens the [USB setup guide](https://github.com/amanattar/koreader-substack#4-connect-substack). Scanning it alone does not sign you in.

> [!WARNING]
> Your session cookie can grant access to your account. Use only your own computer and Kindle. Keep the file private. Never share it in a screenshot, issue, chat, backup link or plugin ZIP. The plugin stores it as plain text on the Kindle.

1. Sign in to [Substack](https://substack.com/) in your desktop browser. Stay on the Substack tab.
2. Open developer tools. In [Chrome](https://developer.chrome.com/docs/devtools/application/cookies), open **Application → Storage → Cookies**. In [Firefox](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/cookies/), open **Storage → Cookies**. Select `https://substack.com`.
3. Find `substack.sid` and copy only its **Value**. Keep the value exactly as displayed.
4. Exit KOReader and connect the Kindle over USB. Save that one value on a single line in `koreader/settings/substack_cookie.txt` with a plain-text editor. In TextEdit on Mac, choose **Format → Make Plain Text**. Check for a hidden second `.txt` extension. Leave out quotes, passwords and other cookies.
5. Eject and unplug. Connect to Wi-Fi, open Substack App and choose **☰ → Connect Substack → Check connection**. Tap **Home** or **Refresh** to load your feed.

If the session expires, repeat these steps with a fresh value. Existing downloads remain readable.

## Browse and read

| Tab | What to do |
| --- | --- |
| **Home** | Drag or flick through your personalized feed. Tap the active tab to jump to the top. **Refresh** looks for new items and keeps the current list if it finds none. |
| **Read** | Open the subscription inbox. This is also available under **☰ → Inbox** if Home has trouble loading. |
| **Following** | Browse subscriptions, star favorites and open a publication to see recent articles. When a publication address is available, tap its name in the feed and choose **Subscribe on phone**. |
| **Saved** | See downloaded items first, then account bookmarks. Tap **Refresh** here to check for changes made on another device. |

**Find a post.** The magnifying glass searches items already loaded, including author names. Search again to move to the next match. To see only articles, open **☰ → Settings** and tap **Home · Notes and articles**.

**Read an article.** Tap its headline or excerpt. KOReader opens a temporary EPUB with your normal font, spacing, margins, dictionary and highlighting controls. Tap **×**, use **Back**, or choose **Tools → Substack App → Back to feed** to return. In a Substack article the × takes priority over a top-left page gesture. Ordinary books keep their usual controls.

**Read a Note.** Tap the text to expand it. Saved Notes open from the offline library. For a lighter feed, switch off **Feed images**. **Download images** controls images in article EPUBs separately.

### Browse a photo gallery

Tap either thumbnail in a multi-photo Note to start there. A **+5** on the second thumbnail means five more photos follow it. The counter at the top shows your position.

| Tap either thumbnail | First photo | After three swipes |
| :---: | :---: | :---: |
| [![A Note with two previews and a +5 badge](assets/screenshots/gallery-feed.png)](assets/screenshots/gallery-feed.png) | [![Photo 1 of 7 in KOReader](assets/screenshots/gallery-first.png)](assets/screenshots/gallery-first.png) | [![Photo 4 of 7 with the same gallery open](assets/screenshots/gallery-fourth.png)](assets/screenshots/gallery-fourth.png) |

- **Swipe left** for the next photo or **right** for the previous one. You can also tap the right or left third of the screen.
- **Tap the center** for KOReader’s zoom and rotation controls. When zoomed in, drag to pan and tap the edges to change photos.
- **Tap ×** to return to the same spot in the feed. You can also swipe down the middle when the image fits the screen.

The viewer loads one photo ahead on Wi-Fi. If a photo is unavailable, you can keep swiping. Save the Note before going offline to keep its supported photos in the saved EPUB.

<details>
<summary>Likes, replies, restacks and sharing</summary>

- The **heart** immediately adds or removes a like on your account. Some Note feeds omit your own reaction after refresh.
- The **speech bubble** shows the first replies and opens the reply editor where supported.
- **Restack** and **+** let you review a restack or new text Note before posting. Replies also ask for confirmation. If a request times out, check Substack before sending it again.
- **Share** displays a QR code for the public link. Subscription changes happen on your phone.

The app focuses on reading. It does not play podcasts or videos, handle chat, or show an activity inbox. Paid articles still require access through your Substack account.

</details>

## Save for offline reading

**From the feed**, tap the bookmark or hold the headline. **While reading**, open **Tools → Substack App → Save article**. This also works if Wi-Fi dropped after you opened the article. A new article save keeps a Kindle copy and requests a Substack bookmark.

| What you see | What it means |
| --- | --- |
| **On Substack** and a down arrow | The bookmark came from your account. Tap **↓** on Wi-Fi to download the article. Opening the title alone does not keep it offline. |
| **Substack · Offline** | The article is bookmarked on your account and downloaded to the Kindle. |
| **Kindle only** | The copy is local. Notes and demo stories stay local. To bookmark an older local article, open it and choose **Save article** while signed in. |
| **Sync pending** | The local copy is ready. Reopen the app or refresh Saved on Wi-Fi with the same sign-in. The plugin checks your bookmarks before retrying a missing save. |
| **Retry** | The download failed. Check access, storage and Wi-Fi, then tap again. |

**Before going offline**, wait for the bookmark to fill in. Open **Saved** with Wi-Fi off and check that the article opens. A cached title or thumbnail alone cannot supply the article text.

**To free space**, tap a filled bookmark and confirm removal. This removes the download and cancels any pending save for it. An existing account bookmark stays on Substack. Removing a bookmark on your phone also leaves the downloaded copy on the Kindle.

**Sync limits.** Saved checks up to 50 pages of 20 articles. An incomplete refresh keeps the previous list. If you replace your sign-in file, pending saves from the old session stay separate. Use **Save article** again for anything you want to send under the new session.

## Reading time and library

- **Reading time** uses KOReader’s Reading statistics plugin. Keep it enabled along with **☰ → Settings → Count reading time**. KOReader’s normal page-time thresholds apply. Article titles can appear in statistics and count as documents there.
- **Book history** stays separate. The plugin skips adding temporary article EPUBs to recent books. It removes each temporary file on close and checks for abandoned copies when it next opens.
- **Downloads** remain in `koreader/settings/substackapp_cache.sqlite3`. KOReader may keep highlights and other reading data in sidecar files. Removing a download does not erase those annotations.
- **Clear feed cache** removes cached lists and previews while keeping downloads. **Offline mode** stops new feed requests and cancels unfinished downloads. Wait for active saves to finish before enabling it.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| **Substack App is missing** | In the file browser, check every page of **Tools**. Try **☰ → Help → Menu search** and search for `Substack App`. Check **Tools → More tools → Plugin management**. Restart KOReader after any change. |
| **It is missing from Plugin management too** | Look for `koreader/plugins/substackapp.koplugin/main.lua`. A ZIP left on the Kindle, a second nested plugin folder, or a copy under `documents/` will not load. Check whether **Help → Disable external plugins and user-patches** is enabled. That setting affects all external plugins. |
| **Only the older Substack Reader opens** | Look for the separate **Substack App** entry. Reassign any old gesture or shortcut to the new action. |
| **No session / Reconnect** | Run the demo to verify the install. Check the exact filename, plain-text format and cookie value. Replace an expired session and reopen the app. |
| **Home is empty or Wi-Fi errors appear** | Check Wi-Fi, device date and time, and **Offline mode**. Try **Check connection**, then **Read**. If only one list fails, Substack may have changed that endpoint. |
| **An article shows only a preview** | Open the same link in a browser signed in to the same account and check your subscription. Some posts contain only embedded media. |
| **The × does not respond** | Dismiss any open KOReader dialog first. Use **Back** or **Tools → Substack App → Back to feed**. If you land in the file browser, reopen **Tools → Substack App**. |
| **My phone bookmark will not open offline** | Tap the down arrow while online. Wait for a filled bookmark before disconnecting. |
| **No reading time appears** | Check both statistics settings above. Read long enough to meet KOReader’s page threshold, turn a page and close the article before checking again. |

**Still stuck?** [Open an issue](https://github.com/amanattar/substack-kindle/issues/new) with your Kindle model, KOReader version, plugin version, the steps you tried and whether the offline demo works. A cropped screenshot of the error helps. Remove personal information and never attach your session file, settings folder, article database or private reading history.

## Updates, removal and privacy

**Update** by repeating the [install steps](#install-or-update). Keep a private backup of the old plugin folder. To roll back, exit KOReader and put that backup back in place. If you used the experimental KUAL edition 0.1.0-alpha.2, also back up and move its `extensions/substackapp/` and `koreader/patches/2-substackapp-launch.lua` out of the Kindle before switching. Keep KOReader’s own launcher.

**Uninstall** by exiting KOReader and removing just `koreader/plugins/substackapp.koplugin`. This leaves downloads and settings on the device. To disconnect both Substack plugins, remove the shared `koreader/settings/substack_cookie.txt`. Keep that file if you still use Substack Reader.

**Share the [installation guide](https://github.com/amanattar/substack-kindle#install-or-update) or the [release ZIP](https://github.com/amanattar/substack-kindle/releases/download/v0.3.0-alpha.5/substack-app-v0.3.0-alpha.5.zip).** Each person should connect their own account. The app is designed for one account per device. Signing out leaves saved articles and cached lists readable. Before handing over a device, privately back up and remove the plugin’s `substackapp_` files and directories under `koreader/settings/`, the shared sign-in file and any remaining reading data you want to keep private.

## Development

Based on [amanattar/koreader-substack at a34fcde](https://github.com/amanattar/koreader-substack/tree/a34fcde807be91caf15a20fc65cb5796c11184cf). See [credits](CREDITS.md), [MIT license](LICENSE.txt) and [design plan](PLAN.md). The plan records the early design and differs from the current app.

```sh
python3.12 -m venv .venv
.venv/bin/python -m pip install -r tests/requirements.txt
.venv/bin/python tests/run.py
luajit tests/jobs.lua
.venv/bin/python tools/build.py
```

Use a physical Kindle to check touch input, e-ink refresh and real Wi-Fi behavior. The Python suite runs Lua 5.1 with simulated device and network APIs, real SQLite, and EPUB ZIP/XML validation. The separate worker test needs LuaJIT 2.1 with string.buffer on macOS or Linux. Packaging writes an install ZIP, source ZIP and checksums under `dist/`. No local settings or account files belong in a release.

Independent community project. Unaffiliated with Substack, Amazon or KOReader.
