# v2026.12.23 · 2026-12-23

- The widget board uses your first name from the device hub, even offline. The clock updates when you return from a book. You can add Calculator to the quick panel, and the top bar now shows more updates and connection messages.
- Under Sleep and wallpaper, choose whether the passcode protects all of GZreader or just your notes. You can also share your sleep and wallpaper choices across your Kindles through the hub.
- Erase part of a stroke and keep both ends. Try smoother curves and gradual width changes on the Scribe. On the Scribe Colorsoft you can see colour as you draw, and erasing preserves nearby shading.
- Voice recordings keep the pen responsive, show elapsed time each second and stop without a popup. Interrupted drawings are easier to recover, and pending attachments sync with Memos. Pen pal recognises a new question written where you erased the last one.
- Choose household sources and story order, preview a paper on the hub and pick personal feeds and sections. The Kindle shows who makes the paper and greys out choices managed on the hub. The AI editor can choose stories and write sections.
- Connect an AI service on the hub and see usage by person. Choose from the models your service offers, with prices where available. The daily paper can use its own model.
- Add the hub to your phone’s home screen. Household members can connect their own services and manage their stickers, paper and wallpapers. Kindles check in when they wake.
- Use the Games tab on the hub to invite friends, start a game or play again. Guests can join with a link or short code. You can remove your guests or give them a private link to return.
- Try Five Dice, Four in a Row, Checkers, Dots and Boxes, Property Lane or Property Sets. Cards include Crazy Eights, Go Fish, Closed Rummy, Last Card and Tripoly. Selected games also let you play against the computer offline.
- Solve a crossword together, share word puzzles or race to find words. Challenge friends at Sudoku and Five Letters. Bingo hosts can invite up to eleven friends and start with the players who are ready.
- Crop & Fill trims the margins of scanned picture books. Fitted pages reclaim space when you hide both bars. GZreader recognises BookOrbit magazine libraries automatically.
- The House board fits on one Scribe screen and has a touch editor. The Home Assistant integration brings Kindle statistics from the hub, and short notifications appear on the top bar.
- Add networks from your phone and share them with your Kindles. Wi-Fi recovers from failed scans and keeps power saving off during downloads, then restores it. Bluetooth reconnects avoid stale requests.
- GZreader now includes ZenOS 4.4.2. Older Kindles draw screens faster, and the Nook Simple Touch has improvements to its display and buttons. Debug reports better protect private details and distinguish update restarts from crashes.

