# v0.13.0 · 2027-01-01

- Photo size setting on the start screen: S (330 px), M (500 px, the size until now), L (960 px), XL (1280 px) or fit this screen (the default: the size that suits the device, e.g. 960 px on a 300 dpi Kindle). Larger photos make larger books (about 230 KB per photo at 960 px instead of 70 KB at 500 px).
- A refresh asks when the guide's photo size differs from the current one; with the current size the photos are downloaded again.
- A plugin update no longer rebuilds every saved guide on its next refresh: only updates that change how books are made do.

# v0.12.0 · 2027-01-01

- A refresh leaves a guide that did not change as it is ("Kraków: up to date"): no rebuild, the file is not written again.
- A refresh uses the settings the guide was made with (photos, limits, cover shape). When they differ from the current ones it asks, listing only the differences, whether to keep the book's settings or use the current ones.
- Links to another name of a page in the book (a redirect, such as "Krakow" on the Kazimierz page) lead to that page instead of the internet.

# v0.11.0 · 2027-01-01

- Refresh saved guides: "Refresh this guide" on the start screen while a guide is open, "Refresh saved guides…" otherwise. A refresh makes the same book a new download with the same choice would make (new districts come in), but downloads only pages and photos that are new or changed; after a plugin update it brings the new features. Books keep what they need for this inside the EPUB; guides saved with earlier versions must be saved once more.
- Phrasebooks: the phrasebooks of the page's country (from the Talk section of the country page, the main language first) form their own group, included in the recommended book.
- The About page shows when each page was last edited, and its page names lead to the pages in the book.
- The first page and the About page say how to update the guide.

# v0.10.1 · 2027-01-01

- Links to a place that does not exist in a page (the wiki has some, e.g. "clip joints" in Common scams) no longer end in "Invalid or external link": within a page they are plain text, into another page of the book they go to the start of that page.

# v0.10.0 · 2027-01-01

- Every edition now knows the kind of page (city, region, country, ...) through its English article: "Recommended for a city", "Districts" on the cover, the parent region and country pages and the travel topics also work in German, Spanish, French, Italian, Polish, Portuguese and Dutch.
- The cover names the kind of page first: City · Districts · Go next · More in Małopolskie.
- Book metadata: publication date, date of the newest page revision, keywords (travel guide, the place, its region and country), the page's address, the place it covers, license CC BY-SA 4.0.
- Browse by continent in all eight offered editions.
- An About page on the start screen (version, licenses, project page).
- The download's page counter counts the page itself, like the menu (Page 2 / 49 … 49 / 49).
- Fixes: closing a question during the download (tap outside, Back) no longer leaves it waiting forever; the photo-limit question names only the limits that are set (no more "inf"); districts of districts that are redirects are counted once; the cover is drawn in KOReader's cache folder and the unfinished EPUB is a hidden file that is removed on failure; opening a page needs one request less; "Open in Wikivoyage" from a link keeps the language.
- Internals: the grouping rules are a module of their own and unit tested in CI, the download runs in four steps, duplicated code removed, a script for the translation files (scripts/l10n.lua).
