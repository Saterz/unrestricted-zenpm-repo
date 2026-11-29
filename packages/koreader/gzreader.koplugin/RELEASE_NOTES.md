# v2026.11.26 · 2026-11-27

- The quick panel's Controls start with Home, and on a Kindle that turns the screen by itself Rotate is one tile with Auto or Manual under it (while Manual, its bottom part turns the screen). In a book, one Reader tools tile opens what a swipe up from the bottom opens (font, layout with Fit pictures, search, bookmarks, highlights), with Story guide, Flashcards, Mark up and Notes after it and Quick note last. Settings → Quick panel can arrange the tiles and add tiles of your own.
- With an AI key (one key, set in Accounts and services or from the setup page): select text and tap ? to have it explained, then ask follow-ups, make it simpler, summarize or translate it, and keep the answer as a note. The dictionary gives a word's meaning in its sentence. Story guide lists people, places, terms and what's happened up to your page, built from the book itself. Flashcards are made from a chapter or a selection, kept in Memos, with a quiz.
- Mark up draws on the page you're reading and saves it to Memos, titled with the book and chapter, with the tags you choose. EPUBs with narration can be read, read with the narration (the sentence highlighted) or listened to as an audiobook; the book's page (one download page for books and audiobooks) chooses the version. The pen's eraser rubs out highlights, and Darker text (experimental) makes letters blacker.
- Write a question in a drawing and tap ✦: the AI writes back in handwriting, a sentence or two, where there's room on the page. Lasso → Tidy straightens handwriting. All thirty of the Scribe's papers, in colour. Zooming, rubbing out and pages with photos are much quicker, text boxes show the paper's lines, and when the screen stops redrawing GZreader logs it and starts it again.
- On touch Kindles the keyboard has a ☺ key beside ⌥ that turns the keys into emoji (Recent first; ABC goes back), and a ✍ key that opens a pad to write on, read into the text.
- The Notes board scrolls with the pen smoothly. A drawing Memos already had is no longer sent again at every sync (the queue behind it was stuck). The tab's row of icons has no full-screen icon (it's in Layout). The journal's feelings no longer flash the window, and Paper opens in its own window.
- The daily paper has a sudoku, word search, maze and crossword every day, made from the day's stories. An AI edition summarizes each story and lays the paper out as pages of articles. A Good news section, stories mixed with good news first (or your choice of order), steadier scrolling, and no embed code or bylines in a story. Its settings are in Settings → Home and tabs → Daily paper.
- The Catalog has Genres on Books and Audiobooks, a Magazines page drawn as a magazine stand, and a Requests page (BookOrbit) drawn as an order desk; Settings → Home and tabs → Catalog pages chooses their order. With BookOrbit every audiobook shows, a download shows its size, and a refused reading position is kept and sent later. An auto-download shelf can mirror the shelf and keep books up to date. Fixed-layout books and magazines fill the screen.
- The House tab shows a hallway with a plate for each room, each room as a wall of switches, dials and locks, and speakers and TVs with Music Assistant's music. An optional Recipes tab shows your Mealie recipes as a recipe box and index cards, and can add a new recipe.
- The sleep screen can show today's or this week's calendar, or a calendar card over your wallpaper.
- Settings has each thing in one place, fewer taps to the sleep screen and fonts, rows where you'd look for them and GZreader's own names. Every service's page starts with what it's connected to, with its options inside. Storage can delete books, audiobooks and music. Add-ons installs ZenPM. About's secret is an animation.
- The setup guide starts by asking how: with your phone, or on the device by ticking the services you use. Immich and Memos can sign in with single sign-on from the setup page, and handwriting-to-text keys can be set from your phone. Settings → Books fits the server you use, with the account on its own page.
- Updates download first after a long sleep, so they're faster. Wi-Fi on Auto tries an empty first scan again instead of failing for 90 seconds. Home's Reading stats opens the stats page on a tap.

