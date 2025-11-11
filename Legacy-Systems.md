# 📦 Legacy Systems

> **v1.x Remote-Control Architecture** | Deprecated since v2.0.0

Diese Seite dokumentiert die alten Remote-Control-Scripts aus v1.x, die ab v2.0.0 als **DEPRECATED** markiert sind. Sie funktionieren weiterhin, werden aber nicht mehr aktiv weiterentwickelt und werden in v3.0.0 vollständig entfernt.

## ⚠️ Deprecation Notice

**Status:** LEGACY / DEPRECATED  
**Location:** `legacy/` Verzeichnis  
**Support:** Maintenance-Only (Bug-Fixes, keine neuen Features)  
**Removal:** Geplant für v3.0.0 (Q3 2026)

### Warum deprecated?

Die v1.x Remote-Control-Architektur hatte mehrere Probleme:
- **SSH-Overhead:** 200-500ms Latenz für jede Operation
- **Kamera-Konflikte:** Mehrere Prozesse konkurrieren um Kamera-Zugriff
- **Komplexe Konfiguration:** .env-Dateien, SSH-Keys, multiple Configs
- **Netzwerk-Abhängigkeit:** Funktioniert nicht ohne stabile SSH-Verbindung
- **Hohe CPU-Last:** TCP-Streaming erfordert 60-80% CPU

**Lösung:** [[Unified Monitor]] - Single-Process-Architecture ohne diese Probleme

## 🗂️ Archivierte Systeme

### 1. python-skripte/ → legacy/

**Remote-Control Python Scripts:**

| Script | Funktion | v2.0 Equivalent |
|--------|----------|-----------------|
| `ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py` | Haupt-Aufnahme-Script mit AI | `unified-camera-monitor.py` |
| `ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py` | Zeitlupen-Aufnahmen | `unified-camera-monitor.py --slowmo` |
| `ai-had-audio-remote-param-vogel-libcamera-single.py` | Audio+Video Aufnahmen | (geplant für v2.1) |
| `config.py` | .env-basierte Konfiguration | CLI-Parameter |

**Migration:**
```bash
# Alt (v1.x)
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 1920 --height 1080 --ai-modul on

# Neu (v2.0)
python3 raspberry-pi-scripts/unified-camera-monitor.py \
    --recording-duration 300 --recording-width 1920 --recording-height 1080
```

### 2. kamera-auto-trigger/ → legacy/kamera-auto-trigger/

**TCP-basiertes Auto-Trigger-System:**

- `ai-had-kamera-auto-trigger.py` - Client-seitiger Trigger-Processor
- `stream_processor.py` - TCP-Stream-Verarbeitung über Port 8888
- `start-vogel-beobachtung.sh` - Haupt-Entry-Point (v1.x)
- `run-auto-trigger.sh` - Auto-Trigger starten
- `setup-firewall-*.sh` - Firewall-Konfiguration für TCP-Stream

**Warum obsolet?**
- TCP-Stream (Port 8888) nicht mehr benötigt
- Unified Monitor macht lokale AI-Inference
- Kein Netzwerk-Overhead mehr

**Migration:**
```bash
# Alt (v1.x)
./kamera-auto-trigger/start-vogel-beobachtung.sh

# Neu (v2.0) - Direkt auf Raspberry Pi
python3 raspberry-pi-scripts/unified-camera-monitor.py

# Neu (v2.0) - Remote vom Client-PC
./start-unified-monitoring.sh
```

### 3. network-tools/ → legacy/network-tools/

**TCP-Stream-Diagnostik-Tools:**

- `test-network-quality.py` - Netzwerk-Qualitäts-Test für TCP-Stream

**Warum obsolet?**
- Unified Monitor benötigt kein TCP-Streaming mehr
- Diagnostik nicht mehr relevant für v2.0 Core-System

**Alternative:**
```bash
# SSH-Verbindung testen (für Remote-Wrapper)
ssh -i ~/.ssh/id_rsa user@raspberry-pi 'echo OK'

# System-Status auf Raspberry Pi prüfen
ssh -i ~/.ssh/id_rsa user@raspberry-pi 'vcgencmd measure_temp && uptime'
```

### 4. raspberry-pi-scripts/ (Stream-Scripts)

