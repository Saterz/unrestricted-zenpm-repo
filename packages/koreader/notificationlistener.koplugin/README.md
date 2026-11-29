# Notification Listener (KOReader Plugin)

This plugin runs a small HTTP listener inside KOReader and lets you forward Android notifications (or any text) to KOReader over your local network (LAN). When a message arrives, KOReader shows it while reading and you can open the full message details.

## Recommended Android app

- **MacroDroid** (recommended)

MacroDroid can send an HTTP request on triggers (for example: “Notification received”, “SMS received”, etc.). This plugin expects **plain text** in the request body.

## KOReader setup

1. Copy this folder as:
   - `koreader/plugins/notificationlistener.koplugin/`
2. Restart KOReader.
3. Open:
   - `Menu -> Settings -> Network -> Notification Listener`
4. Enable:
   - `Enable listener`
5. Open:
   - `Show setup info`

The setup info screen displays your **URL** and the **detected device IP** (when available).

## Important KOReader network settings

To avoid problems receiving notifications (especially after suspend/resume), set these options:

- **Restore Wi-Fi connection on resume**: **ON**
- **Disable Wi-Fi connection when inactive**: **OFF**

These are in KOReader’s network settings.

## MacroDroid setup (example)

Create a MacroDroid macro:

1. **Trigger**
   - For example: `Notification Received`
2. **Action**
   - `HTTP Request`
3. Configure the HTTP request:
   - **Method**: `POST`
   - **URL**: (copy from KOReader `Show setup info`)
     - Example format:
       - `http://<koreader-ip>:8787/ingest/n2w/<token>`
   - **Headers**:
     - `Content-Type: text/plain`
   - **Body**:
     - Plain text message content

Notes:
- The token is required.
- The listener binds to **port 8787** by default.
- Make sure the Android phone and the KOReader device are on the **same Wi-Fi/LAN**.

## Endpoints

- Plain text ingest:
  - `POST /ingest/n2w/<token>`

## Inbox / message details

- Incoming messages are stored in a small in-memory inbox (default max: 100 items).
- From the Notification Listener menu you can:
  - Open inbox
  - Clear all messages

## Security

The URL contains a short secret token. Anyone on your LAN who knows this URL can send messages to your KOReader device.

## Attribution

This plugin was created with **Windsurf (AI)**.
