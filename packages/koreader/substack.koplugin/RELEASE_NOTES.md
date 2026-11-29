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
