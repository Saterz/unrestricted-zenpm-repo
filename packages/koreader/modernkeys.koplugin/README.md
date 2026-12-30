# Modern Keys for KOReader

A phone-style English keyboard for KOReader: four rows, and the numbers and symbols
shown as small hints on the letter keys. Swipe up on a letter to type its hint, or
long-press to pick from its popup.

```
q w e r t y u i o p      1 2 3 4 5 6 7 8 9 0
 a s d f g h j k l       @ # ₹ _ & - + ( )
⇧ z x c v b n m ⌫        * " ' : ; ! ?
?123  ,  🌐  space  .  ⏎
```

- **?123** opens the symbol page: the digits, then the same symbols as the hints.
  **Shift** on it opens the second page (**=\<**): `~ ` | • √ π ÷ × ¶ ∆ / £ € $ ¢ ^ ° = { } / % \ < > [ ] ©`.
- `/` and `_` are also a swipe up from `-` on the symbol page.
- Long press still offers the accented letters (á, à, ä …), as in KOReader.
- Works with KOReader's own keyboard and with keyboards built on it: with
  [Ligature](https://github.com/Pixxel123/ligature.koplugin) you get swipe typing on
  this layout.

## Install

Download `modernkeys.koplugin.zip` from the
[Releases](https://github.com/JebinMatthew25/modernkeys.koplugin/releases), unzip it
into `koreader/plugins/` (so you get `koreader/plugins/modernkeys.koplugin/`), and
restart KOReader. To go back to KOReader's layout, disable the plugin
(Tools → More tools → Plugin management).

Updates: with the [AppStore](https://github.com/omer-faruq/appstore.koplugin) plugin.

It is a plugin rather than a user patch because the F-Droid build of KOReader for
Android does not run user patches.

MIT licence.
