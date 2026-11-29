# v0.1.0 · 2026-10-23

﻿### Highlights in v0.1.0

- **Multi-Book Batch Preparation**: Convert and cache all unprepared Kindle books in the background with progress dialog and abort support, without needing to open books one-by-one.
- **Single-Book Background Preparation**: File Dialog option to prepare a single book without launching ReaderUI.
- **Amazon Daily Reading Goals & Whispersync Streaks**:
  - Automatic progress sync to Kindle's Reader Data Store on device sleep/suspend (`onSuspend`), keeping your Amazon Reading Insights streaks active even when leaving books open.
  - Automatic bootstrapping of missing `.yjf` KRDS sidecars for brand-new books never before opened in the native Kindle reader.
  - Non-blocking Whispersync cloud nudge via LIPC (`/usr/bin/lipc-set-prop com.lab126.todo scheduleTodo 1`) to sync over Wi-Fi.
  - Manual "Sync current book now" menu action to push progress at any time.
- **Enhanced Book Information**: Displays Kindle ASIN/cdeKey, preparation status, and sync details.

### Installation
1. Download `kindle-koplugin-armv7.zip` below.
2. Extract the `kindle.koplugin` folder to `/mnt/us/koreader/plugins/` on your jailbroken Kindle.
3. Restart KOReader.
