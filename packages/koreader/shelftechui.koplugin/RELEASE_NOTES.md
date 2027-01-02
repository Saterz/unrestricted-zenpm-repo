# v1.47.0 · 2027-01-01


- **Reading: the top line is KOReader's alt status bar.** ShelfTechUI's line at the top of the page now follows KOReader's own Alt Status Bar instead of separate switches: it shows when the Alt Status Bar is on (its toggle in the bottom menu, per book), with the items KOReader's menu has ticked (book title and author on the left, the clock in the middle, page number and count, percentage and battery on the right after the chapter). Crengine's own header is never drawn as well. ShelfTechUI's two old switches are gone; your top line carries over as it was.
- **Reading: the status lines' menus in the ribbon look.** Holding the bottom line opens a small card with a black ribbon ("Bottom line") and what its left side says, as radio rows. Holding the top line opens its own card ("Top line"): KOReader's alt status bar items as check rows, the chapter, and Hide the top line. They replace the tall plain list.
- **Fewer duplicate settings.**
  - KOReader's "Status bar" menu, while ShelfTechUI's lines stand in for its footer, keeps only the Alt status bar (the top line) and a word on where the bottom line's choices are; its footer settings did nothing.
  - The end-of-book card follows KOReader's "End of document action": it stands in for the pop-up and the book status page, and KOReader's other actions (next file, file browser, mark as read, back to the start) are KOReader's again. Before, the card ignored the setting.
  - "Quote on the sleep screen" is in KOReader's Sleep screen menu (Device → Screen), with the other sleep screen choices.
  - "ShelfTechUI keyboard" is only in Device → Keyboard (it was in Developer settings too), and "Status line with icons" only in Home → Top panel (it was under the reading toolbar too).
  - **KOReader's News downloader is turned off.** ShelfTechUI's News does its job, so ShelfTechUI keeps KOReader's own News downloader from loading (KOReader's "disabled" mark from Plugin management, set again on every start, so a KOReader update can't bring it back). It used to download every item into a folder of books. Books it already downloaded stay where they are. Developer settings → "Turn off KOReader's News downloader" lets it load again.
