# 📋 Changelog

Vollständige Versionshistorie und Änderungsprotokoll für Vogel-Kamera-Linux.

## 🎯 Übersicht

Diese Seite dokumentiert:
- 🚀 **Neue Features** in jeder Version
- 🐛 **Bugfixes** und Verbesserungen
- ⚙️ **Breaking Changes** und Migration
- 🔒 **Sicherheits-Updates**

---

## ❓ Version 1.3.2 *(Latest)* - 2025-11-06

> 🎬 **Video Analysis Release**  
> Neues Tool zur automatischen Analyse aufgezeichneter Videos mit YOLOv8 für Vogelinhalt-Erkennung.

### 🔍 Video-Analyse-Tool
- **✨ YOLOv8-Integration:** Automatische Vogelerkennung in aufgezeichneten Videos
- **📊 Segment-Detection:** Findet zusammenhängende Zeitabschnitte mit Vogel-Präsenz
- **📈 Detaillierte Statistiken:** Bird Content %, Total Frames, analyzed Frames
- **⚡ Sample-Rate:** Konfigurierbar (Standard: 5), analysiert jeden n-ten Frame
- **🎯 Threshold:** Anpassbare Erkennungsschwelle (Standard: 0.3)

### 📄 Report-Funktionen
- **🖥️ Terminal-Output:** Formatierte Anzeige mit Emoji-Status
- **📄 JSON-Export:** Strukturierte Reports mit `--output report.json`
- **📝 Logging:** Automatisches Logging nach `/var/log/vogel-kamera-linux/YYYY/KW/`
- **✅ Status-Indikatoren:** ✅ Significant bird activity / ⚠️ Limited / ❌ No bird content

### 🗑️ Auto-Delete-Feature
- **🧹 Smart Cleanup:** `--delete` Flag entfernt Videos ohne Vogelinhalt (0%)
- **📁 Verzeichnis-Management:** Löscht leere Ordner automatisch
- **🛡️ Sicherheit:** Nur bei exakt 0% Bird Content

### 📦 Neue Dateien
- **`tools/analyze_video_bird_content.py`:** Video-Analyse-Tool (496 Zeilen)
- **`tools/requirements.txt`:** Python-Dependencies für Tools
- **`tools/README.md`:** Vollständige Tool-Dokumentation

### 📊 Verwendungsbeispiele
```bash
# Einzelnes Video analysieren
python tools/analyze_video_bird_content.py video.mp4

# Mit JSON-Export und Auto-Delete
python tools/analyze_video_bird_content.py video.mp4 --output report.json --delete

# Batch-Processing für Verzeichnis
for video in /media/extern/aufnahmen/2025/KW45/*.mp4; do
    python tools/analyze_video_bird_content.py "$video" --sample-rate 5 --delete --log
done
```

### 🔧 Dependencies
- **opencv-python** >= 4.8.0
- **ultralytics** >= 8.0.0 (YOLOv8)
- **numpy** >= 1.24.0

### 📚 Dokumentation
- **[tools/README.md](../tools/README.md)** - Video-Analyse-Tool Dokumentation
- **[Release Notes v1.3.2](../releases/RELEASE_NOTES_v1.3.2.md)** - Vollständige Release-Informationen

---

## 🔄 Version 1.3.1 - 2025-11-05

> ⚠️ **Trixie Production Release**  
> Stabilitätsverbesserungen, optimierte Parameter und Live-Progressbar für Raspberry Pi OS Trixie (Debian 13).

### 🎬 Live-Progressbar während Aufnahmen
- **✨ Custom Single-Line Progressbar:** Ersetzt tqdm für saubere SSH-Ausgabe
- **📊 Echtzeit-Updates:** Fortschritt während 60s Aufnahmen sichtbar
- **🎯 Visuelle Darstellung:** `[████████████░░░░░░] 67% (40/60s, noch 20s)`
- **✅ Alle Modi:** Zeitlupe, 4K-Video, Audio-Aufnahmen

### 🔧 TCP Stream Watchdog Hardening
- **🛡️ Robuste Fehlerbehandlung:** `set +e` und `|| true` für Fehlertoleranz
- **🔄 Auto-Restart:** 5 Sekunden Cooldown zwischen Restarts
- **🧹 Process Cleanup:** Automatisches Beenden von Zombie-Prozessen
- **⏱️ Stream-Timing:** 20s für Neustart, 5s für laufenden Stream

### ⚡ Optimierte Trigger-Parameter
- **📏 Trigger-Duration:** 1.5s (erhöht für bessere Frame-Statistik)
- **📊 Konsistenz-Rate:** 60% (WLAN-optimiert von 65%)
- **🎯 Threshold:** 0.4 (ausgewogen)
- **🎥 FPS:** 8 (Preview-Stream)
- **📈 Frame-Count-Debug:** Detaillierte Trigger-Logs `(1.9s, 100% Rate, 5/5 Frames)`

### 🐛 Cleanup-Verbesserungen
- **🔚 SIGTERM Cascade:** Graceful Shutdown mit 10s Timeout
- **🔪 SIGKILL Fallback:** Bei Timeout automatisch
- **🧹 Remote-Cleanup:** Stoppt Watchdog und rpicam-vid
- **✨ Saubere Ausgabe:** Keine "Getötet"-Messages bei CTRL+C

