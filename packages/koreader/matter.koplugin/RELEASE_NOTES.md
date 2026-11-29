# v1.4.0 · 2026-05-13

## Matter KOReader Plugin v1.4.0

First published release for this fork.

### Highlights
- EPUB output with real table of contents, cover image support, and richer metadata.
- Improved Matter Markdown rendering, including linked images, titled images, and better image layout in EPUBs.
- Reading progress sync:
  - Pulls Matter progress forward on open without jumping backward.
  - Adds manual reader actions to pull or push progress for the current article.
  - Adds auto-push on close with no-downgrade safeguards.
  - Queues failed/offline progress pushes for retry.
- Improved network timeout handling for API and image downloads.
- Offline pending URL queue and progress-drain visibility improvements.
- Bulk download, post-download actions, and article management improvements.

### Install
Download `matter.koplugin-v1.4.0.zip`, unzip it, and copy `matter.koplugin` into your KOReader `plugins/` directory.
