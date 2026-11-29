# v0.1.2 · 2026-11-23

**TL;DR:** Fixed KOReader crashing on startup on older Android tablets (Android 8).

## Fixed
- On Android 8.0 the plugin crashed KOReader at startup. Loading the keyboard helper needs a real output folder on that Android version, and the plugin didn't provide one. It now does, so it also works on newer Android versions as before.
- If the helper can't be loaded for any reason, the plugin now shows a message and keeps KOReader's own keyboard, instead of crashing the app.

Unzip into KOReader's `plugins/` folder and restart. See the README for details. This project is 100% AI-generated code.

**Full Changelog**: https://github.com/bomberstudios/ko-android-keyboard/compare/v0.1.1...v0.1.2

# v0.1.1 · 2026-11-21

**TL;DR:** Fixed typing sometimes stopping working in KOReader text fields.

## Fixed
- Typing could randomly stop updating KOReader's text field. When a dialog was rebuilt (for example the re-layout that keeps the field above the keyboard) or a new text field opened, the plugin's polling timer was cancelled and never restarted. The keyboard kept working, but KOReader stopped reading what it typed. This showed up most when switching between keyboard and stylus modes.

Unzip into KOReader's `plugins/` folder and restart. See the README for details. This project is 100% AI-generated code.

**Full Changelog**: https://github.com/bomberstudios/ko-android-keyboard/compare/v0.1.0...v0.1.1

# v0.1.0 · 2026-11-21

Unzip into KOReader's `plugins/` folder and restart. See the README for details. This project is 100% AI-generated code.

**Full Changelog**: https://github.com/bomberstudios/ko-android-keyboard/commits/v0.1.0
