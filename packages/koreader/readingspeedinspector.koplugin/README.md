# Reading Speed Inspector for KOReader

A KOReader plugin that shows how reading speed and time-remaining estimates are calculated.

## What it shows

- **Formula breakdown**: `pages_left × avg_time/page = estimated time remaining` for both book and current chapter
- **Per-page histogram**: a bar chart of reading time per page across the entire book, with colour coding for historical data, current session, and capped pages, plus an average line overlay and session start marker
- **Detailed stats**: averaging inputs, session vs historical data split, filter thresholds (min/max page duration), current page dwell time, and page counts

## Installation

Copy the entire folder to your KOReader `plugins/` directory:

| Device | Path |
|--------|------|
| Kindle | `/mnt/us/koreader/plugins/readingspeedinspector.koplugin/` |
| Kobo | `/mnt/onboard/.adds/koreader/plugins/readingspeedinspector.koplugin/` |

Restart KOReader after copying.

## Usage

Open a book, then:

- **Menu**: Tools > Reading statistics > Reading speed inspector
- **Dispatcher action**: Assign "Reading speed inspector" to any gesture or tap zone

The plugin requires the Reading statistics plugin to be enabled.

## How KOReader calculates reading speed

The average time per page is calculated from every distinct page you've read in the current book. Each page's dwell time is filtered:

- **Below 5 seconds**: ignored (you were skimming)
- **Above 120 seconds**: capped (you were away or fell asleep)

Time remaining is simply `pages_left × avg_time_per_page`. There's no per-chapter speed variance — it treats your average as uniform across the whole book.

When you first open a book with no data, the estimate defaults to 60 seconds per page until you start turning pages.

## License

AGPL-3.0
