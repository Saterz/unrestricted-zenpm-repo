# v3.4.0 · 2026-11-27

ReadQuest v3.4.0 — Rank Progression & Reading Trends
This release focuses on two improvements built on the reading history and RPG systems already present in ReadQuest. It does not create a duplicate statistics store or a separate achievement system.
<img width="350" alt="ReadQuest_2026-11-27_123210" src="https://github.com/user-attachments/assets/73e61075-9424-4b23-92ac-3b66646841eb" />
<img width="350"  alt="ReadQuest_2026-11-27_123154" src="https://github.com/user-attachments/assets/fd4d7845-eef4-4033-9794-318c15b1fe06" />

Rank Progression
- Added an eight-tier progression board based on the existing ReadQuest ranks.
- Each tier displays its rank badge and a horizontal row of unlock icons.
- Tapping an icon shows its unlock requirement and details.
- Added skill-point milestone markers to the tier where the corresponding level is reached.
- Grouped overlapping unlocks to avoid duplicate entries:
  - Boss 5 achievement and Boss Slayer title share one progression icon.
  - Legendary item achievement and Keeper of Legends title share one progression icon.
  - Level 10 and Level 25 achievements are represented by their existing rank badges.
- Kept direct shortcuts to Skills, Achievements, Titles, Collections and the Boss archive.
- Corrected the unlocked/locked icon rendering so unlocked items are no longer dimmed.
Reading Trends & Advanced Analytics
- Added Week, Month and Year period selectors to the existing Monthly & Yearly Recap screen.
- Added a smooth line chart:
  - Week: daily pages from Monday to Sunday.
  - Month: daily pages across the selected month.
  - Year: monthly pages across the selected year.
- Added an in-period trend indicator (rising, falling or steady). Future dates/months are excluded when analyzing the current, incomplete period.
- Added comparison against the previous aligned period for pages, reading time and EXP.
- Added average session duration alongside average reading speed.
- Kept the existing multi-book recap list and consistency metrics in the same screen.
- Preserved the familiar Month tab as the default view.
Personal Records
- Added a dedicated Personal Records view in the character/profile area.
- Shows best reading day, best reading week, best reading month, longest session, fastest session and average reading speed.
- Includes current-month reading consistency and daily-goal completion rate.
- Records are calculated from existing Calendar and Session History data.
Data & Compatibility
- No new Lua modules are required; the package retains the seven plugin files expected by the existing updater allowlist.
- Existing EXP, levels, ranks, skills, Boss records, loot, achievements, collections, weekly quest progress, Calendar, Session History, Reading Plans and backups are preserved.
- No historical reading data is fabricated. Analytics only uses data already stored by the installed version.
- New trend direction and summary labels are localized in Vietnamese, English, French, Japanese, Chinese and Korean.
Installation / Update
1. Download readquest.koplugin-v3.4.0.zip from this release.
2. Update through ReadQuest Settings, or extract the ZIP and replace the existing readquest.koplugin folder in KOReader's plugins/ directory.
3. Restart KOReader after installation.
A backup before a major update is recommended.

# v3.0.1 · 2026-11-26

## ReadQuest v3.0.1 — Weekly Recap & Challenge Transition

### New Features
- Added automatic Weekly Challenge Recap.
- Display the previous week's report on the first Home visit of a new week.
- Added a three-page weekly report:
  - Reading overview and statistics.
  - Individual weekly objective progress and reward status.
  - Per-book reading statistics.
- Added four challenge statuses: Complete, Incomplete, Skipped and Not Joined.
- Added weekly reward EXP and reward chest details.
- Added per-book pages, reading time, EXP and Boss status.
- Show the new Weekly Quest invitation after the previous report is closed.

### Improvements
- Added persistent recap-seen tracking.
- Prevented duplicate reports and duplicate rewards.
- Preserved previously claimed rewards during legacy data migration.
- Retry report display when returning to Home after opening a book.
- Added localized weekly report UI in all six supported languages.

### Compatibility
- Preserves existing ReadQuest 3.0.0 data.
- No additional plugin modules required.
- Existing Backup & Restore structure is preserved.

### Installation
Download `readquest.koplugin-v3.0.1.zip` and replace the existing plugin folder, or update directly through ReadQuest Settings.

# v3.0.0 · 2026-11-26

