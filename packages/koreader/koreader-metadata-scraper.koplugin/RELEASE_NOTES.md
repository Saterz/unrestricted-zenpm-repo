# v0.1.4 · 2026-09-06

v0.1.4 is a stability, supportability, and metadata-lifecycle update for Metadata Scraper for KOReader.

## Highlights

- Fixes the Kindle result-selection/preview crash regression and hardens preview rendering.
- Improves KOReader document-handle cleanup, snapshot cleanup, provenance v2, and runtime-state resets.
- Adds consistent provider cooldown and `Retry-After` handling plus conservative batch pacing.
- Adds persistent sanitized diagnostics, stored provider health/test status, and richer safe support metadata.
- Adds settings migrations, credential-free settings export/reset tools, credential masking/validation, and Stable/Test updater channels.
- Adds rollback-safe updater file removal support.
- Makes batch auto-eligibility conflict-aware so hard ISBN/author/language/series/format conflicts cannot be auto-applied merely because the aggregate score is high.
- Adds numeric match evidence and an interactive ready-row batch review/deselect step before writes.
- Expands Undo into bounded multi-revision metadata history.
- Adds exact saved Google Books volume-ID refresh for metadata and cover-only updates without fuzzy fallback.
- Fixes parent-dialog/navigation behavior in KOReader metadata flows.
- Adds `AGENTS.md`, a reusable release checklist, and a rebaselined roadmap that explicitly distinguishes shipped, implemented, partial, and pending work.

## ZenPM status

The static ZenPM repository files are prepared for v0.1.4 and record this exact release asset. GitHub Pages deployment is **not currently enabled** for the repository. The failing Pages Action was removed rather than leaving permanent red runs. A repository administrator must first enable **Settings → Pages → Source: GitHub Actions** before the Pages deployment workflow is restored.

## Still on the roadmap

v0.1.4 intentionally does not complete the full roadmap. Important remaining work includes canonical cross-provider work/edition identity, broader exact-record refresh beyond Google Books, resumable batch processing, full borderline-review flow, batch report/export, multi-source field merging/provenance, cover quality/chooser work, normalization improvements, safe file organization, and audiobook metadata support.

## Installation

Extract the release and copy `metadata_scraper.koplugin` to `koreader/plugins/`. For an existing install, copy the new plugin folder over the old one while preserving `koreader/settings/metadata_scraper.lua`. Restart KOReader completely after updating.

Compatibility: **KOReader 2026.07+**. Current metadata workflow: **EPUB**.

## SHA-256

`metadata_scraper_koreader_v0.1.4.zip`

`3dd4d2992bb3aab88767c388bd23f4c31178968425ec61d0a4ad21d57475ad22`

# v0.1.3 · 2026-08-16

v0.1.3 is a major reliability, matching, and metadata-lifecycle update for Metadata Scraper for KOReader.

It focuses on safer metadata changes, better match confidence, more reliable providers, and a much safer batch workflow.

## Highlights

### Better matching

- Automatically detects valid ISBN-10 and ISBN-13 identifiers from EPUB metadata.
- Validates ISBN checksums and canonicalizes ISBN-10 to ISBN-13 for matching.
- Deduplicates the same book returned by multiple providers.
- Adds clearer match explanations and confidence classes:
  - Exact
  - Strong
  - Possible
  - Weak
- Adds stronger safeguards for conflicting ISBN, author, language, series, year, and edition information.
- Improves author comparison for equivalent forms such as `Dinniman, Matt` and `Matt Dinniman`.

### Edition safeguards

EPUB searches are now explicitly treated as ebook searches.

When a provider clearly identifies a result as another format:

- Audiobook results are capped at 35% for EPUB matching.
- Print editions such as Paperback or Hardcover are capped at 65%.
- Known format conflicts can downgrade even an otherwise exact ISBN match.
- Missing/unknown format information remains neutral.

This helps prevent the wrong edition from being automatically applied during batch processing.

### Safer metadata changes

- Adds a **Current → Proposed** preview before applying metadata.
- Adds **Choose fields for this book…** for one-off field selection without changing global defaults.
- Adds **Undo last metadata update**.
- Undo restores the exact previous KOReader custom metadata and custom-cover state.
- Adds richer per-book provenance and **Last match details**.
- Metadata and cover write failures now use transactional rollback/recovery safeguards.

EPUB files themselves are still not rewritten.

### Safer batch mode

Batch processing is now a two-phase workflow:

1. **Discover** matches.
2. Review a summary.
3. Explicitly choose **Apply**.

The discovery phase makes no metadata or cover changes.

Batch mode also adds:

- Strict — 95%
- Recommended — 90% (default)
- Permissive — 80%
- Skip already matched books — enabled by default
- Frozen field, cover, and write-mode settings between discovery and Apply

