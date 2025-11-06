# 🐦 Vogel-Kamera-Linux Wiki

Willkommen im umfassenden Wiki für das vogel-kamera-linux Projekt!

## 📊 Projekt-Status

- **Aktuelle Version:** v1.3.2 🚀
- **Python:** 3.13+ (Trixie) / 3.11+ (Bookworm)
- **Unterstützte OS:** Raspberry Pi OS Trixie (Debian 13)
- **Legacy:** v1.2.x für Bookworm (Debian 12) - [bookworm-legacy Branch](https://github.com/kamera-linux/vogel-kamera-linux/tree/bookworm-legacy)
- **Lizenz:** MIT
- **Letztes Update:** 06.11.2025

## 🆕 Neue Features in v1.3.2 (Video Analysis Release)

> ⚠️ **BREAKING CHANGES:** v1.3.x ist **NUR** für Raspberry Pi OS Trixie (Debian 13)!  
> Für Bookworm verwenden Sie [v1.2.x (bookworm-legacy)](https://github.com/kamera-linux/vogel-kamera-linux/tree/bookworm-legacy)

- **🔍 Video-Analyse-Tool:** YOLOv8-basierte Nachbearbeitung für Vogelinhalt-Erkennung
- **❓ Detaillierte Statistiken:** Bird Content %, Segment-Erkennung, Frame-Analyse
- **🗑️ Auto-Delete:** Automatisches Entfernen von Videos ohne Vogelinhalt
- **❓ JSON-Export:** Strukturierte Reports für Archivierung und Analyse
- **⚡ Konfigurierbare Sample-Rate:** Performance-Optimierung durch Frame-Skip
- **❓ Strukturiertes Logging:** Logs in `/var/log/vogel-kamera-linux/`

> **🎉 Version 1.3.2 verfügbar!** 
> - ❓ **Video-Analyse-Tool** - Automatische Vogelinhalt-Erkennung in aufgezeichneten Videos
> - ❓ **Segment-Detection** - Findet zusammenhängende Zeitabschnitte mit Vogel-Präsenz
> - 🗑️ **Smart Cleanup** - Auto-Delete für Videos ohne Birds (0% Content)
> - ❓ **JSON-Reports** - Detaillierte Statistiken für Post-Processing
> 
> 📖 **[Release Notes v1.3.1](https://github.com/kamera-linux/vogel-kamera-linux/releases/tag/v1.3.1)**  
> 📖 **[Migration Guide](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/TRIXIE-MIGRATION.md)**

## 🚀 Schnellstart

| Schritt | Beschreibung | Wiki-Seite |
|---------|--------------|-------------|
| 1️⃣ | **Installation** | [[Installation Guide]] |
| 2️⃣ | **Konfiguration** | [[Configuration]] |
| 3️⃣ | **Erste Aufnahme** | [[Usage Examples]] |
| 4️⃣ | **Probleme lösen** | [[Troubleshooting]] |

## 📖 Wiki-Navigation

### 🛠️ Setup & Installation
- **[[Installation Guide]]** - Komplette Einrichtung Schritt-für-Schritt
- **[[Hardware Setup]]** - Raspberry Pi und Kamera-Hardware
- **[[3D Konstruktion]]** - CAD-Dateien und 3D-Druck Anleitungen
- **[[AI Configuration]]** - Erweiterte AI-Modelle und Training 🆕 **v1.1.8**
- **[[Configuration]]** - .env-Dateien und SSH-Konfiguration
- **[[Dependencies]]** - Python-Pakete und Systemvoraussetzungen
- **🔐 [[Git Automation]]** - Sichere automatisierte Git-Operationen

### 🎥 Verwendung
- **[[Usage Examples]]** - Praktische Anwendungsbeispiele
- **[[Command Reference]]** - Alle Parameter und Optionen
- **[[Recording Modes]]** - Video, Audio und Zeitlupe-Aufnahmen
- **[[File Organization]]** - Automatische Dateiorganisation

### 🤖 KI & Technik
- **[[AI Configuration]]** - YOLOv8 Objekterkennung einrichten
- **[[Performance Tuning]]** - Optimierung für Raspberry Pi
- **[[Advanced Features]]** - Erweiterte Funktionen
- **[[API Reference]]** - Technische Details

### 🔧 Problemlösung
- **[[Troubleshooting]]** - Häufige Probleme und Lösungen
- **[[FAQ]]** - Frequently Asked Questions
- **[[Known Issues]]** - Bekannte Probleme und Workarounds
- **[[Debug Guide]]** - Debugging und Logs

### 🎪 Events & Community
- **[[Event Management]]** - Vorträge und Präsentationen
- **[[Contributing]]** - Zum Projekt beitragen
- **[[Feature Requests]]** - Neue Features vorschlagen
- **[[GitHub Discussions]]** - Community-Diskussionen und Q&A
- **[[YouTube Channel]]** - Video-Tutorials und Beispiele
- **[[Changelog]]** - Versionshistorie

## ✨ Highlights

- ✅ **Fernsteuerung** über SSH
- ✅ **KI-Objekterkennung** mit YOLOv8
- ✅ **4K Video-Aufnahmen** bis 60fps
- ✅ **Zeitlupe-Modus** mit 120fps
- ✅ **Automatische Dateiorganisation**
- ✅ **YouTube-Integration** mit QR-Codes
- ✅ **Sichere Git-Automatisierung** mit verschlüsselten SSH-Credentials
- ✅ **Wiki-Sync-Tool** für automatische Wiki-Synchronisation
- ✅ **Event-Management** für Vorträge und Präsentationen
- ✅ **LinuxDay.at 2025** - Erfolgreiches Event am 28.09.2025 in Dornbirn
- 🆕 **Auto-Trigger System v1.2.0** - 1-Sekunden-Reaktionszeit (optimiert von 2s)
- 🆕 **Preview-Stream Management** - RTSP 640x480@5fps (verbessert von 400x300@4fps)
- 🆕 **CPU-Optimierung** - 50-60% Last (reduziert von 82.6%)
- 🆕 **Stream-Restart Control** - `--no-stream-restart` für flexible Verwaltung
- 🆕 **GitHub Actions Integration** - Automatische YouTube-Statistiken mit deutscher Zeitzone
- 🆕 **Netzwerk-Diagnostics** - Umfassende Test-Tools für Verbindungsqualität
- 🆕 **Optimierte Parameter** - threshold 0.50, cooldown 15s, max-cpu-load 5.0

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- **Discussions:** [GitHub Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions)
- **YouTube:** [@vogel-kamera-linux](https://www.youtube.com/@vogel-kamera-linux)

---

💡 **Tipp:** Nutzen Sie die Suchfunktion oben rechts, um schnell Informationen zu finden!