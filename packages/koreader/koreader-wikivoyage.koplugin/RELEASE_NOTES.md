# v0.4.1 · 2026-12-31

- Fix: photos of the later sections of a big page (Do, Eat, ...) were missing because a page was limited to its first 10 photos; the limit is now 40 distinct photos per page and 400 per book.

# v0.4.0 · 2026-12-31

- Fix: a second download from the same page view, or going back to a page after a download, failed with "attempt to index local 'html'" and could take KOReader down. Errors in menu actions are now caught and shown instead of crashing KOReader.
- After a download with failures you get a dialog: Retry now (fetches only what is missing, nothing is downloaded twice), Open anyway, Keep or Delete; the reason (for example rate limit, HTTP 429) is shown. A build error can be retried the same way.
- Photos fall back to the size the page itself shows when the 500 px thumbnail is refused, and the plugin waits longer when Wikimedia says "too many requests".
- The progress bar never moves backwards (with photos the pages are the first half) and has a Cancel button.
- Bigger cover title; the "Related pages" group is no longer listed on the cover (it keeps its place in the table of contents).

# v0.3.0 · 2026-12-31

- A progress dialog with one bar for the whole download (pages, photos, cover and build) and a cancel cross.
- New cover: the lead photo as square as possible, a big title, the groups of the book as lines and "Wikivoyage"; drawn independent of the screen density.
- Book title "Wikivoyage <page>", series "Wikivoyage", a sentence as description (what is included, download date in KOReader's language), real plurals.
- A last page "About this book" with how the book was made, the licenses, page histories (authors) and photo credits.
- Grouped table of contents (the page, parts, around, region, other) listing only the main sections of each page.
- Layout: more space above headings, photos at 80% of the text width and narrowed just enough for their caption to stay on the page, justified text, unindented first paragraphs, no "X redirects here" hints.
- The "Go next" destinations and the rest of the parent region can be added to a download.

# v0.2.0 · 2026-12-31

- Search Wikivoyage or browse by continent, open a page and save it as an EPUB.
- Save a page alone, with its subpages (districts), with the destinations of its "Go next" section, with the rest of its parent region, or with a hand-picked set; everything goes into one book so the links between the pages work offline.
- Links to pages that are not in the book get an "Open in Wikivoyage" button.
- Books get a generated cover (lead photo, title, page count) and a grouped table of contents (page, parts, around, region, other); only the main sections of each page are listed.
- Optional photos at 80% of the text width; justified text; first paragraphs unindented; disambiguation hatnotes ("X redirects here") removed.
- Languages: any Wikivoyage language; "Go next" destinations for English, German and Spanish.
