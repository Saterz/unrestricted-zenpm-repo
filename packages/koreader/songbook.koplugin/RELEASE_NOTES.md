# v1.3.2 · 2026-11-21


- Jam session: a Kindle no longer freezes when it is due to sleep while
  sharing. Sharing and following no longer keep the reader awake; when it
  goes to sleep they pause and start again a few seconds after it wakes.
  While a song autoscrolls the reader still stays awake.
- *Settings → Diagnostic log*: for finding problems, writes what the songbook
  does, the reader's sleep and wake-up events and every 15 seconds its state
  to `koreader/songbook/diag.log`. Off by default.

# v1.3.1 · 2026-11-21


- KOReader no longer crashes when it quits or restarts (an update through
  ZenPM, for example) while the jam session shares, follows or searches.

# v1.3.0 · 2026-11-21


Songs
- Chords stay over their syllables in any font: each chord and its syllable
  are one block instead of a monospace chord line, which drifted with
  KOReader's synthetic bold. Songs use the reader's font and long lines wrap
  between words, so the *Line width* setting is gone.
- Chord grids (`{start_of_grid}`, ChordPro's way to write the rhythm of an
  instrumental part) are a table: one cell per beat, `.` for a beat the chord
  goes on, bar lines, `~` for two chords on one beat; transposed like the rest.
- More than one space between chords keeps its width, so chords without words
  (`[Am]    [G]`) can be spaced.
- With chords hidden, lines of chords alone leave no empty lines.
- A song stays where it was scrolled to when it is transposed or its options
  change.
- Copied `.chopro` files open.

Autoscroll
- The step can be as small as 1/32 of the screen, and in continuous scroll
  mode autoscroll moves without the e-ink flash.
- It doesn't move the song under an open menu (the song flickered); it
  catches up when the menu closes. A transposition doesn't stop it.
- The reader doesn't suspend by itself while it autoscrolls, shares or
  follows; on a Kindle with its framework the Kindle doesn't sleep either.

Jam session
- The guests' pages scroll along with the host's autoscroll, evenly and to the
  last line. Scrolling by hand pauses it on that phone; the ⇣ button resumes
  it or turns it off.
- A reader that follows another one scrolls along with its autoscroll
  (*Scroll with the followed songbook*, on by default).
- Following no longer freezes the reader when the other songbook stops
  answering.

Collections and lists
- Collections can list their songs in the order they were added: ☰ → *Sort
  by order added*; played songs saved as a collection keep the order they
  were played in.
- Lists stay on their page when they change.
- Removing a repository with its songs is much faster; a web page (a Wi-Fi
  login) is no longer saved as a song; the same repository can't be added
  twice.

Betas (1.3.0-beta.1 to beta.14) came before this release, for ZenPM's Beta
updates.

# v1.2.0 · 2026-11-08


- Chords are shown in the chosen notation also without transposing: Czech
  H, B, Ami or English B, Bb, Am. A song tells its own notation with
  `{meta: notation en}` (or `cz`); without it, it is read in the chosen one.

# v1.1.0 · 2026-11-08


- My songs, Favorites and collections: ☰ → *Add to playlist* puts the listed
  songs (after a search, those found) into Up next.