- **Home: Settings in the dock.** A cog the size of the newspaper key sits at the other end of the dock, behind the same bold divider, and stays there in folders too. It swaps ends when the newspaper key is set to the right. The cog is gone from the top status bar; Settings → Home → Status bar can add it back there.
- **Guides are hands-on tutorials.** Each step names a gesture on the real control, outlined, with a ring (tap), two rings (hold) or an arrow (swipe): tap a tab, hold a tab, hold a book, tap the newspaper, swipe down for your reading summary, tap the cog; in a book, the toolbar, Quick Settings, holding a word and the newspaper. Do it and the real thing happens; the guide comes back when you close it. Another gesture gets a nudge; Skip step goes on without it. Settings → System → Guides.
- **Keyboard: KOReader's own, in ShelfTechUI's look.** ShelfTechUI's separate keyboard is gone. KOReader's keyboard now has white rounded keys with a black outline on a white board, a little apart, and a pressed key turns black within its rounded shape, all in black and white so the e-ink panel's fast mode draws it as it is. Its own flashes stay, so no ghost keyboard is left behind. Developer settings → ShelfTechUI keyboard turns the look off.
- **News: the News shelf on home is optional.** Home no longer gets a NEWS shelf by itself, and the one earlier versions added is taken away once. Settings → Home → News → "News shelf on home" adds it back (after For you) or removes it; the News page in the start menu has every article either way. The guides skip the News shelf when there isn't one, and the News guide now covers pinning and refreshing.
- **News: whole articles only.** An article is downloaded only when its page (or its feed) gives the whole story. A teaser, a video's caption or a "read more" line no longer becomes a one-line book: the item stays in the feed marked **Headline Only**. One-line books already downloaded are removed once (pinned ones stay), and their items marked the same way.
- **News: Slaw, the whole magazine.** The Slaw preset now follows Slaw's main feed, every column and article with its full text, instead of only Summaries Sunday's Supreme Court posts.
- **News: Headline Only in the quote sheet.** Tapping a Headline Only item (a Supreme One-Liners post, say) opens the sheet the quote of the day used: its title, what text there is (each decision on its own line), the source and date, and Pin. It opens over the News page, with everything behind it grayed out, and closing it brings you back to the page. It opens at once, with nothing fetched again. The News page also stays open while an article is being fetched, and closes only when the article opens.
- **News: an article's own end card.** Finishing an article (or opening its book status) shows its title, source and date, **Delete** (the article and its book gone, even if pinned: you asked) and **Pin / Unpin**, with **Home** under them in the article (the article kept). Delete and Home both land on ShelfTechUI's home; Delete waits until the article is really closed before removing it. No stars, review or what's next.
- **News: the feed and your downloads, apart.**
  - **Refresh** replaces a feed with exactly what it lists now. Items it no longer lists go from it unless you've pinned them (a pinned item stays, to download whenever you like). Refresh never touches downloaded articles.
  - **Pinned items stay at the top** of the feed, newest first. Below them, unread items come newest first, and read ones (finished, or opened and not still being read) go to the bottom, grayed out, Headline Only tag included. A pinned item that's been read stays on top, grayed.
  - **⟳ asks first**: "This will delete the current feed. If you don't want to lose the current feed items, pin them before refreshing to read later." It refreshes the feed you're looking at (or all of them, on All).
  - **Refresh is manual.** ☰ (and Settings → News) has "Refresh … by itself" for each feed: those are refreshed when the News page opens, as often as "How often" says. Feeds are off by default.
  - **Auto-delete** ("Delete downloads after…") deletes only downloaded articles older than its setting, pinned ones kept. The feed isn't touched: an article still in it can be downloaded again. It no longer kept feeds from showing what they list, which had left TheCourt and Slaw empty; what it had kept out comes back on the next refresh.
