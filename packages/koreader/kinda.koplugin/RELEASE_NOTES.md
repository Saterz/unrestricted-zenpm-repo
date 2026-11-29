# v2.2.1 · 2026-11-29

- **Faster Store**: covers use thumbnails everywhere, are saved on the device, and catalogue pages are kept for 6 hours, so the Store and big lists open in a few seconds after the first visit.
- **Filter on long Store lists**: find in the list by title or author, sort by title or author, and the catalogue's own filters where it has them. Tap "Page 1 of N" to jump to a page.
- **Side buttons** (page up / page down) now turn pages in Settings, the Store, Up next, Go To and the page browser.
- **Updates**: Check for updates retries a failed connection before giving up, with a clearer message if it still can't connect.

Install: unzip into KOReader's plugins folder, or use Kinda → Check for updates.

# v2.2.0 · 2026-11-29

- **Store**: a cart beside the search box on Home and in the Library opens a Kindle-style store over KOReader's OPDS book catalogues (Standard Ebooks, Project Gutenberg, Internet Archive and any you add). Browse, search where the catalogue allows it, download (EPUB first, other formats on request), then Read now or Add to Up next. Tap the catalogue name to switch, add or edit catalogues.
- **Store sources for plugin authors**: other plugins can add themselves to the Store (see the README).
- **Up next list**: UP NEXT and "+N MORE" on Home now open Kinda's own list with covers, instead of an empty collection screen.
- **Plugin store**: if the App Store plugin is installed, Settings and the Library ⋮ menu get a Plugin store entry for finding and updating plugins.

Install: unzip into KOReader's plugins folder, or use Kinda → Check for updates.

# v2.1.0 · 2026-11-28

- Kindle-style ⋮ menu in the Library
- Interface size setting (Standard / Large / Extra large), Large by default: bigger toolbar, Aa sheet, Settings, control centre and menus
- Check for updates no longer freezes the screen while it checks
- Settings page titles refresh after changing a value

Install: unzip into KOReader's plugins folder, or use Kinda → Check for updates.

# v2.0.0 · 2026-11-28

The first public release of Kinda: a Kindle-like interface for KOReader.

**What's in it**
- Home screen: your library, Up next, new books, search
- Library: filter and sort row, scrollbar pager, Kindle-style top bar
- Bottom bar: Home | current book cover | Library
- Reading toolbar (tap the middle or top of a page): Aa with Themes / Font / Layout / More tabs, Go To contents list, page browser, search, bookmark, time left in chapter
- Settings page in place of KOReader's tabbed menu (with search, and "All settings" for the original menu)
- Control centre (swipe down from the top): Wi-Fi, dark mode, rotate, refresh
- Lock screen with time, date and a quote (Kobo, Kindle, PocketBook; preview it on any device)
- Check for updates, built in

**Install:** download `kinda-v2.0.0.zip`, unzip it, copy the `kinda.koplugin` folder into KOReader's `plugins` folder and restart KOReader. If you use ZenOS or another UI plugin, disable it first.

Tested on KOReader 2026.07 (Android, F-Droid build) on a Boox 6" e-ink tablet. The lock screen hasn't been tried on a real Kobo or Kindle yet.

Licence: PolyForm Noncommercial 1.0.0 (no commercial use).