**Legacy-Stream-Scripts → legacy/raspberry-pi-scripts/:**

- `start-preview-stream.sh` - Basis-Preview-Stream
- `start-preview-stream-v2.sh` - Verbesserte Version
- `start-preview-stream-watchdog.sh` - Auto-Restart bei Crash
- `start-tcp-preview-stream.sh` - TCP-Stream auf Port 8888
- `start-tcp-preview-watchdog.sh` - TCP-Stream mit Watchdog
- `start-rtsp-stream.sh` - RTSP-Stream für MediaMTX
- `audio-monitor.sh` - Audio-Monitoring

**Warum obsolet?**
- Unified Monitor hat integrierten Preview
- Keine separaten Stream-Prozesse mehr nötig
- Kamera-Zugriff ist exklusiv für unified-camera-monitor.py

## 📊 Parameter-Mapping (v1.x → v2.0)

### CLI-Parameter

| v1.x Parameter | v2.0 Parameter | Hinweise |
|----------------|----------------|----------|
| `.env` RPI_HOSTNAME | - | Nicht benötigt (läuft lokal) |
| `.env` RPI_USERNAME | - | Nicht benötigt (läuft lokal) |
| `.env` SSH_KEY_PATH | - | Nur für Remote-Wrapper |
| `--duration MINUTES` | `--recording-duration SECONDS` | **Einheit geändert!** |
| `--width` | `--recording-width` | Präfix hinzugefügt |
| `--height` | `--recording-height` | Präfix hinzugefügt |
| `--fps` | `--recording-fps` | Präfix hinzugefügt |
| `--ai-modul on/off` | - | Immer aktiv in v2.0 |
| `--cam 0/1` | `--camera 0/1` | Umbenannt |
| - | `--slowmo` | **Neu:** Zeitlupen-Preset |
| - | `--threshold 0.3` | **Neu:** AI-Schwelle |
| - | `--cooldown 15` | **Neu:** Aufnahme-Pause |
| - | `--preview-fps 6` | **Neu:** Preview-Rate |

### Konfigurationsdateien

| v1.x | v2.0 | Migration |
|------|------|-----------|
| `.env` | CLI-Parameter | Alle Settings als Parameter übergeben |
| `config.py` | argparse | Integriert in unified-camera-monitor.py |
| `mediamtx.yml` | - | Nicht mehr benötigt (kein RTSP-Stream) |

## 🔄 Migration-Guide

### Vollständige Migration (EMPFOHLEN)

**Schritt 1: Repository aktualisieren**
```bash
cd ~/vogel-kamera-linux
git fetch origin
git checkout main
git pull origin main
```

**Schritt 2: Setup-Script ausführen**
```bash
bash raspberry-pi-scripts/setup-unified-monitor.sh
```

**Schritt 3: Altes System stoppen**
```bash
# TCP-Stream stoppen (falls aktiv)
pkill -f "start-tcp-preview"
pkill -f "mediamtx"

# Auto-Trigger stoppen (falls aktiv)
pkill -f "ai-had-kamera-auto-trigger"
```

**Schritt 4: Neues System starten**
```bash
# Standard-Modus
python3 raspberry-pi-scripts/unified-camera-monitor.py

# Zeitlupen-Modus (wie v1.x --duration 5)
python3 raspberry-pi-scripts/unified-camera-monitor.py --slowmo
```

### Temporäre Weiternutzung (NICHT EMPFOHLEN)

Wenn Sie vorübergehend Legacy-Scripts nutzen müssen:

```bash
# Legacy-Scripts funktionieren weiterhin
python legacy/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 1920 --height 1080 --ai-modul on
```

**Wichtig:**
- ⚠️ Keine neuen Features mehr
- ⚠️ Nur Bug-Fixes
- ⚠️ Removal in v3.0.0 (Q3 2026)

### Parallel-Betrieb

**NICHT möglich!** v1.x und v2.0 konkurrieren um Kamera-Zugriff.

```bash
# ❌ FALSCH - Führt zu Konflikten
python legacy/ai-had-kamera-*.py &
python3 raspberry-pi-scripts/unified-camera-monitor.py &

# ✅ RICHTIG - Nur eins zur Zeit
python3 raspberry-pi-scripts/unified-camera-monitor.py
```

