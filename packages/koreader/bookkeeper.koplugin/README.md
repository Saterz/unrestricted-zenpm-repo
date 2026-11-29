# BookKeeper.koplugin
A KOReader plugin that sends your reading statistics to a webhook, perfect for integrating with Home Assistant, Node-RED, Obsidian, or any automation platform that accepts JSON payloads.



```
⚠️ Disclaimer
This plugin was written entirely by an LLM. I created this because I wanted a simple way to dump my reading stats into my Obsidian journal via Home Assistant and Node-RED.

I'm not actively maintaining this project and won't be monitoring issues or pull requests.
Feel free to fork it and make it your own! I might learn Lua someday and revisit this, but no promises. 😊

If something breaks, you're welcome to fix it yourself or use the code as a starting point for your own solution.
the "project description" used by the LLM is included as project description.md
```

## Features

- 📊 **View reading statistics**: Today, week, month, and custom-range reading activity
- 🔗 **Webhook integration**: Send stats via HTTP/HTTPS POST to any endpoint
- 📶 **Auto WiFi management**: Optionally enable WiFi for sync, then restore previous state
- 🔐 **Custom authentication**: Support for Bearer tokens and custom headers
- ⚡ **Automatic triggers**: Send on document close or device suspend

## Installation

1. Copy the `BookKeeper.koplugin` folder to your KOReader plugins directory:
   - **Kindle:** `/mnt/us/koreader/plugins/`
   - **Kobo:** `/.adds/koreader/plugins/`
   - **Android:** `/sdcard/koreader/plugins/`

2. Restart KOReader

3. Find the plugin under **Menu → More tools → Bookkeeper**

## Configuration

### Option 1: `webhook.yaml` (Recommended)
Copy `webhook.yaml.example` to `webhook.yaml` in the plugin folder and fill in your values:

```yaml
url: "https://your.homeassistant.webhook"
headers:
  Authorization: "Bearer YOUR_TOKEN"
stats_period: "custom"
custom_period_days: 10
```

Every option set in `webhook.yaml` overrides the matching setting in the plugin menu (the menu entry is greyed out).

### Option 2: UI Configuration
Configure the webhook URL, authorization and reporting period through the plugin menu.

### Reporting period
The reporting period decides which days are included in the webhook payload. All periods run from midnight to the end of today (local time):

| `stats_period` | Menu entry | Range |
|---|---|---|
| `today` | Today | Today only |
| `month` | This month | 1st of the current month until today |
| `week` | Last 7 days | Today and the 6 days before it |
| `custom` | Last N days | Today and the `custom_period_days - 1` days before it |

If `webhook.yaml` contains `stats_period` (or `include_monthly_stats: true`), the reporting period menu is greyed out. Remove those lines to choose the period in the menu instead.

### Catching up on missed days
Use **One-shot report…** to send the last N days (including today) a single time, for example after a few days without WiFi. It doesn't change the reporting period and works even when `webhook.yaml` sets one. The payload's `period.type` is `custom` for these sends.

Every day with reading activity in the range is sent again as its own entry in `stats`, so the receiving side should update entries by `date` rather than append them.

## Payload

```json
{
  "device": "Kobo",
  "generated_at": "2026-01-10T21:34:12Z",
  "period": { "type": "custom", "days": 10, "start_date": "2026-01-01", "end_date": "2026-01-10" },
  "stats": [
    {
      "date": "2026-01-01",
      "books_read": 1, "pages_read": 45, "pages_per_hour": 38,
      "minutes_read": 70, "seconds_read": 4200,
      "books": [
        { "id": 1, "title": "Example Book", "authors": "John Doe", "pages": 45, "seconds": 4200, "minutes": 70 }
      ]
    }
  ]
}
```

`stats` contains one entry per day with reading activity; days without reading are left out.

## Requirements
- KOReader with the Statistics plugin enabled
- Network connectivity for webhook functionality


## License
MIT: Do whatever you want with it.
