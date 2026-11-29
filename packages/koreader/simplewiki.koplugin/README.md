# simplewiki.koplugin

KOReader plugin for looking up Simple English Wikipedia articles offline.

The plugin uses a prebuilt SQLite database and does not read Wikimedia `.bz2`
dump files on the e-reader.

## What It Does

- Adds a `Simple Wiki (Offline)` item to KOReader.
- Adds a `Simple Wiki (Offline)` button to dictionary lookups.
- Searches article titles from a local SQLite database.
- Returns up to 5 matching articles for disambiguation.
- Shows cleaned article text without reference sections.

## Device Files

Copy the plugin folder to KOReader with this file present:

```text
simplewiki.koplugin/simplewiki/simplewiki-index.sqlite3
```

The e-reader does not need these dump files:

```text
simplewiki-latest-pages-articles-multistream.xml.bz2
simplewiki-latest-pages-articles-multistream-index.txt.bz2
```

Keep the `.bz2` files on a computer for rebuilding the SQLite database later.

## Download Wiki Dumps

Download the current Simple English Wikipedia multistream dump files from:

- https://dumps.wikimedia.org/simplewiki/latest/

Required files:

- https://dumps.wikimedia.org/simplewiki/latest/simplewiki-latest-pages-articles-multistream.xml.bz2
- https://dumps.wikimedia.org/simplewiki/latest/simplewiki-latest-pages-articles-multistream-index.txt.bz2

You can place them in `simplewiki.koplugin/simplewiki/` while building, or pass
their paths to the build script directly.

## Build The SQLite Database

Run this on a computer, not on the e-reader:

```sh
python3 simplewiki.koplugin/scripts/build_simplewiki_sqlite.py \
  --xml simplewiki.koplugin/simplewiki/simplewiki-latest-pages-articles-multistream.xml.bz2 \
  --index simplewiki.koplugin/simplewiki/simplewiki-latest-pages-articles-multistream-index.txt.bz2 \
  --output simplewiki.koplugin/simplewiki/simplewiki-index.sqlite3
```

The build script:

- reads the compressed Wikimedia dump files,
- cleans wiki markup into plain text,
- removes reference and external-link sections,
- flattens wiki tables into readable text rows,
- resolves redirects,
- filters non-article namespaces such as `Category:`, `File:`, and `Template:`,
- creates indexed title and title-term lookup tables for fast search.

The current database schema version is `8`. Rebuild `simplewiki-index.sqlite3`
after plugin updates that change the schema or search tables.

## Copy To KOReader

After building, copy only the generated SQLite database to:

```text
simplewiki.koplugin/simplewiki/simplewiki-index.sqlite3
```

KOReader reads this file directly. It does not decompress dumps, build indexes,
cache article streams, or write article data on the device.

## Notes

- The generated SQLite database is large. A recent build is about 780 MB.
- Searches display `Searching Simple Wiki...` while the lookup is running.
- If the plugin status says the database is missing or invalid, rebuild it with
  the included script and copy the new `simplewiki-index.sqlite3` to the device.
