# v0.8.1 · 2026-11-20

## Fewer screen refreshes, and a landscape layout

### Fewer refreshes on colour Kobos

Measured with a refresh log on a Kobo Libra Colour (KOReader v2026.07.2), on a book with several chapters:

- A tap on **Margins** or **Text size** used to cost two whole-screen colour redraws (36 taps out of 36). It now costs one. The first redraw came from the plugin itself: to measure a partially rendered book correctly it forced a draw on the screen, and the card then redrew the screen again. KOReader now does that draw into a buffer that is never shown, so nothing is sent to the panel for it.
- The time from the tap to the last refresh went from about 1.4 s to about 1 s.
- **Accept** refreshes only the card (about 74% of the screen), not the whole screen. Nothing changes in the page behind it. A tap on a stepper, and **Cancel** on the small card, still refresh the whole screen, because the page reflows.
- KOReader's own "full refresh every 6 redraws" still applies. It fires about half as often now, because there are half as many redraws.
- If KOReader gives the plugin no reader view or no buffer, or the draw fails, it falls back to the old draw on the screen and logs a warning.

### Landscape

In landscape the card with the controls was 1585 px tall on a 1264 px screen, so the title bar and the Cancel / Done row were off the screen. In landscape it is now 90% of the width of the screen (80% in portrait) with two columns: the number, the verdict and the ranges on the left, the longest lines and the steppers on the right, and the buttons across the bottom. It is centred and wider than tall. In portrait nothing changes (the renders are identical to 0.8.0), and the buttons still stay where they are when the card shrinks. The snippets of the longest lines are a bit shorter in landscape because the columns are narrower; the number is always shown.

The cards were laid out and checked at 10 screen sizes in both orientations (Libra Colour, Clara, Nia, Sage and a 600x800 Touch): they fit, are centred, show everything, and keep their buttons in place. This is a desktop build of KOReader, not the panels; the landscape card was also tried on a Libra Colour.

## Upgrading

Copy the `linelength.koplugin` folder over the old one. Nothing else changes: gestures, profiles and the settings stored with your books keep working.

## Notes

The screenshot of the page card in the README is from 0.7.0 and does not show the controls or the landscape card yet.

**Full Changelog**: https://github.com/Charliechin/linelength.koplugin/compare/v0.8.0...v0.8.1

# v0.8.0 · 2026-11-20

## Margin and text size controls on the page card

*Line length: this page* (Typeset menu) can now fix a line length that is too long, from the card itself.

- **Steppers.** Margins and Text size each have a **−** and a **+** around the current value (the numbers KOReader's own Typeset menu shows). A **+** makes the lines shorter, a **−** longer. A tap changes the width of the text by about 5%, lays the book out again and measures the page again. These are the same settings as in the Typeset menu, so they apply to the book and are saved with it.
- **The card shrinks while you adjust.** After a tap on a stepper it drops to the title, the number, the verdict and the controls, so the page behind it shows. The bottom edge stays where it was, so the buttons do not move under your finger. It stays small until you choose:
  - **Accept** keeps the changes and shows the full card again, measured again.
  - **Cancel** puts the margins and text size back to how they were when you opened the card, and shows the full card again.
- **On the full card**, **Done** closes it and keeps the changes; **Cancel** puts everything back and closes it. The X and a tap outside the card keep the changes.

## Fixed: the numbers lagged one change behind

KOReader renders only the chapter on screen when a setting changes, and only when it next draws the page ("partial rerendering", on by default for EPUBs with several chapters). A measurement made right after the change was of the old layout, so the card showed the previous tap's numbers, and reopening the card showed different ones. The page is now drawn before it is measured, and Accept measures it again.

## Upgrading

Copy the `linelength.koplugin` folder over the old one. Nothing else changes: the gesture action keeps its id, so gestures and profiles keep working. (If you still have the old `wordcount.koplugin` folder from before 0.7.0, delete it, or the button shows twice.)

## Tested

On a Kobo Libra Colour with KOReader v2026.07.2. The test suites run a real `ReaderUI` with real taps, including a multi-chapter book rendered partially; see the Tests section of the README. The screenshot of the page card in the README is from 0.7.0 and does not show the new controls yet.

**Full Changelog**: https://github.com/Charliechin/linelength.koplugin/compare/v0.7.0...v0.8.0

# v0.7.0 · 2026-11-20

**Full Changelog**: https://github.com/Charliechin/linelength.koplugin/compare/v0.6.0...v0.7.0

# v0.6.0 · 2026-11-20

**Full Changelog**: https://github.com/Charliechin/wordcount.koplugin/compare/v0.5.1...v0.6.0

# v0.5.1 · 2026-11-20

**Full Changelog**: https://github.com/Charliechin/wordcount.koplugin/commits/v0.5.1
