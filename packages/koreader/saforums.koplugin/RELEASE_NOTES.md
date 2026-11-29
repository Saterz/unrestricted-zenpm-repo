# v0.5.4 · 2026-10-24


## v0.5.4

One fix from the first v0.5.3 device pass.

- Tapping an attachment image no longer errors with "Network error:
  invalid host 'nil'". Attachment images carry a site-relative address
  (attachment.php?attachmentid=N); the viewer needs an absolute one, and
  the fix anchors relative sources to the site root when a post is
  parsed.

# v0.5.3 · 2026-10-24


## v0.5.3

Avatars fetch in the background; nothing blocks the reader anymore.

- Avatar fetching is back ON by default, through non-blocking sockets
  resumed between screen updates instead of blocking connections on the
  reading path (the v0.5.1 freeze on e-ink devices). Fetches run two at a
  time with 15-second deadlines, stop the moment you close the thread,
  and swap in as one repaint that keeps your place; cached faces still
  appear instantly from the device before anything touches the network.
- Truncated or unterminated downloads now fail instead of caching, so a
  dropped connection cannot leave a poster with a permanently corrupt
  face.
- A background swap no longer repaints when you have already moved on to
  another page or a dialog.
- The plugin menu's "Fetch avatars over the network" toggle now turns
  background fetching OFF; leave it on unless you prefer cached faces
  only. The first fetch to each site may pause briefly while its name
  resolves.

# v0.5.2 · 2026-10-24


## v0.5.2

One change over v0.5.1: the avatar pass can no longer freeze the reader.

- Avatar fetching is off by default. The v0.5.1 pass fetched every
  uncached poster's avatar through blocking connections on the UI thread,
  which on e-ink devices froze the reader for as long as the fetches took.
  The pass now reads the on-device cache only: faces you have already
  fetched still appear, immediately, and nothing touches the network on
  open. A "Fetch avatars over the network" toggle in the plugin menu
  restores fetching for anyone who wants it; background fetching is the
  planned end state.

# v0.5.1 · 2026-10-24


## v0.5.1

Two device fixes over v0.5.0; no new surfaces.

- Opening a thread no longer needs a page-turn press to appear on Kindle.
  The thread view and the list menus now claim a full-screen refresh when
  they are shown: a plain show enqueues no refresh of its own, and the
  fetching toast's small box refresh was suppressing KOReader's
  full-screen fallback, leaving the painted page off the e-ink panel. The
  emulator redraws the whole framebuffer on every refresh, which is why
  kodev never showed it.
- The avatar pass is gentler: custom-title art and post icons no longer
  enter it (each was costing a blocking fetch per decorated poster, fetched
  as a 40px avatar), the yield between fetches widens from 0.05s to 0.25s,
  and avatar fetches carry their own 5s block / 15s total timeouts so a
  dead image cannot stall the reader.

# v0.5.0 · 2026-10-10


## v0.5.0

Wave B of the parity program: the lists and the bookmark shelf catch up to
the posts view.

- Thread lists read like the reference client: page counts, replies,
  ratings, "Killed by" last poster on threads you have read, "Posted by"
  on ones you have not, sticky and closed markers, and the bookmark star
  as a letter tag ([O] orange, [R] red, [Y] yellow, [C] cyan, [G] green,
  [P] purple).
- Hold any thread row for the full menu: open first or last page, continue
  at the first unread post, copy the link or title, mark read (never-opened
  threads only) or mark unread, set the star color, and add or remove the
  bookmark.
- Tapping a thread you have seen continues at the first unread post; a
  never-opened thread opens on page 1 without touching your read state.
  Backing out returns to the list exactly where you left it.
- The bookmark shelf gains a persisted filter: all, unread, read, or a
  single star color.
- Per-forum tag filters: pick a tag once and the forum remembers it.
- Site announcements appear on forum lists; tapping one fetches the body
  (read-only) and renders it in the same post view. What you have read is
  tracked on the device, by title.
- The forums index gains a favorites section (pin any forum, reorder by
  hold menu) and collapsible forum groups.
- Jump to page on lists; pagination hides the older-page link when a page
  comes back under 40 rows.
- Polite list caching: forum lists 15 minutes, bookmarks 10, the forums
  index 6 hours; a fresh list opens instantly with no request at all, a
  stale one renders immediately and refreshes in the background, and an
  explicit refresh always bypasses the cache.
- Back-stack fix: screens now stack, so closing a thread reveals its list
  rather than quitting the plugin; a background list refresh never swaps a
  list out from under an open thread.
