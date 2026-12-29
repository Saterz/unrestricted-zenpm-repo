# v0.4.0 · 2026-12-24

## Manga Enhanced v0.4.0

New: full refresh on grey pages.

- E-ink refresh now also flashes the screen on pages with a lot of mid-grey, such as screentone shading, which leaves the most obvious ghosting without a full refresh.
- It also flashes when turning from a grey page to a lighter one.
- New "Grey page" threshold (default 30%, set 0 to ignore grey), next to the existing dark page threshold.

Turn it on under Manga Enhanced > E-ink refresh > Full refresh on dark and grey pages.

Update from the App Store, or download mangaenhanced.koplugin.zip below and copy the folder to koreader/plugins/.

# v0.3.2 · 2026-12-09

## Manga Enhanced v0.3.2

Bug fix: cropped pages with a dark frame no longer show white bars.

- When a framed page is cropped to a different shape from the screen, the spare space is now filled with the page's own dark frame instead of KOReader's white background.

Update from the App Store, or download mangaenhanced.koplugin.zip below and copy the folder to koreader/plugins/.

# v0.3.1 · 2026-12-09

## Manga Enhanced v0.3.1

Bug fix: the Dark borders crop was too aggressive.

- Page numbers and other marks in the black frame or the white margin are no longer cropped off.
- A thin dark edge is kept around the artwork, like the margin the normal auto crop leaves.
- Thin black borders (under 10% of the page) are left alone, so pages that don't need cropping keep their black.

Update from the App Store, or download mangaenhanced.koplugin.zip below and copy the folder to koreader/plugins/.

# v0.3.0 · 2026-12-09

New reading features.

- End of volume screen: see how far you are through the series ("Volume 12 of 72 · 60 to go") and how long the volume took, then mark it as read and open the next unread volume in one tap
- Auto chapters: finds chapters in ComicInfo.xml, the archive's folders or the image file names, or scans for the near-empty pages between chapters. They fill the table of contents, so the status bar can show pages left in the chapter
- Panel gallery: drag a box over a favourite panel to save it, then flip through your collection any time (also available as a gesture)
- Recap: open a comic after 3+ days away and see the last pages you read as thumbnails

# v0.2.1 · 2026-12-09

Bug fixes for v0.2.0.

- Dark borders now work: framed pages (e.g. flashbacks) are cropped even when the frame sits inside a thin white margin, and Steady crop no longer grows them back over the frame
- Skip blank pages has an adjustable threshold (default 1% of the page area)
- Clearer help text for spread rotation and e-ink refresh (long-press any menu item to read it)
