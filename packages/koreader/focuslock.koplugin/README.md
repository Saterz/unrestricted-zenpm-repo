# Focus Lock (KOReader plugin)

Locks down KOReader's own menus so you can focus on reading. Two modes:

## Password lock
Any attempt to open KOReader's top menu or bottom quick-settings panel
instead shows a password prompt. Type your password (16+ characters, set
in advance) to unlock everything again.

## Timer lock
A stricter mode. Set a number of minutes; for that whole time, opening a
menu shows the session status instead of its normal contents. There is
**no password override**. The only ways out are:

- **3 emergency unlocks**, each giving you 1 full minute of unrestricted
  access before the lock resumes automatically.
- **"Quit focus session"** — ends the lock immediately, but permanently
  **deletes the book you're currently reading** (see "Delete vs. trash"
  below). This is the deterrent you asked for, so use it only if you mean
  it.

Reading itself — turning pages, the text on screen — is never touched by
either mode. Only opening a menu is intercepted.

Timer lock is designed to survive closing the app, restarting the device,
or letting the device sleep: it stores a real end-time and re-checks the
clock (not an in-memory countdown) every time KOReader starts back up.

## Installation

1. Fully exit KOReader (don't just let the device sleep — actually close it), then connect your device to a computer.
2. Copy the whole `focuslock.koplugin` folder into KOReader's `plugins/` directory:
   - **Kindle:** `koreader/plugins/`
   - **Kobo:** `.adds/koreader/plugins/`
   - **Android:** `koreader/plugins/` at the root of internal storage
   - **Desktop Linux:** `~/.config/koreader/plugins/`
3. Restart KOReader.
4. Open a book, then go to **Tools → Focus Lock**.

## Using it

- **Tools → Focus Lock → Set password** first (16+ characters, entered twice to confirm).
- **Start password lock** when you want the lighter mode.
- **Start timer lock…** to enter a number of minutes for the stricter mode, with a confirmation screen that spells out exactly what you're agreeing to before it starts.
- While locked, trying to open the top menu or the quick-settings panel brings up Focus Lock's own prompt (password entry, or session status with emergency-unlock/quit options) instead.

