# Wikivoyage for KOReader

Browse Wikivoyage on your e-reader and save travel guides as EPUB books, optionally together with the pages they link to. Everything goes into **one** book, so the links between the pages keep working offline.

## What you get
- Search Wikivoyage (any language) or browse by continent, then open a page.
- **Recommended** book in one tap, chosen by the kind of page: a city with its districts, the "Go next" destinations, the rest of its region, the region and country pages and the travel topics it links; a region or country with its places or regions. Or save the page alone, with its parts, with the "Go next" destinations, with the rest of the region, or with a hand-picked set of linked pages. Districts of districts (Manhattan under New York City) are offered once.
- Everything goes into one EPUB: a cover with a photo of the place, a first page on how to read the book, a table of contents by group (the parts under their page), optional photos, climate charts as tables, and a last page with when and how the book was made, the licenses, the page histories (authors) and the photo credits.
- Links to pages in the book are underlined; links that need the internet (other Wikivoyage pages, websites) have a dashed underline. A Wikivoyage page that is not in the book can still be opened from the book: KOReader's link dialog gets an **Open in Wikivoyage** button.
- **Refresh** a saved guide (start screen, or while reading it): the same book a new download with the same choice would make (new districts come in), but only pages and photos that are new or changed are downloaded; after a plugin update it also brings the new features. A guide that did not change is left as it is; if your settings (photos, photo size, limits, cover shape) differ from the ones the guide was made with, you choose which to use. The book keeps what it needs for this inside the EPUB (guides saved before version 0.11 must be saved again once).
- Only Wi-Fi is needed: the e-reader talks to wikivoyage.org itself. Books are saved in `Wikivoyage/` in your home folder.

Not included: maps (the wiki only offers snapshots without markers).

## How to use
1. Search menu → **Wikivoyage**.
2. **Search Wikivoyage…** (or browse by continent) and open a page, for example a city.
3. Tap **Recommended…** (first entry), or choose another set of pages further down, or **Choose which linked pages to save…**.
4. Tap **Open** when the download is done.

The start screen also has the language, photos on/off, the photo size, photo and page limits (off until you set them; at a limit you can still choose "all"), the cover shape and the save folder.

Photo size: S (330 px), M (500 px, the size of all photos before 0.13), L (960 px), XL (1280 px) or fit this screen (default: the size that fills the photo width on your device without visible enlarging, e.g. 960 px on a 300 dpi Kindle Paperwhite, 500 px on a 6" screen with 600 or 758 px, 1280 px on a Kindle Scribe). Wikimedia only serves these fixed widths. Larger photos make larger books: a photo is about 35 KB at 330 px, 70 KB at 500 px, 230 KB at 960 px and 380 KB at 1280 px, so the Kraków guide with its ~500 photos is about 17, 36, 115 or 190 MB.

## Install
**With the App Store plugin** (Tools → App Store): search for "wikivoyage", install, restart KOReader. Updates show up there too.

**By hand:** download `wikivoyage.koplugin-<version>.zip` from the latest release and extract it so that `koreader/plugins/wikivoyage.koplugin/main.lua` exists (USB, SSH, or KOReader's archive viewer: open the zip, "Extract all files", choose the `plugins` folder). Restart KOReader. If the e-reader's browser only downloads some file types, rename the file back to `.zip` in KOReader's file browser after the download.

## Languages
The plugin follows KOReader's interface language: English, German, Spanish, French, Italian, Polish, Portuguese and Dutch are translated (a language without a translation stays English). The translations are first drafts: corrections from native speakers are welcome, see docs/development.md.

## License
GNU AGPL-3.0, see `LICENSE`.