<html>
<body>
<!--StartFragment--><h1><span>ReadQuest v3.0.0 — The RPG Expansion</span></h1><p><strong><span>From a reading tracker to a complete reading RPG adventure.</span></strong></p><p><span>This is the biggest ReadQuest update since the original v2.5.2 release.</span></p><p><span>ReadQuest has evolved beyond EXP, levels and book battles into a more complete RPG reading experience, introducing daily reading calendars, session history, weekly challenges, backup and restore, character skill trees, collectible titles, a Boss Encyclopedia and collection sets.</span></p><p><span>This release also includes numerous UI improvements, data migration safeguards, bug fixes and expanded functionality while preserving existing reading progress.</span></p><div><hr></div><h2><span>✨ What's New Since v2.5.2</span></h2><h3><span>1. Daily Reading Calendar</span></h3><p><span>A new monthly reading calendar with a GitHub-style activity heatmap.</span></p><ul><li><p><span>View daily reading activity in a calendar grid.</span></p></li><li><p><span>Different heatmap intensities represent reading activity.</span></p></li><li><p><span>Identify days when the daily reading goal was completed.</span></p></li><li><p><span>Tap any date to view its reading statistics.</span></p></li><li><p><span>View credited pages, reading time, EXP and individual books read on that day.</span></p></li><li><p><span>Navigate between previous and current months.</span></p></li><li><p><span>Designed for compact e-ink displays.</span></p></li></ul><h3><span>2. Reading Session History</span></h3><p><span>ReadQuest now maintains a persistent history of individual reading sessions.</span></p><p><span>Each session records:</span></p><ul><li><p><span>Book title.</span></p></li><li><p><span>Reading date.</span></p></li><li><p><span>Session start and end time.</span></p></li><li><p><span>Credited pages.</span></p></li><li><p><span>Actual credited reading duration.</span></p></li><li><p><span>EXP earned.</span></p></li><li><p><span>Starting and ending page positions.</span></p></li><li><p><span>Average reading speed (pages per hour).</span></p></li></ul><p><span>Browse session history, view individual session details and track your reading habits over time.</span></p><p><span>The history is stored independently of the optional Session Summary popup.</span></p><p><strong><span>Retention:</span></strong><span> The latest 300 reading sessions are stored locally.</span></p><h3><span>3. Weekly Quest System</span></h3><p><span>A new weekly challenge system introduces longer-term reading goals.</span></p><p><span>Each challenge week runs from Monday to Sunday.</span></p><p><strong><span>Four core weekly objectives:</span></strong></p>
Quest | Target | EXP
-- | -- | --
Pages of Perseverance | 150 pages | +100
Steady Scholar | Read on 5 different days | +120
Library Explorer | Read 3 different books | +120
Daily Discipline | Complete 2 Daily Quests | +100

