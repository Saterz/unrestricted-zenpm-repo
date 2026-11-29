# v0.1.3-beta · 2026-11-02

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

New since 0.1.2-beta:

* **Dragon Go Server: open games.** A **+** button on the game list shows the games waiting for a player, sorted by rank then name (changeable), each with its board size and time, e.g. `Mac - 6k (+5%) -- 19x19 | J: 30d + 1d`. Open a game's details to join it.
* **Dragon Go Server: Chat.** Type a message with the on-screen keyboard, with earlier comments shown above it. Send it with your next move or as a private message.
* **OGS: Replay.** Watch the moves again from the beginning, or the last 20 or 10 moves, with Pause/Play, Back, Next and Live. Available on watched and finished games, and under **More** while you play. Nothing is sent to the server.
* **OGS: Save game.** Saves a watched or played game to Saved games, so you can play out variations later.
* **OGS: Keep awake** (Settings > Keep awake, on by default). The reader stays awake while a live game is open, so Wi-Fi is not lost; it sleeps as usual afterwards.
* Smaller headers on the tile pages, matching the other screens.
* Sign-ins, settings and saved data now live in a hidden folder on the reader, so they no longer show up in the book list.

License: AGPL-3.0.

# v0.1.2-beta · 2026-10-26

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

New since 0.1.1-beta:

* **Board coordinates setting** (Settings > Board coordinates, on by default): the letters and numbers along the edges of every game board (OGS, Dragon Go Server, play, recording, review). Off gives the board a little more room. Go books are not affected.
* **KOReader menu:** whatever you choose from the GOReader menu entry, including settings, ends on the GOReader tiles, so the menu does not have to be opened again. A new "GOReader home screen" entry opens the tiles directly.
* **Go books:** the list is kept between visits and opens instantly. A **Scan** button searches the library when you want it (the very first visit still scans once). Book tiles have no frame, smaller captions, and the covers stand out.
* Small fix: the slow-draw log line could fail on fractions of a millisecond.

License: AGPL-3.0.

# v0.1.1-beta · 2026-10-26

Beta release. Copy the `goreader.koplugin` folder from the zip into `koreader/plugins/` and restart KOReader.

New since 0.1.0-beta:

* **Tiled home screen** (4x4) with second-level screens: Play (SGF editor, vs Player, vs Computer), OGS (Play, Watch, Chat) and Settings.
* **Play the computer** (GNU Go) and **SGF editor / vs Player** recording and face-to-face play.
* **Play on OGS** with your own account: find a game, play with a CONFIRM MOVE step, pass, resign, undo, count, and one-tap quick messages.
* **Settings:** Wi-Fi networks, screen refresh (changed area only, full refresh every N moves), board coordinates on/off, button pause, quick messages (create, edit, delete), optional features.
* **Optional features** (off until switched on): Dragon Go Server and the Joseki dictionary (experimental beta).
* **Go books:** found anywhere in the library, shown as a grid of covers with name and size; originals are prepared on first open.
* **Saved games** as a thumbnail page; Dragon Go Server games are saved once and downloaded again only when the move changes.
* Many fixes from testing on a Kobo Forma.

License: AGPL-3.0.

# v0.1.0-beta · 2026-10-25

Beta release. Copy the goreader.koplugin folder from the zip into koreader/plugins/ and restart KOReader. See the README.
