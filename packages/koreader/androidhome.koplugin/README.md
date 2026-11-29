# Android Home – KOReader-Plugin

Ein farbiger, an Android angelehnter Homescreen für KOReader: App-Grid,
Dropdown-Menü (⋮) oben rechts, und die Möglichkeit, andere KOReader-Plugins,
Menüpunkte oder Dateien als "App" mit eigenem Logo hinzuzufügen.

## Installation

1. Den Ordner `androidhome.koplugin` komplett in das `plugins/`-Verzeichnis
   deiner KOReader-Installation kopieren, z. B.:
   `koreader/plugins/androidhome.koplugin/`
2. KOReader neu starten.
3. Im Hauptmenü (☰) unter **"Mehr Werkzeuge" → "Android Home"** öffnen.
4. Optional: Über den Dispatcher (Einstellungen → Gesten/Taps) die Aktion
   **"Android Home öffnen"** auf eine Geste (z. B. Tap oben links) legen,
   damit man direkt dorthin springt.

## Bedienung

- **App antippen** → startet die App (Plugin-Menüpunkt, Datei oder
  eingebaute Aktion wie "Dateien"/"Zuletzt gelesen").
- **App gedrückt halten** → Kontextmenü zum Entfernen.
- **⋮ oben rechts** → Dropdown-Menü:
  - App hinzufügen (Plugin/Menüpunkt oder Datei, mit optionalem Logo-Bild)
  - App entfernen
  - Neu laden
  - Über

## Icons / Logos

- Wird beim Hinzufügen kein Bild ausgewählt, bekommt die App automatisch ein
  farbiges "Monogramm"-Icon (erster Buchstabe, abgerundetes Quadrat) – wie
  bei Android-Apps ohne eigenes Icon. Die Farben rotieren durch eine
  Material-Design-Palette.
- Wird ein Bild gewählt (PNG/JPG), wird es auf die Icon-Größe skaliert und
  als Logo verwendet.

## Wichtige Hinweise

- **Farbe:** Das Plugin zeichnet mit echten RGB-Werten. Auf einem
  Farbdisplay bzw. wenn KOReader (wie bei dir über UserLand/Debian auf dem
  Android-Tablet) als normale Linux-Anwendung läuft, wird das auch farbig
  dargestellt. Auf reinen Graustufen-E-Ink-Geräten rechnet KOReader die
  Farben automatisch in Graustufen um – das Layout bleibt aber gleich.
- **API-Stand:** KOReader ändert seine interne Lua-API gelegentlich
  zwischen Versionen. Die `require(...)`-Pfade in `main.lua` entsprechen
  gängigen 2023/2024er-Releases. Falls beim Start ein Fehler wie
  `module '...' not found` erscheint, bitte in deiner KOReader-Version
  unter `frontend/ui/widget/` nachsehen, wie das jeweilige Widget dort
  heißt/liegt, und den entsprechenden `require`-Aufruf anpassen (Stellen
  sind im Code mit `HINWEIS` markiert).
- **"Plugin als App hinzufügen":** Da KOReader-Plugins sich über
  Menüeinträge integrieren (nicht als eigenständig startbare Programme),
  sammelt das Plugin beim Hinzufügen alle aktuell registrierten
  Hauptmenü-Einträge ein (inkl. der von anderen Plugins) und merkt sich den
  angezeigten Text. Beim Antippen der App wird der passende Menüpunkt zur
  Laufzeit erneut gesucht und ausgeführt. Wird das Quell-Plugin später
  deaktiviert, erscheint beim Start ein Hinweis statt eines Absturzes.

## Anpassen

- Spaltenanzahl, Icon-Größe, Farben: oben in `main.lua` (`PALETTE`/`COLORS`,
  `icon_size`, `cell_w`).
- Standard-Apps beim ersten Start: `DEFAULT_APPS`-Tabelle in `main.lua`.
- Gespeicherte Apps liegen in `settings/androidhome.lua` im KOReader-
  Einstellungsordner und können dort auch von Hand editiert werden.
