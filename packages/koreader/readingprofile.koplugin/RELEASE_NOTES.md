# v0.12.1 · 2026-12-29

**Switching the plugin off in Plugin management now works right away.** It saves what it has measured so far, then stops recording and takes its lines off the page. Before, it went on until KOReader was restarted. Your history and settings stay, so you can switch it on again later.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.

# v0.12.0 · 2026-12-29

**How well do you know your own reading? A new block for your home screen asks you.**

It needs [SimpleUI](https://github.com/doctorhetfield-cmd/simpleui.koplugin).

**Can you guess?** asks one question a day about your own reading: which day you read the most, how long you usually read in one go, which book you read the fastest. Tap your guess, and the answers turn into bars that show the right one. There are twelve questions, and none comes back within two weeks. No score is kept, and everything stays on your device.

It takes the place of "Did you know". If you had that block, the question is there after the update. If not, add it in SimpleUI when you arrange your modules. On days without a clear answer to ask about, it takes no space.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.

# v0.11.0 · 2026-12-29

**A new block for your home screen: your shelf. And your week, now in shades of grey.**

Both need [SimpleUI](https://github.com/doctorhetfield-cmd/simpleui.koplugin).

**Your shelf** (new) shows the books of the last seven days. Each one fills up as you read it, and it is thicker the longer you read that day. A tick marks a book you finished. Add it in SimpleUI when you arrange your modules.

**Your week** now also shows when you read: light bars for the morning, dark ones for the night. The time of each day stands beside its bar.

After the update, the plugin goes through your saved history once more, to learn where you were in each book. Nothing is lost.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.

# v0.10.1 · 2026-12-28

**The line when you open a book now shows every time.**

Until now it came only once a day for each book, so it often looked as if it was missing. Now it stays away only if you closed that book less than 5 minutes ago.

It also shows when a chapter is nearly over, from 1 minute left. Before, it needed 5.

If you'd rather not see it, switch off "Show when I'll finish, when I open a book" in the plugin's menu.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.

# v0.10.0 · 2026-12-28

**Will you finish this weekend?**

- From Wednesday to Saturday, the line when you open a book can now say `You’ll likely finish this weekend`, or `You could finish this weekend` when that is less sure. It appears when the day you’ll probably finish is on the weekend.
- The Continue block on SimpleUI's home screen says it too.

It comes from your own days: how much you read lately, and on which days of the week. On 250 simulated readers, "likely" came true about 8 times in 10. Real readers may differ, so tell me if it's wrong for you.

It needs about two weeks of reading first.

For other plugins, `book` and `last_book` in `api.facts()` have a new field: `weekend`.

**Install or update:** in Storefront or the App Store plugin, or download `readingprofile.koplugin.zip`, unzip it, and replace the folder `readingprofile.koplugin` in `koreader/plugins/`. Then restart KOReader. Your history stays.
