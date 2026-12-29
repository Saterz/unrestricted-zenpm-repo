# v1.0.0 · 2026-12-15

Highlight Buttons v1.0.0

First release. A KOReader userpatch that lets you choose which buttons appear in the highlight popup, including buttons added by plugins (X-Ray, Goodreads, StoryGraph and so on).

## New
- Tick list under **Taps and gestures > Long-press on text > Popup buttons**
- Untick any button to hide it; tick it again to bring it back
- If everything is unticked, all buttons are shown rather than an empty popup

## Compatibility and testing
- Tested on a Kindle Paperwhite 4 running KOReader 2026.07.01 with the Zen UI plugin installed
- It only hides buttons; it does not reorder them

## Installation
1. Download `2-choose-highlight-buttons.lua` from the repository
2. Copy it into the `koreader/patches/` folder on your device (create `patches` if needed)
3. Fully restart KOReader
4. Open a book, then go to gear > Taps and gestures > Long-press on text > Popup buttons

To undo, delete the file and restart KOReader.

## AI and data handling
No AI features, no network access, no data collected. Your choices are saved in KOReader's own settings file.
