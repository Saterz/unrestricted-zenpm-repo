# mobi2epub.koplugin

Convert Kindle books to EPUB from inside KOReader, on the device, without
losing the cover, metadata, tags, styling or table of contents.

Handles `.mobi`, `.azw`, `.azw3` and `.prc` — both old Mobipocket (MOBI 6)
files and modern KF8/AZW3 ones, including combination files that hold both.

## Install

Copy the `mobi2epub.koplugin` folder into KOReader's `plugins` folder, next to
`coverbrowser.koplugin` and the rest, then restart KOReader. It should show up
enabled under Settings → Plugin management.

Needs KOReader v2025.04 or newer. That release added the hook plugins use to
put their own buttons in the file browser's long-press menu; on anything older
the plugin loads but the button won't appear.

## Use

Long-press a book and pick **Convert to EPUB**.

The EPUB is written next to the original, in the same folder, so
`Books/Dune.mobi` becomes `Books/Dune.epub`. When it finishes you get asked
whether to delete the original. Saying yes deletes it the same way the file
browser does, so the reading position, history entry and collection entries go
with it.

The button also appears in History, Collections and file search results.

## Settings

Under Tools → MOBI to EPUB:

* **After a successful conversion** — ask about the original (default), always
  keep it, or always delete it.
* **Open the new EPUB when finished** — off by default.
* **Convert with Calibre instead** — only selectable on a desktop install with
  `ebook-convert` on the PATH. E-readers don't have Calibre, so everywhere else
  the built-in converter does the work.

## What gets carried over

Title, authors, publisher, publication date, description, rights, ISBN/ASIN and
language. Tags become `dc:subject` so KOReader and Calibre both pick them up.
The cover is kept as the EPUB cover image and a cover page is generated if the
book doesn't already open with one

For a KF8/AZW3 book the converter rebuilds the publisher's original XHTML from
the skeleton and fragment tables rather than re-rendering anything.


## Memory

Books are converted in constant memory. Records are read off disk as they're
needed and each image goes straight into the archive and is dropped again, so a
222 MB illustrated AZW3 peaks around 19 MB of RSS. 

## Limitations

* **DRM-protected books can't be converted.** The plugin says so instead of
  producing a broken file. Stripping DRM isn't something it does.
* **Print Replica** books (`.azw4`, and some `.azw`) hold a PDF rather than
  reflowable text, so there's nothing to convert.
* Dictionaries and their inflection indexes aren't handled.

## Layout

```
mobi2epub.koplugin/
├── _meta.lua              plugin manifest
├── main.lua               menu, file dialog button, prompts
└── m2e/
    ├── bin.lua            byte reading helpers
    ├── palmdb.lua         Palm database container
    ├── decompress.lua     PalmDOC and HUFF/CDIC
    ├── mobi.lua           MOBI header, EXTH metadata, raw markup
    ├── indx.lua           INDX/TAGX index reader
    ├── kf8.lua            KF8 skeleton/fragment reassembly
    ├── xhtml.lua          kindle: links to relative hrefs
    ├── mobi6.lua          MOBI 6 markup
    ├── tidy.lua           HTML to XHTML repair
    ├── resources.lua      images, fonts, cover
    ├── series.lua         series name and index
    ├── toc.lua            toc.ncx and nav.xhtml
    ├── opf.lua            EPUB package document
    ├── zip.lua            streaming EPUB writer
    ├── htmlutil.lua       markup and encoding helpers
    ├── calibre.lua        optional ebook-convert backend
    └── convert.lua        ties it together
```

