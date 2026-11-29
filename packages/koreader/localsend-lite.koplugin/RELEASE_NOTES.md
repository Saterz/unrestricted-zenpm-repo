# v0.1.4 · 2026-11-19


- Select multiple files directly in the send picker and submit them as a single transfer.
- Keep selections when paging within a folder. Clear them when navigating to another folder.
- Preview the batch list or long-press a file to view its details, a text excerpt, or an available cover.
- Keep the device list open after sending so the same batch can be reused or replaced.

# v0.1.3 · 2026-11-19


- Keep a fixed LocalSend Lite title above the receive status.
- Highlight device nicknames with corner brackets in discovery and transfer dialogs.
- Show a bulleted file list in the receive confirmation and paginate batches at five files per page. Accepting from any page accepts the whole batch.
- Add KOReader emulator screenshots to the English and Chinese READMEs.

# v0.1.2 · 2026-11-18

- Show the current file, file and batch progress, transfer speed, and the number of files saved.
- Add Simplified and Traditional Chinese interface translations.
- Keep Kindle startup responsive while firewall commands run with time limits.
- Add rotating diagnostic logs for sending, receiving, and startup. On Kindle, find them under `koreader/settings/`.
- Verify a four-file batch against the official LocalSend CLI and a delayed fourth upload in loopback tests.

Extract `localsend-lite.koplugin` into KOReader's `plugins/` directory and restart KOReader. See the [installation instructions](https://github.com/bbsteel/koreader-localsend-lite/blob/main/README.md#install) or [中文说明](https://github.com/bbsteel/koreader-localsend-lite/blob/main/README.zh-CN.md).

# v0.1.0 · 2026-11-18

First public release of LocalSend Lite for KOReader.

- Install the `localsend-lite.koplugin` directory from the ZIP, then restart KOReader.
- Open **Tools → LocalSend Lite** to send or receive files.
- See the repository for English and Simplified Chinese documentation and the non-interactive Linux CLI.

Verified on Linux against KOReader v2026.07.1 and the official LocalSend CLI 1.18.2. This release still needs a Kindle Paperwhite 2 hotspot test.
