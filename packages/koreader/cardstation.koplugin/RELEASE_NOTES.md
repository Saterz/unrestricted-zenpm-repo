# v1.0.0 · 2026-08-27

First public release.

Card games for KOReader — solitaire on your own, and real two-player games on a single device.

## Install

Unzip **`cardstation.koplugin.zip`** into KOReader's plugins directory (`/mnt/us/koreader/plugins/` on a Kindle, `.adds/koreader/plugins/` on a Kobo), so you end up with `koreader/plugins/cardstation.koplugin/main.lua`. Restart KOReader.

**Tools → ♤♡ Card Station ♧♢**

## Games

**On your own** — FreeCell, Briscola (vs computer), Scopa (vs computer)

**Two players, one Kindle** — Briscola, Scopa, War

Klondike, Pyramid, TriPeaks, Golf, Yukon and Spider are on the way.

## The two-player part

Most good two-player card games have hidden hands, which is awkward on one screen. Between turns a **curtain** clears the screen completely and asks you to pass the device over.

The curtain forces a full e-ink refresh, and that black flash is not decoration — it is the erase. A partial refresh leaves a legible ghost of the previous screen, which here would mean one player seeing the other's hand through the curtain. It also will not clear on a stray touch: only the large button at the bottom dismisses it, so it survives being handed across a table.

Two consequences that surprise people until they are explained:

- **No Undo in a game that hides cards.** Undoing after your opponent has answered would let you take a card back having seen what it ran into. That is not an undo.
- **Cards are confirmed before they are played.** Tap a card, then Play or Cancel — the remedy for a mis-tap that Undo would otherwise have been.

## Built for e-ink

No animation and no dragging: tap to select, tap to place. An illegal move is simply unselectable, because a dialog costs a full refresh to open and another to close. Card backs are a dot lattice rather than a solid fill, which is the most expensive thing you can put on this panel. There is a **Redraw** button, because the automatic refresh every eight moves is a guess and you can see the screen.

Every game saves after every move — Kindles sleep without asking.

## Requires

KOReader. Tested on a Kindle Paperwhite 11 running v2025.10. Pure Lua, no compiled code, so it should run wherever KOReader does.

## Verifying this download

The zip is built reproducibly — fixed timestamps, fixed permissions, sorted entries — so `python tools/make_release.py` from this tag gives a byte-identical file:

```
6cd2166779f995e51dba7d54e91b6ced09d5a1273b04ebc4d4d0e95f168f1cc3  cardstation.koplugin.zip
```

## Licence

MIT. Card rendering is adapted from [solitaire.koplugin](https://github.com/Lalocaballero/solitaire.koplugin) (MIT, © 2024 Lalocaballero) — see THIRD-PARTY.md. No card imagery, font or sound is bundled; cards are drawn from text glyphs, which is why this is 68 KB.
