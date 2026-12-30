# Bible Companion for KOReader

Your Bibles side by side: open a verse in another Bible, write reflections on verses,
and, with the [Simple Flashcards](https://github.com/JebinMatthew25/simpleflashcards.koplugin) plugin, learn verses by heart.


<p>
  <img src="screenshots/home.png" width="250" alt="Today on SimpleUI's home: suey and the verse of the day">
  <img src="screenshots/bible-note.png" width="250" alt="A reflection as a sticky note on its verse">
  <img src="screenshots/reflections.png" width="250" alt="Reflections, expanded">
</p>

*Today on the home screen · a reflection on its verse · all your reflections.* (World English Bible)

## Install

Download `biblecompanion.koplugin.zip` from the [Releases](https://github.com/JebinMatthew25/biblecompanion.koplugin/releases),
unzip it into `koreader/plugins/` (so you get `koreader/plugins/biblecompanion.koplugin/`), and restart
KOReader. It works on any device KOReader runs on (Kindle, Kobo, Android, …).

Updates: with the [AppStore](https://github.com/omer-faruq/appstore.koplugin) plugin,
which finds this plugin on GitHub and offers each new release.

Works well with (all optional): [Simple Flashcards](https://github.com/JebinMatthew25/simpleflashcards.koplugin)
for verse cards, [Christian Songs](https://github.com/JebinMatthew25/christiansongs.koplugin)
for "Sing", and [SimpleUI](https://github.com/doctorhetfield-cmd/simpleui.koplugin) for the
Today section, suey and quick actions.

You bring your own Bible: any EPUB Bible whose verse style one of `formats/` knows
(see below). Nothing of a Bible's text is included or sent anywhere.

## What it does

- **My Bibles:** a Bible is noticed when you read a page of it (Menu → Tools → Bible
  Companion lists them).
- **The same verse in another Bible:** select a verse → **Open in another Bible**, or
  the gesture *Bible: this verse in another Bible* for the verse at the top of the page.
- **References in any book:** select a reference in any book or note, like
  "1 Cor. 13:4–7", "Ps 23" or "யோவான் 3:16", then tap **Show …**. The passage appears in a
  popup over your book, read straight from your Bible's file, with buttons for your
  other Bibles. **Go to** opens that Bible there; inside a Bible, Back returns.
- **Reflections:** select part of a verse → **Reflect**, and write.
  - They are kept by verse (John 3:16), so they show in every Bible.
  - A small sticky note peeks from the page edge beside each verse you have reflected
    on, in every Bible; tap it to see that verse's reflections as notes laid by the
    verse, pointing at it, each as big as its words (tap one to open it).
  - Minimal Markdown: **bold**, *italic*, `# heading`, `- bullets` (indent to nest),
    `1.` lists, `> quotes`; line breaks and indentation stay as typed (family trees).
    The notes show it plainly (• bullets), the full reflection formatted.
  - Open a reflection to **Edit** it, change its **Verses** (type "Joel 1:5"; another
    book too) or **Delete** it.
  - **Reflections**, a page of its own (Bible Companion menu, the gesture *Bible:
    reflections*, or a SimpleUI quick action): search, **Export** (Markdown, in your
    home folder) and the view as chips: List, Expanded, By book.
- **Verse cards** (with Simple Flashcards): **Add to flashcards** on a verse makes a card with
  the reference on the front and the verse on the back. A passage can be one card or
  one per verse. A card's menu offers **Open in …** and its verse's **Reflections**;
  "Save + memorise" when writing a reflection also makes the card.

- **Today** (with SimpleUI): a section for SimpleUI's home screen, placed like its own
  sections, and suey in SimpleUI's swipe-down panel (menu: *suey in the swipe-down panel*).
  - suey (SimpleUI's critter, its pictures, bubble, mood and talk window) says a line for
    the moment: the church year, Sunday, verses due, a reflection you wrote, your streak,
    the time of day.
  - **Tap the bubble** for what the line is about: review your verses, open that
    reflection, sing (a favourite song of the day); other lines: the next line.
  - **Tap suey to talk**: a short exchange for the moment, your answer, its reply. "Let's
    do something" offers: review, sing, write a reflection, a Bible game (*Which book?*
    from your own Bible, *Who said it?*, *Finish the verse* from your cards), a question
    to reflect on, another word. Your answers and games move suey's mood.
  - The verse of the day, as a quote with its source (from one of your Bibles: a list of
    well-loved verses, a verse you are learning, or one you reflected on this day in an
    earlier year). Tap it for the popup.
  - Every text is yours to change: Bible Companion → *Today: customise texts* copies
    them to `koreader/settings/biblecompanion/today.lua`.

## Any Bible

A Bible is recognised by the way it marks its verses. Each style is one file in
`formats/` (see [formats/README.md](formats/README.md)):

| File | Verses look like | For example |
|---|---|---|
| `verse_ids.lua` | elements with ids like `v43003016` | NKJV and many publisher EPUBs |
| `chapter_verse.lua` | `3:16 For God…` | Project Gutenberg KJV |
| `numbered_paragraphs.lua` | `16. தேவன்…` with chapters as headings | BSI Tamil |
| `ebible.lua` | verse ids like `JN3_16` | every Bible from [eBible.org](https://ebible.org): WEB, BSB, KJV, Tamil IRV and hundreds more |

**Free Bibles that work:** the EPUB Bibles of [eBible.org](https://ebible.org/download.php)
(tested: World English Bible, Berean Standard Bible, King James Version, Tamil Indian
Revised Version; their others are made the same way). They are public domain or free
to share.

A Bible is noticed as soon as it opens. When a book's contents name the Bible's books
but none of these finds its verses, Bible Companion says so once, instead of its
features quietly not showing. To support another Bible, add one file there.

## Data

`koreader/settings/biblecompanion/`:
- `bibles.lua`: My Bibles;
- `reflections/<BOOK>.lua`: one file per Bible book (JHN.lua, PSA.lua, …);
- `today.lua`: your texts for Today, if you customised them.

Nothing of a Bible's text is stored, except the words you quote in a reflection and the
verses on your cards.

## Cloud sync

Your reflections can be synced between devices (a Kindle and a phone, say) through
KOReader's own cloud sync, the one Statistics uses: a WebDAV or Dropbox folder.

1. Add the service once in Cloud storage (Menu → Tools → Cloud storage → Add service).
2. In the Bible Companion menu, **Cloud sync** → choose the same folder on each device.
3. **Sync now**, or **Sync** (a SimpleUI quick action, or a gesture: “Sync my data”).

The folder is shared by Simple Flashcards, Bible Companion and Christian Songs, and
**Sync** syncs all three. Each keeps its own file there (`biblecompanion-reflections.lua`). Changes are merged
item by item: the newer edit wins, and what you delete on one device goes on the others.

## Tests

    luajit tests/run.lua [ta=bsi.epub] [tachapters=…] [kjv=pg10.epub] [nkjv=nkjv.epub]

MIT licence.
