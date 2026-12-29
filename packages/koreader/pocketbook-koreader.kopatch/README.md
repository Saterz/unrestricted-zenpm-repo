# KOReader patches for PocketBook

Four [KOReader user patches](https://github.com/koreader/koreader/wiki/User-patches) that make KOReader on a PocketBook open books, switch books and start in dark mode as quietly as the PocketBook's own reader.

They were written for the **[PocKoBook plugin](https://github.com/alefaraci/pocketbook-suite)**, which makes KOReader look and behave like the PocketBook's reader, and work best with it. Two of them work on their own too.

>[!Important]
> **PocketBook only.** Tested only on a **PocketBook Era Lite (PB710)**, firmware 6.11, with **KOReader v2026.07.1**. Other PocketBook models may work. That hasn't been tried.

## The patches

| Patch | What it does | Needs |
| --- | --- | --- |
| [`2-pocketbook-no-opening-notice.lua`](2-pocketbook-no-opening-notice.lua) | No *Opening file…* message in the middle of the screen while a book opens, and no flash of the screen when it appears. What was on the screen (the PocketBook's home) stays until the book is there. | — |
| [`2-pocketbook-book-switch.lua`](2-pocketbook-book-switch.lua) | No old book on the screen when another one is opened from the PocketBook's home while KOReader is running: a blank *Loading…* page is shown instead, until the new book is open. | [`launcher/koreader.app`](launcher/koreader.app) |
| [`2-pocketbook-dark-mode.lua`](2-pocketbook-dark-mode.lua) | KOReader starts in the PocketBook's dark mode as it is now, before anything is drawn, and dark the way the firmware's own apps are. | the PocKoBook plugin |
| [`2-pocketbook-ui-text-size.lua`](2-pocketbook-ui-text-size.lua) | KOReader's interface text (menus, lists, dialogs) at the size of the PocketBook's own, about 17% smaller. The book's text is never touched. | — |

>[!Note]
> `2-pocketbook-dark-mode.lua` uses the plugin's own modules: without the [PocKoBook plugin](https://github.com/alefaraci/pocketbook-suite), or with its `system_night` switch off, it does nothing. The PocKoBook plugin's apps (Stats, Quotes, News) also run `2-pocketbook-ui-text-size.lua`, when it is installed, so they look as KOReader does.

## Install

With the reader connected over USB (it mounts as a FAT volume, the device's `/mnt/ext1`):

1. Copy the patches you want to `applications/koreader/patches/` (make the folder if it isn't there).
2. For `2-pocketbook-book-switch.lua` only: copy `launcher/koreader.app` to `applications/koreader.app`, in place of KOReader's own (keep a copy of that). One without the other does nothing.
3. Close KOReader before you copy, then power the reader off and on (a real shutdown).

To undo a patch, delete its file and restart KOReader. To undo the launcher, put KOReader's own `koreader.app` back.

>[!Warning]
> `launcher/koreader.app` replaces the file the PocketBook runs to start KOReader. It is KOReader's own PocketBook launcher with one change: when a book is opened from the home screen while KOReader is running, it waits up to a second and a half for KOReader to clear its screen. Keep KOReader's original, and put it back if KOReader no longer starts.

## Licence

The patches: MIT, see [`LICENSE`](LICENSE). `launcher/koreader.app` is KOReader's PocketBook launcher, changed, and stays under KOReader's licence, the [GNU AGPL v3](https://github.com/koreader/koreader/blob/master/COPYING).
