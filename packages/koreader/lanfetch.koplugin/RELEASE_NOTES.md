# v1.3 · 2026-08-18

## [v1.3]

### UI and interaction

- Rebuilt the keypad matrix with high-contrast bordered button rows sized for octet inputs.
- Added a prominent inverted black download button with blitbuffer contrast.
- Added thin borders to the top action strip, micro-nav strip, and new preset button.
- Replaced raw path text with a full-width URL/edit bar beneath octet segments, using middle-ellipsis truncation.
- Tapping the URL mirror bar opens alphanumeric mode with KOReader’s native virtual keyboard.
- Removed emojis and non-standard symbols from dialogs, help text, and folder paths; now uses universally rendered Unicode BMP glyphs.
- Added explicit UI screen refresh calls on dialog close to prevent e-ink ghosting.
- Added a UI screenshot preview to README.md and screenshot.png.

## [v1.2]

### Startup and lifecycle hardening

- Plugin initialization now only registers menu items and dispatcher actions; no storage syscalls at boot.
- Settings loading, folder manager instantiation, base directory creation, and first-run onboarding are deferred until the plugin is first opened.
- Fixed startup crashes on legacy Android/Tolino devices caused by early KitKat MountService file access.
- Added `test_plugin_lifecycle.lua`, covering inert init, lazy state activation, onboarding flow, and flush semantics.

## [v1.1]

### Multi-format downloads and archive extraction

- Expanded support beyond PDF to include EPUB, HTML, Markdown, comics, and arbitrary files.
- Added Content-Type extension auto-resolution (e.g., `application/epub+zip` → `.epub`) for extensionless downloads.
- Integrated libarchive entry-by-entry extraction via KOReader’s ffi/archiver.
- Added automatic/opt-in ZIP decompression into collision-free subfolders, with zip-slip prevention and decompression bomb caps.
- Decompression failures complete softly and preserve the original archive file.

### Yieldable transport and session state machine

- Formalized download states: idle, probing, confirming, downloading, extracting, completed, failed, aborted, closed.
- Single cancellation path; safe retry reuses confirmed metadata; prevents zombie background coroutines.
- Added non-blocking short-poll socket loops across connect, TLS handshakes, sending, and streaming chunks.
- Mid-transfer cancellation is instant and does not freeze KOReader’s UI event loop.
- Extracted `http_hop.lua` for unified HTTP request dispatching, redirect following, and header parsing across preflight probes and actual transfers.

## [v1.0]

### Initial release

- Structured IPv4 input with four octets and port fields, a dedicated e-ink keypad, and auto-tabbing.
- Fast non-blocking UDP subnet probe to auto-fill local network prefixes.
- RFC 5987 Content-Disposition support for automatic remote filename resolution and size preflight checks.
- Target folder presets with quick tags (Inbox, Articles), tag ribbon paging, and native PathChooser base folder selection.
- Direct-to-disk streaming transfer with low memory footprint and immediate post-download open action.

**Full Changelog**: https://github.com/tzhvh/lanfetch.koplugin/compare/v1.0.0...v1.3

# v1.0.0 · 2026-08-18

## lanfetch.koplugin Initial Release

A high-speed, e-ink-optimized KOReader plugin for fetching PDFs, EPUBs, and archive files over your local
  network.
###  Installation
1. Download `lanfetch-v1.0.0.zip` below.
2. Extract `lanfetch.koplugin` into your KOReader `plugins/` directory:
    - **Kobo**: `/mnt/onboard/.koreader/plugins/`
    - **Kindle**: `/mnt/us/koreader/plugins/`
    - **Android**: `/sdcard/koreader/plugins/`
    - **Linux**: `~/.config/koreader/plugins/`
3. Restart KOReader.
