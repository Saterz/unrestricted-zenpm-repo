# v3.0 · 2026-12-31

The plugin is now an app: full-screen, calm, and designed for e-ink. This release brings together everything since v2.5.

### New: a full-screen app

<img width="2960" height="1005" alt="screenshots" src="https://github.com/user-attachments/assets/099ca9cf-189c-45b0-badf-168fedec483e" />

* Five tabs: Inbox, Latest, Today, Following and Library, with covers, publication logos and reading progress
* Everything else is under ≡: Article look, Settings, Account and Tools
* Hold an article for more choices, swipe to turn pages, swipe down to close
* Prefer the old lists? Turn on Settings → App → Plain lists

### New: Today

* A small daily edition: up to four unread articles that fit in about 20 minutes, on one screen
* When you've read them, it says so and stops
* Hold an article to swap it for another, or hold one in the Inbox to add it
* Change the length under Settings → Reading

### New: article pages

* Redesigned typography for headlines, quotes, captions, footnotes and comments
* Pictures are sized to sit in the text
* Articles have their own font, size and margins, separate from your books. Change the text while reading and every other article follows
* Articles you've already saved get the new design when you next open them. Your place and highlights stay

### New: drawings and a garden

* An article without a picture gets its own drawing, made from its title
* Each article you finish this year grows a plant in Library. Tap the garden for My reading

### Fixed

* Auto-download can be turned back on for a publication
* Publications no longer show their web address in place of their name
* Latest shows when it was really last updated, even if one publication can't be reached

### Changed

* Substack is now directly under Tools in KOReader's top menu (it was under More tools)
* The app opens on Today. To start on the Inbox instead: Settings → App

### Install / update

1. Download `substack.koplugin-v3.0.zip` below and unzip it
2. Replace `koreader/plugins/substack.koplugin` on your device with the new folder (the whole folder: it now has an `icons` folder inside)
3. Restart KOReader
4. Open Tools → Substack and tap Sync. The first sync takes longer, because it also fetches logos and covers

Your sign-in, publications, saved articles and reading positions carry over.

Tested on a jailbroken Kindle Paperwhite (10th generation) only. If a screen looks wrong on your device, please open an issue with a photo.

# v2.5 · 2026-11-18

## What's new in v2.5

### Fixed: signing in with an email code
Substack renamed its login cookie from `substack.sid` to `connect.sid`. v2.4 only knew the old name, so code sign-in could fail with "Substack rejected the sign in", or look signed in but stop working.
- Both cookie names are now supported (code, password, pasted cookie and cookie file)
- The plugin checks your session with Substack before saying you're signed in
- Clearer errors, including when Substack's bot protection blocks the device

### New: the people you follow
On Substack, subscribing to a publication and following a person are separate. **Import my subscriptions & the people I follow** now brings in both:
- A person's own publication is added, labelled with their Substack username
- People without a publication appear under **Publications → People you follow**, and their posts arrive with each sync

### New: Inbox grouped by writer
- Each writer gets a heading showing the publication name, the writer's username and how many articles are new, with their articles listed underneath
- Tap a heading to fold or unfold it, or use Collapse all / Expand all at the top
- Long-press a heading to see only that writer
- Publications and articles now show the writer's username, so it's clear who wrote what

### New: choose how far back to download
**Settings → Download posts from:** last 12 hours, 1, 3, 7 (default), 14, 30 or 90 days, any date, or a custom number of days. Older posts stay browsable but don't take up space. Posts you bookmark in the Substack app always come through.

## Install / update
1. Download `substack.koplugin-v2.5.zip` below and unzip it
2. Replace `koreader/plugins/substack.koplugin` on your device with the new folder
3. Restart KOReader

Your sign-in, publications and saved articles carry over.

# v2.4 · 2026-11-18

First GitHub release. Sync Substack publications as EPUBs, read through an Inbox, sign in with an email code, auto-delete finished articles.
