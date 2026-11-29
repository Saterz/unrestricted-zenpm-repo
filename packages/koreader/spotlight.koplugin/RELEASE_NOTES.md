# v0.5.2 · 2026-11-01

<p align="center">
  <img src="https://github.com/TheNickSanchez/spotlight/raw/main/docs/images/spotlight.gif" width="380" alt="Spotlight lighting one sentence at a time">
</p>

**Spotlight** lights the sentence you're on and moves the light one sentence at a time: by tap, or on its own at the pace it learned from your reading. Built for KOReader on Kindle and other e-ink readers.

## What's new in 0.5.2

- **Ready for plugin stores.** Spotlight now carries a version number that [Storefront](https://github.com/ultimatejimmy/storefront.koplugin) and [AppStore](https://github.com/omer-faruq/appstore.koplugin) read, so they can offer updates.
- **Stats fix.** In the exported sessions, `active_seconds` now always equals `manual_seconds + auto_seconds`. Before, rounding could leave them a second apart.
- **Open source.** Spotlight is now licensed under the GNU AGPL-3.0, the same license as KOReader.
- **Privacy, written down.** A new README section: Spotlight never goes online, and everything it keeps stays on your device.
- **Tested against stable KOReader.** Every change now runs the desktop tests and a full end-to-end test in headless KOReader, on both the current stable release and the latest nightly.

## Install

**From a plugin store:** search for Spotlight in Storefront or AppStore.

**By hand:**
1. Download **`spotlight.koplugin-v0.5.2.zip`** below and unzip it. You get a `spotlight.koplugin` folder.
2. Copy that folder into **`koreader/plugins/`** on your e-reader, replacing any older copy.
3. Restart KOReader.

Then open a book and tap the top of the screen: **Spotlight** is the first entry of the first menu tab. Your settings, learned pace and stats are kept across updates.

See the [README](https://github.com/TheNickSanchez/spotlight#readme) for every gesture, setting and known limit.

# v0.5.1 · 2026-10-28

## New: Invert taps

If reaching across the screen to go forward is a stretch, turn on **Spotlight → Invert taps**.

- The tap zones are mirrored: the **left three quarters** of the screen go to the next sentence, and the **right quarter** goes back. "Next" sits right under a left-hand thumb, and it's still the big, easy target.
- It's the same mirror KOReader uses for its own inverted page turns.
- **Auto mode** follows it too: a quick tap on the left skips ahead, and the right quarter goes back.
- **KOReader's own inversion counts as well.** When KOReader's "Invert page turn taps and swipes" is on (as it is for right-to-left books), Spotlight inverts its taps by itself.

## Also since 0.5.0

- **Drop-cap fix.** On a line drawn in pieces, such as a decorative first letter followed by the rest of the line, the band now covers the whole line, not just the first letter.
- **New README,** with screenshots of every feature.

## Install or update

1. Download **`spotlight.koplugin-v0.5.1.zip`** below and unzip it. You get a `spotlight.koplugin` folder.
2. Copy that folder into **`koreader/plugins/`** on your Kindle, replacing the old one.
3. Restart KOReader: top menu → ☰ → Exit, then start it again from KUAL.

Your settings, learned pace and stats are kept.

This build was tested in KOReader nightly v2026.07.2-280 on macOS: 169 desktop tests, plus the end-to-end test that runs headless KOReader at Kindle Paperwhite size.

# v0.5.0 · 2026-10-26

<p align="center">
  <img src="https://github.com/TheNickSanchez/spotlight/raw/main/docs/images/spotlight.gif" width="380" alt="Spotlight lighting one sentence at a time">
</p>

The first release of **Spotlight**, a sentence spotlight and adaptive reading pacer for KOReader.

## Install

1. Download **`spotlight.koplugin-v0.5.0.zip`** below and unzip it. You get a `spotlight.koplugin` folder.
2. Connect your Kindle by USB and copy that folder into **`koreader/plugins/`**.
3. Restart KOReader: top menu → ☰ → Exit, then start it again from KUAL.

Open a book and tap the top of the screen: **Spotlight** is the first entry of the first menu tab.

**Updating from an earlier copy:** replace the whole `spotlight.koplugin` folder. Your settings, learned pace and stats are kept. If you used Auto mode in 0.3, Spotlight first learns your pace from Manual reading (valid timings you already have count toward it), then offers Auto again.

## What's in it

- 🔦 **Sentence spotlight.** A gray band behind the current sentence and a bar in the margin; text stays pure black. It works across page breaks and remembers your sentence in each book.
- 👆 **Manual mode.** Tap right for the next sentence and left for the previous one. Page keys work too. Links, holds and KOReader's menus work as usual.
- ⏱️ **Auto mode, the pacer.** The light moves on its own. Hold anywhere to pause; let go to carry on. Tap to skip ahead or go back. The first sentence after a page turn gets a little extra time, and a speed panel goes from 80 to 400 wpm.
- 🧠 **Learning your pace.** After 40 sentences of Manual reading, "Auto is ready" tells you how fast you read. Spotlight keeps refining your pace, and each book keeps its own.
- 🎚️ **Auto-adjust.** Holds and backs slow the light; skips speed it up. It changes the speed at most once every 15 sentences, quietly.
- 🌙 **Night mode.** The lit sentence shows in day colours on the dark page (or a soft glow, if you prefer).
- 📊 **Reading stats.** Minutes read, sentences, pace and stops for today, the last 7 days and the last 30, with trends. Export them all as JSON.
- 🪶 **Light on e-ink and battery.** It refreshes only the lines that change and keeps KOReader's full-refresh setting. While Auto runs, it keeps the Kindle from going to sleep.

## Works with

- KOReader on a Kindle, or any device KOReader runs on, in page mode.
- Reflowable books: EPUB, FB2, HTML, TXT, MOBI. Not PDF, DjVu or comics.
- Reading, Auto mode and learning were tried on a Kindle Paperwhite (11th generation) during development. This build was tested in KOReader nightly v2026.07.2-280 on macOS: 165 desktop tests, plus an end-to-end test that runs headless KOReader at Paperwhite size.

See the [README](https://github.com/TheNickSanchez/spotlight#readme) for every gesture, setting and known limit.
