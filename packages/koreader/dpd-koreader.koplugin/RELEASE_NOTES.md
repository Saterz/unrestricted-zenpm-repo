# v0.3.3 · 2026-11-11

- **Pāḷi from English words.** Tap **DPD** on an English word, such as *happiness*, to see its Pāḷi words. Some words are both, like *time*. Their Pāḷi entry ends with a link to the English list.
- **More details on one screen.** Tap ▸ on a sense to see its grammar, root, construction and more. Short details now sit two to a line, so you scroll less to reach the commentary.
- **Shorter compound splits.** Look up a compound to see its parts. A part with only one sense now shows that sense next to the part's name, instead of repeating the name on a line of its own.
- **Buttons fit on one line.** When KOReader's interface font wasn't Noto Sans, popup buttons could wrap onto two lines. Now they fit, whatever the font.

## Updating

- **From 0.3.1 or later:** open **DPD → Help & updates → Check for updates**, then restart KOReader. On 0.3.1 and 0.3.2, this menu is called **Help**.
- **From 0.3.0 or earlier:** install by hand once. See the [0.3.1 notes](https://github.com/digitalpalidictionary/dpd-koreader/releases/tag/v0.3.1).
- **Database:** no update needed. Tested with DPD v0.4.20261026.

# v0.3.2 · 2026-10-25

A small fix release for 0.3.1.

- **More reliable automatic update checks.** A completed check no longer blocks later ones, and failed checks wait before trying again.
- **Easier search editing with a keyboard.** The popup's edit (pencil) button can now be reached with the keyboard, and the focus stays visible.
- **Fixes a rare startup problem after an update.** Cleaning up the previous plugin folder can no longer stop DPD from starting.

## Updating

From 0.3.1, use **DPD → Help → Check for updates**, then restart KOReader. From 0.3.0 or earlier, install manually once, as described in the [0.3.1 notes](https://github.com/digitalpalidictionary/dpd-koreader/releases/tag/v0.3.1). No database update is needed.

# v0.3.1 · 2026-10-24

A more comfortable dictionary for everyday reading, with in-app updates and easier navigation.

## What's new

- **Updates inside KOReader.** Check for plugin and database releases from Help. Plugin downloads apply after a restart. Weekly checks are optional, off by default, run only when Wi-Fi is already on, and never auto-install.
- **Native KOReader gestures.** DPD actions now appear in KOReader's own Gesture manager, so you can assign them to gestures or add them to Profiles and Quick menus. Look up a word, search other dictionaries, open recent words, or turn DPD long-press on or off for the current book.
- **Installed dictionaries.** The menu lists the dictionaries in your database, and new dictionaries in later DB releases will show up there.

## Reading and navigation

- Grammar, word origins and compound explanations are clearer, with labelled rows and related words grouped together.
- Long articles keep their part buttons within reach and reopen at your page within the same popup.
- You can move through links and buttons with the keyboard, see which one is focused, and open it with Enter or Select.
- After you follow a link, the dictionary button shows which original word it will look up.
- Database status messages, missing-file recovery and update advice are clearer. The guides are reorganized and the screenshots are new.

## Fixes

- English searches handle capital letters better while keeping punctuation and diacritics.
- Recent lookups keep long queries in full and replay Velthuis searches correctly.
- Text selection in tables is more reliable, and fewer entries split awkwardly across pages.

## Upgrading from 0.3.0 or earlier

Install this release **manually once**: exit KOReader, replace `koreader/plugins/dpd.koplugin` with the folder from `dpd-koplugin-0.3.1.zip`, then restart. Keep `dpd-mobile.db` outside the plugin folder. Your settings and history are kept. After that, the updater can install new plugin releases, but database updates are still separate.

## Known limits

English suggestions can still miss words typed without their accents or using alternate names; that improvement is deferred. Article reading positions last within the current popup, not across closing it or restarting.

# v0.3.0 · 2026-10-21

The first public release of the [Digital Pāḷi Dictionary](https://www.dpdict.net/) (DPD) plugin for KOReader. Long-press a Pāḷi word or compound in your book to see its meanings, grammar and compound parts without leaving the page.

## Install

You need **KOReader v2026.07 or newer** and about **1.1 GB** of free space.

1. **Plugin.** Download `dpd-koplugin-0.3.0.zip` below and extract it into `koreader/plugins/`, so that `koreader/plugins/dpd.koplugin/main.lua` exists.
2. **Database.** Download `dpd-mobile-db.zip` from the [latest DPD release](https://github.com/digitalpalidictionary/dpd-db/releases/latest) (about 200 MB), extract it, and copy `dpd-mobile.db` (about 1 GB) to `koreader/data/dpd/dpd-mobile.db`.
3. **Restart** KOReader, then open **Search → Digital Pāḷi Dictionary → Database status**. It should report core columns OK.

The [README](https://github.com/digitalpalidictionary/dpd-koreader#readme) covers updating, troubleshooting and uninstalling, and the [user guide](https://github.com/digitalpalidictionary/dpd-koreader/blob/main/docs/USAGE.md) explains each feature.

## What it does

- **Compounds, explained.** Brief meanings open for the first analysis that adds to the headwords, with the other analyses a tap away.
- **Every sense in one view**, in DPD's order, with grammar, examples and notes a tap away.
- **Inflected forms recognised**, with the full declension or conjugation table.
- **Find any word.** Suggestions as you type, English → Pāḷi, clearly labelled close spellings, and Velthuis input for typing without a Pāḷi keyboard.
- **Go deeper.** Frequency, root and word families, root matrices and sutta information.
- **Other dictionaries.** Up to nine bundled with DPD, including the CPD, the PTS Pāḷi-English Dictionary and Nyanatiloka's Buddhist Dictionary.
- **Fast on Kindle.** About 50 ms for a typical lookup on a Kindle Paperwhite.

Tested with DPD v0.4.20260926. The PTS dictionary appears once you install a DPD database release that includes it.

## If you tested an earlier version

Replace the `dpd.koplugin` folder; your settings and recent lookups are kept. Since 0.2.1:

- Compounds open only the first analysis that adds something, and a part spelled differently says which word above explains it.
- Grammatical parses are bundled into one row.
- PTS Pāḷi-English Dictionary support.
- Better suggestions after diacritics and for keyboard spellings, and English names in suggestions.

## Feedback

Bug reports and suggestions are welcome as [issues](https://github.com/digitalpalidictionary/dpd-koreader/issues); see [reporting feedback](https://github.com/digitalpalidictionary/dpd-koreader/blob/main/docs/TESTING.md#reporting-feedback) for what to include.

The plugin is MIT-licensed. The dictionary data is © Bodhirasa Bhikkhu under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) and is downloaded separately from DPD. `SHA256SUMS` lists the zip's checksum.
