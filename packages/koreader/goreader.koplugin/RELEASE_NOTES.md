# v0.2.8-beta · 2026-12-24

> **BETA WARNING.** Beta software: tested on a Kobo Elipsa 2E and, by desk tests, the Forma. Back up your saved games before updating. It changes how KOReader opens Go books; if a book misbehaves, turn it off in GOReader > Settings > More > Use GOReader for all Go Books and tell me.

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

**Dragon Go Server**

* Messages: a bar above your games when there is something new; read, reply, accept or decline, mark as read and delete. Board diagrams in messages are drawn.
* Its own corner menu (Kobo Elipsa 2E): Mail, Past games (view, or save to KIFU) and Add game.

**OGS** (Kobo Elipsa 2E)

* The OGS tile opens your running games as boards, with Find a game, Watch, Chat, Past games and Sign in or out in the corner menu.

**Elsewhere**

* A Wi-Fi switch at the top of the Dragon Go Server and OGS pages (Kobo Elipsa 2E). Home on those pages leaves for KOReader's main page.
* Connection test now reports on the network and keeps the report in `.goreader/network-report.txt`.
* The Go book corner is GOReader's menu icon.
* Saved games review on the Elipsa: the board uses the full width.
* Forma: the Elipsa's design can be chosen with `"device.layout": "large"` in `.goreader/settings.json`.

**Not yet confirmed**

* Tested with desk tests. The message actions, past games, the OGS page and the network report have not been confirmed against the live servers or a live network.
* On our Elipsa 2E, name lookups sometimes fail after Wi-Fi comes up; restarting KOReader has helped. If it happens to you, run Settings > More > Connection test.

License: AGPL-3.0.

# v0.2.7.1-beta · 2026-12-23

> **BETA WARNING.** Beta software: tested on a Kobo Elipsa 2E and, by desk tests, the Forma. Back up your saved games before updating. It changes how KOReader opens Go books; if a book misbehaves, turn it off in GOReader > Settings > More > Use GOReader for all Go Books and tell me.

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

A bug fix on 0.2.7-beta.

**Dragon Go Server**

* **Fixed: DGS came back over other pages.** After opening DGS, going on to Go books or another page could bring the DGS page back a few seconds later, more than once, and leaving did not seem to work. Leaving DGS now cancels whatever it was still doing.
* Back, Home and the menu work while your games are being checked (the games are checked one at a time).
* When the network drops, the other games are shown from the saved copies instead of each download failing in turn.

Tested with desk tests, and the DGS fix on a Kobo Elipsa 2E.

License: AGPL-3.0.

# v0.2.7-beta · 2026-12-21

> **BETA WARNING.** Beta software: tested on a Kobo Elipsa 2E and, by desk tests, the Forma. Back up your saved games before updating. It changes how KOReader opens Go books; if a book misbehaves, turn it off in GOReader > Settings > Use GOReader for all Go Books and tell me.

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

New since 0.2.6-beta. Almost all of this is for the Kobo Elipsa 2E; the Forma's screens are as they were (Forma: the setting fix and the Go book changes only).

**Go books**

* **Use GOReader for all Go Books** (Settings; it was "Open Go books here"): the setting now works (it had been missing from the settings list, so the redirect never switched on). Turning it on says that each book is checked once for Go diagrams, and a Go book gets a prepared copy on first open.
* **Go book corner** (Elipsa): a small open book with a Go diagram in a corner of every page of a prepared Go book open in GOReader. A tap opens GOReader's menu over the page. Settings > Go book corner picks the corner (top right to begin with) or turns it off.
* **Exit book:** the menu that the corner opens over a page has a last tile, Exit book: it closes the book and comes back to KOReader's own main page.
* **Board-side moves** (Elipsa): light grey chevrons at the sides of the board of a Go book's replay diagram; a tap steps one move. Settings > Game play > Board-side moves turns them off.
* **Fixed: diagrams with no stones.** In some books (Attacking and Defending Moyos, chapter 2) a diagram that carries marks of its own, such as a triangle, lost all its stones, as did the diagrams after it. They are drawn properly now, and a Go book prepared by an earlier GOReader is prepared again the next time it is opened (from the file browser, ZenOS, the history or the Go books list), when its original is still in the library.
* A progress bar shows while a Go book is being prepared.
* **Full-board diagrams redraw cleanly** on the Elipsa (a better refresh while stepping, with a flash every 10th step; Settings > Game play > Screen refresh).
* The visible `GOReader/Go books` folder is gone; prepared copies stay in a hidden folder.

**KIFU (Saved games, Elipsa)**

