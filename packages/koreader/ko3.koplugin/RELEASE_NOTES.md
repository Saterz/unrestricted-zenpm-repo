# v1.9.2 · 2026-11-28

## What changed in 1.9.2

### The App Store now calls it KO3, not ao3

The KOReader App Store names an installed plugin from `_meta.name` and falls
back to the plugin's folder. It never reads KOReader's `fullname`. With only
`fullname`, KO3 showed up as **ao3** in the store's installed list (the folder
is `ao3.koplugin`), and that same value feeds the store's overwrite guard — it
compared "ao3" with the archive's "KO3" and refused updates.

`_meta.lua` now carries `name = "KO3"` beside `fullname`. KOReader ignores the
field (it logs it as deprecated), but the App Store shows KO3 and can update
it. Verified with the store's own name resolution and collision helper.

### If you installed 1.9.1 through the App Store

Update this once via **Tools → KO3 → Update KO3**, or delete it in the App
Store and reinstall. The 1.9.1 metadata has no `name`, so App Store 1.15.0
still sees "ao3" for that copy and its guard refuses; from 1.9.2 on, App Store
updates work normally.

### Also

- README: link to the landing page.
- 552 offline tests (one new, pinning the App Store name).

Update via **Tools → KO3 → Update KO3**, or let the daily check find it.

# v1.9.1 · 2026-11-28

## What's fixed in 1.9.1

### Refresh now gets the new chapter

AO3's download server caches the generated file by URL, so asking for the same `/downloads/<id>/work.html` again can return the copy made *before* the newest chapter — sometimes for hours. On a live check, work 91979691 read **15/?** on the site while the plain download still said **14/?**; the same URL with a cache-busting value returned **15/?** immediately.

**Refresh from AO3** now appends that value, so AO3 builds the file again. A first download keeps the plain URL, so ordinary saves do not add work for AO3. Nothing is retried automatically: if a download is still short, refresh once more.

### Work details from Subscriptions

A subscription entry carries only a title, byline and work id — not a blurb — so its details page used to open empty. Subscription cards now read the work page once and paint the full record: title, author, fandoms, tags, summary, stats, series membership, and the action buttons. This is the same single request, not an extra one.

Verified with the real page of work 91979691: 15/? chapters, 81,987 words, "Part 1 of Shan'Dur and Appendix".

### Also

- **Back to KO3** in the reader menu and the end-of-work dialog, matching the plugin's name (it still returns to the KO3 screen).
- Third-party notices: the AO3 logo and tag symbols come from `otwarchive` (GPL-2.0-or-later), the runtime libraries come from KOReader (MIT), and the embedded fandom index now documents its source and 77,535-entry count.
- 551 offline tests (2 new: the refresh URL and subscription routing).

Update from **Tools → KO3 → Update KO3**, or let the daily check find it.

# v1.9.0 · 2026-11-28

## What's new in 1.9.0

### The bell

A bell now sits beside the gear on the landing page. It stays quiet until a check finds a work with chapters you do not have; then it takes a filled dot and **Updates** lists the work — "2 new · 3/7 → 5/7" — with a tap to confirm before anything is downloaded. Downloads rows carry the same gap ("#51358966 · 2 new"), and a work AO3 has deleted is named instead of being retried forever.

### Checks are cheap

A check asks AO3 for the work's chapter menu (`/works/<id>/navigate`): the chapter list and nothing else, a kilobyte or two instead of the work, its comments and its images. It never reads a saved file's chapters. One work per tick, at most once a day per work, twelve per run, four seconds apart, and it stops at the first refusal instead of retrying.

### Followed works

Signed in, and with the new **Subscribed works:** switch in Settings, the watch also follows your **work subscriptions**: the list is read once a day (a page per tick, up to five pages) and each work is asked the same question. The first check only records where a work stands, so subscribing to a 150-chapter fic does not raise 150 notifications; after that, chapters added since your last look appear in Updates. The gap clears when you download the work. Series and user subscriptions are not checked.

