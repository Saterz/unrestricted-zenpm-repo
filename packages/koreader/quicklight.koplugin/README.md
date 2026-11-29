# QuickLight (KOReader plugin)

Slide up or down the left edge for brightness, the right edge for warmth. The light follows your finger
without lag, the way it does in Kobo's own software. Nothing on screen is redrawn while you slide; the level
shows for a moment after you lift your finger.

This is [LiveLight](https://github.com/ironicsans/livelight.koplugin) reduced to its "Fast mode" (proposed
upstream in ironicsans/livelight.koplugin#5): while the finger moves only the light is set
(`powerd:setIntensityHW` / `setWarmthHW`), and `FrontlightStateChanged` is sent once, after the lift.
Without that, the reader footer and home-screen status bars redraw on every step, and on a Kobo Clara BW
those e-ink refreshes make the light trail behind the finger.

Also handles ZenOS home screens, which hand gestures to the gesture manager first: the gesture manager's own
edge light action no longer adds a second jump at the end of a slide.

Settings: Taps and gestures › QuickLight (on/off, level box on/off, what each edge does).
Don't run it together with LiveLight; use one or the other.

## Credits

Based on LiveLight by David Friedman. Changes by Jacob, working with Claude.

## License

[AGPL-3.0](LICENSE), as LiveLight and KOReader.