### 🐍 Python Unbuffered Mode
- **⚡ Echtzeit-Output:** `-u` Flag für sofortige Debug-Meldungen
- **📺 SSH Streaming:** Korrekte Progressbar-Darstellung
- **🔍 Besseres Debugging:** Sofortige Sichtbarkeit aller Ausgaben

### 📚 Dokumentation
- ✅ Release Notes v1.3.1 mit vollständigen Details
- ✅ CHANGELOG aktualisiert mit allen Änderungen
- ✅ README auf v1.3.1 angepasst

---

## 🔄 Version 1.3.0 - 2025-11-01

> ⚠️ **BREAKING CHANGES - Trixie Only!**  
> Diese Version ist **NUR** für Raspberry Pi OS Trixie (Debian 13).  
> Für Bookworm verwenden Sie [v1.2.x (bookworm-legacy)](https://github.com/kamera-linux/vogel-kamera-linux/tree/bookworm-legacy).

### 📡 MediaMTX RTSP-Server Integration
- **🔴 Breaking:** FFmpeg 7.1.2 entfernte TCP-Streaming (`tcp://...?listen=1`)
- **✨ Neue Lösung:** MediaMTX v1.9.1+ RTSP-Server mit nativem rpiCamera Support
- **🎯 On-Demand Modus:** Stream startet/stoppt automatisch (löst libcamera Single-Session-Problem)
- **⚙️ Dual-Kamera-Strategie:** 
  - Kamera 1 (i2c@80000): MediaMTX Preview/Trigger
  - Kamera 0 (i2c@88000): High-Quality Aufnahmen
- **🔧 Systemd-Integration:** MediaMTX als System-Service

### ⚡ Optimierte Trigger-Logik
- **trigger-duration:** 2.0s → **1.0s** (5 Frames @ 5fps, schnellere Reaktion)
- **Toleranz-Fenster:** 0.5s (2-3 Frames dürfen fehlen ohne Timer-Reset)
- **Robustheit:** Funktioniert jetzt mit beweglichen Vögeln

### 🔧 Stream-Processor Verbesserungen
- **+** `import sys` hinzugefügt (kritischer Bug-Fix)
- **~** GStreamer-Backend deaktiviert (blockierte RTSP-Verbindungen)
- **~** FFMPEG-Timeouts erhöht: 30s open, 60s read (vorher 10s)
- **+** Retry-Logik: Bis zu 10 Versuche für ersten Frame
- **+** Output-Buffering gelöst: `print() + sys.stdout.flush()`
- **+** `last_detection_time` Tracking für Toleranz-Fenster

### 📦 PEP 668 Compliance
- **🔴 Breaking:** Python PEP 668 - Externally-Managed Environment
- **✨ Lösung:** Python-Pakete auf Raspberry Pi via `apt-get` statt `pip`
- **📦 Pakete:** `python3-scp`, `python3-paramiko`, `python3-opencv`, `python3-numpy`

### 📚 Neue Dokumentation
- **docs/TRIXIE-MIGRATION.md** - Vollständiger Migration-Guide (304 Zeilen)
- **docs/INSTALLATION-TRIXIE.md** - Schritt-für-Schritt Installation (576 Zeilen)
- **docs/SECURITY.md** - MediaMTX Security-Hinweise, Firewall-Regeln
- **README.md** - Trixie-Warning, MediaMTX Requirements, Branch-Strategie
- **docs/CHANGELOG.md** - v1.3.0 Sektion mit Breaking Changes

### 🧪 Getestete Funktionen
- ✅ MediaMTX On-Demand Modus funktional
- ✅ Auto-Trigger mit RTSP-Stream stabil
- ✅ Dual-Kamera-Betrieb ohne Konflikte
- ✅ Manuelle Aufnahmen (5 Zeitlupen-Videos erfolgreich)
- ✅ Trigger-Logik optimiert (1.0s + Toleranz)
- ⚠️ Hailo AI HAT nicht funktional (Trixie DKMS fehlt)

### ⚠️ Breaking Changes
- **Raspberry Pi OS Trixie (Debian 13)** erforderlich
- **MediaMTX v1.9.1+** erforderlich
- **Python 3.13+** (Trixie Standard)
- **Python-Pakete via apt:** `python3-scp`, `python3-paramiko`
- **TCP-Streaming entfernt:** Alle Scripts auf RTSP migriert
- **libcamera:** Nur 1 Session gleichzeitig (gelöst via On-Demand)

### 🔧 Migration von v1.2.x (Bookworm)
1. **Raspberry Pi neu aufsetzen** mit Trixie (kompletter OS-Wechsel)
2. **MediaMTX installieren** (siehe docs/INSTALLATION-TRIXIE.md)
3. **Python-Pakete via apt** statt pip
4. **Code automatisch kompatibel** (keine Anpassungen nötig)
5. **Tests durchführen** (MediaMTX Status, Auto-Trigger)

📖 **Vollständige Release Notes:** [RELEASE_NOTES_v1.3.0.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/releases/RELEASE_NOTES_v1.3.0.md)

---

## 🔄 Version 1.2.0 *(Bookworm Legacy)* - 2025-10-06

### 🎯 Auto-Trigger System & Performance-Optimierung
- **🎯 Auto-Trigger System:** Vollautomatische Vogelerkennung mit optimierter Reaktionszeit
  - **1-Sekunden-Trigger:** Vogel muss nur noch 1 Sekunde sichtbar sein (vorher 2s) ⚡
  - 55% Detection Rate: Mindestens 55% der Frames müssen Vogel zeigen (optimiert von 65%)
  - **Threshold 0.50:** Höhere Genauigkeit, weniger Fehlalarme (vorher 0.40)
  - **Cooldown 15s:** Schnellere Reaktion auf neue Vögel (vorher 30s)
  - Wrapper-Skript `start-vogel-beobachtung.sh` für einfachen Start
- **📡 Preview-Stream Management:** RTSP-Stream für Echtzeit-Überwachung
  - **Auflösung: 640x480 @ 5fps** - Verbesserte Bildqualität (vorher 400x300@4fps) 📺
  - H.264 TCP auf Port 8554
  - Automatischer Stream-Restart nach HD-Aufnahmen
  - Watchdog für Stream-Stabilität
- **⚡ Performance-Optimierung:** CPU-Last drastisch reduziert
  - Von 82.6% auf 50-60% CPU-Last optimiert 📉
  - **5 FPS × 1s = 5 Frames** (optimiert von 8 Frames)
  - **640×480 = 307.200 Pixel/Frame** (verbessert von 120.000)
  - **max-cpu-load: 5.0** (tolerantere Grenze, vorher 4.0)
  - Mathematische Analyse und Dokumentation
- **🔧 Stream-Restart Control:** Neuer `--no-stream-restart` Parameter
  - Für On-Demand-Aufnahmen: Spart 2 Sekunden
  - Auto-Trigger managed Stream selbst
  - Vollständige Dokumentation in docs/
- **📺 YouTube Automation:** Automatische Statistik-Updates
  - GitHub Actions für tägliche Updates (06:00 UTC)
  - YouTube Data API v3 Integration
  - Automatische README.md Updates mit Video-Statistiken
  - **🕐 Deutsche Zeitzone:** Automatische Sommer-/Winterzeit-Erkennung (NEU)
  - Format: `DD.MM.YYYY HH:MM Uhr (Sommerzeit/Winterzeit)`
- **🌐 Netzwerk-Diagnostics:** Umfassende Test-Tools
  - `test-network-quality.py`: Ping, SSH, Bandbreite Tests
  - Farbcodierte Status-Anzeigen
  - Handlungsempfehlungen bei Problemen
- **🛠️ Neue Tools & Skripte:**
  - `start-vogel-beobachtung.sh`: Komfort-Starter für Auto-Trigger
  - `guided-test.sh`: Interaktive Test-Suite
  - `test-network-quality.py`: Netzwerk-Diagnostics
  - `update_youtube_stats.py`: YouTube API Integration

### 📝 Neue Dokumentation
- **AUTO-TRIGGER-PERFORMANCE-OPTIMIZATION.md** - Vollständige Performance-Analyse
- **PARAMETER-NO-STREAM-RESTART.md** - Stream-Management Details
- **AUTO-TRIGGER-STREAM-RESTART.md** - Auto-Trigger Verhalten
- **DOKUMENTATION-UEBERSICHT.md** - Vollständige Dokumentations-Übersicht
- **Komplette Auto-Trigger Dokumentation** im kamera-auto-trigger/docs/

### 🎯 Optimierte Parameter (Update 06.10.2025)
- **trigger-duration:** 2.0s → **1.0s** (schnellere Reaktion)
- **trigger-threshold:** 0.40 → **0.50** (höhere Genauigkeit)
- **cooldown:** 30s → **15s** (häufigere Aufnahmen)
- **preview-fps:** 4 → **5** (flüssigere Vorschau)
- **preview-width/height:** 400x300 → **640x480** (bessere Auflösung)
- **max-cpu-load:** 4.0 → **5.0** (tolerantere CPU-Grenze)
- **detection-rate:** 65% → **55%** (optimierte Konsistenz)

### ⚠️ Breaking Changes
- Python 3.11+ erforderlich (war 3.8+)
- Neue Dependencies: opencv-python, ultralytics, zoneinfo
- YOLO Model jetzt in config/models/
- GitHub Actions nur auf main Branch sichtbar

### 🔧 Migration von v1.1.9
1. `pip install -r requirements.txt` (neue Dependencies inkl. zoneinfo)
2. YOLO Model wird automatisch aus config/models/ verwendet
3. Neue Parameter optional nutzen (`--no-stream-restart`)
4. Optimierte Werte werden automatisch verwendet (können überschrieben werden)

---

## 🔄 Version 1.1.9 - 2025-09-30

### 📊 System-Monitoring und Performance-Optimierung
- **📊 System-Monitoring:** Umfassende Überwachung für alle Kamera-Skripte
  - CPU-Temperatur-Überwachung mit Warnstufen (>60°C Warnung, >70°C Kritisch)
  - Festplatten-Auslastung mit automatischen Warnungen (>80% Warnung, >90% Kritisch)
  - Arbeitsspeicher-Anzeige (verwendet/gesamt/verfügbar)
  - CPU-Load Average mit Performance-Auswirkungen
- **⚡ Performance-Optimierung:** Load-Balancing für verschiedene Aufnahmemodi
  - Standard AI-Modus: Load > 2.0 = Warnung, Load > 1.0 = Beobachtung
  - Zeitlupe-Modus: Load > 1.0 = Kritisch (strengere Anforderungen für 120fps)
  - Audio-Modus: Load-Monitoring für optimale Audioqualität
- **🔧 Monitoring-Tools:** Neue Tools für System-Überwachung
  - `remote_system_monitor.py` - Umfassendes System-Monitoring mit JSON-Export
  - `quick_system_check.py` - Schnelle System-Checks mit Watch-Modus
- **🚨 Benutzer-Interaktion:** Automatische Bestätigungsabfragen bei kritischen Systemwerten

---

## 🔄 Version 1.1.8 - 2025-09-29

### 🏗️ Projekt-Reorganisation und AI-Erweiterungen
- **🏗️ Projekt-Reorganisation:** Professionelle Verzeichnisstruktur (config/, docs/, scripts/, tools/)
- **🤖 Erweiterte AI-Features:** Eigene Vogelarten-Modelle trainierbar mit kompletter Toolkit
- **📚 AI-Training-Tools:** 4 professionelle Tools für Video→Dataset→Training→Integration
- **📖 Umfassende Dokumentation:** 300+ Zeilen AI-Training-Anleitung für deutsche Gartenvögel

---

## 🔄 Version 1.1.7 - 2025-09-28

### 🔧 3D-Konstruktion & Wiki-Sidebar
- 🏗️ **3D-Konstruktions-System:** Neues `3d-konstruktion/` Verzeichnis mit versionierten CAD-Dateien
  - STP-Dateien für "Vogelhaus mit Kamera + Raspi" (All-in-One, 30,7 MB)
  - STP-Dateien für "Vogelhaus mit Kamera" (Modulare Lösung, 4,3 MB)
  - Umfassende Dokumentation mit 3D-Druck Parametern (PETG/PLA+)
  - Versionierte Struktur (YYYY-MM-DD) für zukünftige Updates
- 📚 **Wiki-Sidebar Navigation:** Benutzerdefinierte `_Sidebar.md` für alle Wiki-Seiten
  - 7 strukturierte Kategorien (Schnellstart, Setup, Features, Support, Docs, Development, Community)
  - 25+ Dokumentationsseiten kategorisiert und verlinkt
  - Externe Links zu Repository, YouTube und GitHub Discussions
  - Mobile-responsive Navigation für bessere Benutzerfreundlichkeit
- 📖 **Hardware-Dokumentation:** 
  - Material-Empfehlungen für Outdoor-Einsatz (PETG/ABS)
  - Detaillierte Druck-Parameter und CAD-Software Kompatibilität
  - Professionelle Konstruktions-Anleitungen für Maker-Community

## 🔄 Version 1.1.6 - 2025-09-27

### 📚 Wiki-Sync-Reorganisation
- 🗂️ **Wiki-Sync-Verzeichnis:** Neues dediziertes `wiki-sync/` Verzeichnis für alle Wiki-Tools
- 🔧 **Reorganisiertes Skript:** Überarbeitetes `wiki_sync.py` mit verbesserter Pfad-Behandlung
- 📖 **Erweiterte Dokumentation:** Umfassende README für Wiki-Synchronisations-Workflow
- 💻 **Verbesserte CLI:** Enhanced Command-Line-Interface mit besserer Fehlerbehandlung

### 🐍 Standardisierte Installation
- 🏠 **Virtual Environment Integration:** Alle Wiki-Dokumentation mit standardisierten venv-Setup-Anweisungen
- 🎯 **Einheitliche Python-Umgebung:** Vereinheitlichter Installations-Workflow in der gesamten Dokumentation
- ✨ **Enhanced User Experience:** Klarere, professionellere Installations-Anleitungen

### 📋 Dokumentations-Verbesserungen
- **Installation-Guide.md** - Umfassende venv-Setup-Anweisungen hinzugefügt
- **AI-Configuration.md** - Virtual Environment Workflow integriert
- **FAQ.md** - Enhanced Troubleshooting mit venv-Überlegungen
- **Git-Automation.md** - Aktualisiert mit modernen Python-Umgebungs-Praktiken

---

## 🔄 Version 1.1.5 - 2025-09-25

### 🎤 Neue Features
- 🗓️ **Veranstaltungsmanagement:** Neuer `veranstaltungen/` Ordner für Events und Präsentationen
- 🐧 **LinuxDay.at Integration:** Vollständige Vorbereitung für LinuxDay.at 2025 Vortrag
- 📱 **QR-Code Generator:** Automatische Erstellung von QR-Codes für Veranstaltungslinks
- 📋 **Präsentationsstruktur:** Organisierte Ordner für slides/ und resources/
- 📄 **Event-Dokumentation:** README-Dateien mit eingebetteten QR-Codes und Links
- 🗂️ **Event-Tracking:** Strukturiertes System für vergangene und zukünftige Veranstaltungen

### 🔧 Verbesserungen
- 📂 **Repository-Organisation:** Bessere Strukturierung für öffentliche Präsentationen
- 🔗 **Externe Integration:** Direkte Links zu Veranstaltungswebsites
- 📖 **Dokumentation:** Erweiterte Anleitungen für Vortragsvorbereitung
- 🎯 **Community Building:** Vorbereitung für öffentliche Auftritte und Networking

### 🎤 LinuxDay.at Details
- **Datum:** 27. September 2025
- **Vortrag:** Automatisierte Vogelbeobachtung mit Raspberry Pi, Python und KI
- **Website:** https://www.linuxday.at/
- **QR-Codes:** Automatisch generiert für Website und Vortrag-Link

---

## 🔄 Version 1.1.4 - 2025-09-24

### 🎉 Neue Features
- 🔐 **Sichere Git-Automatisierung:** Vollständig automatisierte Git-Operationen
- 🗂️ **Modulare Struktur:** Git-Automation in separaten `git-automation/` Ordner
- 🔑 **SSH-Credential-Management:** AES-256-CBC verschlüsselte SSH-Passphrases
- 🚀 **Automatischer SSH-Agent:** Keine manuelle Passphrase-Eingabe mehr erforderlich
- 🛡️ **Master-Password-Schutz:** PBKDF2 Key-Derivation mit 100.000 Iterationen
- 🧪 **Umfassende Test-Suite:** Automatisierte Tests für SSH-Agent und Git-Integration
- 📚 **Detaillierte Dokumentation:** Setup-Anleitungen und Sicherheitsrichtlinien

### 🔧 Verbesserungen
- 🏗️ **Repository-Organisation:** Bessere Trennung von Features und Development-Tools
- 🔒 **Sicherheitsstandards:** Eliminierung von Klartext-Credentials
- ⚡ **Developer Experience:** Einmalige Einrichtung für dauerhaft automatisierte Workflows
- 📁 **Projektstruktur:** Klare Separation zwischen Hauptfunktionen und Automation

### 🔒 Sicherheit
- ❌ **Entfernt:** Unsichere `.git_secrets.json` mit Klartext-Passphrases
- ✅ **Hinzugefügt:** AES-verschlüsselte Credential-Speicherung
- 🛡️ **Verbessert:** `.gitignore` für neue Git-Automation Struktur aktualisiert
- 🔐 **Implementiert:** Sichere Memory-Bereinigung nach Operationen

### 📖 Dokumentation
- 🆕 **[[Git Automation]]** Wiki-Seite mit vollständiger Anleitung
- 📋 **README-Erweiterung:** Git-Automatisierung Sektion hinzugefügt
- 🔧 **Setup-Guides:** Schritt-für-Schritt SSH-Credential-Einrichtung
- 🧪 **Test-Dokumentation:** Umfassende Test-Anleitungen

---

## 🔄 Version 1.1.3 - 2025-09-24

### 🎉 Neue Features
- 💬 **GitHub Discussions Integration:** Community-Diskussionsbereich aktiviert
- 🤝 **Community & Diskussionen Sektion:** Neue README-Bereich für Nutzer-Interaktion
- 📋 **Erweiterte Support-Optionen:** Klare Trennung zwischen Discussions und Issues
- 🎯 **Strukturierte Community-Bereiche:** Q&A, Ideen, Hardware-Tipps, Aufnahmen teilen

### 🔧 Verbesserungen
- 📞 **Support-Bereich reorganisiert:** Bessere Nutzerführung zu richtigen Kanälen
- 🔗 **Navigation:** Direkte Links zu Community-Features
- 🏷️ **Badge-System:** GitHub Discussions Badge hinzugefügt
- 📖 **Wiki-Dokumentation:** GitHub Discussions Seite hinzugefügt

### 🌍 Lokalisierung
- 📝 **Deutsche Discussions-Templates:** Vollständig übersetzte Willkommensnachricht
- 🎯 **Community-Richtlinien:** Deutsche Anleitungen für Discussions-Nutzung

---

## 🔄 Version 1.1.2 - 2025-09-23

### 🎉 Neue Features
- 🔧 **GitHub Issue Templates:** Deutsche Bug Report und Feature Request Templates
- 📋 **Repository-spezifische Anpassungen:** Hardware-spezifische Abschnitte für Pi/Kamera
- 🤝 **Community-Engagement:** Strukturierte Nutzen-Bewertung und Akzeptanzkriterien
- 🛡️ **Security Policy:** Umfassende SECURITY.md mit Vulnerability-Reporting
- 📊 **Version-Tracking:** Programmatische Versionsinformationen (version.py)

### 🔧 Verbesserungen
- 📝 **Issue Template Struktur:** Emoji-Icons und bessere Kategorisierung
- 🎯 **Feature Request Process:** Priorisierung und Implementierungs-Bereitschaft
- 🐛 **Bug Report Qualität:** Detaillierte System-Informationen und Reproduktionsschritte
- 🌍 **Lokalisierung:** Vollständige deutsche Übersetzung aller Templates

---

## 🔄 Version 1.1.1 - 2025-09-23

### 🎉 Neue Features
- ✨ **Wiki-Dokumentation** vollständig überarbeitet und erweitert
- 📱 **QR-Code Integration** für schnellen Zugriff auf Aufnahmen
- 🔧 **Adaptive Konfiguration** basierend auf Hardware-Erkennung
- 📋 **Umfassende Logging-Infrastruktur** mit strukturierten Logs

### 🐛 Bugfixes
- 🔒 **Sensible Daten-Schutz:** .env-Datei korrekt zu .gitignore hinzugefügt
- 🔑 **SSH-Verbindung:** Stabilere Verbindungshandhabung bei Netzwerkproblemen
- 📷 **Libcamera-Kompatibilität:** Bessere Fehlerbehandlung bei Kamera-Initialisierung
- 🎵 **Audio-Latenz:** Reduzierte Latenz bei USB-Mikrofonen durch ALSA-Optimierung

### 🔧 Verbesserungen
- ⚡ **Performance:** Optimierte YOLO-Modell-Auswahl je nach verfügbarem RAM
- 📖 **Dokumentation:** Vollständige Wiki mit Installation, Konfiguration und Troubleshooting
- 🛠️ **Debugging:** Umfassende Debug-Tools und Diagnoseskripte hinzugefügt
- 🔄 **Konfiguration:** Zentralisierte config.py für bessere Wartbarkeit

### ⚠️ Known Issues
- SSH-Verbindung kann bei sehr langen Aufnahmen (>30 Min) gelegentlich abbrechen
- 4K@60fps funktioniert nicht auf allen Pi 5 Konfigurationen
- PIL/Pillow-Installation kann bei frischen Installationen fehlschlagen

---

## 🚀 Version 1.1.0 - 2024-12-15

### 🎉 Major Features
- 🤖 **YOLOv8 AI-Integration:** Intelligente Vogel-Erkennung mit konfigurierbaren Modellen
- 🎬 **Zeitlupen-Aufnahmen:** Hochgeschwindigkeits-Aufnahmen mit libcamera
- 🔊 **Audio-Recording:** Synchrone Audio-Aufnahme parallel zu Video
- ⚙️ **Modulare Architektur:** Saubere Trennung von Kamera-, Audio- und AI-Modulen

### 🛠️ Technical Improvements
- 📦 **Zentrale Konfiguration:** config.py für alle System-Einstellungen
- 🔐 **Sichere SSH-Verbindungen:** Ed25519-Schlüssel und optimierte Verbindungsparameter
- 📊 **Strukturiertes Logging:** Detaillierte Logs für Debugging und Monitoring
- 🎯 **Error Handling:** Robuste Fehlerbehandlung und Recovery-Mechanismen

### 🐛 Bugfixes
- ❌ Hardcodierte Pfade entfernt und durch Konfigurationsvariablen ersetzt
- 🔄 SSH-Timeouts bei großen Dateien behoben
- 📁 Automatische Verzeichnis-Erstellung für Ausgabe-Dateien
- 🎥 Libcamera-Parameter-Validierung verbessert

### 📋 Breaking Changes
- ⚠️ **Konfiguration:** Wechsel von hardcodierten Werten zu .env-Datei
- ⚠️ **Pfad-Struktur:** Neue Standard-Verzeichnisse für Videos und Logs
- ⚠️ **Python-Version:** Mindestens Python 3.8 erforderlich

### 🔄 Migration Guide v1.0.x → v1.1.0
```bash
# 1. .env-Datei erstellen
cp .env.example .env
nano .env  # Ihre Einstellungen eintragen

# 2. Virtual Environment aktivieren (empfohlen)
source venv/bin/activate  # falls nicht schon aktiv

# 3. Neue Dependencies installieren
pip install -r requirements.txt

# 4. SSH-Schlüssel auf Ed25519 updaten (optional aber empfohlen)
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub pi@192.168.1.100

# 4. Verzeichnis-Struktur anpassen
mkdir -p videos logs audio slow_motion

# 5. Alte Config-Dateien entfernen
rm config_old.py  # Falls vorhanden
```

---

## 🔧 Version 1.0.3 - 2024-12-10

### 🐛 Hotfixes
- 🔴 **Kritisch:** Memory-Leak bei langen Aufnahmen behoben
- 📷 **Kamera:** Libcamera-Abhängigkeiten für Pi 5 Kompatibilität hinzugefügt
- 🔊 **Audio:** ALSA-Konfiguration für USB-Mikrofone optimiert

### 🔧 Verbesserungen
- ⚡ Startup-Zeit um 40% reduziert
- 📊 Bessere Fortschrittsanzeige bei Video-Verarbeitung
- 🔄 Automatische Cleanup-Routinen für temporäre Dateien

---

## 🎬 Version 1.0.2 - 2024-12-05

### 🆕 Features
- 🎵 **Audio-Support:** Experimentelle Audio-Aufnahme mit arecord
- 📱 **Mobile-Optimierung:** Verbesserte Anzeige auf kleinen Bildschirmen
- 🔍 **Debug-Modus:** Erweiterte Logging-Optionen für Entwickler

### 🐛 Bugfixes
- 🌐 **Netzwerk:** Bessere Handhabung von SSH-Verbindungsabbrüchen
- 💾 **Speicher:** Prüfung des verfügbaren Speicherplatzes vor Aufnahme
- ⏱️ **Timing:** Korrekte Zeitstempel in verschiedenen Zeitzonen

### 🔧 Performance
- 🚀 SSH-Verbindungen werden jetzt wiederverwendet (20% schneller)
- 💡 Intelligente Bitrate-Anpassung je nach Netzwerk-Qualität
- 🎯 Reduzierte CPU-Last durch optimierte Video-Encoding-Parameter

---

## 🚀 Version 1.0.1 - 2024-11-28

### 🐛 Bugfixes
- 🔑 **SSH-Schlüssel:** Automatische Erkennung verschiedener SSH-Schlüssel-Formate
- 📂 **Pfade:** Windows-Kompatibilität für Entwicklungs-Umgebungen
- 🎥 **Video-Qualität:** Standardmäßig höhere Bitrate für bessere Qualität

### 🔧 Verbesserungen
- 📖 **README:** Detailliertere Installations-Anweisungen
- ⚙️ **Konfiguration:** Beispiel-Konfigurationsdateien hinzugefügt
- 🧪 **Tests:** Erste Unit-Tests für Basis-Funktionen

### 📦 Dependencies
- 📌 **Versionen:** Spezifische Versionen für kritische Abhängigkeiten festgelegt
- 🔄 **Updates:** Kompatibilität mit neuesten libcamera-Versionen

---

## 🎉 Version 1.0.0 - 2024-11-20

### 🚀 Initial Release
**Erste stabile Version des Vogel-Kamera-Linux Systems!**

### 🎯 Core Features
- 📹 **Remote-Video-Aufnahme** über SSH auf Raspberry Pi
- 🖥️ **Desktop-Steuerung** von Windows/Linux/macOS
- 📷 **Libcamera-Integration** für moderne Pi-Kameras (Pi 4/5)
- ⚙️ **Konfigurierbare Parameter** (Auflösung, FPS, Dauer)
- 🔐 **Sichere SSH-Verbindungen** mit Schlüssel-Authentifizierung

### 🛠️ Technical Stack
- **Python 3.8+** als Haupt-Sprache
- **Paramiko** für SSH-Verbindungen
- **Libcamera** für moderne Kamera-Hardware
- **OpenCV** für Video-Verarbeitung
- **Raspberry Pi OS** als Ziel-System

### 📋 Supported Hardware
- ✅ **Raspberry Pi 4B** (alle RAM-Varianten)
- ✅ **Raspberry Pi 5** (4GB/8GB)
- ✅ **Pi Camera Module 3** (12MP)
- ✅ **Pi Camera Module 2** (8MP)
- ✅ **Drittanbieter-Kameras** mit libcamera-Support

### 🎬 Aufnahme-Modi
- **Standard-Video:** 1080p@30fps, H.264 Encoding
- **Hochauflösend:** 4K@30fps für detaillierte Aufnahmen
- **Performance:** 720p@60fps für flüssige Bewegungen
- **Langzeit:** Optimiert für stundenlange Aufnahmen

### 🔧 System-Anforderungen
**Desktop-System (Steuerung):**
- Python 3.8 oder höher
- 2GB freier Speicher
- Netzwerk-Verbindung zum Raspberry Pi

**Raspberry Pi (Kamera):**
- Raspberry Pi 4B/5 mit mindestens 2GB RAM
- Raspberry Pi OS (64-bit empfohlen)
- Libcamera-apps installiert
- SSH aktiviert
- 32GB+ microSD-Karte (Class 10)

### 🏁 Erste Schritte
```bash
# Repository klonen
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux

# Virtual Environment erstellen
python3 -m venv venv
source venv/bin/activate

# Dependencies installieren
pip install -r requirements.txt

# SSH-Schlüssel einrichten
ssh-keygen -t rsa -b 4096
ssh-copy-id pi@192.168.1.100

# Erste Aufnahme starten
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 5
```

---

## 🔮 Roadmap & Ausblick

### 📅 Geplante Versionen

#### 🎯 v1.2.0 - Q1 2025
- 🌐 **Web-Interface** für Browser-basierte Steuerung
- 📡 **MQTT-Integration** für IoT-Systeme
- 🤖 **Multi-Species-AI** für erweiterte Vogel-Erkennung
- ⚡ **Performance-Dashboard** mit System-Monitoring

#### 🎯 v1.3.0 - Q2 2025
- 📱 **Mobile App** (iOS/Android) für Remote-Steuerung
- ☁️ **Cloud-Integration** (Google Drive, Dropbox)
- 📊 **Analytics-Dashboard** mit Langzeit-Statistiken
- 🔌 **Plugin-System** für Erweiterungen

#### 🎯 v1.4.0 - Q3 2025
- 🎬 **Zeitraffer-Automatisierung**
- 🔊 **Erweiterte Audio-Analyse** (Vogelgesang-Erkennung)
- 🤝 **Multi-Kamera-Koordination**
- 💡 **Smart-Hardware-Integration** (LEDs, Sensoren)

#### 🎯 v2.0.0 - Q4 2025
- 🌍 **Community-Platform** für Daten-Sharing
- 🧠 **Fortgeschrittene KI** mit lokalen Modellen
- 🏭 **Professional-Features** für Forschung
- 🔬 **Wissenschaftliche Daten-Export**

---

## 📊 Versionsstatistiken

### 📈 Code-Metriken

| Version | Python LoC | Features | Bugfixes | Contributors |
|---------|------------|----------|----------|--------------|
| 1.1.1   | ~2,500     | 4        | 6        | 2           |
| 1.1.0   | ~2,200     | 8        | 5        | 2           |
| 1.0.3   | ~1,800     | 1        | 3        | 1           |
| 1.0.2   | ~1,600     | 3        | 4        | 1           |
| 1.0.1   | ~1,400     | 0        | 3        | 1           |
| 1.0.0   | ~1,200     | 5        | 0        | 1           |

### 🎯 Performance-Verbesserungen

| Metrik | v1.0.0 | v1.1.0 | v1.1.1 | Verbesserung |
|--------|--------|--------|--------|--------------|
| Startup-Zeit | 15s | 12s | 9s | 40% schneller |
| Memory Usage | 180MB | 145MB | 120MB | 33% weniger |
| AI Inference | N/A | 2.3s | 1.8s | 22% schneller |
| SSH Setup | 8s | 6s | 4s | 50% schneller |

---

## 🔄 Migration-Guides

### 🔧 v1.0.x → v1.1.x Migration

#### ⚠️ Breaking Changes
1. **Konfiguration:** Hardcodierte Parameter müssen in .env-Datei
2. **Pfade:** Neue Standard-Verzeichnisse
3. **Dependencies:** Neue AI-Bibliotheken erforderlich

#### 📋 Schritt-für-Schritt Migration
```bash
# 1. Backup erstellen
cp -r vogel-kamera-linux vogel-kamera-linux-backup

# 2. Repository aktualisieren
git pull origin main

# 3. .env-Datei konfigurieren
cp .env.example .env
nano .env

# Mindest-Konfiguration in .env:
# SSH_HOST=192.168.1.100
# SSH_USER=pi
# SSH_KEY_PATH=/home/user/.ssh/id_rsa
# OUTPUT_DIR=./videos
# LOG_DIR=./logs

# 4. Virtual Environment aktivieren (falls vorhanden)
source venv/bin/activate  # Linux/macOS

# 5. Neue Dependencies installieren
pip install --upgrade -r requirements.txt

# 6. Verzeichnisse erstellen
mkdir -p videos logs audio slow_motion

# 6. Erste Testaufnahme
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 2
```

#### 🔍 Migration-Validierung
```bash
# Testen, ob Migration erfolgreich war
python -c "
from config import Config
print('✅ Konfiguration geladen')
print(f'SSH Host: {Config.SSH_HOST}')
print(f'Output Dir: {Config.OUTPUT_DIR}')
"

# SSH-Verbindung testen
ssh -o ConnectTimeout=5 pi@192.168.1.100 'echo SSH OK'

# Erste Aufnahme testen
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 1
```

---

## 🐛 Bekannte Probleme (Historisch)

### ❌ v1.1.0 Known Issues (Behoben in v1.1.1)
- **Issue #001:** SSH-Timeouts bei längeren Aufnahmen
  - **Behoben:** Robustes Connection-Management implementiert
- **Issue #002:** .env-Datei wurde versehentlich committed
  - **Behoben:** .gitignore erweitert, Git-History bereinigt
- **Issue #003:** PIL-Import-Fehler bei QR-Code-Generierung
  - **Behoben:** Bessere Dependency-Verwaltung in requirements.txt

### ❌ v1.0.3 Known Issues (Behoben in v1.1.0)
- **Issue #004:** Hardcodierte IP-Adressen und Pfade
  - **Behoben:** Zentralisierte Konfiguration mit config.py
- **Issue #005:** Keine AI-Integration
  - **Behoben:** YOLOv8-Integration für Vogel-Erkennung

---

## 📝 Changelog-Format

Wir folgen dem [Semantic Versioning](https://semver.org/) Standard:

### 🔢 Versionsnummern
- **MAJOR.MINOR.PATCH** (z.B. 1.2.3)
- **MAJOR:** Breaking changes, neue API
- **MINOR:** Neue Features, rückwärts-kompatibel
- **PATCH:** Bugfixes, kleinere Verbesserungen

### 📋 Kategorien
- 🎉 **Neue Features** - Neue Funktionalitäten
- 🐛 **Bugfixes** - Fehlerbehebungen
- 🔧 **Verbesserungen** - Performance/UX-Optimierungen
- ⚠️ **Breaking Changes** - Inkompatible Änderungen
- 🔒 **Sicherheit** - Security-Updates
- 📖 **Dokumentation** - Docs/Wiki-Updates
- 🧪 **Tests** - Test-Verbesserungen
- 🔄 **Interne Änderungen** - Refactoring, Code-Cleanup

### 📌 Symbole & Status
- ✅ **Implementiert** - Feature vollständig verfügbar
- 🔄 **In Arbeit** - Aktiv in Entwicklung
- 📋 **Geplant** - Für nächste Version vorgesehen
- 💭 **Konzept** - Ideen-Phase
- ❌ **Verworfen** - Nicht weiter verfolgt
- 🔴 **Kritisch** - Sofortige Aufmerksamkeit erforderlich

---

**📅 Letzte Aktualisierung:** 06. Oktober 2025  
**🔗 Vollständige Versionshistorie:** [GitHub Releases](https://github.com/kamera-linux/vogel-kamera-linux/releases)  
**🐛 Issues melden:** [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)  
**💬 Diskussionen:** [GitHub Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions)