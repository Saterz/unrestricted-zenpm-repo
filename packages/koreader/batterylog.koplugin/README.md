# Battery log

Battery log is a [KOReader](https://github.com/koreader/koreader) plugin that tracks battery use alongside
details like frontlight brightness and whether Wi-Fi and Bluetooth are on. I built it mostly for myself
so I could geek out over how much power each feature uses and compare battery life across my e-readers.

<p>
<img src="screenshots/home.png" width="260" alt="Overview: 57%, about 17 hours of reading left, a warning about one night, battery used per hour reading and asleep, and the last 24 hours">
<img src="screenshots/bad-night.png" width="260" alt="One night in detail: lost 16% in 8.8 hours, Wi-Fi was the likely cause">
<img src="screenshots/days-color.png" width="260" alt="Battery used each day, on a color screen">
</p>

*The screenshots show the real plugin in KOReader's emulator, with invented data.*

- **It never wakes your device.** It records only while the device is already awake.
- **Your data stays on the device.** The plugin sends nothing anywhere. It leaves out book titles unless you ask
  for them.
- **Estimates take time.** Early rates are marked as rough. The forecast waits for enough reading data.
- **It is made for e-ink.** Large figures and patterns work in black and white. Color is optional.

The UI is heavily inspired by [Kobalt](https://github.com/nicoverbruggen/kobalt) (see [Credits](#credits)).

[Compatibility](#compatibility) · [Install](#install) · [Getting started](#getting-started) ·
[Features](#what-it-can-tell-you) · [Settings](#settings) · [FAQ](#faq) ·
[Limitations](#what-it-cant-tell-you) · [Report a problem](#something-wrong) · [For developers](#for-developers)

## How does it compare with KOReader’s Battery statistics?

KOReader’s built-in [Battery statistics](https://github.com/koreader/koreader/tree/master/plugins/batterystat.koplugin)
shows battery use while awake and asleep since the last charge, along with estimates of time remaining.
Battery log keeps a history across charges. You can see which night was unusual, compare reading with Wi-Fi
on and off at the same light level, or check whether your drain rate changed after an update.

## Compatibility

You'll need **KOReader v2023.04 or later** and a **touch screen**. I might add more support for physical
buttons later, but I can't promise it. The interface is in English.

I've tested KOReader v2026.07.1 on a **Kindle Paperwhite** and a **Kobo Libra Colour**. Other devices and
versions are untested. If a device doesn't report a value such as battery temperature, the plugin leaves it blank.

**Android and PocketBook users** should treat sleep figures with care. Time spent in other apps counts as
sleep because KOReader can't tell the two apart on those platforms.

## Install

1. Download `batterylog.koplugin.zip` from the [latest release](../../releases/latest) and unzip it.
2. Connect your device over USB and copy the `batterylog.koplugin` folder to:
   - Kindle: `koreader/plugins/`
   - Kobo: `.adds/koreader/plugins/` (your computer may hide the `.adds` folder)
3. Restart KOReader. Recording starts by itself.
4. Open **Tools → Battery log → Open Battery log**, in the library or in a book. For a shortcut, assign the
   **Battery log** action to a gesture.

**To update,** delete the old `batterylog.koplugin` folder, copy in the new one and restart KOReader. You keep
your records; they are stored elsewhere.

**To uninstall,** delete the folder. Your records stay in `koreader/settings/batterylog.sqlite3`, and files you
saved for a computer in `koreader/batterylog/`. Delete those too if you don't want them. A few settings stay in
KOReader's own settings file and do no harm.

## Getting started

Read as usual. You may see a dash under **Reading left** at first. Here's what to expect while Battery log
collects data off the charger.

| What appears | When |
|---|---|
| **Used per hour** | After 10 minutes of the activity shown. Early rates are marked as rough. |
| **Reading left** | After at least an hour of reading and a clear enough battery drop. This can take a day or more. |
| **Frontlight and Wi-Fi tips** | After about two hours of comparable reading on each side of a comparison. |
| **Unusual sleep warnings** | After five sleeps of at least three hours each in the last 60 days, if a recent sleep stands out. |

Swipe left or right to turn pages and down to go back. Your tap gestures still work outside buttons and charts.
If a gesture moves you in the book or closes it, Battery log closes too.

Open **Overview → ⋯** for shortcuts to the latest sleep of at least an hour, frontlight and Wi-Fi comparisons,
and the last seven days compared with the previous seven. These shortcuts leave your saved filters in place.

## What it can tell you

### "Will it last my trip?"

**Overview** shows how many hours of reading you have left, and how many days at your usual pace, sleep
included. Below that is what an hour of reading costs, and an hour of sleep. The rates cover the last
30 days by default. Tap **Used per hour** to choose 24 hours, 7 days or a year. The [forecast uses its own period](#faq).

### "It lost a lot overnight. Why?"

When a sleep in the past week cost far more than usual, **Overview** says so under the battery level. Tap the
warning to see that sleep and, if the plugin can tell, the likely cause. In the example at the top, Wi-Fi was unusually busy.
The battery lost 16% instead of about 1%. Once you have opened that sleep, the warning goes away.

**Asleep** lists the past year's sleeps of an hour or more, except while charging. Sort it by date or by how much
each one cost. Tap **Unusual** or the **More than usual** count to see just the outliers.
On MediaTek Kobos, the battery gauge may update a few seconds after waking. If the gauge barely moved during
sleep and jumps by at least 2 mAh within five seconds of waking, Battery log can count the change with
sleep. This estimate also applies to older records. Smaller changes stay where they were recorded.
**Suspended** shows how much of the time the processor was really stopped, normally over 90%. If the device was kept
running for a good part of a sleep, the list says so. Devices that don't measure this leave it out.
The sleep details show CPU time to help identify busy processes. CPU time cannot tell you the exact battery use of a process.

### "How much does the light cost? And Wi-Fi?"

**Causes** estimates what the light or Wi-Fi adds over the last 60 days of reading. The activity and period
controls apply to the bars below the tip. Tap a light level to compare Wi-Fi on and off at that brightness.
**Light and Wi-Fi together** shows every combination at once.
In the second chart, Wi-Fi use coincided with a rise from 3.1% to 4.6% per hour.

<p>
<img src="screenshots/light.png" width="260" alt="Light above 25% adds about 3% an hour. Battery used per hour by light: 2.3% with the light off, 6.2% at 76-100%">
<img src="screenshots/wifi.png" width="260" alt="With the light at 26-50%: 3.1% an hour with Wi-Fi off, 4.6% with it on">
</p>

### "Where did today's battery go?"

**Days** splits each day into use and sleep. Swipe right for an older week and left for a newer one, or tap
a week below the chart. Daily averages leave out today and the day recording began.

Tap a day to see its timeline. Tap the chart to highlight the matching event in the list. In this example,
the reader used 11% during the day and plugged in the charger that evening.

<img src="screenshots/day.png" width="260" alt="One day with 8% used while awake, 3% asleep and an evening charge">

For the recorded level at a particular time, open **Level** and tap the chart. It shows what the device was
doing and when you plugged it in or unplugged it. **Year** groups charges into 30-day periods.
The oldest period may be shorter.

### "How long has this charge lasted?"

Choose **Charge** in **Level**. The chart starts when you last plugged the device in. Below it you see how long ago
you unplugged it and what it has used since. Once it has used 20%, you also see how long a full charge would last.
The arrow goes back to earlier charges.

<img src="screenshots/level-charge.png" width="260" alt="Plugged in 20:05 at 13%, unplugged 21:25. 24 hours since then, used 20%; a full charge lasts 5 days">

### "Did that update make it worse?"

Wait a week, then open **Advanced → Compare periods**. It sets the last 7 or 30 days against the ones before, and
says when a difference is too small to mean anything. In this example reading costs the same as before. Sleep
costs more, and the page points to that one bad night.

<img src="screenshots/compare.png" width="260" alt="Reading: no clear change. Asleep: uses more than before, with one unusual sleep">

### "Is my battery wearing out?"

Open **Advanced → Battery health** to see how much of its original capacity the battery chip thinks it can still hold.
For example, 90% means a full charge holds about nine tenths of the design capacity. Your current charge
level can still reach 100%. A dash means the device didn't supply a reading.

Tap a month on the chart to see its median full capacity. The chart covers the current month and the previous
five. Its scale starts at zero and shows the percentage of design capacity, or mAh if the device doesn't
report design capacity. Small changes can reflect temperature or a new estimate from the battery chip. The cycles are the
chip's count too, and can differ from the charging sessions Battery log has seen.

The chip can lose its history, for example if the battery runs flat. An old battery then looks new. The page says so
when the estimate is close to 100% and the count is very low, which is also what a new battery shows.

<img src="screenshots/health.png" width="260" alt="Battery health with a chip estimate of 90%, 238 cycles and six months of capacity estimates">

**Live measurements** shows voltage, current, power and temperature where available. Choose **Refresh readings**
for a new snapshot. **Autostandby** shows whether KOReader can put the reader into a low-power state
between taps. **Unsupported** means KOReader lacks this feature on the device. **Disabled** means it is
switched off. **Enabled** means it is configured, though Wi-Fi can still prevent standby.

**Device report** previews the battery path and raw readings you can save to
`koreader/batterylog/batterylog-device.txt` when reporting a problem. Each save replaces the previous report.
It leaves out serial numbers, book titles and activity history.

**Advanced → Charge cycles** shows how long each charge lasted and estimates how long a full one would last.
Tap a cycle for its chart. **Complete** means there are no gaps from unplugging to plugging in again.
**Incomplete** marks gaps in a past cycle. **Current** is the one in progress.

<img src="screenshots/cycles.png" width="260" alt="Charge history with current, complete and incomplete cycles and full-charge estimates">

To compare battery use per hour of reading, open **Advanced → Reading drain over time**. Each point covers
30 days. Use the arrows to see six earlier periods. A brighter light or a change in reading habits can also
raise the rate, so a rise alone doesn't show battery wear.

### Which plugins and patches are busy while I read?

Turn on **Advanced → Plugins and patches → Measure plugins and patches** and read as usual. It is off at first
because timing calls adds a little work. You can leave it on for months.

The page ranks plugins and patches together by processor time per hour of reading over a week, a month or a year.
**Everything else** shows totals for the library, opening and closing books, going to sleep and waking up.
Tap a row to see the trend and call counts. A dashed line marks a day without measurement.

**PATCH** marks scheduled callbacks defined in a patch file. Startup code and methods a patch replaces are
not tracked separately, so a patch without scheduled callbacks won't appear.

A share of 30% means 30% of the CPU time counted on this page. On the Kobo Libra Colour, the page adds a rough
battery limit based on CPU time alone. Keeping Wi-Fi on or updating the screen can use far more.

### "I have my own question"

**Advanced → Explore** lets you ask it. Group your records by one or two things, such as light, Wi-Fi, book
format or hour of the day, and hold others constant. Tap a bar to look inside it; the arrow at the top goes back.
The **⋯** menu can group by the screen in use for you.

Do PDFs use more battery than EPUBs? Group by book format. Then hold *Screen in use* at reading, and hold the
light and Wi-Fi at one value each. If a bar is only an outline, it has too little data to trust.

<img src="screenshots/explore.png" width="260" alt="Explore: drain by light and Wi-Fi together, with error margins">

To work on a computer instead, choose **Advanced → Save CSV files**. It writes four CSV files to
`koreader/batterylog/`. Start with `intervals.csv`: each row is a stretch of time, what the device was doing, and
how far the battery fell.

**Before you share these files,** know what is in them: when you used your device and when it slept, its model, the
processes that ran, the plugins and patch filenames you measured, and, if you enable **Include recorded book titles**, any titles still in the log.
The switch starts off each time you open the export page. Each save replaces the same four files. Deleting the log leaves exports in place.

## Settings

Open **Battery log → Advanced → Settings**:

| Setting | Default | |
|---|---|---|
| Large text | off | Larger labels, details and controls. Also available under **Tools → Battery log** before opening the log |
| Keep recording | on | If you turn it off, you keep what is already recorded |
| Check every | 2 min | Only while you use the device |
| Background processes | on | Needed to find the cause of a bad night, but the most work for the device |
| Measure plugins and patches | off | On the **Plugins and patches** page. Times plugin calls and scheduled patch callbacks |
| Book titles | off | Lets you compare books in Explore. Turning it off keeps the titles already recorded |
| Remove recorded book titles | | Clears the titles in the log. Damaged copies and exports stay unchanged |

You can also pause recording or **Delete all recorded data** from **Tools → Battery log**, even if the
dashboard won't open. Deletion asks for confirmation and can't be undone. Existing CSV exports stay on disk.

Under **Advanced → Records**, check storage use, compress older records or delete a date range.
Compressed records stay in the database but are hidden from ordinary charts and exports. Nothing is
compressed or deleted automatically. See [Managing records](docs/records.md) for archive access, full
exports and backups before downgrading.

## FAQ

### Why is the forecast missing or different from what I expected?

The forecast needs a measurable drop during reading. A short session can show no change.
It uses the last 14 days of reading, or up to 60 days if there's too little data. Changing **Used per hour** doesn't change the forecast.

Open **Overview → ⋯ → Reading left and measurements** to check the reading time and estimated error (±)
behind the forecast. The rest of the page follows **Used per hour**. It shows gaps in recording and how
often the plugin used the fuel gauge or the battery percentage.

<img src="screenshots/measurements.png" width="260" alt="A 14-day forecast alongside 30 days of observations, recording gaps and battery data sources">

### Why do the light or Wi-Fi bars differ from the tip?

The tip compares similar reading conditions over 60 days. The bars average everything that matches your
chosen activity and period. For example, if you usually turn Wi-Fi on with a brighter light, the Wi-Fi bar
can reflect both. Tap it to compare light levels.

### Does recording drain the battery?

Very little. My rough estimate is under 0.01% of the battery per hour of reading, less than 1% of what reading
itself uses. While the device sleeps, the plugin does nothing.

That figure is worked out, not measured directly: the plugin's processor time on a Kobo Libra Colour, times the
battery used per second of processor time in an hour's test on that device. It leaves out storage writes and the
extra work of **Measure plugins and patches**. Other devices may differ.

Battery log never wakes the device. It records changes
such as opening a book, plugging in the charger, adjusting the light, going to sleep or waking up.
By default, a tap or button press also triggers a reading if the last one was over two minutes ago.

### How much space does it use?

Allow roughly 5 to 15 MB a year, depending on how much you read. Compressing or deleting records lets
the database reuse space without shrinking the file.

## What it can't tell you

- **Which app drained the battery outside KOReader.** It sees only the total.
- **How much battery one process used.** It knows how long each process kept the processor busy, and infers the
  likely cause from that.
- **Much about short stretches.** Many devices report the battery in whole percents, so a few minutes of reading
  may show no change at all. Advanced pages show the estimated error as ±.
- **Whether Bluetooth was on,** on some devices. Explore then says *Bluetooth not known*.

Averages leave out time spent charging, time when recording was off, and time around a crash.

## Something wrong?

[Open an issue](../../issues). Say which device and KOReader version you have, and include any lines that mention
`batterylog` in `koreader/crash.log`. Issues are public: look through anything you attach first. If it works on a
device I haven't tried, I'd like to hear that too.

## For developers

Changes are welcome. Two rules: no repeating timers, and never let color be the only way to tell two things apart.

[docs/design.md](docs/design.md) explains what the plugin records, how it calculates its numbers, and why.
`tools/check.sh` runs the tests; you need LuaJIT and SQLite, but not KOReader.

| File | What it does |
|---|---|
| `main.lua` | Handles KOReader's events and the menu |
| `batterylog/collector.lua`, `batterylog/recorder.lua` | Read the device, and decide when to |
| `batterylog/store.lua` | Keeps the records in SQLite, and defines the `intervals` view |
| `batterylog/analysis.lua` | Calculates all the numbers |
| `batterylog/dashboard.lua`, `batterylog/advanced.lua`, `batterylog/data.lua` | Build the pages |
| `batterylog/history.lua`, `batterylog/codec.lua` | Compress and delete records |
| `batterylog/page.lua`, `batterylog/draw.lua`, `batterylog/text.lua` | Lay out, draw and word them |
| `batterylog/gettext.lua` | Keeps the text in English |
| `fonts/`, `icons/` | Make the pages look the same on every device |

## Credits

**The UI is heavily inspired by [Kobalt](https://github.com/nicoverbruggen/kobalt)**, Nico Verbruggen's e-book
reader for e-ink. The serif figures, monospaced capitals, shaded bands and black selections all follow its example.
Thank you! The plugin uses none of Kobalt's code, and its author isn't involved.

The fonts are [Instrument Serif](https://github.com/Instrument/instrument-serif) and
[IBM Plex](https://github.com/IBM/plex) (SIL Open Font License). The icons are from
[Phosphor](https://phosphoricons.com) (MIT); `battery.svg` is adapted from theirs.

## License

[GNU AGPL v3](LICENSE), like KOReader. The fonts and icons keep their own licenses, in `fonts/` and `icons/`.
