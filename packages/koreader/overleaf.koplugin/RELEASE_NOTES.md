# v0.2.9 · 2026-12-30

**Comments**

- List comments opens at once right after comments were imported.
- Comments that are not in your PDF are listed with their file and line, so you can find them on Overleaf.
- The plugin now knows which files your PDF was made from. Comments in other files are no longer highlighted on similar text, and your notes no longer end up in an unused copy of a section. This starts with the next Update PDF.
- The title of a comment's window is always one line.
- Projects you can only read no longer offer Reply, Edit and Resolve.

**Finding text**

- Chinese and Japanese passages over several lines are found exactly.
- Comments on formulas are found in papers that use unicode-math.

**Fixed**

- A suggested edit with an emoji is sent as a comment, as Overleaf cannot keep emoji in LaTeX files.
- When Overleaf refuses to give the project's files, the plugin asks once more.

# v0.2.8 · 2026-12-29

Updating is recommended: this version fixes a case where a suggested edit could change the wrong word.

**Sending notes**

- Selecting a word in a figure or the reference list could edit the same word elsewhere in the text. When nothing around the word fits, it is now sent as a comment instead.

**Comments from Overleaf**

- A comment on a figure or table is highlighted at its caption, no longer over the text around it.
- Comments on formulas and commands are no longer highlighted on unrelated text.
- For a very long comment, or one on text and a figure, only the beginning is highlighted. Long ones are found much faster.

Comments already on your PDF move to the right place with Comments → Import comments.

**Changed**

- Tapping a link in an Overleaf PDF no longer follows it. To follow links, turn on Settings → Follow links in Overleaf PDFs.
- To edit a message in a thread, tap the line with your name.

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
