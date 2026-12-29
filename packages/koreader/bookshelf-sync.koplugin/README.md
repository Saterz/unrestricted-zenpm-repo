# Bookshelf Sync

Your reading list and your finished books on **your own website**, viewed and
edited on an e-reader with [KOReader](https://koreader.rocks).

![Reading list, rating and finished books in KOReader](docs/images/koreader.png)

* **Reading list on the e-reader**, also without Wi-Fi. Add, edit and delete books there.
* **Finished a book?** KOReader asks whether to put it on your shelf, with a rating
  from 1 to 5 and the date. A book from your reading list moves over.
* **Changes made offline** are kept and sent later. Changes made on the website
  show up on the e-reader.
* **Nothing is published by itself.** Books are private until you place the
  `[bookshelf]` shortcode on a public page.
* English and German.

Two parts: a **WordPress plugin** and a **KOReader plugin**. They talk through a
[small documented interface](docs/API.md), so other websites can join in, and a
WordPress plugin that already has a bookshelf can
[plug in its own storage](docs/STORE.md).

This is an early version (0.1.0). It's not affiliated with KOReader or WordPress.

## Installation

**1. WordPress** (6.2 or later, PHP 7.4 or later)

Zip the folder `wordpress/bookshelf-sync`, upload it under *Plugins › Add New ›
Upload Plugin* and activate it. Books are found under *Bookshelf* in wp-admin.

**2. KOReader**

Copy the folder `koreader/bookshelfsync.koplugin` into KOReader's `plugins` folder
(on a Kindle: `koreader/plugins/`) and restart KOReader.

**3. Connect both**

1. In WordPress, open *Tools › Bookshelf Sync* and press *Create a code*.
2. In KOReader, open the tools menu › *Bookshelf › Settings › Connect to your site*,
   and enter the address and the code.

The reading list can also be put on a gesture: *Bookshelf: Reading list*.

**On a public page:** `[bookshelf]`, `[bookshelf show="read"]` or `[bookshelf show="to_read"]`.

## Security

* Each e-reader gets a key of its own that works for the bookshelf only. Lost the
  device? Disconnect it under *Tools › Bookshelf Sync*. WordPress stores only a hash.
* The key lies readable on the e-reader, as with other KOReader plugins.
* Use HTTPS. The certificate must be valid and belong to your address; otherwise
  nothing is sent. Without HTTPS the plugin asks before connecting.
* The code for connecting works once, for ten minutes and for at most five tries.
* Books deleted on the e-reader go to the WordPress trash.
* You get a mail when a device connects. One that isn't used for 180 days loses its access.

More, along the OWASP Top 10, and how to report a problem: [SECURITY.md](SECURITY.md).

## Tests

    luajit tests/shelf_test.lua
    BOOKSHELF_URL=http://localhost:8088 BOOKSHELF_CODE=<code> python3 tests/api_test.py

The second one adds and deletes books: use a test site, never a live one.

Tested so far with WordPress 7.2 on PHP 8.3 and with KOReader 2026.07.1 on Linux,
not yet on an e-reader.

## Good to know

Books you read outside KOReader (in the Kindle's own software or a browser) aren't
noticed; mark them as finished in the list.

If the same field of a book is changed on both sides, the change that reaches the
website last wins.

## Licence

The WordPress plugin is GPL-2.0-or-later, the KOReader plugin AGPL-3.0-or-later,
like the projects they belong to. Each folder has its licence text. The
documentation and tests may be used under either.

Developed with the help of an AI assistant (Claude).
