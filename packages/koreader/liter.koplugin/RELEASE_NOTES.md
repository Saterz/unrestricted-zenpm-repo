# v1.0.1 · 2026-12-07

Bug-fix release.

- Fixed: the "You reached the end of chapter N" prompt (and the plugin's other messages and pop-ups) could stay on screen after closing a story and sit on top of KOReader's own dialogs, including the "Exit KOReader?" prompt. They now close together with the document.

The archive contains only what KOReader needs: unzip `liter.koplugin` into `koreader/plugins/` and restart.

# v1.0.0 · 2026-12-02

First release.

- Feeds: New stories, Top rated, Most read and Most comments (week / month / year / all time, per category)
- Popular tags and tag search, story search, **Surprise me**
- Story lists with rating and word count, a dot for stories already saved, long-press details with *More by this author* and *More like "tag"*
- Series: chapters are recognised, saved in their own folder, downloadable in one go; next / previous chapter from the menu and as gestures
- Settings in one place (filters, list display, series behaviour, cache), find in cache, continue reading

The archive contains only what KOReader needs. Unzip liter.koplugin into `koreader/plugins/` and restart KOReader; then open **Tools → Liter**.
