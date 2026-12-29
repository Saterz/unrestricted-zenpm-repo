# v1.6.1 · 2026-12-29


"Elzevir library", in the Elzevir menu and settings, shows all your books without leaving the e-reader: covers, search, series, shelves, sort. "Receive now" flags a book and syncs. Books already here open from there.

Highlights and notes added, changed or deleted on the site reach KOReader. They are applied when the book is opened, or while it is open and you are not using the screen. If both sides changed, the version of the e-reader is kept. The highlights of the book are copied first.

Your shelves become KOReader collections, with the books that are on the e-reader. Your own collections are never touched.

A book marked as read or rated on the site is marked here too, unless you changed it here since.

Reading on the site, then on the e-reader, brings you back to the same passage: the plugin looks for its text in the book. If it is not found, the page does not move and you choose.

Highlights, shelves and read books can each be turned off on the Sync page.

When you correct a book's details on the e-reader ("Book information": title, authors, series, volume, language, summary), the next sync sends the change to Elzevir. The site shows the current value and yours, and you accept or ignore each one. Nothing is replaced without your consent, on the site or on the e-reader.

Corrections you made before this version are suggested too, at the first sync.

To send nothing, turn off "Send my corrections" on the Sync page.

The rating and review you give a book in KOReader ("Book status") are sent at each sync, and stay private to your account. Clearing them on the e-reader never erases what you typed on the site.

Choose the gesture that hides the reading bars in the Elzevir settings, "Reading" page: a corner, an edge or two fingers. If the gesture already does something, you are asked first, and it gets its action back when you choose another one.

"Items shown" only lists what is on the bar. "Add an item" shows the rest.

"Send books to the server" shows titles and authors instead of file names, and has "Check all".

All this needs Elzevir server 1.6.1. With an older one, everything else works as before.


SHA-256: `3d7096babe61d6f0d7bf47b1a1dcb7453ccafdae1e1b6a076e2f4595c962f809`

# v1.5.2 · 2026-12-28


When a new version is out, you now see it without opening the settings: "Update to vX.Y.Z" comes first in the Elzevir menu, with a "!" badge. The badge is also on the Elzevir tab of simple mode, and on the Elzevir button of SimpleUI. A black banner says the same at the top of the settings. Each leads to the Update page: nothing is installed without your consent.

The option is now called "Check automatically" (Update page), and stays on by default. Turned off, the plugin neither looks for new versions nor announces them.

A sync that fails before the check no longer uses up the one check of the day.

"Add to the home screen" no longer puts the Elzevir button out of sight when SimpleUI's first page is full: it goes to a page with room, or to a new one, and the message says which.

Once the e-reader is set up, the plugin offers to sync and to add the button to the home screen. The sync summary lists the titles received and leaves out what is zero. The pairing page has an "Enter the address" button, and many texts are plainer.

With Elzevir server 1.5.2 and several e-readers paired with a code, you choose in the web app which ones receive a book, and each only downloads its own. Nothing to set on the e-reader. An e-reader set up with a password only receives books sent to all: pair it to choose it.

The settings backup now includes SimpleUI's update check, and the launcher of its next version.


SHA-256: `6fa7bded13297622005e6675f16c352d409d678cb7e8ea95776f4cd1edcca7b7`

# v1.5.1 · 2026-12-28


New Elzevir icon, in the menu and in the settings window: three books and an "e". The two arrows now only mean "sync".

With SimpleUI, a button on the home screen can open the Elzevir settings: E-reader and account, "Add to the home screen". It takes a free place in your quick actions, or a new row at the bottom of the first page. The rest of your home screen does not change.

"Elzevir settings" is also a new action for KOReader's gestures, with or without SimpleUI.

Icons in the settings window are now displayed properly in night mode.


SHA-256: `c706fe1c3bd5bd021d77ac9a13585c706479c30e59d9c1a85890dca51c8f3418`

# v1.5.0 · 2026-12-28


All of Elzevir's settings are now in one full-screen window. KOReader's menu keeps three entries: "Sync now", "Send books to the server" and "Elzevir settings…". Your settings, gestures and backups are kept.

Pair the e-reader with a code: it shows six characters, you type them in the Elzevir web app, and it gets an access of its own, which you can revoke. No password to type, and your other e-readers are not affected. This needs Elzevir server 1.5.0; address and password still work.

"Sync now" shows its progress, then a summary: books received and left, unknown to Elzevir, fonts. A history keeps the last 20 syncs, and the settings home page points out a failed one.

Status bars have a live preview and presets: "Minimal", "Full" and "My settings". A preset leaves margins, text size and gestures alone.

New versions are announced in the settings, with one check a day at most, never turning Wi-Fi on. Nothing is installed without your consent, and your settings are backed up first. Both can be turned off.

Also new: choice of the book folder, connection test, list of received and refused fonts, log viewer that hides passwords and keys, and the server's version. The list of backups shows the names and pins given in the web app.

On PocketBook, an action that needs Wi-Fi no longer opens the system's list of networks: saved networks are tried silently, for 30 seconds at most. If none answers, a message says so and lets you choose a network yourself.

Automatic sync tries refused credentials once a day at most, so that your network is not blocked. If the server does not answer, "Sync now" says so at once.


SHA-256: `6e29006ce6a56781a5f4ac05fc6da5056a8e032b4ca3ac3c2a53a06a842a0a25`

# v1.4.2 · 2026-12-27


Read with your own fonts: upload them in Elzevir, Settings, E-reader, "Fonts", and the plugin installs them in KOReader after the books, at each sync. TrueType (.ttf) and OpenType (.otf), 10 MB each.

They can be used without restarting: open a book and pick one in the font menu. A font deleted from Elzevir is removed from the e-reader too, and books that used it go back to your default font. "Sync now" then offers to restart KOReader; automatic sync never shows anything.

Each font is first tried in a separate process, so that a damaged one cannot freeze KOReader. Only the fonts/elzevir folder is touched, never your other fonts nor a file you replaced there yourself.

To turn it off: Elzevir menu, Sync, "Sync fonts". This needs Elzevir server 1.4.2.

New status bars while reading, one at the top and one at the bottom, both off by default. Choose what each shows (title, chapter, author, time, Wi-Fi, battery, page, progress, pages or time left), on the left, in the center or on the right, with the margin and text size you like. Tap the top bar for the menu, the bottom bar for the reading settings or the next page, as you choose; long-press the bottom bar to skim through the book.

They replace the former top bar: if you used it, you keep the title and time. KOReader's own bars are only hidden, and come back unchanged with "Back to KOReader's bars".

Settings backups now include the status bars and the "Sync fonts" choice.

The plugin now has the same version number as the server: there is no 1.3 or 1.4.0.


SHA-256: `8a4a7583006ddfa01b1b054cbd2854d23f48c9a11899fd54f7fec6c8009bb111`
