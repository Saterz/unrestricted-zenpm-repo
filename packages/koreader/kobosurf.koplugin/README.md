# KoboSurf

A real web browser for **Kobo** e-readers running KOReader — a Kobo port of
[InkSurf](https://github.com/pihokkerr/InkSurf) (Kindle). It runs the
[NetSurf](http://netsurf.dev/notices/) engine (with limited JavaScript via
Duktape) as a separate binary that owns the e-ink screen while KOReader
stays alive underneath: when the browser needs text input it hands over to
KOReader's own on-screen keyboard and resumes exactly where it left off.

**Status: alpha (v0.1.0).** First public release, targeting Kobo Mk.7
devices (Forma, Libra H2O, Clara HD/2E…). Please report issues.

## Features

- Web pages with images and limited JavaScript, rendered for e-ink with
  proper grayscale waveforms and partial refresh
- KOReader on-screen keyboard for the URL bar and every web form field
- **Saved logins for HTTP Basic auth** (`nginx auth_basic` sites): add a
  login once and every request to that host — page, images, CSS, JS — is
  sent authenticated
- Favorites, Open-URL dialog, physical page-turn buttons (top/bottom edge
  keys) for paging, Power button to minimize back to KOReader
- Downloads (WiFi must be connected in Kobo settings)
- "Reader mode": save the current page (with its saved login) and open it
  as a book in KOReader

Not (yet) in v1: rotation, color panels, upstream InkSurf's torrent/VPN/azw3
extras. While a page is open the Kobo will not auto-sleep — minimize or
close the browser to hand the device back.

## Requirements

- Kobo e-reader (Mk.7 generation: Forma, Libra H2O, Clara HD / Clara 2E,
  Aura H2O Edition 2, Sage, Elipsa) with KOReader
- WiFi connected via Kobo's own settings for any browsing

## Install

**From the AppStore plugin** (KOReader 2024.12+ / nightly): open
*Tools → App Store*, search for **kobosurf**, install.

**Manually**: download `kobosurf.koplugin.zip` from the
[latest release](https://github.com/guillaumecharbonnier/kobosurf.koplugin/releases/latest)
and unzip it into KOReader's `plugins/` folder, then restart KOReader.

## Use

KOReader menu → **Tools → Web browser (KoboSurf)**.

First start opens a configurable boot page. The grey toolbar at the top
holds menu / URL / field entry; drag it or tap its buttons; `_` minimizes
the browser to KOReader (the page is kept, resume from the menu). For a
password-protected site: the browser asks once, fill the login and accept
saving it, reload — later visits are automatic.

## Building the engine

The `bin/kobo/` binary is included in releases. To rebuild from source
(Kobo cross-toolchain required) see [BUILD.md](BUILD.md). The engine patches
to NetSurf 3.11 and the `kobofb.c` framebuffer surface live in `device/`.

## Credits & license

- [InkSurf](https://github.com/pihokkerr/InkSurf) by pihokkerr — the Kindle
  original this is ported from
- The [NetSurf project](http://netsurf.dev/notices/) (GPL-2.0-or-later) for
  the browser engine, and FBInk / KOReader for the e-ink groundwork
- GPL-2.0-or-later — see [COPYING](COPYING) and `LICENSE.notice`. Modified
  NetSurf/libnsfb sources are reconstructible from `build-kobo.sh` +
  `device/`.
