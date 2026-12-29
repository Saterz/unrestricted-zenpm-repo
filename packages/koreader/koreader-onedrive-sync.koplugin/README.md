# OneDrive for KOReader

A [KOReader](https://github.com/koreader/koreader) plugin that uses your OneDrive to keep several e-readers in step:

- **Reading statistics**: OneDrive becomes available as a server in KOReader's *Cloud storage*, so the built-in
  statistics sync works with it. Reading time from all devices is merged, not overwritten.
- **Reading position, highlights, notes and bookmarks** of each book.
- **Book status** ("Reading", "On hold", "Finished"), **rating** and **review**, also when changed from the file browser.
- **Settings backup**: back up the settings of each device, restore them, and undo a restore.
- **Book downloads**: KOReader's own *Sync now* of Cloud storage downloads the books you put in a OneDrive folder.

The plugin only has access to its own folder in your OneDrive (`Apps/<your app name>`), not to your other files.

*[Polska wersja](README.pl.md)*

## Requirements

- KOReader 2026.07 or later.
- A personal Microsoft account. Work and school accounts are not supported.
- A Microsoft app registration of your own, made once (see below). It is free; Microsoft's documentation asks for an
  Azure account with a subscription to register one.

Tested by the author on a Kindle, and on the Linux build of KOReader with a mock server (see [Tests](#tests)).

## 1. Register an app with Microsoft (once)

1. Sign in at <https://entra.microsoft.com>.
2. Go to **Entra ID > App registrations > New registration**.
3. **Name**: for example `KOReader`. Your OneDrive folder will be named after it: `Apps/KOReader`.
4. **Supported account types**: choose **Personal accounts only**. Leave **Redirect URI** empty, then select **Register**.
5. Under **Authentication**, set **Allow public client flows** to **Yes** and save.
6. Copy the **Application (client) ID** from the **Overview** page. It is not a secret, and no client secret is needed.

## 2. Install

1. Copy the `onedrive.koplugin` folder into `koreader/plugins/` on the device.
2. Create `koreader/settings/onedrive_client_id.txt` containing the Application (client) ID. You can also type it
   later in **Tools > More tools > OneDrive > Application (client) ID**.
3. Make a copy of `koreader/settings/statistics.sqlite3` before the first sync.
4. Restart KOReader.

Do this on every device; all of them use the same client ID.

## 3. Sign in and sync statistics

1. Turn Wi-Fi on. Open **Cloud storage**, tap **+**, choose **OneDrive**, and tap **Save**. The start folder can stay empty.
2. A web address and a code appear. Open the address on your phone or computer, enter the code and accept.
   The window on the e-reader closes by itself.
3. In **Reading statistics > Settings > Cloud sync**, choose **Edit**, select **OneDrive**, and long-press
   *Long-press here to choose current folder*.
4. Select **Sync now**.

To sync statistics automatically, create a profile in the **Profiles** plugin with the action
*Reading statistics: synchronize*, and set it to run *on book closing*.

## 4. Books: position, highlights, notes and bookmarks

With a book open, in **Tools > More tools > OneDrive**:

- **Synchronize this book** syncs it now. The same is available as the action *OneDrive: synchronize this book*,
  which can be assigned to a gesture.
- **Synchronize books automatically** (off by default, set on each device) syncs when a book is opened or closed,
  and when the device wakes up, provided Wi-Fi is already on. It never turns Wi-Fi on by itself. Nothing is sent
  when an e-reader goes to sleep, as Wi-Fi is being turned off then: changes made before closing the cover are
  sent when the device wakes up, or when the book is closed.

How it behaves:

- The **same file** must be on every device; its name and folder may differ.
- Highlights from all devices are merged. Deleting one on a device deletes it everywhere. When the same highlight
  was edited on two devices, the later edit wins.
- If the book was only read on another device, it moves to that position by itself; *Go back* returns to where
  you were. If it was read on both, you are asked which position to keep.
- Deleting a book, or resetting its settings, does not delete its highlights from OneDrive.
- Highlights that cannot be placed in this copy of the book are kept on OneDrive, but not shown.
- Highlights written into PDF files are not written into the PDF on the other device.
- EPUB and other reflowable books are only synced between devices that use the same version of KOReader's document
  model for that book, as positions depend on it. KOReader proposes to upgrade old books when they are opened;
  accept or refuse it on all devices alike.
- Nothing changes on screen while you are selecting text, or have a highlight, a note or the bookmark list open.
- KOReader's built-in **Progress sync** also syncs the position; do not use both.

## 5. Book status, rating and review

They are synced for all books, including when changed from the file browser.

- By hand: **Tools > More tools > OneDrive > Synchronize book status**, or the action
  *OneDrive: synchronize book status*.
- Automatically, with **Synchronize books automatically** on: when a book is closed (if its status changed), a few seconds after a status
  is changed in the file browser, when the device wakes up, and when the file browser is shown (at most every
  5 minutes).
- Only books that were opened on a device, or had their status changed there, receive the status. A book opened
  for the first time takes the status from the other devices.
- When the same book was changed on two devices, the later change wins.

## 6. Downloading books from OneDrive

This is KOReader's own feature, tested with this plugin. Put books in a folder of the app folder, for example
`Apps/KOReader/books`. In **Cloud storage**, long-press the OneDrive server, select **Sync settings**, choose the
cloud folder and the folder on the device, then **Sync now**. Only new and changed files are downloaded; nothing
is deleted or uploaded.

## 7. Settings backup

In **Tools > More tools > OneDrive**:

- **Back up settings** saves the settings of this device to OneDrive, one file per device.
- **Restore settings** lists the backups, restores the chosen one and restarts KOReader. It warns when the backup
  comes from another device.
- **Undo last restore** goes back to the settings from before the last restore.

A backup includes the settings of KOReader and its plugins, gestures, profiles, collections, advanced settings,
and your CSS style tweaks. It does not include books, reading progress, fonts, user patches, plugins themselves,
Wi-Fi passwords, lookup history, or settings files that contain code rather than data.

Passwords and tokens are left out, recognized by the name of their field. On restore, the ones saved on the device
are kept; on a new device they have to be entered again.

## Known limitations

- Two devices that upload the same file within the same second can overwrite each other's change: OneDrive checks
  for conflicts when an upload starts, not when it ends. The next sync of the other device sends its change again,
  except for reading statistics, where that device's latest records can be lost.
- **Info** in Cloud storage may show no account information, since the plugin only has access to its own folder.
- Messages and menus are in English.

## Privacy and security

- The sign-in token is stored unencrypted in `koreader/settings/onedrive.lua`. Do not share that file. If you lose
  a device, remove the app's access in your Microsoft account settings.
- Files on OneDrive are not encrypted by the plugin: `book-*.lua` and `library.lua` contain book titles,
  highlighted text, notes and reviews; settings backups can contain user names, server addresses and book paths.
- Nothing is sent anywhere but to Microsoft.

## Files on OneDrive

All in the app folder:

| File | Content |
|---|---|
| `statistics.sqlite3` | Reading statistics, written by KOReader's statistics plugin |
| `book-<id>-dom<version>.lua`, `book-<id>-pages.lua` | Position and annotations of one book: `-dom<version>` for EPUB and other reflowable books, per version of KOReader's document model; `-pages` for fixed-page documents (PDF, CBZ…) |
| `library.lua` | Status, rating and review of all books |
| `settings-<model>-<id>.lua` | Settings backup of one device |

`<id>` is KOReader's partial MD5 of the book file, the same on every device. Files named `book-<id>.lua`
were made by earlier versions of the plugin and are no longer used: they can be deleted.

## Tests

The tests start the real KOReader for Linux, with two or more simulated devices, against a mock of the Microsoft
sign-in and OneDrive APIs. They need Python 3 and an unpacked
[KOReader release for Linux](https://github.com/koreader/koreader/releases) (`koreader-linux-x86_64-*.tar.xz`):

```bash
spec/run.sh /path/to/koreader/lib/koreader
```

Independent groups run in parallel and take about 30 seconds. Set `MOCK_PORT` to run two at once, and `KEEP=1`
to keep the logs. `spec/merge_test.lua` holds the merge rules alone.

## Contributing to KOReader

The OneDrive support for Cloud storage is meant to be proposed to KOReader itself; the synchronization of books
and the settings backup are likely to stay a separate plugin.

## License

[GNU Affero General Public License v3.0](LICENSE), like KOReader.