- **News: feeds are fetched side by side.** Each feed is fetched in its own background job, side by side, instead of all in one that a big feed (a whole news site's) could run out of time on, leaving nothing new and no word why. A feed that can't be checked is named next to "checked": "aljazeera.com couldn't check (timed out)".
- **Fixed: KOReader closing** when you chose Close book on the end-of-book card. A book opened from the News page had nothing underneath it, so KOReader quit; Close book now goes to ShelfTechUI's home, the way the toolbar's close does (not KOReader's file browser). One-line articles brought the card up as soon as they opened.
- **News books are kept out of your library.** They're saved in KOReader's own folder; the News tab still shows them. Ones already downloaded move there once, with their reading position. An article whose book has gone is fetched again once.
- **KOReader's pop-ups in the theme**
  - Button dialogs (a book's actions and the like) take their spacing from Android: room inside the card, the title on the left, a gap before the actions, each action a full rounded button with a solid shadow.
  - Number and time pickers, radio lists, the text viewer, three-way confirmations, progress and QR windows as themed cards with the theme's buttons.
  - Every list's page counter is a chip.
  - Buttons on ShelfTechUI's own pop-ups (the shelf editor, the collection manager) follow the theme's corners; they were square in every theme.
- **Home:** an empty tab no longer shows a second row of tabs, and switching from it no longer leaves the top panel drawn twice.
- **Settings:** the tap settings from More → Behavior are in Gestures on home; "Newspaper key: Left/Right/Off" and "Covers contrast boost" are plain rows; "Closing book notification" (never shown) and six gesture switches for controls that no longer exist are gone. Developer settings' "System pop-ups" is now "System pop-ups and lists".
- **Downloading a book, in ShelfTechUI's look.** Every step is a sheet, like the quote and Headline Only, with what's behind it grayed out:
  - **Download?** shows the title, then the author, format, size and source on one line, with Download / Not now. A big file gets a note.
  - **Downloading** has a real progress bar that follows the file as it arrives ("25.6 of 61.0 MB"), or a sweeping bar with the amount so far when the size isn't known. **Stop** (or ×) asks first. It replaces "Tap to pause or cancel", which cancelled on any tap and couldn't pause.
  - **Downloaded** and **On your device** offer Read now. **Download failed** says why in a sentence, with Try again. The store's "Read it now?" uses the same sheet.
- **No more manga reader.** The bundled RakuYomi manga reader (about 1.9 MB, plus its 25 MB runtime downloaded on first use) and its downloader are gone, along with Manga in the store's ☰ and in Settings → Discover. Reading comics a page at a time from your own OPDS servers (Komga, Kavita) still works. Anything the manga reader saved stays in koreader/rakuyomi until you delete it.
- **Smaller:** unused Bookshelf files and functions removed; old ornament previews cleared from the cover cache. A sweep of the whole plugin also removed functions nothing called (two in Glimpse), a colour table and a cover-boost cache left behind by removed features, and unused imports in a dozen files.

# v1.46.0 · 2026-12-21


- **Guides**: a short walkthrough over the screen itself, pointing at the real controls. Getting around (home: shelves and tabs, books, the start menu, news, settings), Reading (in a book: the toolbar, Quick Settings, selecting text) and News. Each asks once, Show me or Not now; Settings → System → Guides runs any of them again.
- **News, in the start menu**
  - The start menu opens on today's news from your sources (TheCourt.ca, Supreme Advocacy on Slaw, and any RSS or Atom feed you add). Tap a headline to read it as a book.
  - Every news book gets a newspaper front page as its cover, the headline as its headline.
  - Hold a headline for a slim ribbon: Pin (kept however the news is deleted) or Delete. Swipe left or right for more. Started articles carry a Resume ribbon; finished ones go grey, at the bottom.
  - A **News tab** on home keeps the articles you've opened, and your other shelves leave them out.
  - Settings → Home → News: how often to check for new items (each time, every 30 minutes up to once a day, or only with ⟳), and when old news deletes itself. ⟳ always gets the feed as it is now. Delete all lets headlines come back on the next check.
- **Wrapped** is a button at the foot of the start menu: the year's from 1 December, last month's recap the rest of the year.
- **Home**
  - The tabs sit in a floating dock at the foot, the newspaper key at its end. In a folder, back and forward keys, with the trail written above.
  - Cover progress on the top panel: a pale circle closing in, or a jigsaw that fills in piece by piece (Settings → Home → Top panel), the percentage small in the corner.
  - The settings cog always on home's bar; friends behind your picture in the start menu.
- **ShelfTechUI's own keyboard**: every key drawn and touched as one board, pressed in its own rounded shape, with its own accent pop-up; KOReader's layouts, languages and globe key as before. Its switch is in Developer settings. Fixed: the keyboard sometimes didn't appear on e-ink (its refresh went to the top of the screen).
- **Delete** in a book card's ⋯ menu, and on the first page of the selection menu.
- **Settings regrouped**: Connect is now Discover (store, Hardcover, recommendations); Wi-Fi and Transfer moved to Device; long sections gathered into submenus (News, Library, Gestures on home, Keyboard, Time and date, Battery and sleep, Updates…).
- **Sleep screen**: the quote alone.
- **Kindle extras (beta)**: an optional KUAL extension for boot, USB and power-off screens, from Settings → System → Updates on a Kindle. Read the warning first.
- **Smaller things**: dead code pruned.

# v1.45.0 · 2026-12-18


- **X-Ray maps**
  - Places on an offline world map: Show on the map from a place, the Places tab and the dictionary pop-up. It uses Whereabouts' map pack if you have it, or offers its own download (61 MB). Spoiler-free X-Ray hides what you haven't reached.
  - The book's own maps (from Glimpse, or any picture of the book) and fan-wiki interactive maps, beside the world: pin places by hand, or let the wiki's markers find them.
- **Kindle status bars** in a book, in place of KOReader's footer: the author and the book in turn at the top left, the time in the middle, the chapter at the right; time left, page or nothing at the bottom, the percent at the right. Settings → Reading → Kindle status bars (off while Bookends is installed).
- **Start menu**
  - Hold a plugin to move it (a d-pad, with its place number to type) or to change its icon.
  - A sort key beside the eye: your order, A–Z, newest, most used or recently used.
  - No ×: the start button shows the drawer open or shut.
  - The icons have no border.
- **Opening a book**: the title, author and one of your highlights from it while it loads, in place of "Opening file".
- **Restarting or quitting**: as KOReader closes, a short terminal sequence says whether it's restarting, quitting or handing the drive to a computer, and stays up until what comes next draws (Settings → KOReader screens).
- **USB drive (Kindle)**: Settings → Device → Plugged into a computer: ask, USB drive without asking, or nothing. A wall charger only charges.
- **Smaller things**: the timing log no longer counts background work as stalls; a few unused requires pruned.

# v1.44.0 · 2026-12-11


- **A new look**
  - Three themes: Modern (black outlines), Retro (a terminal, cassette-futurism) and Tome (double rules, hatching, a gothic display face). Fantasy, Sci-fi, Rustic, wallpapers, frost and theme packs are gone.
  - Home shows covers or a list. Spines, ornaments and face-out are gone, and the open-book chip is rounded in every theme.
  - One navigation row on every screen: home at the top left, the breadcrumb beside it.
  - Settings regrouped; the Insights goal is set by a tap; one Insights screen.
  - Paper texture (Settings → Look): a scatter of grey dots on the white, with Density and Contrast sliders.
- **Start menu as a launcher**: an eye key shows all plugins or only downloaded ones (and remembers it), your Hardcover picture opens its own settings page, settings and power are small keys, and the quote has no border. The micromodules are removed.
- **One book card everywhere** (home, store, Hardcover): the description under the title as the hero, the author a link, ♥ and "+n" beside the title, the format in the corner, download or read at the foot.
  - On home's card: Select is a check circle in the corner; Reading, On hold and Finished sit beside the Read key.
  - Edit, Cover, Highlights and tags, Details from Hardcover and its edition list are the same card.
- **Reader**
  - The reader menu is redesigned: the book's card at the foot, nav row on top, readable italic subtext, and no overlap with long chapter names.
  - Contents, Notebook, Pages, X-Ray and Glimpse are separate screens in the new look, led by the book's cover; the swipe-up text sheet is a card with word tabs (every word fits).
  - The finished-book card fits its buttons.
- **Monthly Recap**: Wrapped for last month, from home's calendar key for the first ten days of each month (Settings → Reading to turn it off or open it any time).
- **Smaller things**: the dictionary takes the theme; the word card in the pull-down is a third shorter and a tap anywhere on it looks the word up; "Couldn't connect to Wi-Fi" is no longer shown (Settings → Connect → Hide Wi-Fi progress messages).

# v1.43.0 · 2026-12-08


- **Calibre in Transfer**: calibre is Transfer's other way in.
  - The card's Calibre row connects to calibre (its "Connect to wireless device"), and counts the books that arrive.
  - Once calibre's been found, it connects on its own, quietly, when Transfer comes on and when the device wakes on Wi-Fi (only if that computer answers: no "searching" or "can't connect"). Transfer's settings: Calibre on its own.
  - ⋯ on the row: the server (automatic, the one found last, or an address), the password, where books land, and KOReader's other calibre settings.
  - The QR square is smaller, to make room.
- KOReader's "Error connecting to the network" (it stayed until tapped, every time the device woke away from known Wi-Fi) is now a note that goes by itself.
