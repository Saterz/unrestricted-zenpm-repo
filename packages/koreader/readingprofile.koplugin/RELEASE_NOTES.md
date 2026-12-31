# v0.13.1 · 2026-12-31

**Title pages are recognised in more books.** Some books don't name their cover or title page in the list of contents, so 0.13.0 still called those pages a chapter.

- The few pages before the first entry in the list of contents are no longer a chapter.
- Neither is a short entry with the book's own name, or one such as "Translated by …".

On these pages the line now says "The book begins in 4 pages".

**New in 0.13.0:** prefaces, forewords, notes and acknowledgements aren't chapters any more, and the chapter count starts at the first real one.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.

# v0.13.0 · 2026-12-31

**The plugin now knows what isn't a chapter.** Until now a copyright page, a list of contents or a preface was treated like any other chapter.

- **Cover, title page, copyright, dedication, contents, praise and thanks at the front:** the line says "The book begins in 9 pages".
- **Preface, foreword, introduction, author's note:** "4 min left in this part". The same goes for the notes and acknowledgements at the end.
- **The chapter count starts at the first real chapter.** Before, a book could count ten chapters as done by the time you reached chapter 1.
- A prologue and an epilogue are still part of the story, and "1. Introduction" is still a chapter.

It goes by the titles in the book's list of contents. A book without such a list, or with unusual titles, works as before. The titles and new texts in other languages haven't been checked by native speakers yet. If a book is judged wrongly, please open an issue with its list of contents.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.

# v0.12.2 · 2026-12-31

**A tap on the line that appears when you open a book now only closes it.** Before, the same tap also reached the book, and turned the page or opened KOReader's menu. A tap or swipe anywhere else still closes it and turns the page, and it still goes away by itself after four seconds.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.

# v0.12.1 · 2026-12-29

**Switching the plugin off in Plugin management now works right away.** It saves what it has measured so far, then stops recording and takes its lines off the page. Before, it went on until KOReader was restarted. Your history and settings stay, so you can switch it on again later.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.

# v0.12.0 · 2026-12-29

**How well do you know your own reading? A new block for your home screen asks you.**

It needs [SimpleUI](https://github.com/doctorhetfield-cmd/simpleui.koplugin).

**Can you guess?** asks one question a day about your own reading: which day you read the most, how long you usually read in one go, which book you read the fastest. Tap your guess, and the answers turn into bars that show the right one. There are twelve questions, and none comes back within two weeks. No score is kept, and everything stays on your device.

It takes the place of "Did you know". If you had that block, the question is there after the update. If not, add it in SimpleUI when you arrange your modules. On days without a clear answer to ask about, it takes no space.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.
