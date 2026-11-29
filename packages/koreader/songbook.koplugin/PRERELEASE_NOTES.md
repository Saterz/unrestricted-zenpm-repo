# v1.3.3-beta.3 · 2026-11-29


- *Browse online* in the Songbook menu is greyed out without a network
  connection (*not connected*), instead of blocking the reader for a while.

# v1.3.3-beta.2 · 2026-11-23


- With chords hidden, tabs (`{start_of_tab}`) are hidden too, instead of
  leaving their label.
- Following: after the reader wakes up, polls that fail while the Wi-Fi comes
  back no longer stop following.
- While the reader scrolls with the followed songbook, the *autoscroll faster /
  slower* gestures say that the other songbook sets the speed, instead of
  changing it for a moment.
- *Edit URL* of a repository refuses the address of another added repository.
- Browsing a jam session's songbook no longer rewrites the settings each time.
- The diagnostic log's description says it writes the state every 15 seconds.

# v1.3.3-beta.1 · 2026-11-22


- Songs always open with their own style, also where KOReader has
  *Embedded style* off by default (Android), so chords stay above the words.

# v1.3.2-beta.2 · 2026-11-21


- Jam session: sharing and following no longer keep the reader awake. When it
  goes to sleep they pause (a Kindle could freeze when it was due to sleep
  while sharing) and start again a few seconds after it wakes.
- The diagnostic log also writes the reader's sleep and wake-up events, slow
  steps of the jam session, and its state every 15 seconds.

# v1.3.2-beta.1 · 2026-11-21


- *Settings → Diagnostic log*: for finding problems (a reader that froze),
  writes what the songbook does and every minute its state to
  `koreader/songbook/diag.log`. Off by default.
