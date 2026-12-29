# v1.0.1-language-fix · 2026-12-25

Fix: the plugin now defaults to English when KOReader has no saved
language setting (the default English setup). Previously it wrongly
assumed Portuguese in that case. Thanks to u/Thick-Lecture-4030 for
reporting it on r/koreader.

# v1.0.0 · 2026-12-21

[mementomori.koplugin.zip](https://github.com/user-attachments/files/36627971/mementomori.koplugin.zip)

First release of Memento Mori, a "life in weeks" plugin for KOReader.

Your whole life as a grid of squares — one per week, one row per year —
full-screen on your e-reader and, if you want, as your sleep screen.

- Full-screen weeks calendar with decade markers; tap or Back to close
- Light and dark themes, three margin sizes, three footer formats —
  every visual choice opens a full-screen preview
- Sleep screen image that only regenerates when the week (or a
  setting) actually changes, so suspending stays fast
- Life expectancy: custom (default 90 years) or the world average
  (73.3 years, UN World Population Prospects 2024)
- Registered KOReader action: bind it to a gesture, key or quick menu
- Interface in 11 languages, following your KOReader language
- Your birth date never leaves the device; there is no network code

**Install:** download `mementomori.koplugin.zip` below, unzip it, copy
the `mementomori.koplugin` folder into KOReader's `plugins` folder
(Kindle: `koreader/plugins/`; Kobo: `.adds/koreader/plugins/`), then
restart KOReader. Menu: Tools → More tools → Memento Mori.

Tested on a Kindle. Reports from Kobo and other devices are very
welcome, especially about the sleep screen image. The newer
translations are not by native speakers — corrections welcome.