### Provider improvements

#### Hardcover

- Retains the Bearer-token authentication fix.
- Retains support for Hardcover's Typesense-backed `hits[].document` search responses.
- Adds provider connection diagnostics and readiness status.
- Can use available format/edition hints as matching evidence.

#### Amazon Creators API

- Adds explicit Amazon credential version support: `3.1`, `3.2`, or `3.3`.
- OAuth endpoints now follow the credential version rather than the selected marketplace.
- Improves OAuth token caching and invalidation.
- Automatically refreshes a rejected cached token once after HTTP 401.
- Parses available Binding and Edition information for edition matching.
- Marketplace changes can reuse an otherwise valid global OAuth token.

#### Google Books

- Improves HTTP 429/quota handling.
- Honors `Retry-After` where available.
- Adds cooldown/readiness reporting.
- Uses the central plugin version for its User-Agent.

#### Open Library

- Adds provider diagnostics and readiness reporting.
- Uses the central versioned User-Agent.

### Reliability and diagnostics

- Adds provider connection testing.
- Adds sanitized support diagnostics.
- Credentials, API keys, Amazon secrets, Partner Tags, and Bearer tokens are redacted from diagnostics.
- Adds cautious one-time retries for transient GET/download failures and HTTP 502/503/504.
- Does not blindly retry HTTP 429, authentication failures, or normal POST requests.
- Validates downloaded JPEG, PNG, and WebP covers before replacing an existing cover.
- Preserves/restores previous covers when replacement fails.

### Updater security

The updater now supports SHA-256 verification for release payloads.

- Files are verified after download.
- Staged files are verified again immediately before installation.
- Missing or invalid hashes abort the update before installed plugin files are modified.
- The v0.1.3 manifest contains SHA-256 values for all runtime payloads.

### Release engineering

v0.1.3 also introduces:

- central plugin versioning;
- Lua 5.1 syntax validation;
- release-tree linting;
- deterministic release ZIP generation;
- extracted-package validation;
- release manifest verification;
- expanded automated regression coverage.

## Installation

Extract the release and copy:

`metadata_scraper.koplugin`

to:

`koreader/plugins/`

Make sure the plugin folder is not nested twice.

For an existing installation, copy the new plugin folder over the existing one while preserving:

`koreader/settings/metadata_scraper.lua`

Restart KOReader completely after updating.

## Amazon users

If you use Amazon Creators API, open the Amazon account settings and save the credential version associated with your credential:

- `3.1`
- `3.2`
- `3.3`

Existing configurations with the field left blank retain legacy endpoint inference for compatibility.

## Compatibility

Target: **KOReader 2026.07+**

Current metadata workflow: **EPUB**

## SHA-256

`metadata_scraper_koreader_v0.1.3.zip`

`a26e523a6284466c631612cfc8e935f557e560e898b6a750d5488ee621a232ba`

## What's next

Larger features remain on the roadmap, including:

- refresh from previously saved provider records.
- richer interactive batch review/reporting.
- multi-revision metadata history.
- provider/source preferences.
- safer library/file organization.
- audiobook metadata support.

# v0.1.2 · 2026-08-15

This release focuses on provider reliability, easier maintenance, and better support for modern Kindle setups.

### Highlights

- Fixed **Hardcover authentication** to correctly use `Authorization: Bearer <token>`.
- Fixed **Hardcover searches returning “No matches found”** despite valid results.
  - Supports Hardcover's current Typesense-backed response format.
  - Handles flat result arrays.
  - Handles `hits[].document`.
  - Handles arrays of hit objects.
  - Handles JSON-encoded result payloads.
  - Returns clearer diagnostics if Hardcover changes its response format again.
- Improved **Google Books rate-limit handling**.
  - Google Books now uses your own API key instead of relying on anonymous/shared quota.
  - HTTP `429` and quota-related `403` responses are handled with cooldown/backoff.
  - `Retry-After` is respected where provided.
  - Other enabled providers can continue working when Google Books is temporarily unavailable.
- Added a built-in **plugin update checker and installer**.
  - Manual **Check for updates** option.
  - Optional automatic checks, at most once every 24 hours.
  - Automatic checks do not turn Wi-Fi on by themselves.
  - Updates are fully staged before installation.
  - Existing plugin files are backed up before replacement.
  - Failed installations attempt to roll back automatically.
  - The updater follows the repository's **latest published GitHub Release**, not arbitrary commits on `main`.
- Added and documented support for modern Kindle installations using KOReader's **`kindlehf`** build.
- Greatly expanded the README with detailed installation, manual updating, credential setup, troubleshooting, rollback, recovery, and release-maintainer guidance.

