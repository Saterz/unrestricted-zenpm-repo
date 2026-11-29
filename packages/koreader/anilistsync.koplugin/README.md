# anilistsync.koplugin

> **Discontinued (2026-08-15).** Rakuyomi v1.39.6 added its own native tracking system (long-press a manga → **Tracking**), covering AniList plus MyAnimeList/Shikimori/Bangumi/MangaBaka/Kavita/Komga/Suwayomi. It's a strict improvement over this plugin: progress auto-syncs server-side right after any local read-state change, and — verified by reading Rakuyomi's actual backend source (`get_local_tracking_progress` in `backend/shared/src/database.rs`) — it computes progress as the *highest chapter ever read* (a SQL `MAX()` over read state), not "whatever chapter you just finished," fixing the regression issue listed below. It also covers most of what was still planned for this plugin beyond that one documented limitation — further fixes and features weren't going to add much on top of what native tracking now does. No reason to run both, so this plugin is disabled in favor of the native feature. Left in place (unlinked) for reference — the OAuth/QR/file-import UX pattern and the search-and-pick linking flow may be worth reusing elsewhere.
>
> Everything below describes the plugin as it worked before discontinuation.

A [KOReader](https://github.com/koreader/koreader) plugin that automatically syncs manga chapter reading progress from [Rakuyomi](https://github.com/tachibana-shin/rakuyomi) to [AniList](https://anilist.co) as you read — no separate "sync" step, no schedule, just whenever a chapter gets marked read.

## Installation

Copy the whole `anilistsync.koplugin` folder into your KOReader `plugins/` directory:

```
koreader/plugins/anilistsync.koplugin/
```

Restart KOReader. "AniList Sync" shows up in the **Tools** screen, as a sibling row below "More tools" — same place as killersudoku/foot-cream/koassistant/etc., not nested inside another menu.

## Setup

1. Open **AniList Sync → Connect to AniList**.
2. **Scan QR to authorize** — pulls up a full-screen QR code for AniList's OAuth authorize URL. Scan it with your phone, log in, and authorize.
3. AniList shows you a token on the resulting page (its own PIN page — no server of ours is involved). Get it back onto the Kindle either of two ways:
   - Paste it directly into the input field, or
   - Edit `anilist_token.txt`, which ships right inside this plugin's own folder (`koreader/plugins/anilistsync.koplugin/anilist_token.txt`) with a placeholder value — open it via FilebrowserPlus and replace the placeholder with your token, then tap **Import from file**. Avoids typing a few-hundred-character token on an e-ink keyboard. Unlike a one-shot drop file, this one stays put — same idea as `koassistant.koplugin`'s `configuration.lua` or `hardcoverapp.koplugin`'s `hardcover_config.lua`, both edited in place. Note it holds your token in plain text, so treat it the same way you'd treat those files.
4. Tap **Save**. You should see a confirmation showing your AniList username.

Then, for each manga you want synced:

5. Long-press it in Rakuyomi's library (or use the ⋮ menu on its chapter list) → **Link to AniList**.
6. Type the title and tap **Search**, then pick the correct match from the results list (title, format, status, chapter count). Picking from search results rather than auto-matching by title is deliberate — auto-matching across scanlation sources is unreliable enough that a wrong match would be worse than one extra tap. If search doesn't find it, **Paste URL/ID instead** falls back to entering an AniList URL or numeric ID directly.

From then on, finishing a chapter and moving to the next one pushes your progress automatically, with a small notification confirming the sync. Already-linked mangas also show a sync-icon badge on their title in Rakuyomi's own library grid/list, so you can tell at a glance which ones are set up.

## How it works

Hooks three points in Rakuyomi's own code (via the same package.path-injection technique this user's `2-rakuyomi-*.lua` patches use, since `rakuyomi.koplugin` isn't guaranteed to already be on `package.path` when this plugin loads):

- `Backend.markChapterAsRead(source_id, manga_id, chapter_id, value)` — fires when a chapter is genuinely finished (not on an explicit manual "mark unread"). Chapter numbers aren't part of this call's own arguments, so the sync separately resolves the real `chapter_num` via `Backend.listCachedChapters`.
- `LibraryView:onContextMenuChoice()` and `ChapterListing:openMenu()` — both get a "Link to AniList" button injected into their existing button dialogs.
- `LibraryView:generateItemTableFromMangas()` — prefixes already-linked mangas' titles with a badge icon (reuses `Icons.SYNC`, Rakuyomi's own "Sync Database"/"Cookie Sync" icon, already confirmed to render in KOReader's bundled Nerd Font subset).

The actual AniList calls go through AniList's GraphQL API (`SaveMediaListEntry` for progress, creates the list entry if one doesn't exist yet), using the same non-blocking, subprocess-based HTTP pattern the `hardcoverapp` plugin uses, so a slow AniList request can't freeze the reader.

The first successful sync for a newly-linked manga also sets its AniList status to "Current." After that, only progress gets pushed, never status again — so it won't fight you if you mark something Paused or Dropped directly on AniList.

## Updating the plugin

If you ever re-copy the whole `anilistsync.koplugin` folder from this repo onto the Kindle to pick up code changes, it'll overwrite `anilist_token.txt` back to the placeholder (this repo's copy never holds a real token). Either skip that one file when copying, or just re-import your token afterward — it's saved separately in KOReader's settings too (`Settings.getToken()`), so the plugin keeps working with the old token even after an overwrite; you'd only need to redo Setup step 3 if you want the file itself to reflect it again.

## Known v1 limitations

- Progress is *set*, not incremented — re-reading an earlier chapter after having progressed further will set AniList's progress back down to that chapter. Same behavior as most auto-trackers.

## Structure

```
anilistsync.koplugin/
├── _meta.lua                  -- plugin name/description
├── main.lua                   -- menu, OAuth flow, and the two Rakuyomi hooks
├── anilist_token.txt          -- your token goes here (placeholder by default)
└── lib/
    ├── anilist_api.lua        -- AniList GraphQL client
    └── anilist_settings.lua   -- token + per-manga link storage
```
