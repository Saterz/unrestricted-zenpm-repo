# v2.4.1 · 2026-12-29

## Titanic Book Frames v2.4.1

### New
- **Overlap status bar** option, on by default. Showing or hiding the status bar no longer re-lays out the book, which fixes some delays with other plugins.
- Support for plugins that draw pages before they're opened, such as `pageturn.koplugin`, so the frame can appear on those pages too.

### Fixes
- Tapping a status bar drawn inside the frame now reaches the status bar, instead of possibly turning the page.
- Opening a book reuses the last measured Bookends space, so margins shouldn't shift on open.
- With overlap on, the status bar's space stays reserved while it's hidden, so margins don't change when you toggle it.

Special thanks to @athrvk the maker of [Pageturn](https://github.com/athrvk/pageturn.koplugin) for adding some codes related that shows the frame with his plugin on coming page

# v2.4 · 2026-12-28

Changelog:

• Tapping a rotation folder now offers All frames or Specific frames, with a live preview in a centred box.
• Folders show how many frames you picked, and presets remember both the picks and the margin type
• Rotation can use several folders at once, including Favorites.
• A new frame can appear on every page, not just on opening a book or at each chapter.

# v2.3 · 2026-12-28

Change log:
• Preset crash: fixed. 
•Long-press now asks whether to delete the preset. 
A similar crash when long-pressing a folder with only sub-folders is fixed too.
• Multiple folders: tick any mix of folders and Favorites under Random or rotating frame.
• New frame on each page: added to the same menu.
• Status bar margins: each frame now remembers its own, and presets restore them. Frames you haven't adjusted start from your old setting.

# v2.2 · 2026-12-28

Bug fixes

# v2.1 · 2026-12-28

# Titanic Book Frames v2.1

Chapter art arrives, plus 22 new frames, for 100 in total.

## New: Chapter art (Ornaments)
Decorate your chapters in EPUB, FB2 and other reflowable books. Find it under **Titanic Book Frames > Chapter art**.

- 16 designs in four folders:
  Christian, Classic, Egyptian and Greek
- Separate settings for chapter start and chapter end
- Place start art above or under the chapter title
- Adjust width and gap, and align left, center or right
- Color options for color e-ink: presets, RGB fine-tuning or a hex code, separate from the frame color
- Add your own transparent PNGs in `chapterart/<folder>/` (use indexed/palette PNGs if you want to recolor them)

## New frames
- **Christian (10):** Byzantine, Chalice, Church, Coptic, Cross Jerusalem, Cross Lattice, Crown of Thorns, Dove Olive, Gothic, Vine
- **Islamic (10):** Allah, Arabesque, Braid, Khatam, Mashrabiya, Mihrab, Quran Illuminated, Quran Mushaf, Quran Unwan, Shurafat
- **Kids (2):** Sea, Space

## Improvements
- Frame thumbnails now release memory when you change pages or close the grid
- **Frame night mode** has moved to **Frame Customization**
