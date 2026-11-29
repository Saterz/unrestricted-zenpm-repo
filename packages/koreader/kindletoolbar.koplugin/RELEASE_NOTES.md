# v1.4.1 · 2026-10-03

A small update that completes the KindleOS gestures from v1.4.0.

### What's new
- **Swipe down from the top edge while the toolbar is open** now closes the toolbar and opens KOReader's menu, just like when you're reading. A quick swipe and a slow drag both work. If you use KindleUI, this opens its quick panel.
- A swipe down anywhere else on the toolbar does nothing, so it won't close it by accident.

### Update
Replace the `kindletoolbar.koplugin` folder in KOReader's `plugins` folder with the one in the zip below, then restart KOReader. Your settings are kept.

Built and tested on KOReader v2026.07.1.

# v1.4.0 · 2026-10-03

This release makes the toolbar open the way KindleOS does, lets its status bar match your home screen, and fixes two issues.

### What's new
- **Opens like KindleOS:**
  - **Swipe up** from the middle of the page, or from the very bottom edge, to open the toolbar. This works with both "Open the toolbar from" choices.
  - **Tap at the top** still opens the toolbar.
  - **Swipe down from the top** opens KOReader's menu again, as on KindleOS.
  - On your first start after updating, these gestures are switched to the new behaviour automatically. Each one can still be turned on or off in the settings.
- **Status bar matches your home screen:** if you use **KindleUI** or **SimpleUI**, the toolbar now shows your home screen's own status bar, with the same items, order and look. Add, remove or move an item there and the toolbar follows. Without one of these plugins, the toolbar keeps its own status bar. You can turn this off under **Status bar: same as the home screen**.

### Fixes
- **No page-turn animation while the toolbar is open:** turning pages from the toolbar no longer plays KOReader's page-turn animation. Normal reading still uses it if you've switched it on.
- **Swiping up from the bottom no longer jumps to another page:** before, the end of that swipe could land on the progress slider. The toolbar now ignores the rest of the swipe that opened it.

### Good to know
- Swiping up from the bottom used to open KOReader's settings panel (fonts, margins…). You can still open it with a tap just above the bottom edge or with the toolbar's **Aa** button, or get the old swipe back by turning off **Swiping up in the middle of the page opens the toolbar**.
- Swiping up does nothing in continuous (scroll) mode, where it scrolls the text.

### Update
Replace the `kindletoolbar.koplugin` folder in KOReader's `plugins` folder with the one in the zip below, then restart KOReader. Your settings are kept.

Built and tested on KOReader v2026.07.1.

# v1.2.3 · 2026-10-01

# v1.2.2 · 2026-10-01

More KindleOS polish, and a new choice of where on the page the toolbar opens.

### What's new
- **KindleOS-style back arrow:** the Library button now uses a thin "←" arrow instead of a chevron. It's centred on the word next to it and drawn at the same thickness as its letters.
- **Choose where the toolbar opens:** pick **Middle and top of the page** (the default) or **Top of the page only**. With "Top of the page only", tapping the middle turns the page as usual.
  - Change it in the settings under **Open the toolbar from**.
  - Or change it straight from the toolbar: **⋮ → Open Toolbar With…** shows the two choices in the same dropdown, with a ✓ next to the current one.
  - The finer switches (middle tap, top tap, swipe down) are still there for custom setups.
- **Smaller status bar:** the clock, Wi-Fi, battery percentage and battery icon are smaller, like on KindleOS.
- **⋮ menu:** "Open Toolbar With…" was added above "Toolbar Settings". If you've customised your ⋮ menu, it's added once, and you can remove it like any other item.

### Update
Replace the `kindletoolbar.koplugin` folder in KOReader's `plugins` folder with the one in **kindletoolbar.koplugin.zip** below, then restart KOReader. Your settings are kept.

Built and tested on KOReader v2026.07.1.

# v1.1.0 · 2026-10-01

A small update that makes the toolbar's status bar look like KindleUI's and tidies up the Library button options.

### What's new
- **KindleOS-style battery:** the battery is now a horizontal battery after the percentage ("82% ▭"), with a small bolt while charging. It replaces the old vertical icon.
- **Status bar matches KindleUI:** the clock, Wi-Fi icon, percentage and battery now use the same size, spacing and margins as KindleUI's top bar. It still works on its own: KindleUI and SimpleUI aren't needed.
- **Cleaner Library button options:** the choices are now simply *File browser, Library, Home screen, Authors, Series* and *Bookshelf*, without plugin names in brackets. Any choice your device can't use is greyed out:
  - Library and Home screen need a home-screen plugin (such as KindleUI or SimpleUI).
  - Authors and Series also need its "Browse by Author / Series / Tags" option switched on.
  - Bookshelf needs the Bookshelf plugin.
  - If your saved choice isn't available, the button opens the file browser.

### Update
Replace the `kindletoolbar.koplugin` folder in KOReader's `plugins` folder with the one in **kindletoolbar.koplugin.zip** below, then restart KOReader. Your settings are kept.

Built and tested on KOReader v2026.07.1.
