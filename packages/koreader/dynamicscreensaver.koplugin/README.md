# Dynamic Screensaver Plugin for KOReader

A custom, battery-efficient e-ink screensaver plugin designed for **KOReader** on **Jailbroken Kindle (including 12th Gen)** and **ZenOS**.

Replaces static sleep screens with a clean, high-contrast dashboard displaying:
- 📖 **Active Book Cover** (high-resolution scaled cover or handsome typographic card)
- 📊 **Precise Reading Progress** (true page position cascade across EPUB, MOBI, PDF, and sidecars)
- 📑 **Chapter Title & Chapter Remaining Pages** (TOC-aware)
- ⏳ **Reading Time Estimates** (estimated time left in current chapter & entire book)
- ⚡ **Reading Velocity / Pace** (pages per hour & minutes per page)
- 📚 **Series & File Badges** (Series name/volume index, format and file size)
- 🔖 **Highlights & Total Reading Time** (bookmarks taken & hours read)
- 🔋 **Kindle Battery Level** & real-time charging status
- 🕒 **Live Date & Clock** (respects 12h/24h Kindle preference)
- ⛅ **Local Weather** (powered by Open-Meteo, **100% free, no API key needed**, offline-cached)
- ⏱️ **Daily Reading Goal Progress Bar** (tracks daily reading time against your goal)

---

## 🎨 Features & Visual Layouts

### 1. Style A: Cover + Bottom Dashboard Bar (Default)
- Allocates **80%** of the Kindle 300 PPI display to your active book cover.
- Bottom dashboard features:
  - **Upper Row**: `🔋 84%` | `Page 500 of 777 (64%)` | `⛅ 21°C London`
  - **Middle Row**: `📖 Chapter 14  •  ⏳ ~18m left in chapter  •  📚 ~3h 45m left`
  - **Goal Row**: `Today: 25 / 30 mins   [==============------]   83%`
  - **Clock**: `🕒 Saturday, Sep 12 • 14:35`

### 2. Style B: Split Dashboard (Literary Info Screen)
- **Left Column (~44%)**: High-resolution scaled book cover.
- **Right Column (~48%)**: Full typographic cards:
  - **Now Reading**: Book title, author, series & volume, format & file size (`EPUB • 2.4 MB`).
  - **Reading Progress**: `Page 500 of 777 (64%)` + visual ASCII progress bar + pages remaining.
  - **Chapter & Time Estimates**: Current chapter name, chapter pages left, time left in chapter & book.
  - **Reading Pace & Stats**: Reading speed (`⚡ 42 pgs/hr`), total reading time (`⏱️ 7h 25m`), highlights count (`🔖 14 notes`).
  - **Daily Reading Goal**: Minutes read today vs. target, visual goal bar.
  - **Device & Environment**: Battery percentage, live date/time, weather condition & temperature.

---

## ⚙️ Configuration & Setup

Open KOReader and navigate to:
**Top Menu** ➔ **Settings** ➔ **Device** ➔ **Dynamic Screensaver**

### Setting Up Weather (No API Key Required!)
1. Tap **Weather Settings** ➔ **Set City**.
2. Type your city name (e.g. `London`, `Berlin`, `Tokyo`, `New York`) and tap **Search & Save**.
3. The plugin will automatically query Open-Meteo's geocoding engine, grab your coordinates, and download the latest forecast.
4. Choose between **Celsius (°C)** and **Fahrenheit (°F)**.

### Testing Without Sleeping
- Tap **Preview Sleep Screen Now** anytime. 
- It renders the exact screensaver view instantly. Tap anywhere on screen to exit preview mode.

---

## 🔋 How It Protects Your Kindle's Sleep & Battery

1. **Bi-Stable E-Ink (0W Consumption)**: E-ink screens only use power when pixels flip. Once rendered, the Kindle halts the CPU into deep Linux suspend. It uses **zero battery** while asleep.
2. **Zero Wi-Fi Drain**: Kindles shut down Wi-Fi during sleep. The plugin **never** wakes Wi-Fi while sleeping. Weather is updated passively in the background while you read and cached to disk.
3. **Instant Suspend**: Generating and blitting the screen takes less than **50ms** before sleep kicks in.

---

## 🛠️ File Structure

```text
dynamicscreensaver.koplugin/
├── _meta.lua            # KOReader plugin descriptor and metadata
├── main.lua             # Lifecycle controller, sleep (onSuspend) hooks, and menu
├── settings.lua         # Persistent configuration and daily reading tracker
├── weather.lua          # Open-Meteo client, WMO condition mapper, and cache manager
├── view.lua             # E-Ink UI compositor (layouts, fonts, and progress bars)
└── README.md            # Documentation and installation guide
```
