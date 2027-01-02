# v0.1.0-beta.1 · 2027-01-02

Nekoyomi 0.1.0-beta.1 is the first beta: a new look for every screen, eight languages and signed updates that can choose their channel.

**This is a beta.** Expect bugs and changes, and back up your KOReader data before relying on it. Versions from this series are marked as pre-releases on GitHub; the **Stable** channel only offers finished versions.

## What's new

### A new look
- **Search** is its own screen: title, genre or a name typed in. Recent searches are kept on the device, and you decide whether they are saved.
- Genres are found by name in the language of the interface, with synonyms, and the filter is offered when a source has one. A source that has no such genre is still searched by title.
- The page of a title shows the synopsis and its genres, and chapters can be filtered, selected and sorted.
- **Settings** is grouped by subject: reading, languages, shelf, search, appearance, storage and privacy.
- Dialogs and menus follow the look of the plugin.
- Covers in search results fill the width, so two sources fit on a page lying down.

### Languages
- Interface in English, Español, Français, Português (BR), 日本語, 한국어, 简体中文 and 繁體中文. Chinese is chosen by the language of KOReader: simplified for mainland China, traditional for Taiwan, Hong Kong and Macao.

### Updates and About
- **Which versions to get**: choose between finished versions and pre-releases. Builds installed as pre-releases start on pre-releases.
- **What's new**: the notes of every version, readable without a connection after the first look.
- **Credits**: the creator and the contributors come from GitHub, with names and pictures. Tapping a person shows a card with a QR code on devices without a browser.
- The About screen says something new each time it opens.

### Fixes
- Taps that went missing with ZenOS are explained: ZenOS's own update check could take the next tap. ZenOS runs pass with that check off.

## Which file do I download?

| Device | File |
| --- | --- |
| Kindle, Kobo, PocketBook (32-bit ARM) | `...-linux-armv7.zip` |
| Android | `...-android.zip` |
| Linux PC | `...-linux-x86_64.zip` |
| Linux ARM 64-bit | `...-linux-aarch64.zip` |

`manifest.json` and `manifest.sig` are used by the updater. You do not need to download them.

## Install

1. Extract the ZIP into KOReader's `plugins/` folder.
2. Restart KOReader.
3. Open **Nekoyomi** from the top menu, under the magnifying glass.

**Updating from 0.1.0-alpha.9:** that package has no signing key, so this one must be installed by hand once. After that, updates arrive inside the plugin.

Requires KOReader 2026.07.1 or newer. See the [installation guide](https://github.com/akachiina/nekoyomi.koplugin/blob/main/docs/install.md) and [known limitations](https://github.com/akachiina/nekoyomi.koplugin/blob/main/docs/limitations.md).
