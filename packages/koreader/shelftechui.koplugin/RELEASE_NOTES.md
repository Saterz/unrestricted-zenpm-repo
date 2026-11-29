# v1.34.0 · 2026-11-26


The book window (hold a book) is reorganised: two tabs, About and Edit (plus Highlights when the book has some).

- About shows the description (Embedded or Hardcover, when there are both), similar books in a row under it, then the reading status and ratings (moved from Edit), then the tags (author, series, collections, genres, folder) at the bottom, with their Edit key.
- At the top of About, a Hardcover key opens the book's Hardcover page (its reviews are there). The book is found and linked if it wasn't already. Beside it, a small download key takes the book's details from Hardcover; it turns grey once the book has them. Hold it to choose which edition's details to take: each edition is listed with its format, year, length, language and publisher.
- The Reviews and My review tabs, and the separate Hardcover tab, are gone.
- The favourite heart (or star) is now beside the title in the header; tap it to add or remove the book.
- A pencil on the cover's bottom-right corner opens the cover picker; Back returns. The Cover tab is gone.
- Edit has a new Edit metadata card: title, authors, series, number in series, language, keywords and description, each with a pencil, and Reset for any you've changed. Changes are saved as KOReader's own custom metadata, so Book information shows them too, and Home updates straight away. The Favorite card has moved to the header.

# v1.33.1 · 2026-11-26


- Finding slow wakes: with the slow-step recorder on (the file koreader/settings/stui_perf), any call that can hold the screen for seconds is now timed and, when it takes over a second, written to crash.log with who made it: a network name lookup, a web request, a call to the Kindle's system services (lipc), a shell command. A step that runs past 3 seconds is also caught where it is, when possible. This is for tracking down the ~10 second wait when Home is woken after a long sleep. Off by default; nothing changes for anyone without the file.

# v1.33.0 · 2026-11-25


- A chip with books from several places: in the chip editor, Source → More → Several sources. Tick the places to combine: the Home library, Favorites, Recently read, the Kindle Virtual Library (on a Kindle), the Kobo library (on a Kobo), and any folders you add (each with everything under it). Their books show together in one shelf, sorted and filtered as the chip says; a book in two of the places shows once. Kindle books still open the Kindle's way; the others are ordinary books.

# v1.32.5 · 2026-11-25


- Details from Hardcover: Home now shows them, and the book keeps its cover. The details were saved, but Home kept showing the old ones and the book lost its thumbnail: it was taken out of the cover cache to be read again, but a snapshot of that cache Home keeps (to start quickly) still had the old entry, so Home never read the book again. The same could happen with Home's own "Refresh metadata". Now a refreshed book is read again at once: its cover comes back and the new title, author and description show, in the top panel too.
- The store: Gutendex (Gutenberg's catalogue, asked when Gutenberg's own search is down) is given longer to answer; on the Kindle it was given up on as it started ("wantread"). A library that's too slow now says "too slow to answer".

# v1.32.4 · 2026-11-25


- Home's top panel: the progress bar fills again. With the Retro theme on a sharp screen (a Paperwhite), the bar's frame and padding grew with the screen but the bar itself didn't, so a bar the height of its line of text was all frame and looked empty at any percentage. A thin bar now gets a lighter frame and a solid fill; bars with room look as before.