<ul><li><p><span>Track collected and missing items.</span></p></li><li><p><span>View individual collection requirements.</span></p></li><li><p><span>Receive EXP when completing a set.</span></p></li><li><p><span>Each collection reward can only be claimed once.</span></p></li></ul><p><span>Existing loot items are included in collection progress after upgrading.</span></p><div><hr></div><h2><span>🛠 Improvements &amp; Bug Fixes</span></h2><h3><span>Reading Statistics and Data Tracking</span></h3><ul><li><p><span>Added daily historical reading buckets for Calendar and Weekly Quest calculations.</span></p></li><li><p><span>Extended per-book daily tracking for pages, reading time and EXP.</span></p></li><li><p><span>Improved historical data normalization and migration.</span></p></li><li><p><span>Preserved existing monthly and yearly statistics.</span></p></li><li><p><span>Older saves without daily history remain compatible; missing historical data is not fabricated.</span></p></li></ul><h3><span>Calendar UI Fixes</span></h3><ul><li><p><span>Fixed selected-day and current-day number visibility.</span></p></li><li><p><span>Corrected text contrast on light and dark heatmap cells.</span></p></li><li><p><span>Improved selection-border drawing order.</span></p></li><li><p><span>Preserved the original heatmap intensity when selecting a date.</span></p></li></ul><h3><span>Weekly Quest Fixes</span></h3><ul><li><p><span>Added explicit Accept/Skip enrollment states.</span></p></li><li><p><span>Fixed legacy weekly records being incorrectly interpreted as user acceptance.</span></p></li><li><p><span>Added one-time migration for older automatic enrollment records.</span></p></li><li><p><span>Preserved already-claimed rewards and loot during migration.</span></p></li><li><p><span>Prevented duplicate weekly EXP and item rewards.</span></p></li><li><p><span>Improved weekly invitation scheduling and Home-context detection.</span></p></li><li><p><span>Avoided requiring a specific FileManager folder or widget identity.</span></p></li><li><p><span>Added retry handling when KOReader's Home interface is still initializing.</span></p></li></ul><h3><span>Session History and Restore Fixes</span></h3><ul><li><p><span>Session history is now saved independently of the optional summary popup.</span></p></li><li><p><span>Improved session start/end and page-range tracking.</span></p></li><li><p><span>Included achievement EXP in the corresponding session totals.</span></p></li><li><p><span>Improved restoration of active reading sessions.</span></p></li><li><p><span>A restored session can remain pending until its matching book is opened.</span></p></li><li><p><span>Improved reading session continuity when restoring from the Home/File Browser.</span></p></li></ul><h3><span>Backup &amp; Restore Reliability</span></h3><ul><li><p><span>Added validation before replacing existing progress.</span></p></li><li><p><span>Added automatic safety backups before restoration.</span></p></li><li><p><span>Improved handling of invalid or damaged backup files.</span></p></li><li><p><span>Added size, nesting-depth and data-structure limits.</span></p></li><li><p><span>Improved recovery handling when writing restored settings fails.</span></p></li></ul><h3><span>Interface and Navigation</span></h3><ul><li><p><span>Redesigned the main dashboard shortcuts.</span></p></li><li><p><span>Added direct navigation to Calendar, Sessions and Weekly Quest.</span></p></li><li><p><span>Added the RPG Expansion section.</span></p></li><li><p><span>Improved navigation from nested detail screens back to their parent lists.</span></p></li><li><p><span>Improved character title handling across the dashboard and status bar.</span></p></li><li><p><span>Added localized text for all new systems.</span></p></li></ul><div><hr></div><h2><span>🌍 Language Support</span></h2><p><span>All new features include localized interface text for:</span></p><ul><li><p><span>Vietnamese</span></p></li><li><p><span>English</span></p></li><li><p><span>French</span></p></li><li><p><span>Japanese</span></p></li><li><p><span>Chinese</span></p></li><li><p><span>Korean</span></p></li></ul><p><span>KOReader language auto-detection and manual language selection remain supported.</span></p><div><hr></div><h2><span>🔄 Upgrade Compatibility</span></h2><p><strong><span>Direct upgrade from v2.5.2 to v3.0.0 is supported.</span></strong></p><p><span>Intermediate versions are not required.</span></p><p><span>The existing GitHub updater can install the v3.0.0 release directly when the ZIP asset is attached correctly.</span></p><p><span>Existing character progress and supported historical data are preserved during migration, including:</span></p><ul><li><p><span>EXP and levels.</span></p></li><li><p><span>Ranks and achievements.</span></p></li><li><p><span>Daily goals and streaks.</span></p></li><li><p><span>Boss progress and defeated records.</span></p></li><li><p><span>Loot inventory.</span></p></li><li><p><span>Existing settings.</span></p></li></ul><p><span>New systems initialize their own data without requiring a character reset.</span></p><p><strong><span>Important:</span></strong><span> Daily Calendar history and individual Session History begin recording when their respective tracking systems are available. Older activity that was never stored at daily or session level cannot be reconstructed automatically.</span></p><div><hr></div><h2><span>📦 Installation / Update</span></h2><h3><span>Automatic Update</span></h3><ol start="1"><li><p><span>Open ReadQuest Settings in KOReader.</span></p></li><li><p><span>Select </span><strong><span>Check for Updates</span></strong><span>.</span></p></li><li><p><span>Download and install v3.0.0.</span></p></li><li><p><span>Restart KOReader after installation.</span></p></li></ol><h3><span>Manual Installation</span></h3><ol start="1"><li><p><span>Download the attached </span><code><span>readquest.koplugin-v3.0.0.zip</span></code><span>.</span></p></li><li><p><span>Extract the archive.</span></p></li><li><p><span>Replace the existing </span><code><span>readquest.koplugin</span></code><span> folder in KOReader's </span><code><span>plugins/</span></code><span> directory.</span></p></li><li><p><span>Restart KOReader.</span></p></li></ol><p><strong><span>Recommended:</span></strong><span> Create a backup before a major upgrade.</span></p><div><hr></div><h2><span>🙏 Support &amp; Feedback</span></h2><p><span>ReadQuest is built for readers who want to make reading more rewarding, measurable and enjoyable.</span></p><ul><li><p><strong><span>Issues &amp; Bug Reports:</span></strong><span> </span><a href="https://github.com/mrHizen/readquest.koplugin/issues"><span>https://github.com/mrHizen/readquest.koplugin/issues</span></a></p></li><li><p><strong><span>Source Code:</span></strong><span> </span><a href="https://github.com/mrHizen/readquest.koplugin"><span>https://github.com/mrHizen/readquest.koplugin</span></a></p></li><li><p><strong><span>All Releases:</span></strong><span> </span><a href="https://github.com/mrHizen/readquest.koplugin/releases"><span>https://github.com/mrHizen/readquest.koplugin/releases</span></a></p></li><li><p><strong><span>Support via PayPal:</span></strong><span> </span><a href="https://www.paypal.com/paypalme/sinhsoi"><span>https://www.paypal.com/paypalme/sinhsoi</span></a></p></li></ul><p><span>Thank you for using ReadQuest and supporting its development.</span></p><p><strong><span>Happy Reading. Defeat your Bosses. Build your Character. Complete your Collections.</span></strong></p><p><span>— ReadQuest Development</span></p><!--EndFragment-->
</body>
</html>

# v2.5.2 · 2026-11-25

## ReadQuest v2.5.2

### What's new
- Redesigned monthly and yearly reading summaries to display multiple books.
- Improved per-book reading statistics, reading time, reading habits and achievements.
- Improved screenshot handling using KOReader's native screenshot functionality.
- Added and improved GitHub Release updater compatibility.

### Bug fixes
- Fixed Lua errors and several plugin issues.
- Improved reading statistics and achievement calculations.
- Improved update package validation and installation safety.

### Update
- KOReader users with an existing ReadQuest 2.5.x installation can check for updates directly in plugin Settings.
- Users of older versions without the built-in updater need to install this version manually once.

### Installation
Download the attached `readquest.koplugin-v2.5.2.zip` release asset.

Restart KOReader after installation.