## 🗓️ Timeline

### v2.0.0 (11.11.2025) - Current
- ✅ Legacy-Scripts nach `legacy/` verschoben
- ✅ Unified Monitor als Haupt-System
- ✅ Legacy-Scripts funktionieren weiterhin
- ✅ Migration-Guide bereitgestellt

### v2.1.0 (Q1 2026) - Planned
- 🔜 Deprecation-Warnings für Legacy-Nutzung
- 🔜 Migration-Tool für automatische Konvertierung
- 🔜 Legacy-Scripts bleiben funktional

### v2.2.0 (Q2 2026) - Planned
- 🔜 Verstärkte Deprecation-Warnings
- 🔜 Legacy-Scripts weiterhin verfügbar
- 🔜 Letzte Version mit Legacy-Support

### v3.0.0 (Q3 2026) - Breaking
- ⚠️ **Vollständige Entfernung** von `legacy/` Verzeichnis
- ⚠️ Legacy-Scripts funktionieren NICHT mehr
- ⚠️ Migration zwingend erforderlich

## 📚 Legacy-Dokumentation

Archivierte Dokumentation für v1.x-Systeme:

- **[docs/legacy/AUTO-TRIGGER-PERFORMANCE-OPTIMIZATION.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/legacy/AUTO-TRIGGER-PERFORMANCE-OPTIMIZATION.md)** - Auto-Trigger Optimierung
- **[docs/legacy/AUTO-TRIGGER-STREAM-RESTART.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/legacy/AUTO-TRIGGER-STREAM-RESTART.md)** - Stream-Restart-Control
- **[docs/legacy/FIX-API-KEY-ZUGRIFF.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/legacy/FIX-API-KEY-ZUGRIFF.md)** - API-Key-Probleme
- **[docs/legacy/INSTALLATION-TRIXIE.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/legacy/INSTALLATION-TRIXIE.md)** - Trixie-spezifische Installation (v1.x)
- **[docs/legacy/SYSTEM-READY.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/legacy/SYSTEM-READY.md)** - System-Bereitschaft v1.x

## 🆘 Support

### Wo bekomme ich Hilfe?

**Für v2.0 (Unified Monitor):**
- [[Unified Monitor]] - Vollständige Dokumentation
- [[Troubleshooting]] - Problemlösungen
- [GitHub Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions) - Community-Support

**Für v1.x (Legacy):**
- [legacy/README.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/legacy/README.md) - Migration-Guide
- [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues) - Bug-Reports (nur kritische Bugs)
- Hinweis: Keine neuen Features mehr für v1.x

### Häufige Fragen

**Q: Kann ich v1.x und v2.0 parallel nutzen?**  
A: Nein, beide konkurrieren um Kamera-Zugriff. Nur eins zur Zeit.

**Q: Wie lange werden Legacy-Scripts noch funktionieren?**  
A: Bis v3.0.0 (Q3 2026). Danach vollständige Entfernung.

**Q: Bekomme ich Updates für Legacy-Scripts?**  
A: Nur kritische Bug-Fixes, keine neuen Features.

**Q: Ist Migration schwierig?**  
A: Nein, Setup-Script automatisiert meiste Schritte. Siehe [[Unified Monitor]].

**Q: Was passiert mit meinen alten Videos?**  
A: Bleiben erhalten. Unified Monitor nutzt gleiches Verzeichnis.

**Q: Kann ich .env-Dateien weiter nutzen?**  
A: Unified Monitor nutzt CLI-Parameter. .env-Dateien werden ignoriert.

## 🔗 Weiterführende Links

- **[[Unified Monitor]]** - Neues Haupt-System (v2.0+)
- **[[Installation Guide]]** - v2.0 Setup-Anleitung
- **[[Configuration]]** - v2.0 Konfiguration
- **[Migration Guide](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/legacy/README.md)** - Vollständige Migration-Dokumentation
- **[Release Notes v2.0.0](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/releases/RELEASE_NOTES_v2.0.0.md)** - Breaking Changes Details

---

**Letzte Aktualisierung:** 11.11.2025 | **Legacy-Status:** DEPRECATED
