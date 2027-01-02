# v1.1.0 · 2027-01-02

## v1.1.0 (2027-01-02): Preserve timezone settings across updates and log the active offset

- Read an optional POSIX timezone from `settings/timezone.txt` before KOReader loads its settings and plugins. Use the inline rule when the file is absent, unreadable, or invalid.
- Log the applied timezone, local time, and UTC offset after refreshing libc.
- Cover preference loading, invalid input, and startup logging in the LuaJIT harness.

# v1.0.1 · 2027-01-01

## v1.0.1 (2027-01-01): Validate timezone settings and correct setup guidance

- Report missing, blank, or NUL-containing timezone values as Lua errors before calling libc. Report a failed `setenv()` call before attempting to refresh the timezone.
- Add a LuaJIT regression harness and run it on GitHub Actions. The harness checks invalid input, libc failure, documented timezone offsets, child process inheritance, and reloads.
- Correct the TZif lookup, AutoWarmth verification, and KOReader startup notes. Document how to carry forward a configured timezone when upgrading.
- Record the patch version in the Lua header and README, and document the constraints of KOReader's early patch loader.

# v1.0.0 · 2026-09-04

First public release of the 1-timezone KOReader user patch.

A tiny patch that forces a correct POSIX `TZ` inside the KOReader process, for framework-less installs (e.g. a jailbroken Kindle booted straight into KOReader) where nothing exports a `TZ` and `os.date()` resolves against a bogus Local Mean Time offset.

What it fixes:

- The footer clock showing the wrong time (often off by an odd number of minutes).
- "Synchronize time" never seeming to help (it corrects UTC, not the display offset).
- AutoWarmth recording a nonsense fractional timezone like `-4.9333`.

## Install

1. Copy the attached `1-timezone.lua` into your `koreader/patches/` directory. **Keep the `1-` filename prefix** — it makes KOReader run the patch early in startup, before anything reads the clock.
2. Set your zone in the `TZ = "..."` line near the top (ships defaulting to Eastern Time; the README has a table of common zones).
3. Restart KOReader (a full exit and relaunch).

See the README for the full `TZ` table and how it works. Licensed AGPL-3.0, matching KOReader.
