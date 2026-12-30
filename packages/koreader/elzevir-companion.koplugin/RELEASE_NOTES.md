# v1.6.3 · 2026-12-30


Security update. Elzevir now checks the certificate of your server before sending anything to it.

Sync right after updating. If it says the certificate cannot be verified, check the date of the e-reader. With a self-signed certificate, turn on "Accept an unverified certificate" in Elzevir settings → E-reader and account.

The catalog opened by KOReader and reading progress sync are not affected by this check.


SHA-256: `3ce157ee16a6134b3557d7258e99f5d373c041970d5f489762a5f87b56eaca62`

# v1.6.2 · 2026-12-30


The notes of a new version are now shown in French when KOReader is in French.

Nothing else changes on the e-reader. With the Elzevir server 1.6.2, the site can be installed on a phone, and a new library gets a "Getting started" guide.


SHA-256: `403b3cd90fd87aefe8cace1e36e863504df9e6a8de569a576a5720919006d084`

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
