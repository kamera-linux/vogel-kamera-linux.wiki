# 🐦 Vogel-Kamera-Linux Wiki

Willkommen im umfassenden Wiki für das vogel-kamera-linux Projekt!

## 📊 Projekt-Status

- **Aktuelle Version:** v2.0.0 🚀 **MAJOR RELEASE**
- **Python:** 3.13+ (Trixie erforderlich)
- **Unterstützte OS:** Raspberry Pi OS Trixie (Debian 13)
- **Legacy:** v1.3.x (Remote-Control) verfügbar in `legacy/` Verzeichnis
- **Lizenz:** MIT
- **Letztes Update:** 11.11.2025

## � v2.0.0 - Unified Camera Monitor

> ⚠️ **BREAKING CHANGES:** v2.0.0 führt eine **komplett neue Architektur** ein!
> - **Unified Monitor** ersetzt Remote-Control Scripts
> - **Läuft direkt auf Raspberry Pi** (kein SSH-Overhead mehr)
> - **Single-Process-Design** (keine Kamera-Konflikte)
> - **Legacy Scripts** verfügbar unter `legacy/` für Migration

### 🚀 Key Features

- **🎯 Unified Camera Monitor** - Single-Process für Preview + AI + Recording
- **🚦 Traffic Light System** - Real-time Health Monitoring (🟢🟡🔴)
- **🔥 Auto-Shutdown** - Hardware-Schutz bei >75°C CPU-Temperatur
- **🌐 Multilingual Docs** - Vollständige Dokumentation in 🇬🇧 🇩🇪 🇯🇵
- **⚡ 70% Latenz-Reduktion** - Eliminierung von SSH/TCP-Overhead
- **🔒 Verbesserte Sicherheit** - Keine SSH-Abhängigkeit für Kernfunktionalität

### 📊 Performance Improvements

| Metric | v1.x | v2.0 | Verbesserung |
|--------|------|------|--------------|
| Latenz | 450ms | 80ms | **-82%** |
| CPU Load | 65% | 42% | **-35%** |
| RAM | 12% | 7% | **-42%** |
| Startup | 3.2s | 0.8s | **-75%** |

> 📖 **[Release Notes v2.0.0](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/releases/RELEASE_NOTES_v2.0.0.md)**  
> 📖 **[Migration Guide](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/legacy/README.md)**  
> 📖 **[[Unified Monitor]] Wiki-Seite** (vollständige Dokumentation)

## 🚀 Schnellstart

| Schritt | Beschreibung | Wiki-Seite |
|---------|--------------|-------------|
| 1️⃣ | **Installation** | [[Installation Guide]] |
| 2️⃣ | **Unified Monitor starten** | [[Unified Monitor]] |
| 3️⃣ | **Erste Aufnahme** | [[Usage Examples]] |
| 4️⃣ | **Probleme lösen** | [[Troubleshooting]] |

### ⚡ Quick Commands

**Auf Raspberry Pi (empfohlen):**
```bash
# Zeitlupen-Modus (120fps)
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py --slowmo

# Standard 4K-Modus
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py
```

**Vom Client-PC (Remote-Wrapper):**
```bash
./start-unified-monitoring.sh slowmo
```

## 📖 Wiki-Navigation

### 🛠️ Setup & Installation
- **[[Installation Guide]]** - Komplette Einrichtung Schritt-für-Schritt
- **[[Unified Monitor]]** - 🆕 v2.0 Hauptsystem (Single-Process Architecture)
- **[[Hardware Setup]]** - Raspberry Pi und Kamera-Hardware
- **[[3D Konstruktion]]** - CAD-Dateien und 3D-Druck Anleitungen
- **[[Configuration]]** - CLI-Parameter und System-Einstellungen
- **[[Dependencies]]** - Python-Pakete und Systemvoraussetzungen

### 🎥 Verwendung
- **[[Usage Examples]]** - Praktische Anwendungsbeispiele
- **[[Command Reference]]** - Alle Parameter und Optionen
- **[[Recording Modes]]** - Video, Audio und Zeitlupe-Aufnahmen
- **[[File Organization]]** - Automatische Dateiorganisation

### 🤖 KI & Technik
- **[[AI Configuration]]** - YOLOv8 Objekterkennung einrichten
- **[[Video Analysis Tool]]** - Video-Nachbearbeitung und Statistiken
- **[[Performance Tuning]]** - Optimierung für Raspberry Pi
- **[[Advanced Features]]** - Erweiterte Funktionen
- **[[API Reference]]** - Technische Details

### 🔧 Problemlösung
- **[[Troubleshooting]]** - Häufige Probleme und Lösungen
- **[[FAQ]]** - Frequently Asked Questions
- **[[Known Issues]]** - Bekannte Probleme und Workarounds
- **[[Debug Guide]]** - Debugging und Logs

### 📦 Legacy & Migration
- **[[Legacy Systems]]** - � v1.x Remote-Control Scripts (deprecated)
- **[Migration Guide](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/legacy/README.md)** - v1.x → v2.0 Migration

### �🎪 Events & Community
- **[[Event Management]]** - Vorträge und Präsentationen
- **[[Contributing]]** - Zum Projekt beitragen
- **[[Feature Requests]]** - Neue Features vorschlagen
- **[[GitHub Discussions]]** - Community-Diskussionen und Q&A
- **[[YouTube Channel]]** - Video-Tutorials und Beispiele
- **[[Changelog]]** - Versionshistorie
- **🔐 [[Git Automation]]** - Sichere automatisierte Git-Operationen

## ✨ Highlights

### v2.0.0 - Unified Monitor
- ✅ **Single-Process Architecture** - Keine Kamera-Konflikte mehr
- ✅ **Zero SSH Latency** - Läuft direkt auf Raspberry Pi
- ✅ **Traffic Light System** - Real-time Health Monitoring (🟢🟡🔴)
- ✅ **Auto-Shutdown** - Hardware-Schutz bei >75°C
- ✅ **picamera2 Integration** - Native Kamera-Kontrolle
- ✅ **Local AI Detection** - YOLOv8 ohne Netzwerk-Overhead

### Legacy Features (v1.x - weiterhin verfügbar)
- ✅ **Fernsteuerung** über SSH (legacy/)
- ✅ **KI-Objekterkennung** mit YOLOv8
- ✅ **4K Video-Aufnahmen** bis 60fps
- ✅ **Zeitlupe-Modus** mit 120fps
- ✅ **Automatische Dateiorganisation**
- ✅ **YouTube-Integration** mit QR-Codes
- ✅ **Video-Analyse-Tool** - Nachbearbeitung und Statistiken
- ✅ **Event-Management** für Vorträge und Präsentationen

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- **Discussions:** [GitHub Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions)
- **YouTube:** [@vogel-kamera-linux](https://www.youtube.com/@vogel-kamera-linux)

---

💡 **Tipp:** Nutzen Sie die Suchfunktion oben rechts, um schnell Informationen zu finden!