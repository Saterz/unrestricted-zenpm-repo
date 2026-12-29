# v0.7.0 · 2026-12-04


- *Connect to Graspium…* opens the connect screen directly, with nothing to choose first: the QR
  code, the address and the short code on one screen. It stays until the reader is connected, the
  code runs out or you press *Cancel*; a tap beside it no longer closes it (with the reader turned
  sideways it still does, where the buttons may not fit on the screen). Typing a code from
  Graspium's settings is a button on the same screen (*Type a code from Graspium instead*).
- A library bigger than one run (10 books / 300 MB) now arrives in one go: after each batch the
  next one starts a few seconds later, until every book is on the reader, a download fails for a
  network reason or the free space is used up; at Graspium's download limit per minute it waits a
  minute and goes on. Before, the rest waited for the next wake-up or
  *Sync now*, at most every 10 minutes. The notice after a batch says how many more are coming.
- The status line counts what is on the reader: "12 of 127 books on this reader" instead of the
  size of the Graspium library alone.

# v0.6.0 · 2026-12-03


- While Graspium answers, the waiting strip shows the book's own small animation instead of the
  stepping dot: the four poses the Graspium app shows (a lighthouse, a dragon, …), as a black and
  white picture left of "Graspium is thinking…", one frame every 0.6 seconds in the order
  1-2-3-4-3-2. Each step is a fast refresh of the picture's rectangle only, paused while a keyboard
  or menu covers the strip, stopped with Cancel or the answer. "Still working…" after 15 seconds
  stays.
- The frames come from the new `POST /wait-animation` and are kept per book in KOReader's
  `cache/graspium/wait/` folder. The plugin asks when a book opens and after an answer, only when
  the reader is already online (never a Wi-Fi prompt for it), in the background, and at most once a
  day per book once it has the frames; while Graspium is still making a book's animation it looks
  again after the next answer. Frames are checked before they are written (2 to 8, each a PNG under
  64 KB). Without an animation, or with any failure, the dot as before.
- A book that has no animation yet gets one made, as when it is opened in the Graspium app (the same
  per-account limit).

# v0.5.0 · 2026-12-03


- The answer opens in a panel on half the screen instead of a full-screen viewer; the book stays
  readable beside it. The panel goes to the side where it does not cover the selected passage.
  What was asked (the question, or the passage) is the panel's title, the page its subtitle. The
  recap may take 70 % of the screen.
- You can keep reading while Graspium answers: waiting is a strip two lines high with a stepping
  dot and *Cancel*, and taps and swipes outside it turn the page as usual. The dot is a small fast
  refresh once a second, paused while a keyboard or menu covers it; after 15 seconds the text
  changes to "Still working…". No toast after your own cancel.
- Once the answer is shown, a tap or swipe outside the panel closes it (as KOReader's dictionary
  popup); the title bar has a close cross; a long press outside still selects text.
- An error offers *Try again* with the same question, so a typed question is not lost.
- *Save as note* keeps the answer open and turns into "Saved ✓".
- Bold and italics in answers: a few key terms and names in bold, titles and quoted words in
  italics. The plugin asks the server for `format = "rich"` and renders the answer with KOReader's
  HTML widget; on a KOReader without it, or when the reply is not the expected subset, the plain
  answer is shown. *Save as note* saves plain text as before.

# v0.4.0 · 2026-11-30


- Connect with a QR code: *Connect to Graspium…* > *Show a QR code* shows the approval link as a QR
  code and a short code below it; a phone signed in to Graspium approves, and the reader connects
  by itself. Refusal and expiry end the wait with a message; the reader slows down when asked.
- A plugin downloaded from Graspium already connected: at its first start with a network it trades
  the one-time secret in `graspium_claim.json` for its token and deletes the file. A used, expired
  or removed download says so and deletes the file; without a network the file waits.
- The typed code stays, under *Connect to Graspium…* > *Type a code*.
