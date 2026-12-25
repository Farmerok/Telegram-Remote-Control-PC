<div align="center">

# 🛡️ PCGuardControl

**Fernsteuerung eines Windows-Computers über Telegram**

![Windows](https://img.shields.io/badge/Windows-7%20%7C%208%20%7C%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/Lizenz-Propriet%C3%A4r-red?style=for-the-badge)

[Einführung](#-einführung) •
[Funktionen](#-hauptfunktionen) •
[Systeme](#️-unterstützte-systeme) •
[Einrichtung](#️-skript-einrichtung) •
[Proxy](#-proxy-einrichtung) •
[Start](#-startdaten-erhalten)

</div>

---

## 📝 Einführung

Willkommen bei **PCGuardControl** — einem Werkzeug zur Fernsteuerung des eigenen Windows-Computers über Telegram.

Der Bot ermöglicht alltägliche Aktionen am PC direkt aus dem Chat: Energie und Ton verwalten, mit Dateien und Anwendungen arbeiten, Screenshots erhalten, Prozesse kontrollieren, eine Fernmaus und -tastatur nutzen, Bildschirm- und Kameraübertragungen starten und vieles mehr.

Es werden **ein oder mehrere Administratoren** unterstützt. Beispielsweise kann mehreren vertrauenswürdigen Benutzern Zugriff auf denselben Computer gewährt werden.

Das Projekt erhält Updates mit Fehlerbehebungen, Verbesserungen und neuen Funktionen.

---

## 🌟 Hauptfunktionen

🔧 **Bequeme Navigation** — die wichtigsten Funktionen sind in übersichtlichen Bereichen zusammengefasst: System, Übertragung, Prozesse, Multimedia, Anwendungen, Plugins und weitere Werkzeuge.

> 👇 Klicken Sie auf einen Bereich, um eine Mini-Galerie und die Beschreibung aufzuklappen.

<details open>
<summary><b>📡 Live-Übertragung</b></summary>

<br>

<p align="center">
  <img src="resource/image/primarymenuserver.png" width="275" align="top" alt="Auswahl des Übertragungsmodus">
  <img src="resource/image/livecamera.png" width="275" align="top" alt="Kamera">
  <img src="resource/image/livedesktop.png" width="275" align="top" alt="Desktop">
  <img src="resource/image/desktop-func.png" width="275" align="top" alt="Funktionen">
  <img src="resource/image/liveFileManager.png" width="275" align="top" alt="Dateimanager">
</p>

- **🖥️ Live-Übertragung** — verfolgen Sie den Desktop in Echtzeit, wählen Sie Monitor, FPS, Qualität und Skalierung. Eine separate Audioübertragung wird unterstützt: Sie können Mikrofon und Systemton hören.
  - **📁 Dateimanager** — die Übertragung enthält einen vollwertigen Dateimanager: Dateien durchsuchen, Vorschau nutzen, herunterladen und löschen.
- **📸 Kamera** — erhalten Sie Bilder von angeschlossenen Kameras und nutzen Sie Videoüberwachung über Telegram. Audioübertragung ist verfügbar: Sie können Mikrofon und Systemton hören.

</details>

<details>
<summary><b>🤖 Bot und Einstellungen</b></summary>

<br>

<p align="center">
  <img src="resource/image/language.png" width="275" align="top" alt="Oberflächensprache">
  <img src="resource/image/botconfig.png" width="275" align="top" alt="Bot-Konfiguration">
  <img src="resource/image/panelbot.png" width="275" align="top" alt="Bot-Panel">
  <img src="resource/image/preferences.png" width="275" align="top" alt="Bot-Einstellungen">
</p>

- **🌍 8 Oberflächensprachen** — Englisch, Ukrainisch, Russisch, Spanisch, Italienisch, Französisch, Deutsch und Arabisch.
- **🤖 Bot-Konfiguration** — verwalten Sie Administratoren, Token, Proxy, Benutzer und den Speicherort der Konfiguration. Für jeden Administrator kann der Zugriff auf Funktionen und Bereiche des Bots separat eingestellt werden.
- **⚙️ Bot-Panel** — über das Bot-Panel sind verfügbar:
  - Neustart des Bots;
  - Neustart mit Administratorrechten;
  - Abschalten des Bots;
  - Benachrichtigungen ein-/ausschalten;
  - Sprachwechsel;
  - Update-Center;
  - Autostart-Verwaltung;
  - Einstellungen;
  - Zurücksetzen der Konfiguration;
  - Bot-Konfiguration;
  - Auswahl des Leistungsprofils des Bots.

</details>

<details>
<summary><b>🧰 System und Energie</b></summary>

<br>

<p align="center">
  <img src="resource/image/panelsystem.png" width="275" align="top" alt="Systempanel">
  <img src="resource/image/systemSection.png" width="275" align="top" alt="Windows-Verwaltung">
  <img src="resource/image/PowerPC.png" width="275" align="top" alt="Energieverwaltung">
</p>

- **🧰 Systempanel** — schneller Zugriff auf System, gefährliche Funktionen, Bereinigung, Programminstallation, Anwendungen, Live-Übertragung, Prozesse, Medien, Module und Plugins.
- **🖥️ Windows-Verwaltung** — Energie, Bildschirmsperre, Abmelden, Netzwerk, WLAN, Neustart des Explorers, Helligkeit, Akku, Diebstahlschutz und Bewegungssensor.
- **🔋 Energieverwaltung** — fahren Sie den PC herunter, starten Sie ihn neu oder versetzen Sie ihn in den Ruhezustand, sofort oder per Timer. Manuelle Zeiteingabe und Abbruch einer geplanten Aktion sind möglich.

</details>

<details>
<summary><b>🎵 Multimedia, Maus und Tastatur</b></summary>

<br>

<p align="center">
  <img src="resource/image/playersettings.png" width="400" align="top" alt="Multimedia-Steuerung">
  <img src="resource/image/devicecontrol.png" width="359" align="top" alt="Tastatur, Maus und Zwischenablage">
</p>

- **🎵 Multimedia-Steuerung** — steuern Sie Wiedergabe und Lautstärke: Pause/Fortsetzen, vorheriger/nächster Titel, Stummschaltung und Lautstärkeänderung.
- **🖱️ Tastatur, Maus und Zwischenablage** — steuern Sie Maus und Tastatur, geben Sie Text ein, senden Sie Tastenkombinationen und arbeiten Sie mit der Zwischenablage.

</details>

<details>
<summary><b>🖼️ Screenshots und Aufnahme</b></summary>

<br>

<p align="center">
  <img src="resource/image/takescreenshot.png" width="480" align="top" alt="Screenshots">
  <img src="resource/image/recording.png" width="340" align="top" alt="Aufnahme">
  <img src="resource/image/recordingexample.png" width="340" align="top" alt="Beispiel einer Bildschirmaufnahme">
</p>

- **🖼️ Screenshots** — erstellen Sie ein Bild von einem oder allen Monitoren, aktivieren Sie die Cursoranzeige, wählen Sie Bildformat, Größe und Standardmonitor.
- **🎬 Aufnahme** — machen Sie Screenshots und Kamerafotos, nehmen Sie Webcam-Videos, den Bildschirm eines oder aller Monitore und den Ton eines ausgewählten Mikrofons auf. Für die Aufnahme können Gerät, Monitor und Dauer gewählt werden.

</details>

<details>
<summary><b>📊 Prozesse</b></summary>

<br>

<p align="center">
  <img src="resource/image/processmonitoring.png" width="400" align="top" alt="Prozessüberwachung">
  <img src="resource/image/checkprocess.png" width="400" align="top" alt="Prozess-Manager">
</p>

- **📊 Prozessüberwachung** — verfolgen Sie den Start von Anwendungen, nutzen Sie eine Blacklist und erhalten Sie Benachrichtigungen über erkannte oder unbekannte Prozesse.
- **🗂️ Prozess-Manager** — zeigen Sie laufende Prozesse, PIDs, Auslastung und Eltern-/Kind-Beziehungen an, nutzen Sie die Suche und beenden Sie den gewählten Prozess.

</details>

<details>
<summary><b>🌐 Browser und Anwendungen</b></summary>

<br>

<p align="center">
  <img src="resource/image/browsercontrol.png" width="275" align="top" alt="Browser-Steuerung">
  <img src="resource/image/installerapp.png" width="275" align="top" alt="Programminstallation">
  <img src="resource/image/myaplication.png" width="275" align="top" alt="Meine Anwendungen">
</p>

- **🌐 Browser-Steuerung** — wechseln Sie Seiten, aktualisieren Sie einen Tab, suchen Sie, öffnen Sie neue Tabs, scrollen Sie die Seite und schließen Sie Tabs oder den Browser.
- **🔧 Programminstallation** — installieren Sie Anwendungen über Chocolatey: wählen Sie Kategorien, nutzen Sie die Suche, Mehrfachinstallation, aktualisieren Sie veraltete Pakete oder geben Sie den Programmnamen manuell ein.
- **🈸 Meine Anwendungen** — fügen Sie eigene Programme mit Namen und Dateipfad hinzu und starten, ändern oder entfernen Sie sie anschließend aus der Liste.

</details>

<details>
<summary><b>📂 Dateimanager</b></summary>

<br>

<p align="center">
  <img src="resource/image/filemanager.png" width="350" align="top" alt="Dateimanager">
  <img src="resource/image/Examplefilemanager.png" width="350" align="top" alt="Beispiel der Dateiansicht">
</p>

- **📂 Dateimanager** — sehen Sie das aktuelle Verzeichnis und die Anzahl der Ordner und Dateien, wechseln Sie zwischen Laufwerken und Verzeichnissen, gehen Sie zurück und verwalten Sie Dateien direkt aus Telegram.

</details>

<details>
<summary><b>🔘 Autoklicker, Scherze und gefährliche Funktionen</b></summary>

<br>

<p align="center">
  <img src="resource/image/clicker.png" width="275" align="top" alt="Autoklicker">
  <img src="resource/image/jokemenu.png" width="275" align="top" alt="Scherzmenü">
  <img src="resource/image/scaryfunc.png" width="275" align="top" alt="Gefährliche Funktionen">
</p>

- **🔘 Autoklicker** — starten Sie automatische Maus- oder Tastenklicks und pausieren Sie sie direkt aus Telegram.
- **🤡 Scherzmenü** — Signalton, Systemwarnungen, chaotische Mausbewegung, Bildschirm einfrieren, Audiowiedergabe, Text-Sprachausgabe und Schütteln des aktiven Fensters.
- **⚠️ Gefährliche Funktionen** — ein eigener Bereich für Aktionen mit erhöhtem Risiko, darunter das Auslösen eines BSOD und das erzwungene Beenden eines Prozesses.

</details>

---

## 📂 Datei- und Ordnerverwaltung

PCGuardControl ermöglicht die Arbeit mit dem Dateisystem des Computers ohne direkten Zugriff auf den Desktop.

| | Funktion | Beschreibung |
|:-:|:--|:--|
| 📁 | **Ordnernavigation** | Wechseln Sie zwischen Verzeichnissen und sehen Sie deren Inhalt an. |
| 📂 | **Ordner erstellen** | Erstellen Sie neue Verzeichnisse am gewählten Ort. |
| ✏️ | **Umbenennen** | Ändern Sie die Namen von Dateien und Ordnern. |
| 🔍 | **Inhalt anzeigen** | Erhalten Sie eine Liste der Dateien und Ordner des aktuellen Verzeichnisses. |
| 📥 | **Hochladen auf den PC** | Senden Sie Dateien aus Telegram auf den Computer. |
| 📤 | **Herunterladen vom PC** | Erhalten Sie benötigte Dateien vom Computer in Telegram. |
| 🚀 | **Dateien starten** | Öffnen Sie Dateien und Programme aus dem gewählten Verzeichnis. |
| 🗑️ | **Löschen** | Löschen Sie ausgewählte Dateien und Ordner. |
| 🔗 | **Download per Link** | Laden Sie Dateien per Direktlink auf den PC herunter. |

---

## 🛠️ Zusätzliche Funktionen

| | Funktion | Beschreibung |
|:-:|:--|:--|
| 💻 | **Konsole** | Führen Sie Windows-Befehle aus der Ferne aus. |
| ✍️ | **Texteingabe** | Geben Sie Text über Telegram auf dem Computer ein. |
| ⌨️ | **Tastenkombinationen** | Senden Sie benutzerdefinierte Tastenkombinationen. |
| 📦 | **Zwischenablage** | Sehen und ändern Sie den Inhalt der Zwischenablage. |
| 👀 | **Zwischenablage-Überwachung** | Erhalten Sie Benachrichtigungen bei Änderungen. |
| 🗣️ | **Sprachnachrichten** | Senden Sie Audio zur Wiedergabe auf dem Computer. |
| 🛡️ | **Firewall** | Verwalten Sie den Status der Windows-Firewall über den Bot. |
| 🖥️ | **Monitorsteuerung** | Schalten Sie den Monitor ein oder aus. |
| ⌨️ | **Eingabesperre** | Schränken Sie die Nutzung von Maus und Tastatur ein. |
| 🪫 | **Akkukontrolle** | Verfolgen Sie den Ladestand des Laptops und erhalten Sie Benachrichtigungen. |
| 🗂️ | **Explorer-Neustart** | Starten Sie den Windows-Explorer ohne Neustart des PCs neu. |
| 🌐 | **Netzwerk und WLAN** | Verwalten Sie Netzwerkfunktionen und WLAN-Parameter. |
| 👮 | **Diebstahlschutz** | Aktivieren Sie einen Schutzmodus, der bei erkannter Aktivität den Bildschirm sperren kann. |
| 🎥 | **Bewegungssensor** | Nutzen Sie die Kamera zur Bewegungserkennung. |
| 🧩 | **Module und Plugins** | Erweitern Sie die Möglichkeiten des Bots über separate Module und den Plugin-Manager. |
| 🧹 | **Bereinigungspanel** | Schneller Zugriff auf Bereinigungsfunktionen. |
| 🗓️ | **Aufgabenplaner** | Führen Sie Aufgaben zu einer bestimmten Zeit, täglich oder nach Zeitplan aus. |
| 💾 | **Konfigurationssicherungen** | Erstellen Sie eine Sicherung der Konfiguration und stellen Sie sie wieder her. |
| 🗃️ | **Plugin-Import und -Sicherungen** | Importieren Sie Plugins und erstellen Sie Sicherungen davon. |
| 🔌 | **USB-Benachrichtigungen** | Erhalten Sie Benachrichtigungen über das Anschließen und Trennen von USB-Geräten. |
| 🔒 | **Sperre von USB-Speichern** | Blockieren Sie die Nutzung von USB-Speichern und überwachen Sie sie. |
| 📡 | **Hintergrundüberwachung** | Überwachen Sie Netzwerk und USB-Aktivität im Hintergrund. |
| 🔁 | **Neustart in BIOS/UEFI** | Starten Sie den Computer direkt in BIOS/UEFI neu. |
| ⚡ | **Energieschema** | Wählen Sie ein Windows-Energieschema. |
| ℹ️ | **Computerinformationen** | Sehen Sie Informationen über den Computer an. |
| 🪟 | **Fensterverwaltung** | Verwalten Sie aktive Fenster. |
| 🚫 | **Benutzersperre** | Sperren Sie Benutzer und legen Sie individuelle Nachrichten für gesperrte fest. |
| 🎹 | **Tastaturaufzeichnung** | Zeichnen Sie Tastenanschläge zusätzlich zur normalen Texteingabe auf. |

---

## 🖼️ Hintergrundbild-Verwaltung

| | Funktion | Beschreibung |
|:-:|:--|:--|
| 📥 | **Bild hochladen** | Speichern Sie das gewünschte Bild auf dem Computer. |
| 🎨 | **Hintergrund festlegen** | Senden Sie ein Bild über Telegram und legen Sie es als Desktop-Hintergrund fest. |

---

## 💬 Benachrichtigungen

| | Funktion | Beschreibung |
|:-:|:--|:--|
| 📝 | **Systembenachrichtigungen** | Zeigen Sie Nachrichten auf dem Computer an. |
| 🔔 | **Bot-Benachrichtigungen** | Schalten Sie Benachrichtigungen über das Panel ein oder aus. |
| 🚀 | **Startbenachrichtigung** | Konfigurieren Sie die Benachrichtigung beim Start des Bots: Erscheinungsbild, Häufigkeit, Detailgrad und wählbare Felder. |
| 📢 | **Update-Benachrichtigung** | Der Bot kann über das Erscheinen einer neuen Version informieren. |
| 💡 | **Hinweise** | Bei Bedarf können Hinweise für einzelne Funktionen aktiviert werden. |

---

## 🤖 Bot-Konfiguration

Aus Telegram können Sie ein eigenes Konfigurationspanel öffnen und Folgendes verwalten:

- **Administratoren** — Administratoren hinzufügen und entfernen sowie für jeden separat den Zugriff auf die benötigten Funktionen und Bereiche des Bots festlegen;
- Token des Telegram-Bots;
- Proxy;
- Benutzer;
- Konfigurationsverzeichnis.

---

## 🖥️ Unterstützte Systeme

| System | Unterstützung | Hinweis |
|:--|:-:|:--|
| Linux | ❌ | Nicht unterstützt |
| macOS | ❌ | Nicht unterstützt |
| Windows 7 | ✔️ | Für den Autostart kann eine manuelle Aktivierung über `msconfig` erforderlich sein |
| Windows 8 | ✔️ | Der Autostart kann über `Task-Manager → Autostart` geprüft werden |
| Windows 10 | ✔️ | Unterstützt |
| Windows 11 | ✔️ | Unterstützt |

---

## ⚠️ Wichtige Informationen

> - Das Projekt ist **proprietär** und hat keinen offenen Quellcode.
> - Funktionen zur Fernsteuerung, zur Arbeit mit Prozessen, Eingaben, Dateien und dem System können erhöhte Aufmerksamkeit von Antivirenprogrammen erregen.
> - Laden Sie das Programm nur aus einer Quelle herunter, der Sie vertrauen.
> - Verwenden Sie denselben Telegram-Token nicht gleichzeitig in mehreren Instanzen des Programms.
> - Prüfen Sie vor der Nutzung von Funktionen aus dem Bereich **Gefährliche Funktionen** die gewählte Aktion sorgfältig.
> - Nutzen Sie das Programm nur auf Ihrem eigenen Computer oder auf Geräten, die Sie steuern dürfen.

### Was ist `update.exe`?

`update.exe` dient zur Aktualisierung von PCGuardControl. Damit können Sie eine neue Version herunterladen und installieren, ohne alles manuell neu zu installieren.

### Zu Antivirus-Erkennungen

Einige Antivirenprogramme können auf Fernsteuerungssoftware reagieren, da diese Funktionen für die Arbeit mit System, Prozessen, Dateien, Eingaben und Netzwerk enthält.

Wenn Ihr Antivirenprogramm eine Warnung anzeigt:

1. stellen Sie sicher, dass die Datei aus einer offiziellen oder vertrauenswürdigen Quelle stammt;
2. prüfen Sie die Datei mit den Ihnen zur Verfügung stehenden Mitteln;
3. fügen Sie sie nur dann zu den Ausnahmen hinzu, wenn Sie sich der Herkunft der Datei sicher sind.

### 🚨 Haftungsausschluss

> **Die Entwickler haften nicht für eine rechtswidrige oder unbefugte Nutzung des Programms.**
>
> Verwenden Sie PCGuardControl nicht, um ohne Erlaubnis auf fremde Geräte zuzugreifen, in fremde Systeme einzugreifen oder Handlungen vorzunehmen, die gegen das Gesetz und die Rechte anderer verstoßen.

---

## ⚙️ Skript-Einrichtung

Es gibt zwei Wege für die Ersteinrichtung.

### Variante 1 — automatisch

1. Starten Sie das Programm.
2. Fehlt `settings.ini`, wird sie automatisch erstellt.
3. Geben Sie den Token des Telegram-Bots und die Administrator-ID an.

### Variante 2 — manuell

Erstellen Sie neben dem Programm die Datei `settings.ini`:

```ini
[BotConfig]
token = YOUR_BOT_TOKEN
admin_list = 123456789, 987654321

[Proxy]
use_proxy = False
proxy_type = http
proxy_url = ip:port
proxy_user =
proxy_pass =
```

> 💡 Der Abschnitt `[Proxy]` ist optional. Wenn kein Proxy verwendet wird, belassen Sie `use_proxy = False`. Bei Bedarf kann das Programm fehlende Parameter automatisch erstellen.

---

## 🌐 Proxy-Einrichtung

Ein Proxy kann verwendet werden, wenn die direkte Verbindung zu Telegram nicht verfügbar ist oder eine andere Verbindungsroute benötigt wird.

<table>
<tr>
<td valign="top" width="50%">

**Mit Benutzername und Passwort**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user = mylogin
proxy_pass = mypassword
```

</td>
<td valign="top" width="50%">

**Ohne Authentifizierung**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user =
proxy_pass =
```

</td>
</tr>
</table>

Unterstützte Typen: `http`, `https`, `socks5`.

> ⚠️ Kostenlose öffentliche Proxys sind oft instabil und können jederzeit ausfallen.

Ist der Proxy beim Start nicht erreichbar, unternimmt der Bot bis zu **3 Verbindungsversuche**, deaktiviert dann den Proxy und startet mit einer direkten Verbindung. Fällt der Proxy erst während des Betriebs aus, wechselt der Bot ebenfalls zur direkten Verbindung und sendet eine Benachrichtigung in Telegram.

Den Proxy können Sie direkt im Bot einrichten oder ändern:

**Bot-Panel → Bot-Konfiguration → Proxy**

---

## 🔑 Startdaten erhalten

### 1. Token des Telegram-Bots

1. Öffnen Sie [@BotFather](https://t.me/BotFather).
2. Senden Sie den Befehl `/newbot`.
3. Folgen Sie den Anweisungen von Telegram.
4. Kopieren Sie den erhaltenen Token in den Parameter `token` der Datei `settings.ini`.

Formatbeispiel:

```text
123456789:ABCDefghIJKLMNOPQRSTUVWXYZ
```

> 🔐 **Geben Sie niemals Ihren echten Bot-Token weiter.** Mit ihm kann man Zugriff auf die Steuerung des Bots erhalten.

### 2. Telegram-ID des Administrators

Ihre Telegram-ID erhalten Sie über spezielle Info-Bots, zum Beispiel `@userinfobot`.

Tragen Sie die ID ein bei:

```ini
admin_list = 123456789
```

Für mehrere Administratoren geben Sie die IDs durch Kommas getrennt an:

```ini
admin_list = 123456789, 987654321
```

---

<div align="center">

⬆️ [Nach oben](#️-pcguardcontrol)

</div>