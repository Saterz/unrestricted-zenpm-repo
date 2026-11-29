# v1.0.0 · 2026-08-05

Shows the **current book cover on the PocketBook sleep / lock screen**, replacing the default "ZZZ" image.

PocketBook reads that screen from `system/resources/Line/taskmgr_lock_background*.bmp`, and nothing writes those files. This patch copies KOReader's cover image there whenever it updates.

It does **not** touch `system/logo/offlogo/pb_shutdownlogo.bmp` — that one is selectable in the firmware's settings. For the shutdown image, set *Personalize → Logos → Power-off Logo* to **Random logo**.

## Install

Drop `2-pocketbook-lockscreen-cover.lua` into `/mnt/ext1/applications/koreader/patches/`, restart KOReader, open a book. Keep the `2-` prefix — it sets load order.

Requires KOReader **2026.03+** and the `coverimage` plugin. Full setup in the README.

## Tested on

PocketBook Era (PB700), firmware 6.8, KOReader v2026.07.1. Other models likely work but are untested.

## Known behaviour

PocketBook caches the lock image in memory, so after starting a new book the sleep screen may show the previous cover until you power cycle. Firmware behaviour, not fixable from KOReader.
