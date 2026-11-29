# v1.0.1 · 2026-10-13

Remove the X-Ray button rearrangement so other plugins keep their original button positions. Add note remains beside Highlight and its note-saving behavior is unchanged.

Replace the existing `2-dictionary-add-note.lua` in KOReader’s `patches` folder and fully restart KOReader.

Local contract checks pass for inline Add note, preserving plugin rows, exact word selection, and saving one highlight before opening the note editor. This update has not yet been tested on a device.

# v1.0.0 · 2026-10-05

Add notes to word highlights directly from the dictionary popup.

- **Add note** sits beside **Highlight**.
- The existing **X-Ray** action sits beside **Wikipedia**.
- The selected word is highlighted without sentence expansion.

Tested on a Boox Palma 2. Requires a recent KOReader release; Android F-Droid builds do not support user patches.

Install the attached Lua file in KOReader’s `patches` folder and fully restart KOReader. See the README for details.
