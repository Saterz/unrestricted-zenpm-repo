# v0.22.4 · 2026-12-23

## Fixes
- **Cross-device unstar reconciliation**: Incremental sync now reconciles `starred` against the server's starred list and clears stale local `starred = true` flags when an article was unstarred on iOS Reeder or Miniflux Web.
- **Cross-device read reconciliation**: Added `API.fetchRecentlyRead(cfg, changed_after)` (`GET /v1/entries?status=read&changed_after=...`) during incremental sync so articles read on another device are immediately removed from Kindle's unread queue even when a feed's total server unread counter exceeds the local `sync_days` window.

# v0.22.3 · 2026-12-17

## Improvements
- **Adaptive batch sizing**: Uses `30` entries/page over remote/Funnel connections (vs `60` on LAN) instead of `100`, keeping each HTTP payload small so progress updates frequently and weak/complex networks don't drop huge responses mid-transfer.
- **Single transient retry**: Automatically retries a failed page once before aborting.

# v0.22.2 · 2026-12-17

## Fixes
- **Prevented false timeout on large `/v1/entries` batches over Tailscale Funnel**:
  - Raised HTTPS data-transfer timeout from `8s/15s` to `15s block / 45s total` so 100-article bilingual payloads complete reliably over slow cellular/DERP relays.
  - Kept fast fail-fast preflight `API.quickCheck` at `3s LAN / 6s block (10s total) HTTPS` so offline/dead Wi-Fi still aborts quickly without freezing.

# v0.22.1 · 2026-12-17

## Fixes
- **Fixed Kindle UI freeze on offline / weak Wi-Fi / captive portal**:
  - Set both `http.TIMEOUT` and `https.TIMEOUT` (LuaSec previously ignored `http.TIMEOUT` and hung up to 60–120s per HTTPS request) in `koreeder_api.lua` and `koreeder_imgcache.lua`.
  - Wrapped all network calls with KOReader `socketutil:set_timeout(block, total)` + `reset_timeout()` hard wall-clock deadlines.
  - Added fast fail-fast preflight `API.quickCheck(cfg)` (`2s` LAN / `4s` HTTPS, `6s` max total) at the start of `Store.sync`, aborting immediately on dead networks instead of cascading across 10+ requests.

# v0.22.0 · 2026-12-15

- Tracks monotonic reading depth (`25 / 50 / 75 / 100%`) completely offline across both Built-in Reader and KOReader Native Reader (`onPageUpdate` + `onEndOfBook`).
- Persists pending progress in lightweight `cache_state.lua` and batch-reports to `POST /v1/koreeder/progress` on next sync (silently ignored on vanilla Miniflux servers).
