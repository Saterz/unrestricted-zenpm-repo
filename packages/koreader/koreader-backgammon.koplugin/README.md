# Backgammon for KOReader

A two-player backgammon game for e-ink readers, built as a [KOReader](https://github.com/koreader/koreader) plugin. Both players share one device and take turns.

<p>
  <img src="screenshots/kindle-move.png" width="31%" alt="A checker selected, with the points it can move to marked">
  <img src="screenshots/kindle-bar.png" width="31%" alt="A checker entering from the bar">
  <img src="screenshots/kindle-bear-off.png" width="31%" alt="Bearing off, with doubles half played">
</p>

## What it does

- Full backgammon rules: opening roll, hitting, entering from the bar, bearing off, and gammon and backgammon wins.
- Only legal moves are offered, including the rules that both dice must be played when possible and that the higher die must be played when only one can be.
- Tap a checker, then tap a marked point. Undo takes back moves within a turn; End turn hands the dice over.
- A running score across games: 1 point for a win, 2 for a gammon, 3 for a backgammon.
- The game is saved at each roll and end of turn, and on exit or sleep, so you can pick it up later.
- Drawn for e-ink: solid and outlined checkers, no animation, and a full-screen flash every few turns to clear ghosting.
- Scales to the screen size. Portrait is the tested layout; a landscape layout exists but has only been run in the desktop test harness.

Not included: the doubling cube, match play, and moving one checker with both dice in a single tap (each die is its own move).

## Tested on

A Kindle with a 1072×1448 screen (firmware 5.18.6) running KOReader v2026.07.2.

The layout has also been checked in a desktop test harness at sizes from 600×800 to 1860×2480, but it has not been run on other devices. It needs a touch screen. If you try it elsewhere, an issue saying how it went is welcome.

## Install

1. Download `backgammon.koplugin.zip` from the [latest release](https://github.com/bahadirefeoglu/koreader-backgammon/releases/latest) and unzip it.
2. Connect your device over USB and copy the `backgammon.koplugin` folder into `koreader/plugins/`.
3. Eject the device and restart KOReader.
4. Open KOReader's top menu, go to the Tools tab (the wrench icon) and tap **Backgammon**. It is at the end of the list, possibly on the second page.

To update, replace the folder with the new one. Your saved game and score live in `koreader/settings/backgammon.lua` and are kept.

If the menu entry is missing or the game crashes, `koreader/crash.log` on the device says why.

## How to play

White plays the outlined checkers and Black the solid ones. Both home boards are next to the two trays.

1. Tap **Roll**. The first roll of a game is the opening roll: one die each, and the higher die starts.
2. Small tabs on the edge of the board mark the checkers that can move. Tap one, then tap a marked point to move it.
3. A checker that was hit waits on the bar and has to come back in before anything else moves.
4. Once all 15 of your checkers are in your home board, move them into your tray to bear them off. The first player to bear off all 15 wins.
5. Tap **End turn** when you have no moves left. It stays greyed out while a legal move remains.

**Menu** has New game, Reset score, How to play and Exit.

## Open it with a gesture

The plugin registers a "Backgammon" action. To bind it, open KOReader's settings (gear) tab, tap **Taps and gestures**, then **Gesture manager**, pick a gesture, and choose **Backgammon** under **General**.

## Kindle home-screen icon (optional)

<img src="kindle-home-icon/icon.png" width="140" alt="The Backgammon home-screen icon">

Some jailbroken Kindles show shell scripts from the `documents` folder as items on the home screen. If your Kindle already has a KOReader icon that is a file called `KOReader.sh` in `documents`, you can add a Backgammon icon that opens straight into the game:

1. Open your `KOReader.sh` and look at its last line. If it is not `/var/local/kmc/bin/kpm launch koreader --asap`, edit the last line of [`kindle-home-icon/Backgammon.sh`](kindle-home-icon/Backgammon.sh) to match yours.
2. Copy `Backgammon.sh` into the Kindle's `documents` folder.
3. The icon appears once the Kindle has indexed the file. If KOReader is running, that happens after you exit it.

Started this way, the game's menu shows **Exit to home screen**, which closes KOReader as well. The script only writes the current time to `/tmp/backgammon.autostart` and then starts KOReader; the plugin sees that request at start-up and opens the game.

## Known issue

On Kindle firmware 5.18 the Kindle's own status bar keeps drawing its clock and battery level over KOReader. In the game they land on the top corners of the header until the next tap repaints it. This is not specific to the plugin.

## Development

The rules engine (`backgammon.koplugin/backgammon_engine.lua`) is plain Lua with no KOReader dependencies. The board (`backgammon_board.lua`) is drawn with rectangles and KOReader's text widget only.

```bash
# Rules tests, including 200 random games checked against an independent reference
luajit tests/engine_test.lua

# UI tests: loads the plugin against KOReader's own widget classes, taps through
# games and writes SVG snapshots. Needs a KOReader source checkout.
mkdir -p /tmp/backgammon-snapshots
KOREADER_SRC=/path/to/koreader luajit tests/ui_test.lua /tmp/backgammon-snapshots
```

`tests/device_render.lua` renders the board off-screen on a Kindle with KOReader's real fonts and drawing code; see the comment at the top of the file.

`screenshots/landscape-desktop-render.png` shows the landscape layout as drawn by the desktop harness. The other screenshots were rendered on the Kindle by KOReader's own drawing code.

## License

[MIT](LICENSE)
