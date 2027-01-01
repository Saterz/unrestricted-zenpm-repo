# v1.1 · 2026-12-31

Release 1.1

- Search function for article titles (magnifying glass icon in footer)
- Clear button appears beside search when active
- Page jump dialog: -5/-1/+1/+5 adjustment buttons and custom page input
- Fetch status shown in footer during background fetches
- Version: 261231-175444

# v1.0 · 2026-12-31

Fork of QuickRSS plugin by qewer33

Updated UI and bug fixes

- Fixed cache write bug preventing feed population after cache clear + reopen
- Atomic cache writes via io.open bypassing LuaSettings stale cache
- Swipe down to fetch on feed view
- Retry mechanism for cache reads after fetch (up to 30 retries at 0.5s)
- Remote full-text extractor cache clear on local cache clear
- Release number and version timestamp shown on About page
- Version: 261231-122722
- Release: 1.0