Changes since v2026.11.22.

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-2026.11.26.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-2026.11.26.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-2026.11.26.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-2026.11.26.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-kobo-2026.11.26.zip`: Kobos (test build: unzip onto the Kobo's drive; NickelMenu or KFMon starts it)
- `gzreader-nook-1st-edition-2026.11.26.zip`: Nook 1st Edition (test build)
- `gzreader-nook-2026.11.26.zip`: Nook Simple Touch (test build)

# v2026.11.22 · 2026-11-23

- On a Kindle Colorsoft or Scribe Colorsoft, the pictures from your Immich album (the sleep screen and the Home wallpaper) are kept in colour instead of being made grey. Pictures already on the Kindle stay grey until they are swapped for others from the album (about half each time GZreader gets new pictures).
- On a Kindle Colorsoft or Scribe Colorsoft, the bar beside each event is in its calendar's colour: the one your calendar app gave it (CalDAV's calendar colour, or the X-APPLE-CALENDAR-COLOR of a calendar link, as iCloud's have), else one of six colours in turn. Holidays are red. Other Kindles keep telling calendars apart by shades of grey.
- On a Kindle Colorsoft or Scribe Colorsoft, a tag you gave a colour in Memos (Settings → Tags; a tag's name, or a pattern such as project/.* for the tags under it) shows in that colour: as a chip in a note, as on the web, and on the tag chips at the top of the Notes tab. GZreader reads the colours from Memos with your notes.
- On a colour Kindle (Colorsoft, Scribe Colorsoft) the daily paper's section headings are printed in their own colours (World red, Technology blue, Science green, Books violet, Curiosities orange, your own sections one of a few others, always the same one), and the heavy rule under the nameplate, on the paper and on Home, is red. Stories' pictures were already shown in colour there. On every other Kindle the paper looks as before.
- The sync page made the Catalog tab's small covers grey for every Kindle. A colour Kindle (Colorsoft, Scribe Colorsoft, with KOReader's colour rendering on) now tells the page so, and gets them in colour (covers it already has stay as they are until the book's cover changes). Covers fetched over Wi-Fi, album art and audiobook covers were already in colour there. Grey Kindles get grey covers as before.
- On a colour Kindle (Colorsoft, Scribe Colorsoft) the journal's mood faces have the Memos web journal's own colours, from deep blue for very unpleasant through sand for neutral to orange for very pleasant: the big face beside the slider, the slider's seven steps and its dot, and the face beside a saved entry on the board and on its page. Other Kindles show the same greys as before.
- In the House tab, a light that takes a colour has eight colours to choose under its dimmer (Warm, Red, Orange, Yellow, Green, Blue, Purple, Pink), and a thermostat has its modes under its target (Heat, Cool, Heat · cool, Auto, Off, the ones it has), the current one marked. On a colour Kindle (Colorsoft, Scribe Colorsoft) a light that's on shows its bulb in its colour (warm yellow when it has none), and a thermostat's icon is orange while it heats and blue while it cools.
- On a colour Kindle (Colorsoft, Scribe Colorsoft) Home's Grimmory reading stats are on an exercise book's page: blue lines, a red margin, the numbers and the streak's tally marks in blue ballpoint, and yellow tape at the top (the page was made grey before it was tilted; it now keeps its colour). The Reading goals widget's bars are green, a deeper green once a goal is reached. Grey Kindles look as before.
- The sync page and the setup page made every sleep screen picture grey (your own pictures, and Immich's when they come with a sync). For a colour Kindle (Colorsoft, Scribe Colorsoft, with KOReader's colour rendering on) they're now made in colour, as the book's cover already was; grey Kindles get grey pictures as before. Pictures already on the Kindle stay as they are: add them again for colour.
- The drawing screen has a Stickers tool, under Text: the 935 Kid Pix stickers of the Memos fork's drawing sheet (animals, food, flags, vehicles, praise and more, in 42 categories). The first tap opens them, a tap on one takes it, and then each tap on the page puts it down there; tap Stickers again for another sticker or its size (Small, Medium, Large). A sticker is a picture in the drawing, as in Memos' Kid Pix mode: Undo takes it off, the lasso moves and sizes it, and Memos shows it. They come from your Memos server (the fork, with its sticker pictures): a category is fetched over Wi-Fi the first time it's opened and then kept on the Kindle. On a colour Kindle they're in colour. Pictures with a clear ground (stickers, PNGs) now show the paper and the ink under them instead of a box.
- Each start, GZreader checked for settings left by versions before 1.35 (old tab lists, the usage log, KOReader settings it used to turn off once, and so on) and put them right. Every Kindle has had those fixes long ago, so the checks are gone. Nothing changes on a Kindle on 1.35 or a later test build. This includes the Wi-Fi setting from before 1.28: a Kindle that never chose On, Off or Auto since then is on Auto (choose again in the quick panel's Wi-Fi tile if it should be On or Off). Kept: moving saved passwords into the protected file, and hiding Wi-Fi names in a saved log.
- The note editor adds what Memos' "/" menu adds: Heading 1 to 4, Bullet, Numbered and To-do lists, Quote, Callout (Note, Tip, Important, Warning or Caution), Collapsible section, Code block, Table and Divider. Type / on an empty line (as in Memos), tap + on the formatting bar or ⋮ → Add a block on a touch Kindle; on a keyboard Kindle the toolbar's + Block or Alt+F (Alt+M has it too). A heading or list turns the line into it; the others go on their own line. An opened note now shows a callout with its kind in bold instead of [!WARNING] (its bar in the kind's colour on a colour Kindle).
- Settings → Accounts and services → Notes → Default space (with a Memos that has spaces): the space a new note starts in, the quick note and a new drawing note too, when the Notes tab isn't showing a space (one it shows still comes first). You can still choose another in the editor. Journal entries keep going to the journal space set in Memos' journal settings.
- KOReader's fonts have no emoji, so 😀 👍 📚 showed as empty boxes. GZreader now has OpenMoji's emoji fonts: emoji show as black line drawings on every Kindle, Kobo and Nook (in notes, the note editor, tags, calendar events, titles), and in OpenMoji's colours on colour Kindles and Kobos with colour rendering on. All emojis designed by OpenMoji – the open-source emoji and icon project. License: CC BY-SA 4.0.
- With Fast ink (the Kindle Scribe's pen mode), what a stroke leaves to do (the paper's greys around the ink, a highlighter's grey, Undo waking up) waited for a half-second pause in the writing. Done then, it often ran into the first stroke of your next word: that stroke had to wait for it to finish on the screen (a few tenths of a second), so its ink began late and then caught up. It now waits until you lift the pen away from the screen, or hold it still for a second and a half, and is done anyway 5 seconds after your last stroke. On ruled or squared paper, and with the highlighter, the greys come back a moment later than before.
- OpenMoji's colour emoji font (2.8 MB) only draws on a colour screen. The Kindle 2, 3, DX, Kindle 4 and Touch (and Nook) packages no longer have it, and an update leaves it out on every device without a colour screen (removing it where it was). The black emoji font stays, so emoji look the same. Drawing text also no longer looks for emoji in colour on a screen that can't show colour, and a colour Kindle reads only the parts of the colour font it needs.
- On a page with a sticker or a photo anywhere on it, all the ink went on the screen with the slower refresh that pictures need (so a stroke stays solid over their greys), even far away from the picture. Now only a stroke that crosses a picture (or the paper) gets that refresh; everywhere else on the page the ink is as quick as on a blank page.
- While the House tab was open, it fetched your devices from Home Assistant every 30 seconds and drew the whole list again each time, a full e-ink refresh (a flash, and battery) even when nothing in it had changed. Now it still asks every 30 seconds, but only draws the list again when something it shows changed: a light turned on or off, a temperature, a lock, the line saying why it couldn't update. Tapping a device or Refresh still updates the screen at once.
- On a colour Kindle (Colorsoft, Scribe Colorsoft) the highlighter, the pencil and the shader drew pixel by pixel through a slow path, much slower than on other Kindles. They now write the page's and the screen's pixels directly, with exactly the same colours as before, and the shader keeps track of what each stroke has shaded in one reused piece of memory instead of a new list for every stroke. Nothing changes on grey Kindles or in the saved drawings.
- Start-up and sleep do a little less work: the daily paper, sync through a computer and audiobooks are loaded only when they're used (on a Kindle with Wi-Fi, sync through a computer isn't loaded at all; going to sleep no longer loads the audiobook player when no audiobook was opened), and the end of the previous run's log is kept only when debug reports are on, read from the end instead of reading the whole log.
- Rubbing out a stroke drew its place again from the strokes around it, but on the Kindle Scribe with Fast ink each stroke rubbed out was an ordinary screen update: the display's pen mode went off for it and the next one waited for it, so the eraser fell behind the pen. With Fast ink the place is now shown at once the way ink is, in pen mode, and its paper's greys come back when you pause, as after a stroke; a big place, or one under the tools, is shown as before. Finding where a rubbed-out stroke was (and which strokes cross it) also no longer goes through every point of every stroke.
- Each step of a pinch or of moving a zoomed page made two new tables in memory for every point of every stroke on the page (hundreds of thousands on a full page), and drew every stroke again, even those off the screen. On a Kindle with little memory, clearing all that away made the page stop for a moment. The points now move where they are, and zoomed in, only the strokes on the screen are drawn again. The page looks the same and is saved exactly as before.
- On Kindles with a 5-way (Kindle Keyboard, DX, Kindle 4), every step in the quick panel refreshed the whole screen. Now only the tile the focus leaves and the one it reaches are refreshed, so moving around the panel is quicker and calmer; the whole panel is still drawn when it opens.
- Every 30 seconds while an audiobook or music played, its player built and redrew the whole screen to move the time on, and on Kindles with a 5-way (Kindle 2, 3, 4, DX) each press of the 5-way did the same to move the outline. Now only the time and its progress strip are drawn again (and the CD player's little display), and only when the time shown has changed; the 5-way redraws just the key or line it leaves and the one it moves to. Moving onto another page of a list, a new chapter or track, the sleep timer's minutes and the cassette's reels still redraw the whole screen, as before.
- While diagnostic logging is on, the drawing screen now writes a few more numbers to the log, so drawing can be tuned on each Kindle: when it opens, how the screen is turned and what the page is drawn on; how long the first few full redraws of a page take, with the number of strokes and the zoom; how much memory GZreader's Lua code holds each time a page is shown (only read, nothing is freed for it); with Fast ink (the Kindle Scribe's pen mode), every wait of 200 ms or more for the screen as it happens (at most 20 each time), and when the drawing closes how many waits there were, the longest and how long they were. Only numbers are written, never what you draw or write. Nothing else changes.
- GZreader can now sign in to a BookOrbit server instead of Grimmory. Choose BookOrbit under Book server on the setup page, or Settings → Accounts and services → Books → Connect to BookOrbit by typing, and give BookOrbit's address and the KOReader sync user name and password you made in BookOrbit (Settings → KOReader; not your website sign-in). The Catalog then shows BookOrbit's books: all books, libraries, collections as shelves, SmartScopes as magic shelves, authors, series and search, with covers, and you can download books and have a collection download by itself. This is the first part: reading progress, highlights, bookmarks, statistics and audiobooks aren't sent to BookOrbit yet, so GZreader only reads from it. A Kindle is signed in to one book server at a time: the books downloaded from the other one stay on the Kindle and in the Downloads tab, and open as before, but they aren't tied to a book on the new server (no downloaded mark in the Catalog, nothing synced for them) until you sign in to the old one again. The password is never stored (only its MD5, which is what BookOrbit's e-reader sign-in uses, kept on the Kindle's own disk), and nothing of the sign-in is logged.
- On its first start (and in Settings → General → Setup Guide) GZreader now begins by asking how you will use it: with Grimmory, with BookOrbit, or on its own, sending books from your browser. The next page fits the answer: for Grimmory or BookOrbit, setting up from a browser (the QR code, with that server already picked on the page) or typing the sign-in on the Kindle; on its own, the QR code that opens the page where you drop your books. The guide's later page about sync says what is true for your answer too. If the Kindle is already signed in, that server is the default and keeping the connection is offered as before. The answer only chooses what the guide offers: nothing is hidden or switched off, and you can connect a book server later in Settings → Accounts and services → Books.
- With BookOrbit as the book server, reading progress now syncs both ways: your place is sent as you read, when you close a book and when the Kindle sleeps (queued while Wi-Fi is off), and when you open a book GZreader goes to where you left it on another device, asking first before going back. BookOrbit works out its web reader's place from the Kindle's itself, so the exact page carries over. Books already in GZreader/books (downloaded from Grimmory before you switched, or copied over USB) are matched to BookOrbit's by the file's fingerprint: the ones BookOrbit has become its downloads (marked in the Catalog, progress synced) whatever the file is called. A file that was changed since BookOrbit's copy (some servers write the cover or details into a download) won't match and stays a plain book on the Kindle. Highlights, bookmarks, reading time, ratings and audiobooks aren't synced with BookOrbit yet.
- With BookOrbit as the book server, highlights and the notes on them now sync both ways in EPUBs and the other reflowable books: a highlight you make on the Kindle (with its colour, style and note) appears in BookOrbit's web reader, and one made, changed or removed there appears, changes or goes on the Kindle. It runs a few seconds after a book opens, a few seconds after you change a highlight, on Sync now, and when the book closes if something is waiting. BookOrbit converts the positions for its web reader itself. A highlight BookOrbit can't place in this copy of the book is skipped and noted in the log. Highlights in PDFs aren't exchanged (BookOrbit places them in reflowable books only). The switch is the same one as for Grimmory: Settings → Accounts and services → Books → Sync highlights and notes.
- With BookOrbit as the book server, the pages you dog-ear now sync both ways in EPUBs and the other reflowable books: a bookmark made on the Kindle appears in BookOrbit, one made on another device appears on the Kindle (the page gets its dog-ear), and removing one on either side removes it on the other. It runs when a book opens, a few seconds after you add or remove a bookmark, and on Sync now. It needs a BookOrbit that offers bookmark sync (GZreader asks the server at sign-in); bookmarks in PDFs stay on the Kindle. The switch is the same one as for Grimmory, in Settings → Accounts and services → Books.
- With BookOrbit as the book server, its audiobooks are now in the Catalog's Audiobooks page: listed with covers, downloaded (an interrupted download continues where it stopped), played with their chapters, and where you stopped listening syncs both ways with BookOrbit's player. BookOrbit keeps its audiobook routes apart from the e-reader sign-in, so this needs an API key as well: make one in BookOrbit (Settings → API keys, with read and write access) and enter it on the setup page under the BookOrbit connection, or in Settings → Accounts and services → Books → BookOrbit API key. The key is checked when you enter it, kept on the Kindle's own disk with the other sign-ins, never shown again and never logged. A read-only key lists and downloads but can't save your place; a key that has expired is reported so you can make a new one. Without a key nothing changes: books, progress, highlights and bookmarks need only the sign-in.
- With BookOrbit as the book server, your reading time now reaches BookOrbit's reading activity: the pages you read and how long each took, as KOReader's own statistics record them, are sent a few seconds after a book closes (and at most every ten minutes otherwise) for the books that are BookOrbit's. BookOrbit makes its reading sessions from them and ignores anything it already has, so nothing is counted twice. Ratings sync both ways too: the stars you give a book on the Kindle are set in BookOrbit, and BookOrbit's rating is taken on the Kindle when you haven't rated the book here. Both follow the Sync switch in Settings → Accounts and services → Books; reading time needs KOReader's reading statistics to be on (they are by default).
- With BookOrbit as the book server and its API key entered, a book's menu can put it on your BookOrbit collections and take it off them (Add to shelf / Remove from shelf, as with Grimmory's shelves): the change shows on the Kindle at once and reaches BookOrbit the next time there's Wi-Fi. Only your own collections are offered, not ones other people shared with you. Without the API key the menu says where to enter it (Settings → Accounts and services → Books); browsing collections in the Catalog doesn't need the key.
- With BookOrbit as the book server and its API key entered, the Catalog's BookOrbit card has Request a book: type a title (and the author if you like), choose Book or Audiobook, and BookOrbit gets the request as if you'd made it on its Requests page. My book requests lists what you asked for with its state (waiting for approval, searching, downloading, in the library, declined) and any note from whoever decided; a request that isn't finished can be cancelled from there. The API key needs “Request books” ticked when you make it in BookOrbit. The key's setting is now called BookOrbit API key (it was BookOrbit API key (audiobooks)), since audiobooks, collections and requests all use it.
- BookOrbit can now be signed in to with only its address and an API key, on the setup page (the QR code): choose BookOrbit, open “sign in with an API key instead”, paste the key. The Kindle uses the key to ask BookOrbit for your KOReader sync sign-in and signs in with it, so there's no sync user name or password to type, and the same key is kept for audiobooks, collections and book requests. If your BookOrbit account has no sync sign-in yet, one is made for you under your account's name. The key needs “KOReader sync” ticked and read and write access when you make it (BookOrbit: Settings → API keys). Signing in with the sync user name and password works as before.
- Home's reading stats widget (now called Reading stats (every device)) takes its numbers from the book server this Kindle is signed in to: Grimmory as before, or BookOrbit. With BookOrbit the slots can show Read today, this week, this month or this year, Day streak, Longest streak, Days read this year, Finished this year, Reading goal, Badges, Books in the library and Reading now. Tapping the widget opens a reading stats page (also Catalog → the server's card → Reading stats). With BookOrbit: the last seven days as bars, the past year as a grid of days, the reading goal and next badge as progress bars, the book of a year ago, this year's finished books and the highlight of the day. With Grimmory: this week's books, the month as a calendar and books finished by month. In colour on colour screens. About BookOrbit now says that BookOrbit is a separate project and GZreader isn't part of it.
- Signed in to BookOrbit, every download and library refresh used to start a background process to refresh a Grimmory login that BookOrbit doesn't have; it did nothing, but starting it costs time and memory on an old Kindle. It no longer starts. Grimmory's bookmark module is also no longer loaded when the book server is BookOrbit. Measured on a Kindle 3 in the emulator, opening a book, 20 page turns and closing it take the same CPU time signed in to BookOrbit as signed in to nothing.
- Wherever GZreader asks for BookOrbit's API key it now says what the key needs, in the words of BookOrbit's Create API key page: Access Read and write; Extra permissions KOReader sync (to sign in with the key) and Request books (to request books); nothing else, and not Administrator access. Messages point at BookOrbit's settings where they really are (Settings → You → API keys, Settings → Devices → KOReader). When the key can see your sync sign-in, GZreader also checks how BookOrbit delivers read-aloud EPUBs to it: if that's set to the original with narration, which a Kindle can't play and which makes the files much bigger, the setup page says so and where to set it back to Automatic. A sync sign-in the Kindle makes itself is left on BookOrbit's defaults.
- The setup page's Grimmory tab is now called Books, and its heading names the server: Grimmory or BookOrbit, changing as you choose under Book server. Choosing BookOrbit shows BookOrbit's own form: the API key first (the easy way: the key alone signs the Kindle in), with the KOReader sync user name and password as the other way, and no single sign-on button, which BookOrbit's e-reader sign-in doesn't have. After connecting, the page and the Kindle say Connected to BookOrbit (they said Grimmory). Saving an API key is now confirmed on the page, with what the key can do (request books, sign in by itself), and removing one is confirmed too. Disconnecting and the Kindle's summary after setup also name the right server.
- After switching to BookOrbit, books downloaded earlier (from Grimmory, or copied over) still said Download in the Catalog: they were only matched to BookOrbit's books when the library list was next rebuilt, which could be much later. They're now matched by their files a couple of seconds after signing in, and again whenever Wi-Fi comes on, so the Catalog says Read and their progress syncs. A file BookOrbit doesn't have as the very same file stays unmatched; the log says how many were matched.
- Signed in to BookOrbit, the Catalog's Shelves card and list are now called Collections, as BookOrbit calls them, and the list's self-filling ones are marked SmartScope (they were smart shelf). Texts that named Grimmory name BookOrbit: Fetching from BookOrbit… while a list loads, Refresh list from BookOrbit, a book's missing description, the Audiobooks tab's line, and the messages about a different copy and about a book that can't be synced. With Grimmory everything reads as before.
- For the Kindle Colorsoft and Scribe Colorsoft. Drawing: the pen has ten colours, as on the Scribe Colorsoft (black, grey, red, orange, yellow; green, aqua, blue, purple, pink), and the pencil takes them too. The highlighter comes in five colours (yellow, green, blue, pink, orange). A new Shader, under the pen, lays a broad, soft wash in the pen's colour for shading and backgrounds, a shade deeper with each stroke over it (in grey on other Kindles). Memos gets every stroke in its colour. Notes: the formatting bar has an A that colours the selection's words or highlights them in one of five colours. Memos has no Markdown for colour, so it's written as a small HTML tag that Memos keeps as it is: the GZreader fork of Memos shows the colours, and other copies of Memos show the words uncoloured. Opened notes show the colours too, and a highlight shows as a grey band on other Kindles.
- A new option of Home's current book and Recent strip (Settings → Home and tabs → Home → Widgets → Featured book or Book strip → Recently read on every device): they also show the books and audiobooks you're in the middle of on your other devices, from Grimmory or BookOrbit, newest first, also the ones that aren't on this Kindle. A book that isn't here has a small arrow on its cover, and a tap shows its page with Download. Audiobooks show as cassettes (on the bookshelf, on their side until picked). The list is fetched when Wi-Fi is already on. BookOrbit's audiobooks need its API key. Off unless you turn it on.

Changes since v1.35.0.

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-2026.11.22.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-2026.11.22.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-2026.11.22.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-2026.11.22.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-kobo-2026.11.22.zip`: Kobos (test build: unzip onto the Kobo's drive; NickelMenu or KFMon starts it)
- `gzreader-nook-1st-edition-2026.11.22.zip`: Nook 1st Edition (test build)
- `gzreader-nook-2026.11.22.zip`: Nook Simple Touch (test build)

# v1.35.0 · 2026-11-19

GZreader now has a folder of its own, and the drawing screen gets handwriting to text.

- **Its own folder.** Everything GZreader keeps is now in one `GZreader` folder (app, books, music, audiobooks, notes), so KOReader can be installed beside it. It moves everything there itself at its first start: books, reading positions, highlights, history and sign-ins carry over.
- **Handwriting to text.** Write with the pen (or a finger) and it becomes typed text, read on the Kindle or, with your own key, online. The lasso's **To text** converts writing you've already done.
- **Drawing is safer.** What you draw is kept as you go and offered back if GZreader stops before you save. The Kindle no longer falls asleep or freezes mid-drawing, and the eraser keeps up on a full page.
- **One top bar for notes and drawings.** ✕ asks Save or Discard, and both have photo, tag, space and visibility. A new drawing's paper is chosen in a window. The quick note is a sticky note you can also draw on.
- **Journal.** Location and weather, as the web journal adds them. The prompt is kept with a drawn entry, and the drawing shows under the tags.
- **Daily paper on the Kindle 2, DX and DX Graphite.** It comes with each sync with the computer, from the feeds whose sites let a web page read them.
- **Fixes.** A slow Kindle 3 no longer gets signed out of Grimmory. A book replaced on Grimmory is offered again. Music no longer shows up in Recently read. A runaway timer can't freeze the Kindle.
- **Kobo.** The pen draws with pressure and your hand can rest on the screen (test build).

Every change, in full: [GZreader's changelog](https://github.com/9retirement6irk/GZreader/blob/main/plugins/gzreader.koplugin/gzreader_changelog.lua).

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-1.35.0.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-1.35.0.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-1.35.0.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-1.35.0.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-kobo-1.35.0.zip`: Kobos (test build: unzip onto the Kobo's drive; NickelMenu or KFMon starts it)
- `gzreader-nook-1st-edition-1.35.0.zip`: Nook 1st Edition (test build)
- `gzreader-nook-1.35.0.zip`: Nook Simple Touch (test build)

# v1.34.0 · 2026-11-19

Settings rearranged like an iPhone's, the daily paper gets whole stories, and GZreader comes to Kobo.

- **Settings, reorganised.** A one-screen first page (Wi‑Fi, General, Display, Sleep, Audio, Home and tabs, Reader, Accounts and services, Privacy). Dark mode is on one page, and your accounts are together. Nothing you set changes, only where it is.
- **Daily paper.**
  - Whole stories, taken from each story's page when the feed has only a summary.
  - A picture in the opened story.
  - Typeface, size and spacing for stories and for the paper's pages.
  - Smooth scrolling.
- **Notes.**
  - Opened notes show bold, italic, links, quotes, lists and tables as Memos does.
  - Keyboard Kindles get the formatted editor and the note bar.
  - Saving… shows on screen, Back saves, and drafts keep what you type if the Kindle stops.
- **Drawing.**
  - Draw a rough shape and hold to make it clean.
  - Shapes show as you drag.
  - On the Kindle Scribe, tilt shades with the pencil, and there's a pen / finger button.
  - Pictures from Immich can be moved and sized with the lasso.
- **Auto brightness** on Kindles with a light sensor.
- **Kobo (test build):** a package for every Kobo KOReader runs on, started from NickelMenu or KFMon.
- Also: the quick panel's Send books is now **Connect**. Every request identifies itself as GZreader/version. Debug reports are more reliable. There's a secret in Settings → About.

Every change, in full: [GZreader's changelog](https://github.com/9retirement6irk/GZreader/blob/main/plugins/gzreader.koplugin/gzreader_changelog.lua).

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-1.34.0.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-1.34.0.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-1.34.0.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-1.34.0.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-kobo-1.34.0.zip`: Kobos (test build: unzip onto the Kobo's drive; NickelMenu or KFMon starts it)
- `gzreader-nook-1st-edition-1.34.0.zip`: Nook 1st Edition (test build)
- `gzreader-nook-1.34.0.zip`: Nook Simple Touch (test build)

# v1.33.0 · 2026-11-18

A daily newspaper on Home, a much better drawing screen, and notes beside your book on the Scribe.

- **Daily paper.**
  - News feeds you choose, fetched once a day into a folded newspaper on Home's shelf.
  - Pictures, a weather box, and today's calendar events on the front page.
  - Feeds can be chosen from your phone or computer.
- **Drawing.**
  - The pencil has a pencil's texture and draws much faster.
  - A lasso moves, resizes, copies and cuts.
  - Typed text boxes, and a hand tool to move the page.
  - Notebook papers with punched holes.
  - Ink keeps up with the pen on the Kindle Scribe.
- **Notes.**
  - Archive, delete and see archived notes.
  - Photos from Immich in notes and drawings.
  - Pictures sized and aligned as in Memos.
  - A # and arrow-key bar on the keyboard.
  - Quick to open however many notes you keep.
- **Journal:** type or draw right under the prompt. Moods and tags look as in Memos.
- **Kindle Scribe:** notes beside your book (split view). No more restart after a two-finger tap.
- **Calendar:** holidays you can turn on. iCloud links work.
- **Fixes:**
  - Wi‑Fi connects again on the Paperwhite and Touch.
  - Kindle 3 updates download again.
  - A Kindle whose clock ran down sets it when Wi‑Fi connects.
- **Reset GZreader** (About → Advanced) starts afresh.

Every change, in full: [GZreader's changelog](https://github.com/9retirement6irk/GZreader/blob/main/plugins/gzreader.koplugin/gzreader_changelog.lua).

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-1.33.0.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-1.33.0.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-1.33.0.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-1.33.0.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-nook-1st-edition-1.33.0.zip`: Nook 1st Edition (test build)
- `gzreader-nook-1.33.0.zip`: Nook Simple Touch (test build)
