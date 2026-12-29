# v1.0.9 · 2026-12-22

Pokes Kindle powerd inactivity timer every 60s while a download is active so sleep/Wi-Fi power-save does not interrupt large downloads (normal sleep resumes automatically when idle). Also adds a one-click Retry / Resume button in the web UI (session memory only, CSRF-protected).

# v1.0.8 · 2026-12-22

Includes all v1.0.7 aria2 speed tunings plus a smoother web UI: press Enter in the link box to start immediately, auto-submit 4-digit PIN with autofocus, auto-suggested audiobook name from magnet dn=/URL filename, quick Clear button, status card at top with phase accents, browser tab title progress, and instant submit feedback.

# v1.0.7 · 2026-12-22

Tunes aria2 for faster BitTorrent and HTTP downloads on Kindle: --bt-max-peers=55, --bt-request-peer-speed-limit=512K, --enable-peer-exchange=true, --max-overall-upload-limit=128K (prevents upload from starving 2.4 GHz Wi-Fi RX), --max-connection-per-server=8, --split=8, --min-split-size=1M, and --disk-cache=16M.

# v1.0.6 · 2026-12-22

Disables IPv6 in aria2 (--disable-ipv6=true) to eliminate IPv6 bind errors on Kindle, switches DHT bootstrap to IPv4 router.bittorrent.com:6881, sets shorter tracker timeouts, and appends fallback public HTTP/HTTPS/UDP trackers to bare info hashes and trackerless magnets (while preserving user-supplied trackers).

# v1.0.5 · 2026-12-22

Adds --dht-entry-point=dht.transmissionbt.com:6881 so fresh Kindle installations with no dht.dat can bootstrap DHT and discover magnet/info-hash peers instead of timing out with aria2 exit code 7. Also clarifies timeout error messaging and includes all v1.0.4 live progress feedback.
