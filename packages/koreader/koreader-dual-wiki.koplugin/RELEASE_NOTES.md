# v1.4.0 · 2026-09-10

# v1.3.6 · 2026-09-10

# v1.3.5 · 2026-09-09

# v1.3.4 · 2026-09-08

Hardening release: no new lookup features — this round makes the transport safer, the release process stricter, and completes a full manual QA pass. Safe to update from any 1.3.x.

### Added
- **Connection reuse for faster lookups (continued)**: the TLS keep-alive pool introduced in v1.3.3 now only talks to the wiki hosts this plugin actually uses (Wikipedia, Wiktionary, Wikidata, Moegirlpedia, Fandom, Bilibili Game Wiki). Any other host automatically uses KOReader's standard transport untouched — the custom fast path can never be pointed at a server it wasn't built for.
- **Opt-in strict TLS verification**: advanced users can set `dualwiki_tls_strict = true` in `settings.reader.lua` to enable full certificate-chain verification on the pooled transport. Off by default — many e-ink devices boot with a wrong clock or lack CA bundles, and forcing verification would break lookups for most people. If no CA bundle is found on the device, the plugin falls back to the default lenient mode and logs a one-time warning.
- **Standard testing pipeline**: the project now ships a six-layer release gate (static analysis → unit tests → emulator smoke → real-network integration across all 7 engines → plugin-coexistence checks → signed manual QA) with a one-command runner (`run_full_suite.sh`). This is what stands between the source and every future release zip.

### Fixed
- **Subdomain settings are now capped** at the 63-character DNS label limit, both when saving and whenever they are read back — a hand-edited `settings.reader.lua` can no longer produce a malformed wiki URL.

### Infrastructure
- **CI tag/version gate**: a release tag that doesn't match the plugin's `_meta.lua` version now fails the build instead of packaging a wrong-version zip.
- **Full manual QA round**: every core lookup path (7 languages × zh/en/ja/de/fr/es/ru + Fandom + BWiki + Wiktionary), all settings flows, and coexistence with vocabbuilder / gestures / coverbrowser verified in the emulator against real devices' viewport; see `tests/L6_HANDOFF_TO_ANTIGRAVITY.md` for the signed report.

**QA**: unit 48/48, transport 16-case whitelist matrix green, real-network integration 33/33 (survived 26 rate-limit events), coexistence suite green, L6 manual checklist all-pass with screenshots.

**Upgrade**: download `koreader-dual-wiki-v1.3.4.zip`, extract over `koreader/plugins/`, restart KOReader. No settings migration needed.

# v1.3.3 · 2026-09-07
