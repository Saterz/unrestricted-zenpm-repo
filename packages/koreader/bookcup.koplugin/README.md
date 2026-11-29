# BookCup for KOReader

![GitHub release (latest by date)](https://img.shields.io/github/v/release/advokatb/bookcup.koplugin?style=for-the-badge&color=orange) ![GitHub all releases](https://img.shields.io/github/downloads/advokatb/bookcup.koplugin/total?style=for-the-badge&color=yellow) ![Platform](https://img.shields.io/badge/Platform-KOReader-success?style=for-the-badge&logo=koreader)


A tournament bracket for books you have **finished** in KOReader. Pick a monthly, quarterly, or yearly winner by tapping matches.

## Install

1. Download `bookcup.koplugin-vX.Y.Z.zip` from [Releases](https://github.com/advokatb/bookcup.koplugin/releases).
2. Unzip so you have a folder named `bookcup.koplugin`.
3. Copy it into KOReader’s `plugins` directory.
4. Restart KOReader.

## Use

**Tools → BookCup**

- Choose **Month**, **Quarter**, or **Year**.
- Only periods with at least two completed books show a bracket.
- Tap two books (or the empty slot they would fill) and pick a winner.
- A book with no opponent advances automatically.
- **Reset** rebuilds that period’s bracket. **Winners** lists champions you already picked.

Completed books come from KOReader history where the book status is *complete*. Covers are taken from sidecar files or the cover cache when available.

English UI, with Russian and Ukrainian translations.

## Gestures

The Dispatcher action is `bookcup_open` (event `BookCupOpen`).

## Uninstall

In KOReader plugin management you can also delete plugin settings (`bookcup.lua`).

## License

MIT. See [LICENSE](LICENSE).
