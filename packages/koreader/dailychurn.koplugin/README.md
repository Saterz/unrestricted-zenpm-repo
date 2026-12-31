# The Daily Churn

A morning newspaper for a 6" Kobo running KOReader, built on your own server.

## Kobo
Install with the KOReader App Store plugin, restart, then Tools > Daily Churn > Server address:
`SERVER-IP:8098/TOKEN` (add a second address after a space, e.g. a Tailscale one).

For the 6:00 wake-and-fetch, set Network > "Action when Wi-Fi is off" to "turn on".

## The paper

Set `"pictures"` to the RSS feed of a picture column to print every image from each new post at the end of the paper.

Reddit often refuses anonymous requests. Run `build.py reddit` from cron a few times a day (for example `17 */3 * * *`); the morning build uses the last copy that got through, for up to 3 days.

To also get each edition by email, set `"email"` in `config.json`. It is sent with `msmtp`, which must already be set up.
Short highlights. Tap a headline for a QR code to the full article. A story appears once: later
days skip it (`seen.json`).

## Server
Needs Docker, python3, ffmpeg and a Playwright headless Chromium
(`build.py` calls it through `RENDER`; point that at your own runner).

    cp config.example.json config.json   # set token, place, feeds, calendar link
    python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
    .venv/bin/python build.py
    docker compose up -d

Run `build.py` from cron before 6:00 each morning. Test: `.venv/bin/python test_build.py`.

Masthead font: UnifrakturMaguntia, SIL Open Font License (OFL.txt).
