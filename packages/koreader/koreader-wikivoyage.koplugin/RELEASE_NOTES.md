# v0.10.0 · 2027-01-01

- Every edition now knows the kind of page (city, region, country, ...) through its English article: "Recommended for a city", "Districts" on the cover, the parent region and country pages and the travel topics also work in German, Spanish, French, Italian, Polish, Portuguese and Dutch.
- The cover names the kind of page first: City · Districts · Go next · More in Małopolskie.
- Book metadata: publication date, date of the newest page revision, keywords (travel guide, the place, its region and country), the page's address, the place it covers, license CC BY-SA 4.0.
- Browse by continent in all eight offered editions.
- An About page on the start screen (version, licenses, project page).
- The download's page counter counts the page itself, like the menu (Page 2 / 49 … 49 / 49).
- Fixes: closing a question during the download (tap outside, Back) no longer leaves it waiting forever; the photo-limit question names only the limits that are set (no more "inf"); districts of districts that are redirects are counted once; the cover is drawn in KOReader's cache folder and the unfinished EPUB is a hidden file that is removed on failure; opening a page needs one request less; "Open in Wikivoyage" from a link keeps the language.
- Internals: the grouping rules are a module of their own and unit tested in CI, the download runs in four steps, duplicated code removed, a script for the translation files (scripts/l10n.lua).

# v0.9.0 · 2027-01-01

- Translations: the plugin's texts are available in German, Spanish, French, Italian, Polish, Portuguese and Dutch (KOReader's interface language; first drafts, corrections welcome).
- The "Go next" section is found in all eight offered editions (English, German, Spanish, French, Italian, Polish, Portuguese, Dutch).
- The cover is a photo, not a map: the page image is used only if it is a photo, else the first photo of the page.
- Cover groups: Districts (city), Places (region), Regions (country), Countries (continent) instead of "Parts of X"; "More in X" for the rest of the region.
- Two titles that lead to one page (a redirect and its target) are offered and counted once (Kraków: 49 pages, not 50).

# v0.8.1 · 2026-12-31

- Every external link has a dashed underline on its text (also on the About page); the globe is gone. Internal links keep the solid underline, and "How to read this book" explains the two looks.
- The progress bar no longer waits when the total is corrected (the real number of photos, the timing of the first photos): it keeps its place and the rest of the bar stands for the remaining work.

# v0.8.0 · 2026-12-31

- Climate charts are plain tables (months, highest and lowest temperature, precipitation, snow) instead of a jumble of numbers; the imperial copy is left out.
- Travel topics are split: practical advice (Pickpockets, Common scams, Tipping) stays "Travel topics"; history, itineraries and themes (Via Baltica, Russian Empire, Cold War Europe) form "Further reading". Both are in the recommended book, but not on the cover.
- The group of the "Go next" destinations is called "Go next"; the parent regions are not listed on the cover.
- The parts of a page are sub-entries of the page in the table of contents (no "Parts of X" heading); the index page lists the same structure and has no explanatory text.
- A first page, "How to read this book", names the Wikivoyage edition and the save date and explains the three link looks.
- The progress bar counts units of work, times the first photos against the pages to fit the device, never moves back and leaves 1% for the cover and the EPUB.

# v0.7.1 · 2026-12-31

- Links that leave the book are easy to tell from internal ones: another website is plain text followed by a small globe that is the link; another Wikivoyage page that is not in the book keeps its text as the link, with a dashed underline; internal links stay underlined. A link whose text is an address (https://..., www....) stays as it was.
