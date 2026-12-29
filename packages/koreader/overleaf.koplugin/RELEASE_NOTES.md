# v0.2.7 · 2026-12-28

Mostly a clean-up of the code.

**Changed**

- In PDFs you can comment on, a long-press on a single word always opens the same menu as when you select several words. The dictionary is in that menu. The setting to turn this off is gone.
- Getting comments shows one window with one Stop button from start to finish.

**When updating from an old version**

- From 0.1.1: notes are sent automatically again, even if you had turned that off. You can change it under Settings → Send notes.
- A suggested edit that has been waiting since 0.2.4 or earlier may be sent as a comment instead.

# v0.2.6 · 2026-12-28

**Fixed**

- After "Update PDF", selecting text could pick the words of the old PDF until KOReader was restarted, so a comment could end up on the wrong words.
- A selected displayed equation is now treated as one formula.

**Comments**

- Comment threads are easier to read, with the commented text as the title and each message set apart.
- Tap anything you wrote in a thread to change it, replies included. If it was changed on Overleaf too, you are told first.
- Long threads: tap to turn the page. After a reply you see your reply.
- Suggested edits show the old and the new text on separate lines.
- "Add comment" says at once when the text is not in the LaTeX source, such as an entry in the reference list.

**Changed**

- Overleaf is first in the Tools menu, unless you have put it somewhere yourself.
- In projects you can only read, such as those from a sharing link, highlights and notes work as in any other book. "Export notes" is gone: KOReader can write highlights into the PDF or export them itself, see the README.
- When only a part of the login cookie was copied, the plugin says so.

# v0.2.5 · 2026-12-26

This version makes sending notes safer. Updating is recommended.

**Security**
- The plugin now checks that it is really talking to Overleaf before it sends your login cookie. This needs the right date and time on your device.
- Text from your paper is no longer written to KOReader's log.

**Sending notes**
- Suggested edits change the right word when it occurs several times nearby.
- Comments and replies are no longer sent twice when the connection is slow or drops.
- When Overleaf refuses a change, you are told, and the note stays on your device.
- One note that cannot be placed no longer stops the others from being sent. You are told which note it is and why.
- If a comment was changed on Overleaf too, you are asked before it is replaced.
- Splitting a paragraph in a suggested edit works.
- "Suggest edit" also opens on Wi-Fi without internet.

**PDFs**
- PDFs you move or rename in KOReader stay connected to their project.
- A new project's PDF never overwrites another file.
- Notes are kept in an update when KOReader stores them by a file's contents ("hash").
- Getting comments shows how many files have been read.

# v0.2.4 · 2026-12-26

- The windows for reading and writing comments are only as large as they need to be, so more of the page stays visible.
- Getting comments has a Stop button, and stops at once.
- "Main LaTeX file" lists Overleaf's own choice once, and choosing the file you already use no longer downloads the PDF again.
- The project list says when it is offline.
- Sending an empty reply closes the window.

# v0.2.3 · 2026-12-26

- Importing comments is faster: placing them in the PDF used to spend most of its time redrawing the progress message.
- Comments whose text was deleted on Overleaf are marked as such, at the end of the comment list. They no longer mark a neighbouring word in the PDF.
- Line numbers in the margin of review copies are no longer highlighted along with a comment.
- "Suggest edit" is right above "Add comment" in the highlight menu, and both are in the dictionary window too.
- Tap your own comment to edit its text, also from the comment list. The list shows who wrote each comment.
- Clearer messages: when Wi-Fi is off, when Overleaf does not answer, and why a suggested edit was sent as a comment. Fewer messages that you have to tap away.