* **A new screen** for a saved game, an analysed game and a Dragon Go Server replay: one top bar (players, ranks, stones taken; the player to move in a black box), the board, a panel and one row of buttons.
* **TREE | COMMENT | ANALYSIS** panels. The tree is the Try moves style (numbered stones, pinch to zoom, two fingers to drag). Comment mode has note, label and all-commentary buttons; a tap on the commentary opens the note box, one finger scrolls it, two fingers open all commentary. Analysis shows the lead graph; blunders are marked **X** and mistakes **!** on the board and in the tree; suggested plays are lettered squares, not stones.
* **Play** replays the game from where you are, a move every 1.5 seconds; any tap stops it.
* **Play it out:** a tap on an empty point of the board asks "Log variations and play it out?"; Yes plays that move as the start of a line (also MORE > Play it out). The lines are kept in the game's file.
* Chevrons at the board's sides step one move (Settings > Game play > Board-side moves).
* The tile and titles say **KIFU**, with a close-up of a numbered game as its picture. Running Dragon Go Server games no longer show in KIFU.

**Dragon Go Server (Elipsa)**

* **Works offline:** it opens at once from the kept list ("DGS · offline · N to move") and then offers to connect. The first time ever it explains that the games have to be loaded.
* A **DGS** tag on every Dragon Go Server game kept in KIFU.
* Home and the menu switcher no longer bring back DGS after you have left it.

**Play it out in a game waiting on the opponent:** the thought bubble says "Play out"; the Pass and More buttons sit in the corner with an X to leave.

**Settings (Elipsa):** Game play (Board coordinates, Board-side moves, Keep awake, Quick messages, Screen refresh, Button pause), More (ZenOS widget, Forget sign-ins, Connection test, Use GOReader for all Go Books, Receive games), then Wi-Fi, Optional features and Go book corner. Receive games has left the home header. The menu icon at the top right of every page is a small board; Go Notes has a bowl of stones and the same top bar as the other pages.

Tested with desk tests and, on a device, only on a Kobo Elipsa 2E.

License: AGPL-3.0.

# v0.2.6-beta · 2026-12-19

> **BETA WARNING.** Beta software: tested on a Kobo Elipsa 2E and, by desk tests, the Forma. Back up your saved games before updating. It changes how KOReader opens Go books; if a book misbehaves, turn it off in GOReader > Settings > Open Go books here and tell me.

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

New since 0.2.5-beta. Most of this is for the Kobo Elipsa 2E; the Forma's screens are as they were.

**Go books**

* **Go books open in GOReader from anywhere:** the file browser, ZenOS and the history. An interactive Go book is prepared the first time (a copy is written; your original is never changed) and opens with its live diagrams. Other books, and anything opened with "Open with", open as before. Settings > Open Go books here turns this off.
* **No Go books folder to fill:** GOReader no longer creates `GOReader/Go books`. Open a book from anywhere and it is found and prepared; prepared copies stay in a hidden folder. A book already in that folder is still found.

**Play it out**

* A game opens as the plain position. Lines you have tried wait behind a thought-bubble button in the bottom row, with the number of lines on it. You no longer need to tap a move first.
* In Try moves, branches you have not stepped into are shown as a letter, not a grey stone.
* A move you have tapped but not confirmed now shows the stones it would capture already off the board (Dragon Go Server and OGS).
* Captures, suicide and ko are checked in Try moves, Play against the computer and Play against a person.

Tested with desk tests and, on a device, only on a Kobo Elipsa 2E.

License: AGPL-3.0.

# v0.2.5-beta · 2026-12-16

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

New since 0.2.4-beta. Most of this is for the Kobo Elipsa 2E; the Forma's screens are as they were.

**Saved games**

* **Tags.** Mark games as commented, pro, or with tags of your own. Each tag has a picture on the game's board, along with marks for an AI review and for lines you have played out.
* **Filter** by tag from the funnel icon, and sort by player, AI review, played out or a tag.
* **Press and hold** a game for its board, its details and its tags.
* **Delete several games at once:** tap the garbage can, tick the games, confirm.
* **Copies** of the same game are found, and can be merged into one (comments, variations and tags kept) or deleted.

**Go books**

* Upright covers with the title below.
* Press and hold a book for its details (including how many interactive diagrams it has), tags, delete, and editing the title and author shown.

**Try moves**

* A bigger button back to the game's position, and a box for each line under CHOOSE:.
* The variation trees zoom with a pinch and move with a two-finger drag.
* **Play out works while you wait for your opponent**, to think ahead.
* Played-out lines are now always saved in the game's file. The Auto-save variations setting is gone.
* After the last SUBMIT & NEXT GAME you come back to the list of games in progress.

**General**

* The menu icon at the top right opens the home tiles.
* Icon and text sizes retuned for the Elipsa 2E.

Tested with desk tests and, on a device, only on a Kobo Elipsa 2E.

License: AGPL-3.0.
