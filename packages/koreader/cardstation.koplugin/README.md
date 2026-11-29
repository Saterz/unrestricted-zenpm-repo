# Card Station

Card games for KOReader. Solitaire on your own, and real two-player games on a
single device — you pass it back and forth, and a full-screen curtain makes
sure nobody sees the other hand.

Built for e-ink: no animation, no dragging, tap to select and tap to place.
Every game saves after every move, because Kindles sleep without asking.

**Tools → ♤♡ Card Station ♧♢**

---

## Games

### On your own

| Game | |
|---|---|
| **FreeCell** | Every card face up from the deal. No luck, no hidden cards — almost every deal is winnable and losing is your own fault. Supermoves supported. |
| **Briscola (vs computer)** | Italy's most played card game. Three cards in hand, one trump suit, and you never have to follow suit. |
| **Scopa (vs computer)** | Capture from the table by matching or by adding up. Four points a deal, plus one every time you clear the table. |

### Two players, one Kindle

| Game | |
|---|---|
| **Briscola** | The two-player form is the standard one, not a cut-down version of something bigger. |
| **Scopa** | Same deck, more arithmetic, more decisions. |
| **War** | No decisions whatsoever. Included because it is the fastest way to teach someone how the app works. |

More solitaires are coming: Klondike, Pyramid, TriPeaks, Golf, Yukon and
Spider.

---

## The two-player part

Most good two-player card games have hidden hands, which is awkward on one
screen. Card Station handles it with a **curtain**: between turns the screen
clears completely and asks you to pass the device over.

The curtain forces a full e-ink refresh, and that black flash is not
decoration — it is the erase. A partial refresh leaves a legible ghost of the
previous screen, which on a reading app is cosmetic and here would mean one
player seeing the other's hand through the curtain.

It also will not clear on a stray touch. Only the large button at the bottom
dismisses it, so it survives being handed across a table.

Two consequences worth knowing:

- **There is no Undo in a game that hides cards.** Undoing after your opponent
  has answered would let you take a card back having seen what it ran into.
  That is not an undo.
- **Cards are confirmed before they are played.** Tap a card, then Play or
  Cancel. It costs one tap on the only decision you make that turn, and it is
  the remedy for a mis-tap that Undo would otherwise have been.

---

## Install

**Requires KOReader.** Tested on a Kindle Paperwhite 11 running KOReader
v2025.10. Pure Lua with no compiled code, so it should run wherever KOReader
does.

### From a plugin store

Search for it in [AppStore](https://github.com/omer-faruq/appstore.koplugin)
or [Storefront](https://github.com/ultimatejimmy/storefront.koplugin) on the
device.

### By hand

1. Download `cardstation.koplugin.zip` from
   [Releases](https://github.com/alfajrd/cardstation.koplugin/releases).
2. Unzip it into KOReader's plugins directory:
   `/mnt/us/koreader/plugins/` on a Kindle, `.adds/koreader/plugins/` on a
   Kobo.
3. You should end up with `koreader/plugins/cardstation.koplugin/main.lua`.
4. Restart KOReader. The entry is under **Tools**.

If it does not appear, check `koreader/crash.log` — a plugin that throws while
loading is dropped from the menu with nothing on screen to say so.

Saved games and statistics live in `koreader/settings/cardstation.lua`, outside
the plugin folder, so upgrading never loses a game in progress.

---

## Playing

**Tap a card, then tap where it goes.** Tap empty space to change your mind. An
illegal move is simply unselectable — nothing is ever refused with a dialog,
because a dialog on e-ink costs a full refresh to open and another to close.

| | |
|---|---|
| **Hint** | A nudge, not a solver. Prefers sending a card home, then anything that frees a column. Absent in games with hidden hands, where there is nothing honest for it to say. |
| **Undo** | Up to 40 moves, in games where it is sound. |
| **☰** | Rules, restart the same deal, a new deal, and the running-score toggle where a game has one. |
| **Redraw** (top left) | Forces a full e-ink refresh. The automatic one every eight moves is a guess; you can see the screen and it cannot. |

**Restart replays the identical shuffle.** A deal you lost is worth another
attempt, and without a fixed seed "restart" would quietly hand you a different
puzzle.

---

## For developers

A game is a module in `games/` that exports pure functions — plain tables in,
plain tables out, no KOReader and no screen. `scene(state, viewer)` is the only
one that knows a display exists, and even that returns a description rather
than drawing anything.

That constraint is the whole architecture. It means the rules of every game are
tested headlessly on a build machine:

```
python tools/check_lua.py
```

which compiles every file under a real LuaJIT 2.1 (the interpreter KOReader
runs), runs the suite in `tests/`, and checks for a handful of constructs that
compile fine and fail at runtime. Needs `pip install lupa`.

The tests are not decoration. They pin the things that are wrong silently:
that Briscola's Three beats its King while being worth fewer points; that
Scopa's tied category scores for nobody; that a computer opponent gives the
same answer when the human's hand is changed behind its back.

Build a release with `python tools/make_release.py`.

---

## Licence

MIT — see [LICENSE](LICENSE).

Card rendering and the Klondike engine are adapted from
[solitaire.koplugin](https://github.com/Lalocaballero/solitaire.koplugin)
(MIT, © 2024 Lalocaballero). Its two best decisions are kept: BMP suit glyphs
rather than the `U+1F0A0` block that no e-reader font carries, and red suits
drawn in dark grey rather than black, which is legible on 16-level greyscale.
Full attribution in [THIRD-PARTY.md](THIRD-PARTY.md).

No card imagery, font or sound is bundled — cards are drawn at runtime from
text glyphs, which is why this is measured in kilobytes.
