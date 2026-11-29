# readaloud-v0.2.5 · 2026-09-08


The freeze, found and fixed.

- **Starting the stream deadlocked KOReader.** The stream player is launched
  with its input on a FIFO, which blocks until the feeder opens the other
  end, and the feeder was launched only after the player's launch returned;
  the launch itself waited on a pipe the blocked shell still held. The log
  from 0.2.4 showed the UI stopping at exactly that step while the fetch
  child carried on. Background jobs are now started with their standard
  streams detached before they run, so nothing can hold that pipe, and a
  test launches a job blocked on a FIFO to prove the caller returns at once.
  The same launch path is used for every player, so the per-utterance path
  can no longer stall the UI for the length of a clip either.

# readaloud-v0.2.4 · 2026-09-08


- **The fetch is traced end to end.** The log now records when each fetch
  child is spawned and finishes, and the child itself writes its progress
  (request sent, audio received, decoding, done) into the same file, with a
  heartbeat line every five seconds while anything is in flight. A freeze now
  leaves a trace of the exact step it happened in.

# readaloud-v0.2.3 · 2026-09-08


Chasing the freeze, with evidence this time.

- **A log that survives a power cycle.** Every line now goes straight to
  `koreader/readaloud.log` (the old log lived in settings that are only
  flushed later, so a freeze erased exactly the lines that mattered). *Audio →
  Log* shows the file.
- **The stream works on Kindle.** KOReader's cache sits on the FAT user
  partition, where a FIFO cannot be created, so the continuous stream never
  actually engaged there. Its FIFO and queue now live on /tmp, and queue
  entries are small job files naming the PCM to play, so nothing is copied or
  hard-linked.
- **The word walk is sliced.** crengine is asked for at most ~0.15 s of work
  per tick; a group accumulates over several ticks and is finalized when it
  reaches its size. Text between words is never requested across a paragraph
  boundary.

# readaloud-v0.2.2 · 2026-09-08


Fixes a freeze while "Fetching audio…" that needed a power cycle.

- The stream feeder paused with a fractional `sleep`, which busybox on Kindle
  can refuse, leaving the feeder spinning at full speed. It now uses `usleep`
  (with a whole-second fallback) and exits on its own when the player it feeds
  has gone.
- The word walk over crengine happens once per group, and the words it finds
  are reused for the marker timeline instead of walking again. Groups are
  built one per tick and capped at ~2000 bytes, so the UI never stalls for
  more than a fraction of a second.
- The log records how long each walk, timeline and stream start took.

# readaloud-v0.2.1 · 2026-09-08


Punctuation reaches the voice.

- **Real sentences.** KOReader's sentence-segment call only grabs punctuation
  around an existing selection; given a single point it returns nothing, so
  the plugin had been falling back to one word per "sentence", joined by
  spaces with the punctuation dropped, and capping each request at forty
  words. Sentences are now built from crengine's word navigation, keeping the
  text between words, so full stops, question marks, quotes and paragraph
  breaks all reach the voice, and requests carry the intended three minutes
  of text. Headings and unpunctuated paragraphs get a full stop so the voice
  pauses at them.
