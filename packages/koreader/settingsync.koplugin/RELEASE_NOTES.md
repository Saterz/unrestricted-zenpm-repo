# v0.2.1 · 2026-12-20

## What's fixed

- Review titles, conflict prompts, sync summaries, profile listings and gesture details now use natural singular and plural forms, including "1 setting differs".
- Simplified and Traditional Chinese translations cover all 159 messages.
- KOReader now reads the plugin ID from the folder name without a deprecated metadata warning.

## Install or upgrade

Back up your existing plugin folder. Extract settingsync.koplugin-0.2.1.zip into KOReader's plugins directory, replacing only settingsync.koplugin. Restart KOReader.

## Verification

Lint, translation checks, 33 regression tests, upgrade and rollback checks, and both loopback WebDAV adapters passed. Six launches in the sibling KOReader SDL emulator covered push, pull, conflict resolution, persistence, repeat sync and offline handling. Physical input, e-ink refresh and manual account entry remain untested.

SHA-256  ac68b832568d3cfade03b2624e0078555a295a92e21f486dd3bcac7762ebf81a

# v0.2.0 · 2026-12-20

## What's new

- Sync now reports completed changes and keeps the previous sync time when a transfer fails or review is incomplete.
- Conflict review and cross-device restore preserve unselected settings. If a backup changes during review, compare again before applying.
- WebDAV works on local networks without internet access. Device listings distinguish incomplete results from empty backups.
- The diff viewer handles mixed keys, false values and cloud-only selections more reliably.

## Install or update

Download **settingsync.koplugin-0.2.0.zip** below. Exit KOReader, extract the archive into the KOReader plugins directory and restart. For upgrades, back up your settings and replace only the settingsync.koplugin folder.

Before the first sync, review **What to sync**. Enabled groups can include passwords and API keys in plain text. Use the same WebDAV folder and profile on both readers to share settings. Sync one reader at a time.

[English guide](https://github.com/Cusanity/settingsync.koplugin/blob/v0.2.0/README.md) · [简体中文](https://github.com/Cusanity/settingsync.koplugin/blob/v0.2.0/README_zh.md)

## Verification

31 automated regression tests passed, along with loopback WebDAV tests for both adapters and simulated upgrade and rollback checks. Native KOReader launches and physical Kindle and Kobo testing remain unverified.

ZIP SHA-256 `c9da82064f01f7d110a884c728d1e6b5ac5775a531c37021cb818d35a33cac13`
