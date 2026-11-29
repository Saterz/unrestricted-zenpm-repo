# v1.1.2 · 2026-11-25

Copy `lardo.koplugin/` from the attached zip into `koreader/plugins/`,
or install it from the KOReader AppStore plugin.


**Full Changelog**: https://github.com/ArturZurawski/lardo.koplugin/compare/v1.1.1...v1.1.2

# v1.1.1 · 2026-09-23

Copy `lardo.koplugin/` from the attached zip into `koreader/plugins/`,
or install it from the KOReader AppStore plugin.


**Full Changelog**: https://github.com/ArturZurawski/lardo.koplugin/compare/v1.1.0...v1.1.1

# v1.1.0 · 2026-09-23

**Reading**
Full-screen reading view, edge to edge: no dialog frame, no oversized title bar. A recipe is split into chapters — description, ingredients, instructions, notes — with the ingredients one key press (S) away, so you never scroll past the other three while cooking. Jumping to them is also a Dispatcher action, bindable to any key or gesture.
Reading position bar split per chapter, each segment under its chapter's name; movable to the bottom edge, the right edge, or off.
Font size and typeface from everything KOReader has installed, applied to the recipes and to the list.
Keep the recipe on screen. A Kindle blanks the screen on a timer it gives you no setting for. Lardo tells the device otherwise every four minutes while a recipe is open, and holds off KOReader's own auto-suspend at the same time.
Status in the corner of the header: battery, clock, Wi-Fi, and a letter while the screen is being kept on — arrangeable, and redrawn on the interval you pick.

**Finding a recipe**
Type to filter by name, description and tags. On a keyboard device the letters go straight into the list; on a touch screen tapping the count turns that same line into a real field with the keyboard under it, narrowing the list on every letter. Nothing to confirm.
Tags on the rows, next to the time.
Sort by name, newest, recently changed, or favourites first — stars come from Mealie.

**Getting there**
Start with Lardo instead of the file browser, from Settings → File browser or Lardo's own menu.
A "book" in the library: Lardo.lardo, in a folder of your choosing, that opens Lardo when tapped.
One menu, and it is KOReader's own — Tools → Lardo, with an optional tab of its own in the menu's top row.

**Offline and the network**
Recipes live on the device, one file each, read when opened. For 300 recipes that is ~190 kB kept in memory instead of ~1.7 MB.
One network operation. Refresh fetches the index and every recipe that is new or changed, in a single Wi-Fi session, then hands the radio back to KOReader. It stops after three failures in a row rather than spending minutes on a connection that is gone.
Configuration over USB: server address and API token in a plain lardo.conf, re-read whenever it changes, and written back when you change either from inside KOReader. Nothing is ever written to the server.

**Interface**
Polish translation of the plugin's own interface, plus chapter wording for nine languages.
The top of the screen is the menu, the way it is everywhere else in KOReader: tap it on the list or in a recipe. A ✕ at the end of a recipe's header is the way out; on a keyboard device the Back key is.

# v1.0.0 · 2026-09-16

initial

Copy `lardo.koplugin/` from the attached zip into `koreader/plugins/`,
or install it from the KOReader AppStore plugin.


**Full Changelog**: https://github.com/ArturZurawski/lardo.koplugin/commits/v1.0.0
