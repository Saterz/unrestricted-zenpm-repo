# v0.9.0-beta.1 · 2026-12-30

# BookBasket for KOReader v0.9.0-beta.1 — Discover

Public pre-release for ARMv7 Kindle; experimental ARMv7 Kobo.

## New: BookBasket Discover
- Live Hardcover trending charts (week, month, 3 months, year and all time).
- Browse title, confirmed author, publication year, rating and synopsis.
- On-demand grayscale cover art resized for e-ink.
- Up to three public non-spoiler community reviews.
- Copy title, author, or both into the editable BookBasket search field without automatically searching or downloading.
- Personal read-only Hardcover API key; no shared credentials. Temporary key storage and disconnect option. A full device reboot may require re-entering the key.

## Also new since beta.5
- Sequential download queue with progress, one transient retry, skip and cancel, failure summary and retry failed.
- Optional removal of newly saved books from the basket (off by default).
- Prior basket, navigation and library tools retained.
- The experimental Open Library lookup was removed before publication.

## Tested / limitations
- Go regression tests, Lua Discover and prior feature mocks, ARMv7 build and ZIP checksum passed.
- Physical Kindle Hardcover HTTPS, ranking, cover resizing, explicit author roles and public review retrieval passed in the earlier standalone probe.
- Maintainer reported the integrated Discover screens and copy actions working, and the connection survived a KOReader restart.
- Queue failure handling tested with synthetic fixtures and mocks. Successful end-to-end live queue transfers were not validated in this candidate.
- Full device reboot persistence, wider Kindle models, stock KOReader, physical Kobo and Storefront upgrade remain untested.
- The exact tested ZIP is unchanged, so its embedded README retains candidate/test wording. See the repository README for public setup instructions.

## Installation
Use the attached compiled ZIP or enable pre-release updates in Storefront and select `v0.9.0-beta.1` once its catalogue refreshes. Back up the plugin and settings first, restart KOReader, and check About. For Discover, create a personal read-only Hardcover API key with catalogue and public social/review permissions; do not grant write scopes.

SHA-256: `af8b880410180af64b8b4858adeebfbb742669f8bbc62fb6ee6d46b89d694f6e`

BookBasket does not host books or verify copyright status. Access and download only content you have permission to use. Hardcover metadata and review content are attributed to Hardcover; BookBasket is independent of Hardcover.

# v0.7.0-beta.5 · 2026-12-29

# BookBasket for KOReader v0.7.0-beta.5

A small public pre-release focused on basket management.

## New
- Remove one book, multiple books, or every book from My basket.
- Multi-select supports Select page, Select all across pages, and Clear selection.
- Confirm before removing selected entries, including single-book removal.
- Selection and bulk removal support legacy/non-EPUB basket entries; download selection retains the existing 30-EPUB limit.
- Removal affects only the basket, not downloaded EPUBs, reading data or download history.

## Testing and compatibility
- Go regression tests, Lua selection and existing UI regression mocks, and the Linux ARMv7 build passed.
- The maintainer reported the basket update working on Kindle Paperwhite 10th generation with KOReader/ZenOS.
- A transient provider connection issue was reported resolved; no network, TLS or download workflow changes are included in this update.
- Kobo remains experimental. Physical Kobo, stock KOReader and Storefront beta.5 upgrade testing remain pending.
- Wi-Fi reconnection is on demand; continuous Wi-Fi hold is not implemented.

## Installation

Use the attached compiled `bookbasket.koplugin.zip`. In Storefront, enable pre-release updates and select `v0.7.0-beta.5`. Back up your plugin and settings, restart KOReader and check the UI/backend versions.

SHA-256: `ae852e645e2bcbb27434bbde68ba874e5b4c20e010c5c949e90c6e5f2b41fcc5`

The exact tested ZIP remains unchanged, so the embedded README retains test-candidate wording. The repository README and these release notes reflect the public pre-release status.

BookBasket does not host books or verify copyright status. Only access or download content you have permission to use.

# v0.7.0-beta.4 · 2026-12-28

# BookBasket for KOReader v0.7.0-beta.4

A public pre-release addressing community feedback about Wi-Fi, navigation and download directories.

## Changes
- Native KOReader connectivity prompts before network operations, with on-demand reconnection after idle Wi-Fi disconnection.
- Improved Back navigation in secondary menus and deferred panel transitions.
- Native folder chooser for download and move destinations, with path validation.
- Device-specific Kindle and Kobo storage defaults; legacy Kobo settings migration without moving existing books.
- Shorter connection errors with a separate technical details screen.

