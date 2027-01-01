# v0.7.0 · 2027-01-01

## v0.7.0 (2027-01-01): Show only one poster's posts

- Hold a post and choose "Show only posts by" its poster to read a thread
  without everyone else, which suits Let's Plays and long effortpost threads.
  Page turns and jumps keep the filter, and the title starts with the poster's
  name.
- Hold any post there and choose "Show all posts" to go back to the post you
  started from.
- Reading this way never marks anything read. "Mark read to here" is not
  offered while the filter is on, because the site numbers filtered posts
  separately and the mark would land in the wrong place.

# v0.6.1 · 2027-01-01

## v0.6.1 (2027-01-01): Split the UI into focused modules

- Opening a page directly ("Open first page", a page turn, a jump) starts at
  the top of the page again. Since v0.5.6 it skipped to the first unread post,
  which is meant only for continuing a thread.
- Development: the 1,400-line UI file is now one small core plus a module each
  for the forum index, thread lists, reading and post cards. Row text,
  permalinks, settings access and the image cache moved into modules of their
  own with direct tests. Nothing else behaves differently.

# v0.6.0 · 2027-01-01

## v0.6.0 (2027-01-01): One view per thread, a font size setting and less dead code

- Turning a page replaces the page you were on. Back returns to the thread
  list in one press however far you read, memory use stays flat, and avatar
  downloads for a page you left stop. If the next page fails to load, you
  stay where you were.
- New setting: Tools > SA Forums > Post font size, from 12 to 22. The default
  is the size it has always been.
- "Fetching..." messages appear while something loads and go away when it is
  done. They used to appear after the wait and then sit on top of the page.
- "Clear session" asks before logging you out.
- Images you have viewed are kept up to 64 MB; after that the ones you have
  not looked at for longest are deleted.
- Removed the unused EPUB and HTML renderers and the check for old EPUB files
  at every KOReader start. Thread files left by v0.1.0 in the plugin's data
  folder are yours to keep or delete.
- Docs: README, spec, roadmap and the parity plan match what ships.

# v0.5.7 · 2027-01-01

## v0.5.7 (2027-01-01): Fix stale lists and thread-open crashes

- "Refresh forum list" shows the refreshed list. It used to fetch the new one
  and leave the old one on screen.
- Unread counts are fetched again after you continue a thread or mark it read
  to a post, instead of showing the old numbers for up to 15 minutes.
- Opening Bookmarks while logged out asks you to log in.
- Tapping the "Favorites:" heading no longer closes the forum list, and
  backing out of a favorite forum returns to it.
- A list that finishes updating in the background no longer covers the
  announcement you are reading.
- A post without a post number no longer crashes the thread. "Mark read to
  here" is only offered where it can work.

# v0.5.6 · 2027-01-01

## v0.5.6 (2027-01-01): Show quotes, punctuation and images correctly

Reading fixes: what the poster wrote is what you see.

- Long quotes show their first three lines again. On a device they collapsed
  to an empty box above "+N lines".
- Bold text and your own name render bold inside quotes and spoilers instead
  of leaving stray symbols, and your name inside bold text no longer ends the
  bold early.
- Ampersands, quotation marks, apostrophes and angle brackets show as
  themselves. Posts used to display codes such as `&amp;` and `&quot;`.
  Curly quotes and accented letters in thread titles decode too.
- Continuing a thread opens at the first unread post. It used to open at the
  top of the page, and past page one it marked every post as unread.
- Text on long pages is no longer cut off at the right edge, and the page no
  longer scrolls sideways.
- Images with a query string, a site-relative address or an attachment
  address open when tapped. Viewed images are kept and open instantly the
  second time, and two images with similar long addresses no longer swap.
- A spoiler that contains underlined text or an image stays hidden to its
  end.
- A link only becomes a video placeholder when it points to YouTube, not when
  the address contains "youtu". Image links with a query string are
  recognized.
- Threads with a single vote show it, and the gap beside a quote's bar is
  back.
