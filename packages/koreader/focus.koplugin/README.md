# Focus

A KOReader plugin that keeps you on the page. Choose a number of minutes, and until they are up only turning pages, bookmarking, adjusting the light and sleep work. Definitions, highlights, menus, font changes and other books have to wait.

<p>
<img src="docs/screenshots/focus-panel.png" width="260" alt="The focus panel over a page, with the time left and buttons to add a bookmark, change the brightness, end early or close">
<img src="docs/screenshots/reminder.png" width="260" alt="A small reminder at the top of the page: Focus session, 18 min left">
<img src="docs/screenshots/early-exit.png" width="260" alt="The early exit window, asking for four random words, with the keyboard open">
</p>

## Install

Needs KOReader v2026.07.1 or newer and a touchscreen. It has been used on a Kobo Clara HD; other devices are untested. Page-turn buttons and keyboards are not blocked.

1. Download `focus.koplugin.zip` from the [latest release](https://github.com/hundredpinbowling/focus.koplugin/releases/latest) and unpack it.
2. Put the `focus.koplugin` folder in KOReader's `plugins` folder (on a Kobo, `.adds/koreader/plugins`), so that `main.lua` ends up at `plugins/focus.koplugin/main.lua`.
3. Restart KOReader.

You can also put a clone of this repository there. If you use GitHub's **Download ZIP** instead, rename the folder to exactly `focus.koplugin`, or KOReader ignores it.

## Use

With a book open, choose **Focus session** in the tools menu, or assign **Start focus session** to a gesture.

During a session, tap the top of the screen for the time left, bookmarking, brightness and ending early, which means typing four random words. Turning past the last page also ends the session, and restarting KOReader always clears it.

If a KOReader update changes something Focus depends on, it refuses to start a session and says why. If something goes wrong during a session, the session ends.

## Report a problem

[Open a bug report](https://github.com/hundredpinbowling/focus.koplugin/issues/new?template=bug_report.yml). Long-press **Focus session** in the tools menu to see the versions it asks for.

## Development

See `CONTEXT.md` for the terms used and `docs/adr/` for design decisions. The version number is in `_meta.lua`. `test/make-screenshots` regenerates the pictures above.

### Tests

    test/run                  # against the minimum supported release
    test/run --nightly        # against the latest nightly
    test/run blocking pinch   # one spec file, tests whose name contains "pinch"

The tests drive a real KOReader without a visible window. The first run downloads it into `.koreader/`, separate from any other installation. Needs x86_64 Linux. `KEEP=1` keeps each test's logs and settings; `KO_DEBUG=1` makes the logs verbose.

### Checklist on a Clara HD

Update KOReader first if it is older than v2026.07.1.

- [x] Sleep and wake during a session: still blocked, and the time left has gone down
- [x] Sleep past the end: the session has ended and nothing is blocked
- [x] Brightness, warmth and light on/off work from the focus panel and by gesture
- [x] Tapping the top of the screen opens the focus panel reliably
- [x] The exit phrase can be typed without frustration
- [x] The reminder is readable, including after a long-press
- [x] Restarting KOReader during a session clears it

## License

[GNU Affero General Public License v3.0](LICENSE), the same as KOReader.
