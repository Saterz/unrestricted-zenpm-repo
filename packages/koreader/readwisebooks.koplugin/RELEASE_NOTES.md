# v0.2.26 · 2026-12-17

- Show estimated pending session counts for each sync history range.
- Add **Readwise Books: Sync now** to KOReader's bindable actions.
- Add optional public feed posting for future reading. Posting is off by default.
  Historical sessions and retries of private uploads stay private.

# v0.2.25 · 2026-12-10

- Read ISBNs from KOReader's native document metadata instead of its filtered
  display properties. Upload warnings now show actual EPUB ISBNs and detect
  edition mismatches correctly. Current-book sync metadata uses the same source.
- Keep cancellation, saved-upload recovery, and existing reading-sync links
  unchanged. Add regression coverage matching KOReader's metadata layout.

# v0.2.24 · 2026-12-10

- Warn before a new EPUB upload when native ISBNs differ from the linked
  Readwise edition, conflict, or cannot be compared. Cancel creates no upload;
  Upload anyway rechecks the file and linked edition before continuing.
- Keep saved-upload recovery, reading-sync links, and session acknowledgments
  unchanged. Use Readwise's current grouping labels in upload guidance.

# v0.2.23 · 2026-12-10

- Add a manual Upload current EPUB action with background file transfer and
  recovery through saved upload IDs. Existing reading-sync links are preserved.
- Stream EPUB files in the background with verified TLS, bounded memory, and
  separate upload deadlines. The Readwise token is never sent to file storage.
- Check saved uploads before retrying and require confirmation before starting
  a fresh upload. File uploads leave existing reading history intact.

# v0.2.22 · 2026-12-02

- Release ZIPs now use the lowercase name `readwisebooks-X.Y.Z.zip` and contain
  the `readwisebooks.koplugin` folder. The KOReader menu still says Readwise Books.
- When upgrading from `ReadwiseBooks.koplugin`, close KOReader and move the old
  folder out of `plugins/` before extracting the new ZIP. Keep
  `settings/readwisebooks.lua` and its backup to preserve your sync history.