## Compatibility and testing
- Kindle Paperwhite 10th generation (ARMv7, KOReader 2026.07.1 with ZenOS): beta.4 UI and backend, folder picker, synthetic library navigation and Wi-Fi/connection setup tested on hardware.
- Go regressions, Lua mocks, package integrity, Kindle LuaJIT syntax, storage checks and simulated Kobo paths passed.
- Kobo ARMv7: experimental. A community tester reported beta.3 search, basket and EPUB transfer working; beta.4 still needs physical Kobo validation.
- Beta.4 stock KOReader, full transfer workflow and Storefront upgrade remain unverified.
- Wi-Fi reconnects when requested; continuous idle Wi-Fi hold is not implemented. Global sleep and Wi-Fi preferences remain unchanged.
- Strict TLS remains the default. Legacy server keys require explicit approval; first-use inspection does not independently authenticate the server.

## Installation
Use the attached compiled `bookbasket.koplugin.zip` only. Storefront users can enable pre-release updates in Versions. Back up plugin, settings and reading data before installing. Restart KOReader and verify UI and backend versions.

SHA-256: `03ad8039ef407e45976bd935925f48b11c6739c748b4741143f49a8537a60839`

The ZIP is the byte-for-byte Kindle-tested candidate, so its bundled README still uses test-candidate wording. The repository README and these release notes reflect the current pre-release status.

BookBasket does not host books or verify copyright status. Only access or download content you have permission to use.

# v0.7.0-beta.3 · 2026-12-27

# BookBasket for KOReader — v0.7.0-beta.3

First community beta candidate: a standalone Kindle ARMv7 KOReader plugin, separate from the original BookBasket terminal application.

## Features

- Native e-ink interface, with an optional ZenOS navigation shortcut
- IRC catalogue discovery, provider selection and cached results
- Multiple selection, basket and EPUB transfer workflows
- Download history and opening locally stored EPUBs in KOReader
- Title - Author filename previews, collision-safe cleanup, confirmation for deletion and library moves
- Strict TLS by default, explicit first-use server-key inspection/approval, exact-key checks on subsequent pinned connections, and connection diagnostics

## Installation

**Kindle ARMv7 only.** Runtime tested on the Kindle Paperwhite 10th generation with KOReader 2026.07.1 and ZenOS 4.4.2. Other platforms and stock KOReader are not validated.

**Storefront beta:** If BookBasket is discoverable, select this exact pre-release from Versions. Do not install from a source branch; the compiled backend is only in the attached release archive. Storefront installation has not yet been verified. Manual installation below remains the fallback.

Download `bookbasket.koplugin.zip` and `SHA256SUMS`. Extract the ZIP and copy the `bookbasket.koplugin` folder into `koreader/plugins/` on a compatible Kindle. Restart KOReader and open BookBasket from Tools. See the README for detailed installation, connection setup and removal instructions.

No Termux, SSH or compiler is required by the installed plugin. No books, personal settings, cached catalogue data or credentials are included.

## Tested

- Kindle Paperwhite 10th generation, Linux ARMv7
- KOReader 2026.07.1 with ZenOS 4.4.2
- Go regression suite, package checksum, clean backend defaults and synthetic filename cleanup
- Actual packaged Lua interface, first-use certificate inspection/cancellation, explicit key approval, live registration and repeat registration
- Actual UI filename cleanup using a disposable synthetic fixture

## Known limitations

- Beta quality. Stock KOReader without ZenOS, other Kindle models, USB installation from a different computer, Kobo, PocketBook and Android have not been validated for this package.
- The legacy IRC server certificate may not pass strict TLS checks. Prefer an independently confirmed public-key fingerprint. First-use key approval is optional and carries an interception risk; comparison with an observed key does not independently establish server identity. Unexpected key changes are rejected.
- IRC availability, catalogue providers and DCC transfers depend on third-party services. The live connection and cleanup flow has been verified in this candidate; prior development versions also exercised live catalogue and download workflows.
- BookBasket does not host books or verify the copyright status of content available through third-party services. Users are responsible for ensuring they have permission to access and download content. Keep backups of your reading data.

## Licence

MIT, with original OpenBooks and BookBasket copyright notices retained. Compiled dependency notices and Go licence files are bundled with the release.

Please report device/KOReader version, plugin version and a redacted error excerpt in Issues. Do not share personal settings, books, credentials or unredacted logs.
