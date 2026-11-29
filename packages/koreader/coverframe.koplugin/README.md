# Cover Frame Screensaver — `coverframe.koplugin`

A [KOReader](https://github.com/koreader/koreader) sleep-screen plugin that drops
the **cover of the book you're currently reading** into a **picture frame painted
into a scene image** — e.g. an empty frame hanging on a wall. Put several scenes in
a folder and it picks one at random each time the device sleeps.

![status](https://img.shields.io/badge/status-works%20for%20me-green) ![built](https://img.shields.io/badge/built-vibe--coded-ff69b4)

> ### 🛋️ This is vibe-coded
> This plugin was built **conversationally with an AI assistant** (Claude / Claude
> Code) in one long back-and-forth session — describe it, generate it, test on
> device, tweak, repeat. It's a personal hack that works on my setup, not a
> hardened project. Read the code before you trust it, and expect rough edges.
> PRs welcome, but no promises on maintenance.

---

## What it looks like

![preview](examples/preview.png)

*A scene from `examples/` with a placeholder cover composited into the frame — this
is exactly what the plugin produces on the sleep screen (here in `contain` fit).*

You make a scene — an empty ornate frame on a ruined wall, a lone machine gazing at
it — and the plugin composites your current book's cover into that frame. Sleep the
Kindle and your book is "hanging on the wall." Add an email via KOReader's built-in
sleep-screen message and you've got a lost-and-found note too.

## Try it — the bundled example

[`examples/`](examples/) has a ready-to-use scene:

- `machine_room.png` — the scene image (1024×1536)
- `machine_room.png.rect` — its frame rectangle (`614 326 228 468`)
- `preview.png` — the composite shown above (placeholder cover)

Drop `machine_room.png` **and** `machine_room.png.rect` into your scene folder,
enable the plugin, and **Test composite now** to see your own current book in that
frame. (The placeholder cover in the preview is generated art — your real book cover
replaces it.)

## How it works

No temp files, no settings hacks. The plugin wraps `Screensaver:setup()`, and when
enabled:

1. Picks a random scene image from your scene folder.
2. Pulls the current book's cover as a `BlitBuffer`
   (`ui.bookinfo:getCoverImage`, same call KOReader's built-in "cover" mode uses).
3. Composites the cover into the frame rectangle (scale + letterbox/crop).
4. Hands the finished `BlitBuffer` to KOReader's normal image-screensaver path via
   `self.image`.

Everything stays in memory as `BlitBuffer`s. The frame geometry
(`computeFit` / `clip`) is pure and unit-tested off-device.

## Requirements

- KOReader (developed against **2026.07.1**, tested on a **Kindle Paperwhite 12th
  gen**). Other devices/versions likely work but are untested.

## Install

Clone (or copy) this repo into KOReader's plugins folder so the path is
`koreader/plugins/coverframe.koplugin/`:

```sh
cd /path/to/koreader/plugins
git clone https://github.com/Mangust1/coverframe.koplugin.git
```

Restart KOReader.

## Setup

**Menu → Screen → Cover frame screensaver**

1. **Scene folder…** — a folder of your scene images (PNG/JPG). Default:
   `<koreader data dir>/coverframe`.
2. **Set default frame rectangle…** — `x y w h` in *scene pixels*: the empty frame's
   inner rectangle. Used for any scene without its own sidecar (see below).
3. **Fit mode** — `contain` (letterbox, recommended), `fill` (crop), or `stretch`.
4. **Test composite now** — renders it into a fullscreen viewer so you can check the
   fit before committing.
5. **Enabled** — flip on, then actually sleep the device.

### Per-scene frame rectangles (sidecars)

Different scenes have the frame in different places, so each scene can carry its own
rectangle. Next to `myscene.png`, drop a file `myscene.png.rect` containing one line:

```
683 252 336 546
```

(`x y w h`, whitespace-separated). If a scene has no sidecar, the global default
rectangle is used. This lets a folder of different scenes each land the cover
correctly, and random rotation "just works."

### Making a scene

- Generate/draw an image with an **empty, face-on picture frame** and a **flat,
  plain interior** (a mat colour). Portrait book-cover proportions (~2:3) fit
  covers best. Size it to your screen resolution to avoid letterboxing.
- Measure the frame's **inner rectangle** in pixels and write it to the sidecar.
- Keep the frame roughly face-on — this does simple axis-aligned scaling, not
  perspective warping.

### "Return to owner" note

Want your email on the sleep screen? Use KOReader's **native** feature:
**Screen → Sleep screen → Sleep screen message** + enable *Show custom message* +
set position to the bottom. It draws on top of the composite; no plugin support
needed.

## Fit modes

- **contain** — whole cover fits inside the frame, centered; the frame's flat
  interior shows as an even margin (reads like a mounted print). Recommended.
- **fill** — cover fills the whole frame, cropping overflow.
- **stretch** — cover distorted to exactly fill the frame.

## Layered (transparent) frames

Scenes can now composite the cover **behind** the scene so foreground elements —
a character standing in front of the frame, the frame's inner lip — correctly
**occlude** the cover, instead of the cover painting over them.

Give a scene a **transparent hole** where the frame interior is (an RGBA PNG). The
plugin detects the alpha automatically: `buildLayered()` paints the cover behind and
`alphablitFrom`s the scene on top, so the hole reveals the cover and opaque pixels
occlude it. Scenes with no alpha fall back to the flat on-top blit, so a folder can
mix both — no setting to flip.

Making the transparent hole is the manual part; see
[`docs/transparency.md`](docs/transparency.md) and the helper
[`tools/punch_frame_alpha.py`](tools/punch_frame_alpha.py) (flood-fill / texture /
hand-painted-outline methods). Verified on a Kindle Paperwhite 12th gen.

## License

MIT — see [LICENSE](LICENSE).
