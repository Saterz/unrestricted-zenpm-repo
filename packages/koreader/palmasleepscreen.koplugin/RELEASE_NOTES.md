# v1.1.0 · 2026-07-19

Cover enhancement for the Kaleido 3 panel, a full-screen preview, and a set of
experimental output options for chasing the colour shift the Boox screensaver
applies to the image.

### Added

- **Cover enhancement** (off by default). Takes luminance sharp from the original
  and chroma from a blurred copy, so detail lands on the 300 PPI monochrome layer
  and colour reaches the 150 PPI colour layer as a smooth wash. Six adjustable
  parameters: saturation, brightness, contrast, sharpness, colour smoothing and
  a neutral threshold. Suppresses the magenta/green dither speckle that faint
  colour variation across a smooth gradient produces. The processed cover is
  cached on disk, keyed by book, geometry and parameters.
- **Hide battery and date**. Drops the secondary row and moves the time left onto
  the progress line, for use with the Boox status bar drawn over the sleep screen.
- **Preview**. Renders and shows the result full screen, exactly as written to
  disk. Tap anywhere to close.
- **Output format**: PNG with alpha, PNG without alpha, or JPEG with adjustable
  quality. The extension follows the format, and switching reports both paths.
  The device accepts all of them and renders them identically, so this turned out
  not to be the lever it was added to test.
- **Greyscale output**.
- **Colour quantization** to 16, 8 or 4 levels per channel, with ordered
  dithering. Kaleido 3 renders 16 grey levels and 4096 colours, so 16 levels is
  the panel's own palette.
- **Test pattern**, for identifying what the system does to the image rather than
  guessing: grey ramps, the 16 Kaleido grey levels, R/G/B ramps, swatches at full
  and half strength, and a near-neutral gradient.
- Interactive renders now report dimensions, format and file size.
- This release workflow.

### Notes

The Boox screensaver does not display the file as written — it re-renders it
through its own pipeline, which is why an image can look right in Preview and
wrong once the device sleeps. Every output format produced the same result, so
the transform acts on the decoded bitmap rather than the file. The experimental
options above exist to pre-compensate for it; none of them is a confirmed fix.

Note that Boox uses separate slots for the standby and power-off screensavers,
and the power-off slot is monochrome regardless of what it is given.

BMP output was tried and removed. Writing one works; it is Preview that crashes
KOReader on it, because ImageViewer cannot decode BMP. Since the format turned
out not to affect what the panel shows, it was dropped rather than guarded.

# v1.0.0 · 2026-07-19

First release.

A KOReader plugin that composes a sleep screen image from the current book's
cover and your reading progress: the cover full-bleed across the top, never
cropped, and an information panel below it filled with the cover's dominant
colour.

Built for the Onyx Boox Palma 2 Pro's 824 × 1648 (2:1) screen, where scaling a
2:3 cover to fill the display either distorts the art or wastes a quarter of it.
Every dimension is derived from the screen size reported by KOReader, so nothing
is actually hardcoded to that device.

**Shows:** title, author and series, a progress bar with chapter boundaries
notched along its lower edge, percentage read, chapter out of total, estimated
time left, battery level, and a timestamp of the last render. Missing fields are
hidden rather than shown empty.

**Panel colour** is sampled from the cover, pulled toward mid-lightness for the
Kaleido 3 colour layer, then adjusted until it clears a 6:1 WCAG contrast ratio
against its text.

**Settings:** open a book → tap the top of the screen → ⚙ Settings → Screen →
scroll to the bottom → Palma sleep screen.

**Install:** drop the `palmasleepscreen.koplugin` folder into `koreader/plugins/`
and restart KOReader.

Output is always PNG. Rendering defaults to once per chapter — see the README for
why every-page is not the default, and for the Android storage and media-index
gotchas.

Licensed AGPL-3.0, matching KOReader. Inspired by
[customisablesleepscreen.koplugin](https://github.com/pxlflux/customisablesleepscreen.koplugin).
Written mostly with Claude Code, directed and reviewed by a human.