Changes since v2026.12.16.

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-2026.12.23.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-2026.12.23.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-2026.12.23.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-2026.12.23.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-kobo-2026.12.23.zip`: Kobos (test build: unzip onto the Kobo's drive; NickelMenu or KFMon starts it)
- `gzreader-nook-1st-edition-2026.12.23.zip`: Nook 1st Edition (test build)
- `gzreader-nook-2026.12.23.zip`: Nook Simple Touch (test build)

# v2026.12.16 · 2026-12-16

- The quick panel's View offers Bookshelf, Widget board, List with details, Simple list and Tiles on every tab. Widget board is Home as cards with Downloads and the Catalog together as the Library; there is no separate Unified view. The board has covers on Continue reading and Also reading, and Discover's title opens a Discover page.
- Browse's lists (authors, series, libraries, magazines) show in the Library itself with its keys, with author photos and series and magazine covers. With BookOrbit a key requests a book the server doesn't have. A copy of your library is kept on the Kindle, so the Library, search and the end of a book answer at once and work with Wi-Fi off.
- The end of a book looks like the widget board while Home is the board, in colour on colour Kindles, and shows the next book in the series and more by the author from BookOrbit or Grimmory even when they aren't on the Kindle.
- Settings → General → Printing sets up a printer on your network. Print a book's pages from the quick panel, a note or a drawing from its own menu, with paper size, both sides, colour and copies. A bar across the top shows progress while you keep using the Kindle. Downloads show the same way on touch screens; both bars lie over the top row.
- New: Hangman, Battleship, Five Letters, Groups of Four, Spelling Hive, Letter Square, Pattern Tiles, Triangles, and Sudoku as a game of its own. The board has Keep playing, three tabs and a footer; a game's menu is a sheet with Theme and Difficulty; invites and turns from people on your hub show on the board. Word Tiles says whose turn it is, looks up a tapped word, and takes typing on keyboard Kindles.
- The game board and the daily paper can be added to the tab bar like Podcasts. The setup guide starts with the daily paper and game board ticked and offers Home as a widget board.
- On touch Kindles the Notes board fills the page in columns, like the Memos web page, and scrolls with a bar that shows the notes' dates. There is one layout: short notes are only as tall as their words. Refresh is where Layout was; Draw is purple and Journal green on colour Kindles. Drafts remember sharing choices, and an open note does less work.
- Recording and transcribing show as a bubble so you can keep typing or drawing. Listen back on the Kindle with a player (a bar to move along, pause, 10 seconds back or on). Recordings are louder and kept as MP3s, an eighth the size. The microphone is found properly on Kindles where one input carries nothing.
- The House tab is a board of cards with physical-looking controls, shown whatever View is chosen, with entities edited on the tab. The big room card can follow a room sensor (Edit → Featured room). Scents has Personal and Home tabs. House saves less often, looks devices up faster and follows changes made elsewhere.
- The Recipes tab's Bookshelf view is a binder with contents and dividers; a recipe is a page with tick boxes; Cook along steps through it with a timer. The box and cards stay under Settings → Recipes → Look.
- Calendar has + New for an event in a CalDAV calendar. Podcasts show as tiles with their pictures, no longer freeze on very large artwork, and the quick panel's tile says Podcast. A sticker pack's sub-packs are a drop-down list. Narrated books whose narration was moved beside the book can be listened to again.
- Fit pictures has Fill, which stretches a picture book's pages to the whole screen, per book. Pages coloured in with the highlighter or shader open and zoom far faster. Writing on a shaded part of a page on a Scribe no longer leaves pale blocks. A book's page redraws the whole screen.
- On colour Kindles the quick panel's tiles that are on are rounded and tinted and its sliders stay in colour while dragged. The quick panel opens from every full-screen page (games, the leaderboard, previews). Friends and Your games use larger type.
- Changing Fit pictures in the reader's menu no longer stops KOReader. Finishing writing on a PDF or planner asks nothing of the PDF after it's closed, and each step of Done is written to the log at once. Auto light skips sensor reads while the light is off. Code nothing calls and steps only needed when updating from before 1.32 were removed.
- The hub has a Devices tab with every Kindle and how it is, a page for each game showing its board, and stats for each person; a name changed on the hub stays after single sign-on. Started from /var/local by an installer, GZreader moves books, music, audiobooks, podcasts and notes into its own folders once.

Changes since v2026.12.14.

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-2026.12.16.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-2026.12.16.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-2026.12.16.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-2026.12.16.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-kobo-2026.12.16.zip`: Kobos (test build: unzip onto the Kobo's drive; NickelMenu or KFMon starts it)
- `gzreader-nook-1st-edition-2026.12.16.zip`: Nook 1st Edition (test build)
- `gzreader-nook-2026.12.16.zip`: Nook Simple Touch (test build)

# v2026.12.14 · 2026-12-14

- The Library puts what's on the Kindle and what's on your server in one tab. Choose it with View → Unified in the quick panel, or with Home as a widget board. It's a list or covers that scroll by rows, with drop-downs for the order, what's shown (all books, on this Kindle, by format: EPUB, narrated EPUB, audiobooks) and Browse (authors, series, libraries, magazines… shown in the Library itself). An A–Z strip runs down the side in Title and Series order, a scroll bar in any other. A hold on a book that's on the Kindle opens its menu; a narrated book shows once.
- Home can be a widget board (View → Widget board, on the Home tab), in the Desk view's place: the book you're reading, your streak and week, the daily paper, notes with keys for a new note or drawing, the calendar with each event in its calendar's colour, music, podcasts, a year-in-reading heat map, quick keys and Discover's covers. Every card has its picture; hold the board to add or remove cards.
- The music player is redrawn in every view: Collection (a stack of covers), Radio (stations made from the music on the Kindle), Mixtapes and favourites, and Playing (the cover as a disc), with the queue under it. The audiobook player has the same look: Listening (the cover on a cassette), Chapters, a Timer dial and a Shelf, where Browse lists your server's audiobooks. ✕ in the corner closes a player; the quick panel opens by a pull down or Menu. The shelf's CD player and walkman in Downloads open them, and music no longer makes stand-in books. On touch Kindles the play bar redraws cleanly.
- Sign in to PinePods (typed, or from your device hub) for a Podcasts tab: your shows, episodes downloaded to the Kindle and played there with your place kept, in a player of its own with Podcasts, On this Kindle and Listening pages. There's a Podcasts card on the widget board.
- On a Colorsoft or Scribe Colorsoft, picture books and the sleep screen came up in greys. GZreader no longer asks the screen for the grey dithering that removed the colour, and refreshes pictures with the screen's colour refreshes (Settings → Display and light → Screen → E-ink settings → Colour refresh chooses how widely). GZreader's own screens use colour as well: one accent for what's on or chosen in the players, the Library and the quick panel; a yellow light bar and a warmth bar from cool to warm; gold stars, gold, silver and bronze places, the weather's sun and rain. Grey screens look as before. The word search no longer stops GZreader on a colour Kindle.
- Narrated books (read-along EPUBs) now play on the Kindle 3, which said "No player has been found for M4A audio". Their sentences are read once and kept, and a big book's narration is kept beside the book, so they open quickly (it froze a Kindle 3 for half a minute at each open). Read aloud and narration have a sleep timer (15 to 60 minutes) in the quick panel.
- With AI turned on in your Memos, Notes can search by meaning, answer a question from the notes Memos finds about it, and suggest up to three tags for a note saved without any. On Kindles with a microphone you can record while you write or draw, and Memos turns it into text. The journal saves goals met and the weather as tags and offers your own causes.
- A book's page before download fills the screen, with its cover, rating, a big Download button, facts and genres, and at its foot rows of covers you can tap: More in series, By author and Similar (from BookOrbit or Grimmory).
- Reading Wrapped counts every device's year from BookOrbit or Grimmory (open it from the reading stats page). The Story guide is BookOrbit's own: who's who, how they're tied and the chapters so far, up to your page, kept for offline. Books BookOrbit doesn't have can be uploaded to its Library Dock.
- Sign in to Music Assistant (under House, beside Home Assistant; typed, from the phone setup page or the hub) and the quick panel's Output tile sends a Bluetooth Kindle's sound, through ToothSpin, to a speaker you choose.
- The maze follows a line drawn with the pen or a dragged finger, and shows the way you've come as a line. Achievements has bigger text, most of all on a Scribe, and a cleared Mahjong table counts its time for the score card.
- Settings → Display and light → Menu style draws Settings as cards. With it, the quick panel in a book has a card with the book, how far through, and the chapter.
- ZenOS is updated to 4.4.1: a Wi-Fi crash after waking is fixed, the library and stats are faster, comics show their details, connection alerts can be hidden, and light and warmth gestures show a slider at the top that you can tap or drag. GZreader's text sizes are kept.
- Newer Kindles check their system files at every start, so a changed one can keep the Kindle from starting. From the moment GZreader starts on a Kindle, a guard refuses any attempt by code running in it (GZreader, ZenOS, KOReader, or a plugin or patch you added) to write, remove or rename a file on the system part, or to run a command that would make it writable; each refusal is noted in the log. The remotes and controllers setup, which changed system files, is not offered.
- The device hub can export packs as a file and import them, a pack can have up to 100 sub-packs and a sticker pack up to 1,000 stickers, and a PinePods sign-in can be kept there for all your devices.
- The games' word lists and the colour emoji font are no longer in every package: they are downloaded when first needed. The dictionary comes only from GZreader's website (or your hub), as the sticker and paper packs do. Fit pictures no longer stretches magazines with pages of different sizes.

Changes since v2026.12.03.

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-2026.12.14.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-2026.12.14.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-2026.12.14.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-2026.12.14.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-kobo-2026.12.14.zip`: Kobos (test build: unzip onto the Kobo's drive; NickelMenu or KFMon starts it)
- `gzreader-nook-1st-edition-2026.12.14.zip`: Nook 1st Edition (test build)
- `gzreader-nook-2026.12.14.zip`: Nook Simple Touch (test build)

# v2026.12.03 · 2026-12-04

- The English dictionary now comes from GZreader's website, where the sticker and paper packs are, with the updates branch as a fallback. A Kindle joined to a device hub gets it from the hub, which fetches it from the website once and keeps it for all its Kindles. Wherever it comes from, it's checked against its listed size and SHA-256 before it's added. The sync page takes it from the website too.
- Daily paper: Aa on the paper's pages now opens the same menu as Aa in a story (size, typeface, line spacing), and both use one setting, so a change in either place shows in both. The paper's pages follow the size within limits that keep the columns working. Settings → Daily paper has one Type item in place of The paper's pages and Story text; a size or typeface chosen for the pages before is kept.
- Daily paper: the close button at the top right of the paper's pages is now a boxed ✕, the same as the one at the top of a story, level with Refresh and Aa.
- Game board: when the AI's answer to Generate a theme isn't a usable theme (a question back, or too few words), GZreader asks it once more and says what was wrong. If it still sends none, you see what it said instead. Words sent without clues now count too.
- Send the diagnostic log to a browser: the screen says what to check if the page won't open (the same Wi-Fi; on an iPhone, the browser's Local Network setting). The log notes when a phone reaches the page, and the Kindle's firewall opening for it now goes first, so other rules can't block it.
- Game board: Mahjong, the one-player tile-matching game (Mahjong solitaire). Take free tiles off in matching pairs to clear the Pyramid or the Towers. Hint, Undo and Shuffle help, and following the hints always clears the table. Three new trophies: Clear table, Steady hand and Both tables.
- Game board: the nine games are in three rows of three. The trophy cabinet and score card are now one Achievements panel: the trophies won on a shelf (newest first) with the next to win, this week's days running and squares, and the latest finishes. On a hub, Friends is a strip under it.
- Game board on a Kindle joined to a hub: Challenge friends… in the crossword, word search, scramble, maze and Mahjong gives you and up to 7 friends the same puzzle. Each plays it on their own Kindle; your time and the help you took go to the hub, which ranks you once everyone's done: finished first, then the fastest, each help counting 30 seconds. Invites and results are with your other online games.
- Game board on a Kindle joined to a hub: a Leaderboard (at the end of the board's Friends strip, or in a game's menu) shows who's finished the most this week, this month or all time, challenges won and days running, or one game's counts and best times. Your Kindle sends counts and times only; Settings → Game board → Show me on the hub's leaderboard leaves you off.
- Fit pictures has a new option, Hide the bars in picture books: when a fitted book (a picture book, or a magazine made from a PDF) opens, its status bar and title bar are hidden as a tap would hide them, so the pages fill more of the screen. A tap shows them again; closing the book brings them back for your other books.

Changes since v2026.12.02.

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-2026.12.03.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-2026.12.03.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-2026.12.03.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-2026.12.03.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-kobo-2026.12.03.zip`: Kobos (test build: unzip onto the Kobo's drive; NickelMenu or KFMon starts it)
- `gzreader-nook-1st-edition-2026.12.03.zip`: Nook 1st Edition (test build)
- `gzreader-nook-2026.12.03.zip`: Nook Simple Touch (test build)

# v2026.12.02 · 2026-12-03

- Quick panel → View → Desk on the Home tab makes Home a desk you tap your way around: the book you're reading, the daily paper with a story, a pen tray (Write, Draw, Journal), a flip clock and an AA battery cell, your latest sticky notes and the pad of all your notes, the calendar, the game board, the recipe box, the house as it is now, a shelf of the books you read lately and the Catalog's drawers. While Home is a desk the tab bar and the status bar are hidden, and every other page has an X at the top right that brings you back. Hold the desk to choose what's on it.
- On touch Kindles a journal entry opens in a window like the paper and sticker windows: how you felt, what you did, goals, where you are and the weather, and the prompt with Another. Write about it opens a page of its own on wide-ruled lines with a margin; Draw about it opens the drawing screen on the whole screen, on wide-ruled paper with a margin.
- The Paper window's groups are smaller (Goals, Reviews, Lists; Habits, Body; Budget, Saving, Debt), the six papers you used last come first under Recent, checklists sit in Lists and Cornell and two-column pages in Lines, and isometric grid, dots and maths squares are in Paper. Playful planner pages have a sparkle, the Washi week page is gone, and a planner opens straight on its pages. Paper packs (with sub-packs, each pack its own tab) download from the window's + Packs tab.
- Stickers are chosen in a window with three built-in packs (Whimsy, Neon dream, Planner) and more to download from its + Packs tab. Drag to size a sticker instead of choosing from a list, and Kid Pix's categories drop down; Kid Pix shows only when your Memos has it.
- Turning to a page on the same paper is quicker, fast ink is always on with the pen, Erase page moved into ⋮ beside a new Delete page, and Quick note goes straight to a sticky note to write on with a pen. The pen pal sees the page's paper and writes its answers on the ruled lines. Immich photos are picked in a window with albums in a dropdown.
- Settings → Sleep and wallpaper → Home background opens a window of your own wallpapers and downloadable wallpaper packs; from a browser, the setup page can send your own wallpaper to the Kindle.
- The calendar can show your notes on the days they were written and your Immich photos on the days they were taken (both optional, in the calendar's settings). On colour Kindles today is red and weekends and events are tinted.
- On colour Kindles book spines take their cover's colour on wooden shelves, reading stats are in red ink, sticky notes are in a pad's colours, and the House tab shows locks, doors and lit rooms in colour.
- Text is bigger on the game board and in every game, and a game opened from a menu no longer shows only a strip of itself. In the word search, circle a word with the pen; in a quiz, circle an answer or fill in its bubble, and the red pen crosses out and circles as you watch.
- The device hub gets pages to edit the sticker, paper and wallpaper packs your Kindles download (sub-packs inside sub-packs, folding sections, names typed in place, planner books, Put back for a page left out, a Games pack with hangman) and can arrange GZreader's own papers. It can back a Kindle up every day or week and restore the backup onto another, shows each Kindle's storage, memory, firmware and last warning, and can ask a Kindle to install an update, restart or take its sign-ins again. Mosaic can be played with someone on your hub, and online games follow changes made on the hub's Games page.
- The setup guide shows every tab on one page as tiles with icons, and the quick panel tour waits for the QR code screen to close. The setup page in a browser can send your own backgrounds, stickers and wallpaper to the Kindle and fetch paper, sticker and wallpaper packs.
- The Catalog says Connect your book server until one is set up, magazines read on other devices look like magazines on Home, and a recipe's card shows its picture.
- The English dictionary and the shelf ornaments are downloads now, so GZreader itself is smaller. Notes and books no longer wait for the daily paper to download, and an empty AI answer is asked for again instead of showing "no answer".

Changes since v2026.11.30.

### Download

Already on GZreader: Settings → Updates (Kindles without Wi‑Fi: the sync page). To install: https://github.com/9retirement6irk/GZreader/wiki/Installing

- `gzreader-kindle-legacy-2026.12.02.zip`: Kindle 2, DX, Kindle Keyboard
- `gzreader-kindle-2026.12.02.zip`: Kindle 4, Kindle Touch
- `gzreader-kindlepw2-2026.12.02.zip`: touch Kindles on firmware 5.6.1 – 5.16.2
- `gzreader-kindlehf-2026.12.02.zip`: touch Kindles on firmware 5.16.3 and later
- `gzreader-kobo-2026.12.02.zip`: Kobos (test build: unzip onto the Kobo's drive; NickelMenu or KFMon starts it)
- `gzreader-nook-1st-edition-2026.12.02.zip`: Nook 1st Edition (test build)
- `gzreader-nook-2026.12.02.zip`: Nook Simple Touch (test build)
