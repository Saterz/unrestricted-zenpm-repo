# v1.0.7-test.7 · 2027-01-02

## Optional Android HTTP/3 transport
- Install the normal KOReader plugin ZIP. For Android 10+ arm64 devices, optionally install the separate signed HTTP/3 companion APK once. If BOOX freezes newly installed apps, enable the companion in App Management and launch it once. ReadRSS then uses it automatically.
- Private custom HTTPS RSSHub requests prefer HTTP/3 and fall back to the original bounded HTTPS path when the companion or QUIC is unavailable. Local HTTP instance priority remains unchanged.
- The helper uses a loopback-only, per-host authenticated session, system certificate validation, a two-request concurrency limit, and bounded 8 MiB responses. No global proxy/VPN or automatic diagnostic upload is required.

## Validation
- Physical BOOX Leaf5, Android 13, proxy off: 19/19 remote subscriptions refreshed through HTTP/3 in 28 s; 0 TLS resets. Automatic LAN instance: 19/19 in 18 s.
- 100 automated unit/data and simulated integration checks passed; 79 Lua files syntax-checked.
- Plugin ZIP: 680 KB. Optional arm64 APK: 3.26 MB. Installed helper PSS during the final refresh was approximately 26 MB; active native processes approximately 8 MB RSS each.

This is a pre-release. HTTP/3 availability still depends on the target server and network. The stable release remains unchanged.

# v1.0.7-test.6 · 2027-01-02

Rollback pre-release based on test.4.

- Remove the experimental Turbo fallback introduced in test.5. BOOX field reports showed long delays and incompatible hostname verification.
- Restore test.4 request behavior and retain sanitized TCP/TLS/HTTP diagnostic logs. Subscription and cache handling are unchanged.
- This addresses the performance regression, not the original HTTPS handshake resets.
- 45 unit/data checks and 54 simulated integration checks passed; 77 Lua files syntax-checked.

Stable v1.0.6 is unchanged.

# v1.0.7-test.5 · 2027-01-02

Experimental compatibility pre-release for private HTTPS RSSHub instances.

- When the original two TLS attempts are reset, try the KOReader Turbo HTTP backend within the existing request deadline.
- Enforce TLS 1.2+, CA verification and hostname validation before sending the request; no insecure downgrade, automatic redirect, or bypass of explicit application proxies.
- Preserve the phase diagnostic report, subscriptions, cache, and ordinary feed behavior.
- 47 unit/data checks and 54 simulated integration checks passed; 79 Lua files syntax-checked. BOOX physical-device testing remains necessary.

Stable v1.0.6 is unchanged.

# v1.0.7-test.4 · 2027-01-02

Diagnostic pre-release for BOOX / KOReader connection resets.

- Record sanitized per-feed TCP connection, TLS handshake, HTTP transfer, retry timing and worker concurrency in the existing shared diagnostic report.
- Record UTC timestamps and bounded worker-timeout diagnostics. No access keys, request bodies or sensitive headers are logged by the new trace; no automatic uploads.
- Install, refresh, then open Refresh Results → Share diagnostic report.
- 45 unit/data checks and 54 simulated integration checks passed; 77 Lua files syntax-checked. Physical-device verification is pending.

Stable release v1.0.6 remains unchanged.

# v1.0.7-test.3 · 2027-01-01

## Private RSSHub instance configuration (pre-release)

- Separate instance address and optional path access key; edit saved instances, keep the default selection and local reachability settings, and test the connection manually.
- Mask configured path keys in the instance list, refresh details and shared diagnostic reports.
- Limit concurrent private HTTPS refreshes to two, then one after a connection reset. Try a bounded TLS 1.2 reconnect on transient resets, without retrying HTTP errors.
- Retain the 15-day configurable cache, image caching and subscription consistency improvements. No cache reset required.

44 unit/data checks, 53 simulated integration checks and 75 Lua syntax checks passed. Physical BOOX network verification is pending.
