# Resume Marker for KOReader

Resume Marker adds a simple “I stopped here” marker to KOReader.

Long-press a word or select some text, then choose **Set resume marker**. A small
vertical line appears in the page margin beside the marked line.

The marker is separate from bookmarks, highlights, notes, and annotations.

## Features

- One resume marker per book.
- Set a marker from the dictionary or text-selection popup.
- Return to it from the reader menu.
- Replace it by setting a new marker.
- Clear it whenever it is no longer needed.
- Keeps the marker after closing the book or restarting KOReader.
- Does not modify the book file.

## Usage

### Set a marker

1. Open a supported book.
2. Long-press a word, or select multiple words.
3. Tap **Set resume marker**.

The margin marker will appear beside that line. Setting another marker in the
same book replaces the previous one.

### Return to a marker

1. Open KOReader's top menu while reading.
2. Open the **Navigation** tab (bookmark icon).
3. Choose **Resume marker → Go to resume marker**.

### Remove a marker

Open **Resume marker** in the Navigation tab and choose
**Clear resume marker**.

## Installation

Copy the complete `resumemarker.koplugin` folder into KOReader's `plugins`
directory.

The resulting path must end with:

```text
koreader/plugins/resumemarker.koplugin/main.lua
```

On Kobo, the usual path is:

```text
/mnt/onboard/.adds/koreader/plugins/resumemarker.koplugin/
```

Restart KOReader after installation. If needed, enable **Resume marker** under
**Plugin management**, then restart KOReader again.

## Compatibility

Tested with KOReader v2026.03 and current KOReader source.

Supported:

- EPUB and KEPUB
- FB2
- MOBI
- Other reflowable documents handled by KOReader's CREngine

PDF and DjVu are not currently supported.

If a book file is replaced with a modified version, its saved marker may no
longer point to the same location. Set a new marker in that case.

## License

MIT — see [LICENSE](LICENSE).