### A real bug found by testing a real download

AO3's own HTML download has no `dd.chapters` cell — that is the website's markup. Its preface spells one Stats row out as text ("Published: … Words: 675,137 Chapters: 159/159"). The saved-work check only knew the website shape, so on every genuinely saved work it saw no chapter count: the details row and **Check for updates** never appeared either. The parser now reads the Stats row, bounded to the preface, without scanning the megabytes of chapters.

Verified end to end against a real download of *The Evans Boy: Halcyon Days* (159 chapters, 4.36 MB): the saved copy said 159/159, lowering it to 1/159 made the bell, Updates and the Downloads badge fire; a followed-work run against a 150-chapter baseline reported "9 new · 150 → 159".

### Also

- 549 offline tests (23 new for the watch, subscriptions and the download Stats row).
- Five more emulator captures, including the settings switch and a real live check.

Update from **Tools → KO3 → Update KO3**, or let the daily check find it.

# v1.8.1 · 2026-11-28

## What's fixed in 1.8.1

**Subscriptions now list your works, series and authors.** The parser was reading an old work-blurb shape (`li.subscription` headings) that AO3 stopped using in 2014. The live page is a definition list (`dl.subscription` with one `dt` per entry), so every account list came back empty even with subscriptions saved. It now reads those cells and prefers the work or series title over the byline link next to it. The test fixture is a copy of AO3's real markup.

**Series membership appears on Work details however the work was opened.** A listing card carries only what its blurb printed, and blurbs have no series, so the Series group could only appear when that page had been fetched for something else. Now a card paints details immediately and then reads the work page once to fill the group: signed in, the existing action-state read does it with no extra request; signed out, one quiet request does. Work details itself still makes no request.

### Also

- 512 offline tests (7 new): subscription cells and byline handling, series filled for a listing work, the remembered no-series answer, offline silence, and the signed-in single-request path.
- Emulator captures: `screenshots/73-subscriptions-list.png` and `screenshots/74-series-from-listing.png`.

Update from **Tools → KO3 → Update KO3**, or let the daily check find it.

# v1.8.0 · 2026-11-27

## What's new in 1.8.0

**The filter screen is now a printed form, not a settings list.** The funnel opens a **Sort by** tile and a two-column grid of dimension tiles, each with an icon and a live count ("2 included · 1 excluded"). Include and Exclude moved onto the dimension page as one checked switch, so both sides of a filter share a page. **Sort by** uses AO3's own columns for that listing — Date Updated, Kudos and Hits on a tag page, the full edit-search set (Best Match, Creator, Title, dates, words, hits, kudos, comments, bookmarks) with direction on a keyword search, and Date Bookmarked / Date Updated / Word Count on bookmarks. Sort and filters are pending until **Apply filters**, survive paging, and leave with the listing.

**Favourite fandoms.** Hold a fandom in the letter index to pin it. Pinned rows carry a heart, a **Favourites** shelf appears on the landing page (four tiles, then **All favourites**), and holding a tile unpins it. The list lives in `settings/ao3_prefs.lua`, so Log out keeps it.

**Continue reading.** The landing page now offers the last saved work you opened, under the Library shelf. It reopens that copy at the position KOReader stored and disappears if the file is deleted.

**Series on Work details.** A work that belongs to one or more series gets a **Series** group: "Part 2 of Series Name" opens that series' works. Several series, unknown positions and AO3's previous/next-work links in the same block are all handled.

**Check saved works for new chapters.** Work details shows "2 new chapters · 3/7 → 5/7" when your saved copy is behind, with no request. **Downloads → Check for updates** makes one work-page request, says "Up to date · 3/7" or offers **Get new chapters** before replacing the copy. Finished works and one-shots keep **Refresh from AO3**.

### Also

- 505 offline tests (96 new): filter tiles and sorting, favourite fandoms, series parsing, and saved-work updates.
- Emulator captures for every new surface are in `screenshots/63`–`72`.

Update from **Tools → KO3 → Update KO3**, or let the daily check find it.
