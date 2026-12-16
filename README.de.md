# ROBIT EV3py

[English](README.md) · **Deutsch** · [Українська](README.uk.md)

**ROBIT EV3py** ist eine App für Windows und Mac, mit der du Programme für
LEGO MINDSTORMS EV3 in Python schreibst und **direkt auf dem Stein** mit der
originalen LEGO-Firmware ausführst. Keine SD-Karte, kein Firmware-Wechsel, und
nach dem Hochladen läuft der Roboter ohne Computer.

Was drin ist:

- **Code-Editor** mit Tabs, Suche, Kontextmenüs und Hilfe beim Tippen:
  Autovervollständigung, Parameter einer Funktion beim Darüberfahren, Sprung
  dorthin, wo eine Funktion geschrieben ist (Strg/Cmd+Klick oder F12),
  Hervorhebung aller Stellen, an denen ein Name vorkommt;
- **Compiler** nach `.rbf`, dem Format der originalen EV3-Firmware;
- **Hochladen und Starten** mit einem Klick über USB, Bluetooth oder WLAN;
- **Live-Monitor**: Motoren, Sensoren, Akku und deine Variablen, während das
  Programm läuft;
- **Simulator**, um Programme ohne Roboter auszuprobieren;
- **Projekte mit Git-Verlauf** und GitHub-Abgleich: Commit, Push und Pull,
  GitHub-Branches im Bereich Source Control, Hilfe bei Konflikten;
- **verständliche Fehler**: eine Fehlermeldung bleibt stehen, bis du sie
  schließt, und eine verlorene Verbindung zum Stein steht mit Grund in Output;
- **Themes**: Hell, Dunkel, Vienna 1900 (Schwarz und Gold im Stil der Wiener
  Secession) und die Feiertags-Themes Winter Night, Fir and Gold,
  Cozy Christmas. Die Statusleiste unten übernimmt die Farben des Themes.

## Herunterladen

