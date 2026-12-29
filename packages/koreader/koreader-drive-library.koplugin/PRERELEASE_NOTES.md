# v0.6.0-beta.2 · 2026-12-07

> [!NOTE]
> **Pre-release / test version.** The new features are tested against a replica of Google Drive, but not yet in everyday use on a device. If you want to try them, back up your KOReader folder first. The stable version is 0.5.4.

## Fixed in beta.2

- **No USB connection to the PC:** the cause was this plugin, not another app. Its background backup kept running after KOReader had closed for the USB connection and kept the storage busy, so the connection was refused (message: `luajit`). The backup is now stopped first and made up later.
- **Wi-Fi came back on by itself:** the automatic backup while charging switched Wi-Fi on even if you had just switched it off. It no longer does.
- **Sign-in data in the settings backup:** now removed before uploading where the plugin recognises it. When restoring, the sign-ins on your device stay.

If the USB connection still fails, exit KOReader to the device's normal interface and connect from there, if necessary after a full restart, and please open an issue.

> [!IMPORTANT]
> **If you used "Back up settings" in beta.1:** the backup in your own Drive can contain sign-in data of other plugins that store it in KOReader's settings file, for example Readest or KOReader's progress sync. The text for beta.1 said otherwise, which was wrong. Please:
> 1. Update to beta.2.
> 2. In Google Drive, open your library folder (by default `KOReader Library`), then `.KOReader-Backup`, and delete the dated folders made with beta.1, also from the trash. beta.2 makes a new backup the next time one is due.
> 3. Sign out of the affected services and sign in again, so the old sign-in data is replaced.
>
> The files are only in your own Google Drive. If you never switched on "Back up settings" (it is off by default), you don't have to do anything.

## Install

Unpack the ZIP, copy the folder `drivelibrary.koplugin` into `koreader/plugins/` and restart KOReader. Setup: see the README.

<details>
<summary><b>How to update from beta.1</b></summary>

Replace the whole folder `drivelibrary.koplugin` in `koreader/plugins/` and restart KOReader. Your settings and the Drive sign-in stay. If beta.1 blocks the USB connection, wait a minute or two until its backup is done, leave the cable plugged in and choose "Start USB storage" in KOReader's menu. Or exit KOReader and connect from the device's normal interface.

</details>

<details>
<summary><b>New in 0.6.0 (all optional, off by default)</b></summary>

- **Back up new books to Drive without deleting them:** while charging or on Wi-Fi. Books stay on the device.
- **Back up settings:** daily or weekly while charging, KOReader's settings, reading statistics, history, gestures, collections and patches go to `.KOReader-Backup` in Drive (the last 5 stay). Wi-Fi passwords and the Drive sign-in stay on the device. Sign-ins, passwords and API keys that other plugins store in KOReader's settings are removed before uploading where the plugin recognises them.
- **Restore settings from Drive:** pick a backup, KOReader restarts and puts it in place. Your current settings are set aside first, so you can go back.
- **Rename and move, both ways:** in the cloud view (long-press → Rename / Move …) the device follows; in KOReader's file manager Drive follows, later if you are offline.

</details>

<details>
<summary><b>Deutsch (USB-Fehler behoben, Hinweis für alle, die beta.1 benutzt haben)</b></summary>

**Vorabversion zum Testen.** Die neuen Funktionen sind gegen ein nachgebautes Google Drive getestet, aber noch nicht im Alltag auf einem Gerät. Wer sie ausprobieren will, sichert vorher seinen KOReader-Ordner. Die stabile Version ist 0.5.4.

## Behoben in beta.2

- **Keine USB-Verbindung zum PC:** Ursache war dieses Plugin, keine andere App. Seine Sicherung im Hintergrund lief weiter, nachdem KOReader sich für die USB-Verbindung beendet hatte, und hielt den Speicher belegt. Deshalb wurde die Verbindung abgelehnt (Meldung: `luajit`). Jetzt wird die Sicherung vorher beendet und später nachgeholt.
- **WLAN ging von selbst wieder an:** Die automatische Sicherung beim Laden schaltete das WLAN ein, auch wenn man es gerade ausgeschaltet hatte. Das macht sie nicht mehr.
- **Anmeldedaten in der Einstellungs-Sicherung:** Sie werden jetzt vor dem Hochladen entfernt, soweit das Plugin sie erkennt. Beim Zurückspielen bleiben die Anmeldungen auf deinem Gerät.

