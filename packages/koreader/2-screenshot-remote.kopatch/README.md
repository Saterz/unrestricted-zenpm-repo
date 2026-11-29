# 2-screenshot-remote

[English](README.md) | [简体中文](README.zh_CN.md)

> **KOReader user patch — put a QR code on the e-ink screen, scan it with your phone, and drive the device from a browser.**

> **Author**: [Arin-Chin](https://github.com/Arin-Chin) · **License**: AGPL-3.0 · **Compatible**: KOReader (LuaJIT)

A single-file [KOReader user patch](https://github.com/koreader/koreader/wiki/User-patches) that starts a small HTTP server on the device, shows a QR code for it on screen, and serves a responsive web UI. The reader and the phone only need to be on the same Wi-Fi network — no app, no account, no cloud.

| Feature | Description |
| :--- | :--- |
| **Live screen** | The browser view refreshes itself whenever the device screen changes (page turns, menus, dialogs) — nothing is captured while the screen is idle |
| **Screenshot** | Saves a PNG into KOReader's screenshot folder on the device |
| **Export PNG** | Downloads the screen shown in the browser to the phone, without writing another file on the device |
| **No extra dependency** | Uses only KOReader core APIs: `ui/message/simpletcpserver` (LuaSocket), `ui/widget/qrmessage`, `Screen:shot()`, `UIManager` |

## Install

| Step | Action |
| :--- | :--- |
| 1 | Copy `2-screenshot-remote.lua` into `<koreader>/patches/` (create the folder if it does not exist) |
| 2 | Make sure user patches are enabled: gear menu → **Tools → More tools → Disable external plugins and user-patches** must be **off** |
| 3 | Restart KOReader |

> The `2-` prefix is KOReader's patch priority: patches are applied in numeric order, and `2` means *late, after UIManager is ready*. Keep the prefix, and keep only one copy of the file in `patches/` — two files would register the menu entry twice.

## Usage

1. Reader menu → **Tools → More tools → 手机遥控截图** → **显示二维码并启动遥控**.
2. Scan the QR code with your phone. The QR is dismissed automatically as soon as the browser connects, and times out after 2 minutes anyway.
3. The page shows the live screen with three icon buttons on the right:

| Button | Endpoint | Action |
| :--- | :--- | :--- |
| Refresh icon (⟳) | `GET /view` | Captures the screen for the browser only, writing nothing to the screenshot folder |
| Camera icon | `GET /shot` | Captures and **saves** `Screenshot_YYYY-MM-DD_HHMMSS.png` into the screenshot folder |
| Download icon (⭳) | `GET /download` | Downloads the image currently displayed in the browser, without capturing anything |

4. When you are done, open the same menu entry and tap **停止遥控** to stop the server.

### HTTP API

Everything the page does is a plain GET request, so the endpoints are easy to script:

| Endpoint | Response | Notes |
| :--- | :--- | :--- |
| `/` | HTML | The web UI |
| `/ver` | text | Screen revision counter; the page polls it every 1.5 s and refetches the image when it changes |
| `/view` | image/png | Live capture, kept in a temporary file |
| `/shot` | image/png | Capture saved into the screenshot folder |
| `/download` | image/png | Same image as the last capture, sent as a download attachment |
| `/prev`, `/next` | text | Turn one page back / forward (no button in the UI) |
| `/refresh` | text | Full screen refresh, to clear e-ink ghosting (no button in the UI) |

## How it works

* **Server** — `ui/message/simpletcpserver` is registered through `UIManager:insertZMQ()`, so requests are handled inside KOReader's own UI loop: no background thread, no extra binary.
* **QR code** — `ui/widget/qrmessage` draws the URL `http://<device-ip>:8090/`.
* **Screen capture** — `Screen:shot(path)` writes a PNG. Live-view captures go to `/tmp/screenshot_remote_live.png` (RAM, rewritten on every refresh) and only the camera button writes into the screenshot folder.
* **Change detection** — while the server is running, `UIManager.setDirty` is wrapped with a counter (`/ver`). A repaint request means the screen changed, so the browser refetches the image — no full-frame captures while nothing happens.
* **Kindle** — the patch opens and closes port 8090 in `iptables` on start/stop, because the stock firewall drops incoming connections.

## Requirements

| Item | Requirement |
| :--- | :--- |
| KOReader | A recent build with LuaJIT (verified on v2026.07) |
| Network | Device and phone on the same LAN; port 8090 free on the device |
| Device | Any KOReader target; Kindles are handled explicitly (firewall rule) |

## Limitations

* **No authentication.** Anyone who can reach the port can view and screenshot the screen. Use it on a trusted LAN, and stop the server when you are finished.
* **Battery.** While the server runs, KOReader's UI loop wakes up regularly to poll the socket, so stop it when you no longer need it.
* **Rare missed updates.** Only repaint requests are counted; the few direct screen refreshes that bypass `UIManager:setDirty()` (e.g. the tiny page-turn marker) are picked up by the next repaint.

## Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| Menu entry missing | The file must be in `<koreader>/patches/` and user patches must be enabled; restart KOReader |
| "没找到局域网 IP" | Connect the device to Wi-Fi first — the patch needs a LAN IPv4 address |
| Server does not start | Port 8090 is already in use (e.g. by the HTTP inspector plugin); stop the other service or change `PORT` in the patch |
| The page looks different from the description | Reload the page (the HTML is served with `Cache-Control: no-store`, so a stale UI is never cached) |
| A screenshot file appears on every page load | You are running an older copy of the patch — update the file and restart |

## License

AGPL-3.0 — see [LICENSE](LICENSE).
