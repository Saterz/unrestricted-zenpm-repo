# Ponte for KOReader

[Ponte](https://pontereader.com) is a library of world classics adapted into clear English for
B1 readers. This plugin brings your Ponte books to your e-reader.

- See your Ponte library in KOReader, read about the books and download them.
- Continue where you stopped, on the e-reader or on the website.
- Your highlights and notes are the same in both places.

You need a Ponte account. One book is free to read in full. The others are for members.

## Install

Tested with KOReader 2026.07.1.

- **With the App Store plugin:** search for “Ponte” and install it.
- **By hand:** download the latest release, unpack it and copy the folder `ponte.koplugin` into
  `koreader/plugins` on your device. Then restart KOReader.

## Connect

1. On pontereader.com, open **Account → E-reader** and create an e-reader password.
2. In KOReader, open the tools menu and choose **Ponte → Sign in**. Enter your email address and
   that password.
3. Choose **Ponte → Books**, tap a book and download it.

Books are saved in a folder called `Ponte`.

## Good to know

- The plugin syncs when you open or close a book from Ponte, and shortly after you highlight
  something, while your device is connected. It never turns on Wi-Fi by itself. You can also choose
  **Ponte → Sync this book now**.
- What you do offline is synced later. If you changed the same note in both places, you keep both
  versions.
- If you read further somewhere else, the plugin asks before it moves you.
- KOReader's bookmarks (the folded page corner) are not synced.
- On the website, a highlight that runs on into the next section ends with its first section.
- If KOReader's own Progress sync already uses Ponte's server automatically, it stays in charge of
  your place, and the plugin syncs only highlights and notes.
- Each book is made for you and has your email address inside. Please don't share it.

## Privacy

The plugin talks only to pontereader.com, and only about books from Ponte. It sends nothing about
your other books. It stores your email address and a code made from your e-reader password on the
device, in `koreader/settings/ponte.lua`. The password itself is not stored. “Sign out all devices”
on the website, or a new e-reader password, ends its access at once.

## Problems and licence

Write to support@pontereader.com if something doesn't work. Please say which device and which
version of KOReader you use. We don't take code contributions.

The plugin is © 2026 Ponte and published under the [GNU AGPL, version 3](LICENSE), like KOReader
itself. The licence covers this plugin only. It doesn't cover the books, the name Ponte or
pontereader.com.
