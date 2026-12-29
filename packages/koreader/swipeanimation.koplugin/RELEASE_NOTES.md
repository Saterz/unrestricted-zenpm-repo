# v5.5.0 · 2026-11-02

Page turns on PocketBook no longer slow down when you hold the device the other way up from how KOReader started, and chapter boundaries should no longer tear. Tuned and tested on a PocketBook Era Lite.

## Faster

- **Holding the device the other way up.** KOReader's blitter is much slower when the screen is turned 180°, which happens whenever the device is held the opposite way up from how KOReader started. EPUB pages now use the plugin's own copy for this, and drawing a page on the Era Lite dropped from about 105 ms to about 55 ms. Upright or upside down from the start is unchanged, at about 41 ms.

## Fixed

- **Tearing at chapter boundaries.** A chapter flash redraws the whole screen at once, and it landed about 290 ms after the last strip of the wipe before it, while the panel was still drawing that strip. It now waits for the gap below.
- **Wipes arriving early.** A page with little text draws so quickly that its wipe could land too soon after the last one. Two wipes in a row now start at least the gap below apart.

## Changed

- **Gap after a full refresh or direction change** now defaults to 460 ms on PocketBook, up from 430, and also sets the two waits above. Sustained quick turning tops out at about 2.2 pages a second instead of 2.3. A single page turn is not slower.
- **Log page-turn timing** now also records whether a button or a tap caused the turn, the direction, how the screen was turned, and the real spacing between updates. Some field names changed: `tap_to_input` is now `press_to_input`, and `tap_to_first_strip` is now `press_to_first_strip`.

## Good to know

- Tearing was already rare, so a short test can't prove it's gone. With 430 ms, one tear on a normal page remained in about 350 turns. 460 ms adds margin for that case, but it has only had a short test so far. If yours tears, raise the gap.
- If you saved a value for the gap, it stays as it is. To move to 460 ms, open the setting and choose *Restore default*.
- The half-turn copy covers EPUB and other books KOReader opens with crengine, on black-and-white PocketBook screens. PDFs, colour screens, landscape and night mode without hardware inversion keep KOReader's own blitter.
- Kobo and other devices are unchanged. Their gap defaults to 0, so none of these waits apply.
- Tested in portrait on an Era Lite. Landscape and other PocketBook models are untested.

## Install

Replace the `swipeanimation.koplugin` folder in `koreader/plugins/` (`applications/koreader/plugins/` on PocketBook) with the one in the zip and restart KOReader.

# v5.4.1 · 2026-11-01

Quick page turns no longer tear on PocketBook after a chapter flash or when you change direction, and PocketBook gets new defaults that feel much faster. Tuned and tested on a PocketBook Era Lite. This release replaces v5.4.0.

## Fixed

- **Tearing after a full refresh.** A chapter boundary, a page with images, or the periodic full refresh keeps the panel busy longer than a strip does, so a page turned right after it could tear. The next turn now waits until the panel has had time to finish.
- **Tearing when changing direction.** A wipe ends at the edge where a wipe in the other direction starts, so its first strips landed on strips the panel was still drawing. That turn now waits too. If you reverse slowly, nothing changes.

## New

- **Gap after a full refresh or direction change** in *Swipe animation settings*. Default 430 ms on PocketBook and 0 (off) elsewhere. Lower it if those turns feel slow, and raise it if they tear. On the Era Lite 350 ms tore, and 400 ms still tore now and then.

## New PocketBook defaults

| Setting | Before | Now |
|---|---|---|
| Refresh mode | UI | Fast |
| Frame delay | 20 ms portrait, 10 ms landscape | 16 ms |
| Animation steps | 8 portrait, 6 landscape | 8 |
| Minimum gap between page turns | 450 ms | 250 ms |
| Animated turns in a row | 3 | no limit |

If you have never changed a setting, you get its new default when you update. Any value you have saved stays as it is. To move to a new default, open that setting and choose *Restore default*, or pick *Fast refresh* for the refresh mode.

Kobo and other devices keep their defaults.

## Good to know

- Tuned on an Era Lite in portrait. Landscape and other PocketBook models are untested, and neither is a book with images. If your panel tears, raise the two gaps.
- With a minimum gap this short, keep *Animated turns in a row* at no limit, because the plain refresh it falls back to can tear.
- If you turn on *Mild global refresh*, flashes become plain partial refreshes and only the minimum gap applies to them.

