# Simple Flashcards for KOReader

Simple flashcards on your e-reader: make cards from any highlight, learn texts by heart
with gaps that grow as you learn, review with a flip and a swipe. Offline, any language.

<p>
  <img src="screenshots/card-front.png" width="190" alt="A verse card with gaps">
  <img src="screenshots/card-back.png" width="190" alt="The answer, recalled words in bold">
  <img src="screenshots/my-cards.png" width="190" alt="My cards">
  <img src="screenshots/statistics.png" width="190" alt="Statistics">
</p>

- **Add:** select text in any book → **Add to flashcards**. You get a card with a front
  (the question; the book and chapter to start with) and a back (what you selected).
- **Review:** Menu → Tools → Simple Flashcards, or a gesture (Gesture manager → General →
  *Simple Flashcards: review*).
  - Some words of the back are hidden on the front; more are hidden as you learn it.
    Tap a gap for its first letter, tap again for the word.
  - Tap the card to flip it, then swipe: ← Again · ↓ Hard · → Good · ↑ Easy.
  - Hold a card to edit it, turn its gaps off (a plain question/answer card), start
    it over or delete it.
- **Practice:** all the cards (or one deck) in random order, Again or Got it, when you
  want to test yourself beyond today's review. Nothing is saved: when cards come back
  and your streak stay as they are. On the finished screen, in My cards when nothing is
  due, or in the menu.
- **My cards**, a page of its own: the search box and **Review** (or **Practice**) at the top, the view
  (List, Expanded) and the deck as chips, every card newest first. Tap one
  to edit it.
- **Reverse cards:** in a card's menu (hold it), **Add reverse card** makes a second card
  with the sides swapped: for a verse card, the words first and the reference to recall.
- **New cards per day** (menu): for all decks, and for any deck its own number.
- **Statistics** (menu): cards by stage, what is due in the coming days, reviews in the
  last 7 and 30 days, how many you remembered, your streak, and each deck.
- The [FSRS](https://github.com/open-spaced-repetition/py-fsrs) algorithm decides when
  a card comes back. New cards per day can be set in the menu.


## Install

Download `simpleflashcards.koplugin.zip` from the [Releases](https://github.com/JebinMatthew25/simpleflashcards.koplugin/releases),
unzip it into `koreader/plugins/` (so you get `koreader/plugins/simpleflashcards.koplugin/`; keep that folder name, other plugins find it by it), and restart
KOReader. It works on any device KOReader runs on (Kindle, Kobo, Android, …).

Updates: with the [AppStore](https://github.com/omer-faruq/appstore.koplugin) plugin,
which finds this plugin on GitHub and offers each new release.

## Data

`koreader/settings/simpleflashcards/`:
- `decks/<deck>.lua`: one file per deck, with its cards and their progress;
- `stats.lua`: the days you studied (your streak) and settings.


## Cloud sync

Your cards and their progress can be synced between devices (a Kindle and a phone, say) through
KOReader's own cloud sync, the one Statistics uses: a WebDAV or Dropbox folder.

1. Add the service once in Cloud storage (Menu → Tools → Cloud storage → Add service).
2. In the Simple Flashcards menu, **Cloud sync** → choose the same folder on each device.
3. **Sync now**, or **Sync** (a SimpleUI quick action, or a gesture: “Sync my data”).

The folder is shared by Simple Flashcards, Bible Companion and Christian Songs, and
**Sync** syncs all three. Each keeps its own file there (`simpleflashcards.lua`). Changes are merged
item by item: the newer edit wins, and what you delete on one device goes on the others.

## For other plugins

Simple Flashcards is generic; another plugin can feed it cards (Bible Companion does):

```lua
-- add cards from anywhere
self.ui.simpleflashcards:addCards({ { deck = "French", front = "the house", back = "la maison", gaps = false } })

-- make the cards yourself when "Add to flashcards" is tapped in your kind of book:
-- return true when you handled it, false to let Flashcards make a plain card
function MyPlugin:flashcardFromSelection(pos0, pos1, add)
    add({ { deck = "...", front = "...", back = "...", source = { plugin = "myplugin", ... }, key = "..." } })
    return true
end

-- buttons in the menu of your cards (card.source.plugin == "myplugin");
-- call leave() when the button opens something else (it closes the review)
function MyPlugin:flashcardActions(card, leave)
    return { { text = "Open source", callback = function() leave(); ... end } }
end
```

A card spec: `deck`, `front`, `back`, `gaps` (default true), `small_numbers`, `source`
(anything, for you), `key` (the same key in a deck is not added twice).

## Tests

    luajit tests/run.lua
    python3 tests/fsrs_parity.py 5 800 > /tmp/h.json && luajit tests/fsrs_parity.lua /tmp/h.json

MIT licence; the scheduler is a port of py-fsrs (MIT), see LICENSE.
