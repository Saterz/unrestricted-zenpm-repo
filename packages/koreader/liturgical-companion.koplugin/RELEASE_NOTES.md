# v0.4.47 · 2026-10-29

Historical-Missal Bible readings now use the correct Vulgate numbering, with all 466 distinct passages available in all eleven languages. Two malformed references are corrected. Historical English uses public-domain Douay-Rheims passages; separately credited supplements cover missing local text.

The embedded package adds 44 Office readings, reaching 445 of 603 genuine assignments. New material includes older English editions, four Sol translations from public-domain Latin/Greek, and 36 CC BY translations from Migne Reading Room with their original publisher/model/licence credits. Office texts appear in English across interface languages.

Descriptions for thirteen saints missed by name/date matching are restored in all eleven languages, including Mother Teresa, Edith Stein, Faustina, Dominic Savio, John XXIII and Titus Brandsma. Existing local Wikipedia text takes precedence over translated fallbacks.

Validation: 45 Lua tests, 18 curation tests, Bible coverage in all eleven languages, KOReader display checks and AppStore install/upgrade checks for both packages. Office sourcing remains incomplete: 158 assignments still need source/alignment work or reuse-rights review.

Choose the smaller ZIP for references only, or the `embedded-content` ZIP for texts and pictures. Both install into the same plugin folder.

# v0.4.46 · 2026-10-27

Complete the Rosary prayers in all eleven languages, close the modern
Lectionary's embedded Bible passage gaps, and fill individual Martyrology
description gaps from the available English/Latin sources.

- Bible: all 2,566 audited modern-Lectionary citation/numbering pairs resolve
  in every supported language. Corrected assignments, containing passages and
  AI supplements retain separate source/model credits.
- Martyrology: existing local descriptions remain; missing descriptions use
  public-domain English/Latin, then English Wikipedia. Each translated
  fallback identifies its source and actual model, retaining Wikipedia's
  CC BY-SA attribution. Traditional Chinese script conversion is credited.
- Rosary: complete prayers and Litany of Loreto in Polish, Russian and both
  Chinese scripts, with model attribution.

Choose the small references-only package or the **embedded-content** package
for Bible texts, Rosary prayers, saint descriptions/pictures, and available
English Catena/Office texts. Both install into the same plugin folder.

Remaining content sourcing: 203 of 604 Office readings and Martyrology
descriptions without an available reusable source. The historical-Missal
Bible-numbering audit is deferred; it is not included in the modern-Lectionary
coverage claim.

# v0.4.45 · 2026-10-23

- The collapsed Roman Martyrology index is always shown in every package.\n- Embedded packages always show available Martyrology descriptions when the section is expanded, independently of the reading-text preference.\n- Saint and feast pictures remain embedded-content only.

# v0.4.44 · 2026-10-23

- Office of Readings in English: 401 of 604 readings (three more), with model and source-language attribution for new public-domain Migne translations.\n- Tap embedded saint, feast and Rosary pictures to view them full-screen; tap again to return to the entry.\n\nAssets: the standard package contains references only; the embedded-content package includes offline texts and pictures.

# v0.4.40 · 2026-10-20

- Embedded texts without a translation in the panel's language (Office of Readings, Catena Aurea, Rosary prayers) now
  show the English text, with a note saying so (all 11 languages, drafts), instead of nothing.
- Office of Readings in English: 398 of 604 readings (30 more).
  - Public-domain English: Athanasius (Festal Letters 5 and 14), Chrysostom (on the devil as tempter), Patrick's
    Confession, Damascene (Exposition of the Faith 1), Macarius (Mason), Boniface's letter to Cuthbert (Kylie) and
    Louis IX's teachings to his son (Joinville, Marzials).
  - Translated by Claude Opus 5.5 and marked as such: Nazianzen (Oration 14), Basil (Homilies 6 and 20), Athanasius
    (Letter to Serapion), Eusebius (Isaiah 40), Chrysostom (before his exile), Origen (Prayer, Martyrdom, Joshua,
    Leviticus, Genesis), Procopius (Proverbs 9), Gregory's Dialogues (Scholastica), Augustine (Galatians), Baldwin
    of Ford (three treatises), Bede (Magnificat).
