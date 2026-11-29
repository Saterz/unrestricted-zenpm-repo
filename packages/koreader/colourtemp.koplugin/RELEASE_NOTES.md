# v1.1.0 · 2026-10-02

Software warm tint (colour temperature) for KOReader on Android phones and tablets, as a self-contained plugin. No KOReader files are modified.

## Install

Unzip `colourtemp.koplugin.zip` and copy the `colourtemp.koplugin` folder into `koreader/plugins/` on the device, then restart KOReader. The entry **Colour temperature** appears right under **Night mode** in the Settings tab.

## What it does

- Multiplies every frame KOReader posts to the screen by a warm colour (1800 K to 6500 K, with an intensity slider and presets), like a night-light filter. Black stays black, white becomes cream to orange. Night mode is handled (dark page, slightly warm text).
- Makes KOReader treat the phone as a device with warm front lights, so the bundled **AutoWarmth** plugin ("Auto warmth and night mode"), the stock warmth gesture actions and the **Frontlight warmth** status bar item all work, driven by the tint. KOReader's 0–100 % warmth maps to 6500–1800 K.
- Maps the right-edge swipes to warmer / cooler by gesture distance on first start (only slots that were "Pass through"), the same default KOReader uses on readers with warm lights. The distance curve is KOReader's own: a flick is 100 K, half a screen about 600 K, a full swipe 2400 K.
- Four gesture actions: toggle, set colour temperature, warmer, cooler.

Tested on an Android phone (EPUB, night mode, AutoWarmth, right-edge gestures). Disabled automatically on non-Android builds and on Android e-ink devices.
