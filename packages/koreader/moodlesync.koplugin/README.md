# moodlesync.koplugin

Your Moodle courses on your e-reader. A [KOReader](https://github.com/koreader/koreader) plugin for jailbroken Kindles, Kobo, PocketBook and Android.

Pick the courses you take this semester. MoodleSync downloads their documents, keeps them up to date and turns each course page into a readable overview. Lecture slides, exercise sheets, assignments and the tutorium timetable are all one tap away, even offline.

Works with any Moodle that has the mobile app service enabled. Comes with a preset for **ISIS (TU Berlin)**.

<p>
  <img src="docs/screenshots/course-picker.png" width="24%" alt="Course picker">
  <img src="docs/screenshots/overview.png" width="24%" alt="Course overview in the reader">
  <img src="docs/screenshots/browse.png" width="24%" alt="Browsing a course section">
  <img src="docs/screenshots/menu.png" width="24%" alt="MoodleSync menu">
</p>

<sub>Screenshots from the KOReader desktop emulator.</sub>

## Features

- **Course picker:** your current-semester courses come first, older ones are one tap away
- **Sync now:** downloads new and changed files only, one at a time, and you can cancel it anytime
- **Automatic sync** when Wi-Fi connects or KOReader starts. It only runs in the file manager, never while you read, and at most every 30 minutes
- **Readable file names:** files are named after the activity as shown on Moodle (`T15 - Einführung in die Schätztheorie.pdf` instead of `blatt15.pdf`)
- **Course overview** (`_Übersicht.html` / `_Overview.html`): section texts, labels such as timetables or office hours, web links, and links to every downloaded file
- **Textseiten and assignments** as HTML pages with their attached files. Assignments show due dates
- **New files** are listed after each sync and collected in a KOReader collection (`ISIS – Neu`). Opening a file removes it from the collection
- **Browse courses:** look into any enrolled course and open single files without syncing the course
- **Gesture action** "MoodleSync: sync now"
- **Keeps your reading history clean:** course files you open don't show up in History or home screen plugins such as SimpleUI, so your books stay on top (can be turned off)
- Files removed from Moodle can be kept (default), moved to an archive folder, or deleted
- Flat folders: `ISIS/Statistik 2/…`. Files only go into section subfolders when names clash

Formats KOReader can't open (e.g. `.docx`, `.zip`) are skipped and listed in the course overview.

## Install

**From a plugin store:** with [Storefront](https://github.com/ultimatejimmy/storefront.koplugin) or [AppStore](https://github.com/omer-faruq/appstore.koplugin), install `moodlesync.koplugin` from GitHub.

**Manually:** download `moodlesync.koplugin-<version>.zip` from [Releases](../../releases) and extract it into `koreader/plugins/`, so you get `koreader/plugins/moodlesync.koplugin/main.lua`. Restart KOReader. You'll find the plugin under **Tools (🛠) → MoodleSync**.

## Log in

### ISIS and other sites with single sign-on

ISIS logs you in through TU Berlin's SSO, so the plugin never sees your password. Instead you get a **token** once, on a computer:

```bash
python3 tools/get_token.py --save .token
```

1. Open the printed link and log in as usual.
2. The browser ends on an error page ("The address wasn't understood"). That's expected.
   - **Firefox:** open DevTools (F12) → **Network**, click the `launch.php` row and copy the `Location` response header (`moodlemobile://token=…`).
   - **Chrome:** open DevTools *before* logging in. The console shows `Failed to launch 'moodlemobile://token=…'`.
3. Paste it into the script. It prints your 32-character token.
4. On the e-reader: **MoodleSync → Account → Enter token**.

The token stays valid until you revoke it, usually for months. It gives access to your Moodle account, so don't share it. You can revoke it on Moodle under *Preferences → Security keys*.

### Other Moodle sites

**Account → Moodle site → Other site…**, enter the URL, then **Log in with username and password**. The password is only used to get a token and is not stored.

## Use

1. **Select courses**, then tap your courses.
2. **Sync now.** The first sync takes a while.
3. Open `ISIS/<course>/_Übersicht.html` for the course page, or the `ISIS – Neu` collection for what's new.

Settings: download folder, automatic sync, file names, and what happens to files removed from Moodle.

## Fair use

MoodleSync syncs only the courses you select. It downloads only changed files, one at a time, and syncs automatically at most every 30 minutes. Please keep it that way, and follow your university's terms of use. ISIS has disabled bulk course downloads in its own app, so be gentle.

## Development

```bash
luajit spec/run.lua                     # unit tests (any Lua 5.1+: luajit, lua5.4, texlua)
```
```bash
python3 tools/probe.py --course <id>    # raw API view of a course
```
```bash
texlua spec/live.lua <courseid> <dir>   # build a course folder from your real account, writes only the HTML documents
```
```bash
sh tools/build_release.sh               # dist/moodlesync.koplugin-<version>.zip
```

`moodlesync/util.lua`, `plan.lua`, `render.lua`, `course.lua`, `moodle.lua` and `sync.lua` have no KOReader dependencies and are unit tested. `main.lua` (UI) and `moodlesync/http.lua` are the KOReader glue.

**UI test in the KOReader emulator:** extract a Linux KOReader release and link this repo into `<cfg>/koreader/plugins/moodlesync.koplugin`. Put your token into `<cfg>/koreader/settings/moodlesync.lua`, copy `spec/uitest_patch.lua` to `<cfg>/koreader/patches/2-moodlesync-uitest.lua`, and run this from `lib/koreader`:

```bash
KO_MULTIUSER=1 XDG_CONFIG_HOME=<cfg> SHOTS=<dir> UITEST_COURSES="Course A,Course B" ./reader.lua
```

The test walks through the menus, course picker, a sync (cancelled after `UITEST_MAX_FILES`), the new-files list, the overview in the reader, the collection, and browse mode. It saves a screenshot of every step to `<dir>`.

**Releasing:** bump `version` in `_meta.lua` and push a tag `v<version>`. CI runs the tests and publishes the zip.

## License

[MIT](LICENSE)
