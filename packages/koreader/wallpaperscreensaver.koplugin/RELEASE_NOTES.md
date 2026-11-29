# v1.0 · 2026-07-15

v1.0.0 — Initial release
Plugin for [KOReader](https://github.com/koreader/koreader) that automatically saves the cover of the book you're reading as an image, so you can use it as your device's screensaver/wallpaper.

Features
Automatically exports the current book's cover to /storage/emulated/0/Pictures/cover.png on open.
Skips re-export if the same book is reopened (avoids unnecessary writes).
Manual menu entry to force-update the wallpaper from the current cover.
Configurable output paths (wallpaper.koplugin/main.lua).
Bilingual README (English / Español).
Notes
On Android, KOReader needs the "All files" permission, or the write will fail silently.
On Onyx BOOX, the screensaver image must be selected manually the first time (Boox doesn't watch folders like Kobo does).
