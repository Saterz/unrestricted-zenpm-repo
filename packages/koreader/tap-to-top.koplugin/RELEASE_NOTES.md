# v1.4.1 · 2026-10-23

- Respect KOReader's native **Tap to follow links** setting throughout the plugin. When it is off, link locations no longer block tap-to-top, delay taps for a stored double-tap binding, or claim alternate link gestures.
- Show **Links** as gray, inactive text in **Conflicting tap actions** while native link taps are off. Hold the row for an explanation.
- Preserve the saved Links gesture and restore it when the native setting is turned back on.
- A disabled Links binding no longer activates the long-press threshold editor or changes two-finger recognition.

Validation covers all four link bindings with native link taps off in reflowable and paged modes, overlapping highlights, pending actions, gesture timing, and desktop right-click. The installed KOReader app also verified its actual checkbox, the gray/inactive row, immediate line alignment over real links, live re-enabling, and internal link navigation.

Extract `tap_to_top.koplugin.zip` into `plugins/tap_to_top.koplugin/` and restart KOReader. The archive contains `main.lua`, `_meta.lua`, and `README.md` directly at its root, without an enclosing folder. Existing plugin choices and KOReader's native settings are preserved.

# v1.4.0 · 2026-10-23

- **Double tap** is now the default input for opening saved highlight menus inside the tap-to-top region.
- The **long-press movement threshold defaults to 32 px**. Its row is always visible under **Conflicting tap actions**: gray when no action uses long press, and editable when one does.
- Long-press movement now honors the threshold. Moving within the same word beyond it preserves dictionary lookup on release; dragging across words keeps native passage selection.
- Replace the conflicting-action demo with the double-tap default and add a dictionary demo showing word lookup inside an existing highlight while its menu uses long press.

Existing saved settings are retained on upgrade. New installations use the new defaults.

Validation: native KOReader captures verified the gray/active threshold row and its 32 px editor, double-tap highlight menus, and dictionary lookup of a word inside a highlighted passage. Tap-action, gesture detection (touch and desktop), PDF alignment, and Velocity Scroll interaction checks passed.

Extract `tap_to_top.koplugin.zip` directly into `plugins/tap_to_top.koplugin/`, then restart KOReader. The archive contains `main.lua`, `_meta.lua`, and `README.md` at its root, without an enclosing folder.

The four GIF assets are available below, including the updated double-tap demo and the new dictionary demo.

# v1.3.6 · 2026-10-23

- Rename the settings submenu to **Conflicting tap actions** throughout the plugin and documentation.
- Show **Version: 1.3.6** in the main plugin settings.

The archive contains the plugin files directly, with no enclosing folder. Extract it into a directory named `tap_to_top.koplugin` under KOReader's `plugins` directory. Restart KOReader after updating.

# v1.3.4 · 2026-10-23

Double-tap waiting now applies only to the link or saved highlight actually tapped when that action is assigned to Double tap. Ordinary tap-to-top taps and actions assigned to other inputs respond immediately.

- Link targeting keeps priority over overlapping highlights.
- Moving from a pending double-tap target to ordinary content rechecks the new location and acts immediately.
- Reader gesture preferences and outside-region behavior are preserved.

Passed the gesture, screenshot-handler, PDF, and Velocity Scroll integration checks. Also verified in the installed KOReader app with a real document: immediate ordinary taps, waiting only on a saved highlight, a working double-tap highlight menu, and right-click actions.

Create `koreader/plugins/tap_to_top.koplugin/` and extract the ZIP contents directly into it, then restart KOReader. The ZIP has no enclosing folder.

# v1.3.3 · 2026-10-23

Fixed a second desktop right-click crash in KOReader's global screenshot gesture handler. Converted two-finger taps now include the required span field, set to zero for a mouse click.

The regression check now routes gestures through KOReader's actual screenshot handler as well as its touch-zone and gesture detector code. The original crash was also reproduced in a headless run of the installed KOReader app; the fix passed with a real HTML document, saved highlights, native highlight dialogs, and an unclaimed right-click reaching global handlers.

Create `koreader/plugins/tap_to_top.koplugin/` and extract the ZIP contents directly into it, then restart KOReader. The ZIP has no enclosing folder.