Klappt die USB-Verbindung trotzdem nicht: KOReader beenden und aus der normalen Oberfläche des Geräts verbinden, notfalls nach einem vollständigen Neustart, und bitte ein Issue schreiben.

## Wichtig nach beta.1

**Wer in beta.1 „Einstellungen sichern“ benutzt hat:** In der Sicherung in deinem eigenen Drive können Anmeldedaten anderer Plugins stehen, die sie in KOReaders Einstellungsdatei ablegen, zum Beispiel Readest oder KOReaders Lesestand-Abgleich. Im Text zu beta.1 stand das Gegenteil, das war falsch. Bitte:
1. Auf beta.2 aktualisieren.
2. In Google Drive deinen Bibliotheksordner öffnen (ab Werk `KOReader Library`), darin `.KOReader-Backup`, und die Datumsordner aus beta.1 löschen, auch aus dem Papierkorb. beta.2 legt eine neue Sicherung an, sobald wieder eine fällig ist.
3. Dich bei den betroffenen Diensten ab- und wieder anmelden, damit die alten Anmeldedaten ersetzt werden.

Die Dateien liegen nur in deinem eigenen Google Drive. Wer „Einstellungen sichern“ nie eingeschaltet hat (ab Werk aus), muss nichts tun.

## Installieren

ZIP entpacken, den Ordner `drivelibrary.koplugin` nach `koreader/plugins/` kopieren und KOReader neu starten. Einrichtung: siehe README.

## Von beta.1 aktualisieren

Den ganzen Ordner `drivelibrary.koplugin` in `koreader/plugins/` ersetzen und KOReader neu starten. Deine Einstellungen und die Drive-Anmeldung bleiben. Blockiert beta.1 die USB-Verbindung, ein, zwei Minuten warten, bis die Sicherung fertig ist, das Kabel stecken lassen und im KOReader-Menü den USB-Speicher starten („Start USB storage“). Oder KOReader beenden und aus der normalen Oberfläche des Geräts verbinden.

## Neu in 0.6.0

Alles freiwillig, ab Werk aus.

- **Neue Bücher in Drive sichern, ohne sie zu löschen:** beim Laden oder bei WLAN. Die Bücher bleiben auf dem Gerät.
- **Einstellungen sichern:** täglich oder wöchentlich am Ladekabel kommen KOReaders Einstellungen, Lesestatistik, Verlauf, Gesten, Sammlungen und Patches nach `.KOReader-Backup` in Drive (die letzten 5 bleiben). WLAN-Passwörter und die Drive-Anmeldung bleiben auf dem Gerät. Anmeldungen, Passwörter und API-Schlüssel, die andere Plugins in KOReaders Einstellungen ablegen, werden vor dem Hochladen entfernt, soweit das Plugin sie erkennt.
- **Einstellungen aus Drive zurückspielen:** einen Stand wählen, KOReader startet neu und setzt ihn ein. Der jetzige Stand wird vorher beiseitegelegt, du kannst also zurück.
- **Umbenennen und Verschieben in beide Richtungen:** in der Cloud-Ansicht (lang drücken → Umbenennen / Verschieben …) folgt das Gerät, im Dateimanager von KOReader folgt Drive, ohne WLAN später.

<sub>Probleme bitte als Issue melden, am besten mit der <code>crash.log</code> aus dem KOReader-Ordner.</sub>

<sub>Der Code wurde vollständig von Claude (KI von Anthropic) geschrieben.</sub>

</details>

---

<sub>Please report problems as an issue, ideally with <code>crash.log</code> from the KOReader folder.</sub>

<sub>The code was written entirely by Claude (AI by Anthropic).</sub>
