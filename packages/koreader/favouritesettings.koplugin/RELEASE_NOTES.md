# v1.1.0 · 2026-09-29

Thanks to jlinear and Gormagon on MobileRead for the reports. All three are in **Quick actions**.

### Fixed

- **Only the first quick action of a session was saved.** Adding a second or third did nothing until KOReader was restarted. The flag Dispatcher uses to report an edit was being caught in a way that only worked once.
- **Tapping a quick action did nothing.** Actions are sent as events to whatever is on top of the screen, and that was the still-open menu, which swallowed them. The menu now closes first, the way QuickMenu already does.
- **The QuickMenu options did nothing.** *Execute*, *Execute one by one*, *Show as QuickMenu*, *QuickMenu position* and the rest configure how a whole *set* of actions runs together. Favourites run one at a time from the tab, so none of it applied — those options are gone from the submenu.

### Also

- A quick action that does not apply where you are (a fixed-layout action while reading an epub, a reader action in the file browser) is greyed out instead of silently doing nothing.
- The README now has screenshots.

### Installing

Unzip `favouritesettings.koplugin-v1.1.0.zip` into KOReader's `plugins/` folder and restart. The zip already contains a correctly named `favouritesettings.koplugin/` directory, so there is nothing to rename — unlike GitHub's "Download ZIP" button, which gives you `-main` on the end and will not load.
