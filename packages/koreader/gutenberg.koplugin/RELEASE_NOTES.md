# v2.1.0 · 2026-12-05

Optimized for Kindle & Kobo KOReader:
- Anchors **Store** directly to the SimpleUI bottom navigation bar (settings/simpleui/sui_settings.lua -> simpleui_bar_tabs, plus legacy simpleui.lua support)
- Enables all 6 free global libraries by default (Project Gutenberg, Internet Archive, ManyBooks, OAPEN, Feedbooks Public Domain, Unglue.it)
- Adds Kobo /mnt/onboard/Books/UnlimitedLibrary auto-detection alongside Kindle /mnt/us/Books/UnlimitedLibrary
- Fixes multiline Lua string syntax and wraps source chips for 600x800 E-Ink screens