Die neueste Version gibt es immer hier: **[Releases → Latest](https://github.com/yehor-creator/robit-ev3py-releases/releases/latest)**.

Direkte Links zu den Dateien der neuesten Version:

| System | Datei |
| --- | --- |
| Windows 10/11 (Installer) | [ROBIT-EV3py-Windows-x64-Setup.exe](https://github.com/yehor-creator/robit-ev3py-releases/releases/latest/download/ROBIT-EV3py-Windows-x64-Setup.exe) |
| Mac mit Apple Silicon (DMG) | [ROBIT-EV3py-macOS-AppleSilicon.dmg](https://github.com/yehor-creator/robit-ev3py-releases/releases/latest/download/ROBIT-EV3py-macOS-AppleSilicon.dmg) |

Ältere Versionen: [alle Releases](https://github.com/yehor-creator/robit-ev3py-releases/releases).

## Systemvoraussetzungen

**Windows**

- Windows 10 oder 11, 64 Bit (x64). Windows auf ARM wird nicht unterstützt.
- Microsoft Edge **WebView2 Runtime**. Windows 11 und die meisten aktuellen
  Windows-10-PCs haben sie schon. Wenn die App nicht startet, installiere sie
  von [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/)
  (Evergreen Runtime).
- Python musst du nicht installieren, es ist in der App enthalten.

**Mac**

- Ein Mac mit Apple Silicon (M1, M2, M3, M4, M5 oder neuer).
- Macs mit Intel-Prozessor werden nicht unterstützt.

**Internet**

- Der erste Start braucht eine Internetverbindung (siehe
  [Datenschutz und Verfügbarkeit](#datenschutz-und-verfügbarkeit)). Danach
  funktionieren App und Roboter offline.

**Roboter**

- LEGO MINDSTORMS EV3 mit der originalen LEGO-Firmware.
- Ein USB-Datenkabel, Bluetooth oder ein EV3-kompatibler WLAN-Adapter.

## Installation unter Windows

1. Lade `ROBIT-EV3py-Windows-x64-Setup.exe` herunter.
2. Starte die Datei. Administratorrechte sind nicht nötig: die App wird nur für
   deinen Benutzer installiert.
3. Erscheint das blaue Fenster **„Der Computer wurde durch Windows geschützt"**
   (SmartScreen), klicke auf **„Weitere Informationen"** und dann auf
   **„Trotzdem ausführen"**. Siehe
   [Warum Windows und macOS warnen](#warum-windows-und-macos-warnen).
4. Folge dem Installer. Wenn du willst, hake „Create a desktop shortcut" an.
5. Die App erscheint im Startmenü, zusammen mit einer Verknüpfung
   **(simulator)**, die sie im Simulator-Modus ohne Roboter öffnet.

Deinstallieren kannst du sie unter Einstellungen → Apps. Deine Projekte
bleiben erhalten.

## Installation auf dem Mac

1. Lade `ROBIT-EV3py-macOS-AppleSilicon.dmg` herunter.
2. Doppelklicke auf die DMG-Datei. Es öffnet sich ein Fenster mit
   `ROBIT EV3py` und einer Verknüpfung zu **Programme** (Applications).
3. Ziehe `ROBIT EV3py` auf **Programme**. Wirf danach das Laufwerk
   „ROBIT EV3py" in der Finder-Seitenleiste aus (Taste ⏏); die DMG-Datei kannst
   du löschen.
4. Erster Start:
   - Öffne die App mit Doppelklick. macOS meldet, dass der Entwickler nicht
     überprüft werden kann. Klicke auf **„Fertig"** (nicht „In den Papierkorb").
   - Öffne **Systemeinstellungen** → **Datenschutz & Sicherheit**, scrolle nach
     unten und klicke neben ROBIT EV3py auf **„Dennoch öffnen"**.
   - Bestätige mit deinem Mac-Passwort und klicke noch einmal auf **„Öffnen"**.
   - Bei älteren macOS-Versionen reicht Rechtsklick auf die App →
     **„Öffnen"** → **„Öffnen"**.
5. Danach öffnet sich die App ganz normal.

Meldet macOS, die App sei **„beschädigt"** und solle in den Papierkorb, öffne
das Terminal und führe aus (Pfad bei Bedarf anpassen):

```bash
xattr -dr com.apple.quarantine "/Applications/ROBIT EV3py.app"
```

Danach öffnet sich die App.

## Warum Windows und macOS warnen

Die App hat noch kein kostenpflichtiges Code-Signing-Zertifikat von Microsoft
oder Apple. Deshalb kennen Windows SmartScreen und macOS Gatekeeper den Autor
nicht und zeigen eine Warnung. Das heißt nicht, dass die App einen Virus
enthält. Lade die Dateien nur von der Seite
[Releases](https://github.com/yehor-creator/robit-ev3py-releases/releases)
dieses Repositorys herunter.

## Erster Start und Roboter verbinden

- Beim ersten Start öffnet sich eine Welcome-Seite, und die App legt ein
  Projekt **My project** an.
- **USB:** verbinde den EV3 mit einem Kabel, das Daten überträgt (kein reines
  Ladekabel). Ein Treiber ist nicht nötig.
- **Bluetooth (Windows):** koppel den EV3 zuerst in den Windows-Einstellungen
  und wähle dann in der App seinen **ausgehenden** COM-Port. Der eingehende
  COM-Port funktioniert nicht.
- **Bluetooth (Mac):** koppel den EV3 in den Bluetooth-Einstellungen des Mac und
  wähle den Stein in der App.
- **WLAN:** braucht einen EV3-kompatiblen WLAN-Adapter und die Adresse des Steins.
- Schließe andere EV3-Apps (zum Beispiel LEGO MINDSTORMS), die denselben Port
  benutzen könnten.
- Die App merkt sich die letzte Verbindung, beim nächsten Mal genügt
  **Connect**.

Wichtige Tastenkürzel:

| Aktion | Windows | Mac |
| --- | --- | --- |
| Kompilieren | Strg+B | ⇧⌘B |
| Auf den Roboter laden | Strg+D | Menü Run |
| Laden und starten | Strg+R | ⌘↵ |
| Stoppen | Strg+. | ⌘. |
| Befehlspalette | Strg+Umschalt+P | ⇧⌘P |
| Datei schnell öffnen | Strg+P | ⌘P |
| Source Control (Git) | Strg+Umschalt+G | ⇧⌘G |
| Zur Funktion springen | F12 oder Strg+Klick | F12 oder ⌘+Klick |

## Wo deine Dateien liegen

- **Projekte** (Programme und die Bibliothek `lib`):
  - Windows: `Dokumente\EV3Py Projects\<Projektname>`
  - Mac: `Dokumente/EV3Py Projects/<Projektname>` (im Terminal `~/Documents`)

  Jedes Projekt hat seinen eigenen Git-Verlauf. Du kannst diese Ordner wie
  normale Dateien kopieren und sichern.
- **Einstellungen, Logs und Build-Ausgabe:** der Ordner `ev3py-studio` in
  deinem Benutzerordner (Windows: `%USERPROFILE%\ev3py-studio`,
  Mac: `~/ev3py-studio`).
- Startet die App nicht, schau in `ev3py-studio\logs\startup.log`.
- Aktualisieren oder Deinstallieren der App lässt deine Projekte unberührt.
- [Git](https://git-scm.com/) ist optional, aber Verlauf und GitHub brauchen es.
  Unter Windows installiere Git for Windows.

## Arbeiten mit GitHub

Jedes Projekt ist ein eigenes Git-Repository. Im Bereich **Source Control**
(Strg+Umschalt+G / ⇧⌘G) kannst du:

- Änderungen speichern (Commit) und den Verlauf ansehen;
- ein GitHub-Repository verbinden (eine Adresse wie
  `github.com/name/repository` genügt) und Änderungen senden oder holen
  (Push und Pull);
- auf einem anderen Computer weiterarbeiten: ein neues Projekt anlegen und aus
  demselben Repository pullen;
- die Branches des Projekts sehen, auch die auf GitHub;
- einen Konflikt lösen: der Bereich zeigt die betroffenen Dateien und bietet
  **Abort merge** an.

Wenn etwas schiefgeht (nicht angemeldet, kein Internet, Repository nicht
gefunden), zeigt Source Control eine verständliche Meldung mit den Details von
Git. Dafür muss [Git](https://git-scm.com/) installiert sein (unter Windows Git
for Windows).

## Datenschutz und Verfügbarkeit

**Anonyme Nutzungsstatistik (standardmäßig an).** Bei jedem Start sendet die App
ein Ereignis an [Aptabase](https://aptabase.com): App-Version, Betriebssystem,
Sprache und das Land, das Aptabase aus der Verbindung ableitet (die IP-Adresse
wird nicht gespeichert). Namen, Dateien, Programme oder Roboterdaten werden
nicht gesendet. Der Windows-Installer weist darauf hin, auf dem Mac
erscheint beim ersten Start ein Hinweis. Ausschalten kannst du sie
jederzeit unter *Settings → Workbench → Privacy*.

**Länderprüfung.** ROBIT EV3py ist in Russland, Iran und Irak nicht verfügbar.
Beim Start ermittelt die App das Land ihrer öffentlichen IP-Adresse
(api.country.is, ersatzweise ipapi.co) und merkt sich die Antwort, um später
offline zu funktionieren. Deshalb braucht der erste Start einmal Internet.

## Aktualisieren

Lade die neue Datei von
[Releases → Latest](https://github.com/yehor-creator/robit-ev3py-releases/releases/latest)
herunter und installiere sie über die alte Version (auf dem Mac die App in
Programme ersetzen). Projekte und Einstellungen bleiben erhalten.

## Probleme und Fragen

Wenn etwas nicht funktioniert, eröffne ein
[Issue](https://github.com/yehor-creator/robit-ev3py-releases/issues) mit
deinem System, der App-Version und dem, was passiert ist. Hänge
`startup.log` an, wenn die App nicht startet.

---

Dieses Repository enthält nur die fertige App zum Herunterladen. Der Quellcode
liegt an anderer Stelle.