## Install

Replace the `swipeanimation.koplugin` folder in `koreader/plugins/` (`applications/koreader/plugins/` on PocketBook) with the one in the zip and restart KOReader.

# v5.3.0 · 2026-11-01

Page turns on Kobo MTK devices now feel much more immediate, without changing how the wipe looks. Tested on a Kobo Clara BW.

## New

- **Direct strip updates** (black-and-white Kobo MTK panels, on by default). Strips go straight to the display driver with the reading waveform (GLR16, or GLKW16 in night mode) in partial mode, as Kobalt and NickelDissolve do. KOReader's own refresh functions can only send a strip with the AUTO waveform. The strip count defaults to 10 (12 on panels of 1600 px and up) and the frame delay to 0, because the driver already paces the wipe. Values you have set yourself are kept.
- **Wake panel on touch** (all Kobo MTK devices, on by default). The display controller wakes as soon as a finger touches the screen, as Nickel does, instead of right before a refresh.
- **Log page-turn timing** (off by default). Writes one line per page turn to `crash.log`, with the time spent in each stage from the tap to the moment the driver has taken the first strip.

Both Kobo options are in *Swipe animation settings* and can be switched off.

## Good to know

- Direct strips were tested on the Clara BW only. Colour Kobos and the Elipsa 2E keep the existing strips, and so do dithered pages and *Fast refresh*.
- Wake panel on touch was also tested on the Clara BW only, and runs on all Kobo MTK devices.
- In testing, the timing log showed about the same time to the first strip with both options on or off (113 and 116 ms), although the difference is easy to feel. The log stops when the driver takes the strip, so the improvement seems to come from what the panel does after that point.
- Non-Kobo devices are unchanged.

## Install

Replace the `swipeanimation.koplugin` folder in `koreader/plugins/` with the one in the zip and restart KOReader.

# v5.2.0 · 2026-10-29

## Pacing against tearing on quick page turns

Turning pages quickly on a PocketBook (about one turn every half second) could show strips of two pages mixed on the panel: the display controller is still executing the previous strips when the next page is painted, and on PocketBook no wait helps (`WaitForUpdateComplete()` returns at once). The e-ink engine now paces page turns by time, with two rules:

* **Minimum gap between page turns** (default 450 ms on PocketBook, 0 elsewhere): measured from the last screen update; a turn that comes sooner waits for the remainder before the new page is painted.
* **Animated turns in a row** (default 3 on PocketBook, no limit elsewhere): turns less than 0.7 s apart form a burst; from the fourth one on, the page is shown with a plain refresh until the turns slow down.

Both are adjustable under *Swipe animation settings*. Other devices keep their previous behaviour; if a quick burst of turns tears on yours, try 450 ms and 3. See *Quick page turns (pacing)* in the README for the details.

Also in this release:

* PocketBook listed as a tested device (Era Lite), with its plugin path in the install steps.
* `_meta.lua` no longer carries the `name` field, which KOReader 2026.07.1 ignores with a warning.

Tested on a PocketBook Era Lite and a Kobo Clara BW. Requires KOReader 2026.07.1 or later.

**Install:** unzip, copy the `swipeanimation.koplugin` folder into `koreader/plugins/` (`applications/koreader/plugins/` on PocketBook, `.adds/koreader/plugins/` on Kobo), restart KOReader.

# v5.1.1 · 2026-10-03

## Kobo MTK fence is now off by default

The *Kobo MTK: sync panel before animation* option (wait for the previous update, send a no-change full-screen update, wait again before the wipe strips) used to be on by default, inherited from the original patch set where it was always on.

After a week of reading on a Kobo Clara BW with it turned off, page turns were paced just as evenly (after chapter flashes, after menus, after wake from sleep), and the first strip starts sooner. So from this release it is a **legacy option, off by default**.

### What changes for you

* **Kobo MTK devices (Clara BW / Colour, Libra Colour, ...)**: if you never touched the switch, the fence is now off after updating. If the first strip of a page turn looks visibly slower than the rest on your panel, turn it back on under *Taps and gestures → Swipe animation settings → Kobo MTK: sync panel before animation*.
* If you had already turned it off, nothing changes.
* Other e-ink devices and Android: no change.

### Install / update

Download `swipeanimation.koplugin.zip`, unzip it and copy the `swipeanimation.koplugin` folder into `koreader/plugins/` (replace the existing folder), then restart KOReader.
