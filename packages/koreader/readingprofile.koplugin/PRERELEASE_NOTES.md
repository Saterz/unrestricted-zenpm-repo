# v0.3.0-beta.2 · 2026-12-25

A test version. If you'd rather have the one that is known to work, take [0.2.0](https://github.com/athrvk/readingprofile.koplugin/releases/tag/v0.2.0).

**Since beta 1:** only the version number. Beta 1 called itself 0.2.90, so Storefront would have kept offering it after it was installed. If you have beta 1, nothing else changes.

**New in 0.3.0: good places to stop.** In a long chapter, the line under the text also says when one is coming: `About 30 min left in chapter, good place to stop in 5 min`, and then `good place to stop on this page`.

- **Breaks that are printed in the book,** such as a row of stars, are found in every language.
- **In English books without them,** a small neural net finds where a scene ends. It runs on your device, speaks up only when it is sure, and nothing of the text is saved. [How it was made, and how good it is](https://github.com/athrvk/readingprofile.koplugin/blob/v0.3.0-beta.2/docs/design.md#good-places-to-stop).
- **To switch it off:** in the menu, under "Time left in the chapter", untick "Also show good places to stop".

**Not known yet**
- It was tested in KOReader's emulator only, not on an e-reader. Does turning pages feel slower?
- The net learned from older novels. How does it do in recent ones?

Please tell in an [issue](https://github.com/athrvk/readingprofile.koplugin/issues), and name your device.

**Install:** download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. In Storefront: open the plugin, go to "Versions" and switch on "Allow pre-release updates". In the App Store plugin: open the list of other releases and untick "Filter pre-releases". Your history stays.

**Later, for 0.3.0:** Storefront will offer it as an update. The App Store plugin may not, because it takes a beta for newer than its final version; there, install 0.3.0 from the list of releases.

# v0.3.0-beta.1 · 2026-12-25

A test version. If you'd rather have the one that is known to work, take [0.2.0](https://github.com/athrvk/readingprofile.koplugin/releases/tag/v0.2.0).

**New: good places to stop.** In a long chapter, the line under the text also says when one is coming: `About 30 min left in chapter, good place to stop in 5 min`, and then `good place to stop on this page`.

- **Breaks that are printed in the book,** such as a row of stars, are found in every language.
- **In English books without them,** a small neural net finds where a scene ends. It runs on your device, speaks up only when it is sure, and nothing of the text is saved. [How it was made, and how good it is](https://github.com/athrvk/readingprofile.koplugin/blob/v0.3.0-beta.1/docs/design.md#good-places-to-stop).
- **To switch it off:** in the menu, under "Time left in the chapter", untick "Also show good places to stop".

**Not known yet**
- It was tested in KOReader's emulator only, not on an e-reader. Does turning pages feel slower?
- The net learned from older novels. How does it do in recent ones?

Please tell in an [issue](https://github.com/athrvk/readingprofile.koplugin/issues), and name your device.

**Install:** download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. In the App Store plugin: open the list of other releases and untick "Filter pre-releases". Your history stays.

KOReader shows this version as 0.2.90, so that 0.3.0 will be offered to you as an update.
