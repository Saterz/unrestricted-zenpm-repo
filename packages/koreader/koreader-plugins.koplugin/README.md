# koreader-plugins

Small [KOReader](https://github.com/koreader/koreader) plugins, one folder each.

| Plugin | What it does | Where it works |
|---|---|---|
| [malloctrim](malloctrim.koplugin) | Returns freed memory to the system after dictionary popups, which stops out-of-memory crashes. Not needed with [hayabiki](https://github.com/Jefik/koreader-hayabiki), which does the same | Any KOReader on glibc (Kindle, Kobo, PocketBook, Linux) |
| [linegap](linegap.koplugin) | Normal column spacing, and ruby, table cells and upright runs in place, with Japanese fonts that declare a line gap | [koreader-tategumi](https://github.com/m-tky/koreader-tategumi) |
| [autovertical](autovertical.koplugin) | Turns on vertical reading by itself for Japanese books | koreader-tategumi |

## Install

Copy the `.koplugin` folders you want to `koreader/plugins/` (`/mnt/us/koreader/plugins/` on a Kindle) and restart KOReader.
