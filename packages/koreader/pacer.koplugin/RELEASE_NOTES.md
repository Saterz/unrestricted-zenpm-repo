# v1.2.5 · 2026-12-26

Pacer now opens paused on your page, so you choose where to start, and it no longer lets the device fall asleep while you read.

**New**
- **Choose where to start.** Pacer opens with its controls on the page: tap a word, then **Read**. Selecting a word and choosing **Speed read from here** still starts at once.
- **Chapter progress in Focus.** A thin line at the bottom fills up as the chapter goes by. It changes only when the screen is being cleaned anyway, so it adds no flashing.
- **Clearer controls.** **Read** stands out, and your real pace is in black instead of grey.
- **Simpler screen settings.** Choose **sharper**, **balanced** or **faster**. The technical options are under **Advanced**.

**Fixed**
- After the device had been asleep once with Pacer open, it could fall asleep again in the middle of reading.
- While paused, the device now goes to sleep on its own as usual.
- The **Pacer: speed read** action was unknown until a book had been opened, so buttons and gestures using it might not work after a restart.

**Install:** download `pacer.koplugin.zip` below, unzip it into KOReader's `plugins` folder (replace the old `pacer.koplugin`) and restart KOReader. Your settings are kept.

Pacer has been used only on a Kobo Libra 2, with English books. The changes in this version have passed automated tests but have had little use on a real device so far, so [reports are welcome](https://github.com/tymurb-pm/pacer.koplugin/issues).

Want the book read aloud as well? Try the [narration beta](https://github.com/tymurb-pm/pacer.koplugin/releases/tag/v1.3.0-beta1).

# v1.2.3 · 2026-12-25

First public release of Pacer, a speed reading plugin for KOReader with a proper Focus mode: one word at a time (RSVP), with the focal letter always in the same spot. It also has Flow (a moving highlight) and Spotlight (only the current words show).

- Focus: a fixed focal letter, one word at a time up to about 420 wpm, and a half-second pause after every sentence.
- Works with EPUB and PDF books.
- See the [changelog](https://github.com/tymurb-pm/pacer.koplugin/blob/main/CHANGELOG.md) for all fixes.

**The only e-reader it has been used on is a Kobo Libra 2, with English books**, on KOReader v2026.07.1. Other devices and languages may work but have not been tried.

To install, download `pacer.koplugin.zip` below, unzip it, copy the `pacer.koplugin` folder into KOReader's `plugins` folder and restart KOReader.
