# v2.0.0 · 2026-09-25

# New

- Keypad font picker. Choose which font the lock screen's digits are drawn in, from any font already on your device — the same list KOReader's own "Change font" menu uses. Picking a font that later can't be loaded (say, it lived on a removed SD card) silently falls back to the default instead of crashing.
- "Device owner" button. An optional, unobtrusive button near the bottom of the lock screen that anyone can tap without the PIN, showing a short message you write yourself (a name, phone number, email — whatever helps a stranger return a lost device). Off by default; turn it on and write your message from the PinLock menu (Device owner message, and Show 'Device owner' button on lock screen). The popup has a × to close and only takes up as much space as the message needs, not the whole screen.

# Changed

- Dropped the bundled font — the keypad now uses KOReader's own default (NotoSans) out of the box, so there's nothing extra to download. Pick a different one yourself via the new font picker if you'd like.
- The PinLock menu moved to ⚙ Settings → Screen → PinLock.

# v1.0.1 · 2026-09-20

Adds a "Keypad font" option to the PinLock menu: pick any font already
on your device (bundled with KOReader, or in your own fonts folder) for
the lock screen's digits, using the same font list KOReader's own
"Change font" menu draws from. A "Default" entry goes back to
KOReader's UI font.

If a chosen font can't be loaded for any reason (e.g. it lived on
removable storage that's since been taken out), PinLock silently falls
back to the default instead of failing.

Settings → Screen → PinLock → Keypad font.

# v1.0.0 · 2026-09-19

First public release of PinLock: a minimalist PIN-code lock screen for KOReader.

Features:
- Numeric keypad lock screen, styled after the Kobo Settings PIN prompt but
  redesigned to be compact and centered rather than full-screen
- Configurable PIN length (4–8 digits)
- Lock on KOReader startup and/or on wake from sleep, toggled independently
- "Lock now" action, bindable to any gesture via KOReader's gesture manager
- PIN is never stored in plain text (salted SHA-256)
- 5-attempt lockout with a 30-second cooldown
- No extra fonts or dependencies bundled — uses KOReader's own UI font

Settings live under Settings → Screen → PinLock.

See the README for full install instructions and the security model
(this is a casual lock, not full-disk encryption).
