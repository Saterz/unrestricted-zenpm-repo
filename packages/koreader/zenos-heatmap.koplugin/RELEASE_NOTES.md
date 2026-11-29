# v0.1.4 · 2026-09-16

- Cells stay square. When the row height limits them, the graph is centred with its edges brought in instead of being stretched to the row width.
- The widget reports its painted edges to ZenOS, so the space above and below the heatmap now matches the other rows.

# v0.1.3 · 2026-09-15

- The heatmap no longer counts against Home's size budget in ZenOS's Widgets list: switch it, and anything else, on in any order; Home shrinks the other widgets a little to make room. Nothing in ZenOS is changed on disk.
- Year to date is the graph alone again, one Home row; ZenOS's Reading stats widget stays ZenOS's. The 0.1.2 "ZenOS stats above the year graph" toggle is gone.
- Month and 3-month now fit any row height, down to one row; 3-month is centred when no stats sit beside it; the year fills the row width with the typical week off and centres in taller rows.
- Month: a thin hairline under the typical-week tracks, matching the row graphs.
- The "days read" stat is captioned as such.

# v0.1.2 · 2026-09-14

- **Show on Home** in the plugin menu switches the widget on even when ZenOS's Widgets list says Home is full; ZenOS then shrinks the other widgets a little.
- Today's cell wears a thick border around it at every size.
- **ZenOS stats above the year graph** (on by default): the three numbers of ZenOS's Reading stats widget in a row over the year graph, so the widget can stand in for that row. The year then takes two Home rows in automatic height; switch it off for one row.
- Month labels stay whenever they are on, shrinking with the cells in a short row; year cells widen to fill the row.
- The stats follow the font size of ZenOS's Reading stats widget.

# v0.1.1 · 2026-09-14

Fixes the widget asking for more Home space than it uses: Automatic height is now one Home row for the year to date view and two for the 3-month and Month views (they were two and three). An Extra small height option is added.

If ZenOS reports not enough Home space, another widget has to give up a row: the Book strip in two-row mode takes five, the Featured book three and a half, Reading stats one.

# v0.1.0 · 2026-09-14

First release.

A Reading heatmap widget for the ZenOS Home page: a calendar of minutes read for the year to date, the last 3 months, or the month, with weekday letters, your typical week drawn as shaded tracks, today marked, and shading relative to your own average or at fixed thresholds. In the 3-month and month ranges two of ZenOS's reading stats sit beside the graph.

Install: unzip into koreader/plugins/ so that koreader/plugins/zenheatmap.koplugin/ exists, restart KOReader, then enable the widget under Zen Settings > Home > Widgets > Reading heatmap. Settings are in the KOReader menu under More tools > Reading heatmap.

Needs ZenOS 3.0 or newer (tested on 3.3.0-alpha16) and KOReader 2026.07 or newer.
