# v1.0.0 · 2026-10-05

First release.

- When you finish a drag-selection, it extends over punctuation that is directly attached to it: opening marks before the start, and trailing marks after the end.
- In word mode, the highlight-dialog adjusters add or remove punctuation on its own before moving by whole words. Addresses koreader/koreader#13581.

**Install:** copy `2-highlight-punctuation.lua` into KOReader's `patches/` folder and restart KOReader. The zip also contains the README and LICENSE. See the [README](https://github.com/DerailleurAgile/koreader-highlight-punctuation#installation) for details.

Tested on KOReader v2026.07.1, Kindle Paperwhite 3.
