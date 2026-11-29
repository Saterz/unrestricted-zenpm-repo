# v1.1.1 · 2026-09-21


### Fixed

- Removed full CWNG shelf reconciliation from KOReader `ReaderReady`, so opening
  an EPUB/CBZ no longer waits behind a whole-library shelf scan and remote book
  identity lookups.
- Automatic shelf refresh is now scheduled after network connection, delayed
  until the reader is usable, and limited to one run every 10 minutes.
- Recently unresolved checksum-to-book mappings are negatively cached for 24
  hours during automatic sync instead of issuing the same progress + annotation
  requests on every refresh. Manual shelf/metadata sync bypasses that cooldown
  and retries immediately.
- Generated cover images (`.cover.jpg`, `.cover.png`, and other image formats)
  are excluded from the device book inventory used for shelf reconciliation.
  KOReader exposes image document providers, which previously caused those
  assets to be treated as candidate CWNG books.

### Changed

- Manual **Sync CWNG shelves to KOReader Collections now** remains an immediate
  full reconciliation and forces retry of previously unresolved books.
- Reading-progress synchronization remains on the normal document-open path;
  only library-wide shelf work was moved out of it.

# v1.1.0 · 2026-09-21


### Added

- Optional synchronization of CWNG book metadata into KOReader custom metadata
  sidecars without replacing or re-downloading the local book file.
- Manual **Sync CWNG book metadata now** action.
- Optional **Sync CWNG book metadata with shelves** toggle so the normal shelf
  refresh can also keep metadata current.
- OPDS metadata parsing for title, authors, series, series index, language,
  tags/keywords and description.
- Metadata ownership tracking per book and field.

### Changed

- CWNG OPDS is also the authoritative metadata source for fields CWSync manages.
- Existing KOReader custom metadata is treated as user-owned and is not adopted
  or overwritten by default.
- When CWSync previously wrote a field, later CWNG edits are propagated only
  while the local value still matches the last CWSync-written value.
- A manual KOReader edit to a CWSync-managed field automatically makes that
  field user-owned; subsequent metadata syncs leave it untouched.
- Metadata cache invalidation and KOReader metadata-change events are emitted
  after successful updates so browser/reader views can refresh without changing
  the underlying EPUB/PDF.

### Compatibility

- Metadata sync uses the OPDS catalog and checksum-to-`calibre_book_id`
  resolution already available in CWNG 4.1.43.
- Cover synchronization is intentionally not included in this release.

# v1.0.3 · 2026-09-21


### Changed

- Native KOReader Collection names now match their CWNG shelf names exactly.
  The automatic `[CWNG xxxx]` account suffix is no longer shown.
- Account scoping remains internal to CWSync state rather than being encoded in
  the visible Collection name.
- Existing CWSync Collections created by 1.0.0-1.0.2 with a
  `[CWNG xxxx]` suffix are migrated to the clean shelf name on the next
  successful shelf sync.

### Fixed

- Added preflight collision protection before changing KOReader Collections.
  CWSync now refuses to overwrite an existing unmanaged KOReader Collection or
  silently merge same-name Collections from different CWNG accounts.
- Duplicate same-name shelves within one CWNG account are rejected explicitly
  because KOReader cannot represent them as two distinct native Collections
  without changing their visible names.
- Shelf-name swaps are applied safely by removing the previous managed names
  before creating the replacement Collections.

# v1.0.2 · 2026-09-21


### Fixed

- Stopped the automatic `NetworkConnected` hook from calling the newer
  queued-book delivery pipeline on CWNG 4.1.43.
- Removed the remaining automatic probe of
  `PUT /kosync/syncs/inventory` on stable CWNG servers, preventing silent
  HTTP 405 responses in the KOReader log.
- Automatic network synchronization now refreshes shelves through the
  stable OPDS-based path instead.

### Changed

- Queued-book delivery remains available as an explicit manual action for
  CWNG servers that implement the newer device-capability endpoints.

# v1.0.1 · 2026-09-21

CWSync 1.0.1 for KOReader. Preserves Calibre-Web NextGen shelf order in native KOReader Collections, including books already present from OPDS downloads.
