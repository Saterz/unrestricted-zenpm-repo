# Wikivoyage for KOReader

Browse Wikivoyage on your e-reader and save travel guides as EPUB books, optionally together with the pages they link to. Everything goes into **one** book, so the links between the pages keep working offline.

## What you get
- Search Wikivoyage (any language) or browse by continent, then open a page.
- Save a page alone, with its subpages (districts), with the destinations of its "Go next" section (English, German, Spanish), with the rest of its parent region, or with a hand-picked set of linked pages.
- A generated cover, a grouped table of contents (the page, its districts, nearby destinations, the rest of the region) and optional photos.
- Links to pages that are not in the book get an **Open in Wikivoyage** button.
- A last page with when and how the book was made, the licenses, and links to the page histories (authors) and photo credits.
- Only Wi-Fi is needed: the e-reader talks to wikivoyage.org itself. Books are saved in `Wikivoyage/` in your home folder.

Not included: maps (the wiki only offers snapshots without markers).

## How to use
1. Search menu → **Wikivoyage**.
2. **Search Wikivoyage…** (or browse by continent) and open a page, for example a city.
3. Choose what to save: the page alone, with its subpages, with the "Go next" destinations, with the rest of the region, or **Choose which linked pages to save…**.
4. Tap **Open** when the download is done.

The start screen also has the language, photos on/off, the page limit per download and the save folder.

## Install
**With the App Store plugin** (Tools → App Store): search for "wikivoyage", install, restart KOReader. Updates show up there too.

**By hand:** download `wikivoyage.koplugin-<version>.zip` from the latest release and extract it so that `koreader/plugins/wikivoyage.koplugin/main.lua` exists (USB, SSH, or KOReader's archive viewer: open the zip, "Extract all files", choose the `plugins` folder). Restart KOReader. If the e-reader's browser only downloads some file types, rename the file back to `.zip` in KOReader's file browser after the download.

## License
GNU AGPL-3.0, see `LICENSE`.
