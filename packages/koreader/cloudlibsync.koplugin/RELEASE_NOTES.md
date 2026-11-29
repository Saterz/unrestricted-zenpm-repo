# v1.2.1 · 2026-11-15

**- Keep folder covers hidden from PROPFIND listings**
Servers like nginx-dav-ext-module never list dot-files but accept
PUT on them, so an uploaded .cover.* looked deleted on the next run:
the local cover was removed (allow_delete) or re-uploaded each sync.
Absence from the listing is no longer treated as a remote deletion
for covers.

# v1.2.0 · 2026-11-15

Sync folder cover images (.cover.*) despite hidden-file rule

# v1.1.3 · 2026-11-15

**- Fix remote scan looping into folders with encoded names**
listFolder compared decoded PROPFIND hrefs against an encoded self
path, so a folder whose name contains spaces, accents or "-" listed
itself as a child, leading to a 404 on "folder_name/folder_name" and a cancelled
sync. Compare both sides decoded, add webdavapi listing tests and
bump version to 1.1.3.

**- Fix failed transfers recorded as synced, causing deletions**
A failed upload/download (413, network error, known-too-large skip)
was still written to the snapshot. On the next run the missing copy
looked like a deletion and, with allow_delete enabled, the good copy
was deleted. Only record a snapshot entry when both sides really hold
that version; failed updates keep the old reference so they're retried.

# v1.1.1 · 2026-10-03

Add version to _meta.lua

# v1.1.0 · 2026-10-03

Add Import from Cloud storage... feature
