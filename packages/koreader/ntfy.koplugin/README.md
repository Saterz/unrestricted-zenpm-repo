# ntfy.koplugin

KOReader plugin that shows messages from an [ntfy](https://ntfy.sh) topic as toasts. Built to
get the discord-ntfy forwarder's Discord DMs/mentions on a Kobo.

- Polls `<server>/<topic>/json?poll=1&since=<last time>` every 1–10 min, only while Wi-Fi is
  already connected (it never turns Wi-Fi on by itself).
- Nothing runs while the device sleeps; on wake or Wi-Fi reconnect it catches up. Up to 3 new
  messages get a toast each, more get one summary toast. The last 50 are kept under
  **Settings › Network › ntfy notifications › Recent notifications**.
- "Discord only" skips messages without the `speech_balloon` tag (e.g. email alerts).
- Dispatcher action "Check ntfy notifications" can be bound to a gesture.

## Install

Copy `ntfy_config.example.lua` to `ntfy_config.lua` and fill in the topic (gitignored; the
topic is the only secret), then copy the folder to `.adds/koreader/plugins/ntfy.koplugin/`.