### Confirmed working

Hardcover authentication and search have been successfully tested with real searches, including **Dungeon Crawler Carl**.

A confirmed modern Kindle setup is:

- Kindle Coloursoft
- Firmware 5.19.5
- Vera jailbreak
- KOReader `kindlehf`
- KOReader 2026.07+

### Providers

#### Open Library

- Enabled by default.
- No API key required.

#### Google Books

- Requires your own Google Books API key.
- Includes improved handling for quota and rate-limit responses.

#### Hardcover

- Requires a Hardcover API token.
- You may enter either the raw API token or a value already beginning with `Bearer `.
- The plugin normalises the value so it will not accidentally send `Bearer Bearer <token>`.

#### Amazon

Requires valid Amazon Creators API credentials:

- Credential ID
- Credential secret
- Partner Tag
- Marketplace
- Search index

Amazon integration uses the official **Creators API** and does not scrape Amazon HTML pages.

## Updating from v0.1.0 / v0.1.1

For this release, perform one manual update:

1. Exit KOReader completely.
2. Extract the release ZIP.
3. Copy `metadata_scraper.koplugin/` over the existing `koreader/plugins/metadata_scraper.koplugin/` folder.
4. Choose **Merge** and/or **Replace** when prompted.
5. Do **not** delete `koreader/settings/metadata_scraper.lua`.
6. Safely eject the Kindle.
7. Restart KOReader completely.

Your existing provider credentials should remain intact because they are stored separately from the plugin code.

After installing v0.1.2, future published releases can be checked from:

**Metadata Scraper → Check for updates…**

## Fresh installation

Copy the complete plugin folder to:

`koreader/plugins/metadata_scraper.koplugin/`

The final structure should look similar to:

- `metadata_scraper.koplugin/_meta.lua`
- `metadata_scraper.koplugin/main.lua`
- `metadata_scraper.koplugin/README.md`
- `metadata_scraper.koplugin/update.json`
- `metadata_scraper.koplugin/lib/http.lua`
- `metadata_scraper.koplugin/lib/matcher.lua`
- `metadata_scraper.koplugin/lib/updater.lua`
- `metadata_scraper.koplugin/lib/util.lua`
- `metadata_scraper.koplugin/lib/writer.lua`
- `metadata_scraper.koplugin/providers/amazon.lua`
- `metadata_scraper.koplugin/providers/googlebooks.lua`
- `metadata_scraper.koplugin/providers/hardcover.lua`
- `metadata_scraper.koplugin/providers/openlibrary.lua`

Make sure you do **not** accidentally create a nested folder such as:

`metadata_scraper.koplugin/metadata_scraper.koplugin/main.lua`

Restart KOReader after installation.

## Metadata behaviour

The plugin can write KOReader-native custom metadata including:

- Title
- Authors
- Series
- Series index
- Language
- Keywords / genres
- Description
- Custom cover

Publisher, publication date, ISBNs and provider IDs may be shown during matching, even where KOReader does not expose them as writable custom metadata fields.

The plugin does **not** rewrite or modify the EPUB itself.

## Batch mode

Batch mode remains intentionally conservative:

- Current folder only
- Non-recursive
- Maximum 20 EPUBs per run by default
- Automatic application only for matches scoring 90% or higher by default

These safeguards reduce accidental edition mismatches and unnecessary API requests.

## Update system

The built-in updater:

1. Checks the repository's latest published GitHub Release.
2. Reads the tagged `update.json` manifest.
3. Verifies that the manifest version matches the release version.
4. Downloads all required files into a staging directory.
5. Backs up existing plugin files.
6. Replaces files only after all downloads complete successfully.
7. Attempts rollback if installation fails.

Restart KOReader after an update so the new Lua modules are loaded.

> The updater checks **published GitHub Releases** only. A fix merged into `main` will not be offered automatically until a new release is published.

## Notes

- EPUB files are never rewritten.
- Metadata and custom covers are stored through KOReader-native sidecars/settings.
- API credentials are stored locally in KOReader settings and are not encrypted by this plugin.
- Hardcover's API is still in beta and may change.
- Amazon Creators API availability depends on your Amazon Associates / Creators API eligibility.
- The plugin targets KOReader 2026.07+ and currently focuses on EPUB files.

For detailed setup, credential configuration, manual update procedures, troubleshooting, rollback, and provider-specific notes, see the README.

# v0.1.0 · 2026-08-14

**Initial release of Metadata Scraper for KOReader.**

Supports Hardcover, Amazon Creators API, Google Books and Open Library; KOReader-native metadata sidecars and custom covers; match scoring; configurable metadata fields; bounded folder batch processing; and Zen UI-friendly controls. Targeted against KOReader 2026.07.
