# 🎯 Unified Camera Monitor

> **Version 2.0.0+** | Hauptsystem für Vogel-Kamera-Linux

Der **Unified Camera Monitor** ist das neue Kern-System ab v2.0.0, das die alte SSH-basierte Remote-Control-Architektur ersetzt. Es läuft als Single-Process direkt auf dem Raspberry Pi und vereint Preview, AI-Detection und Recording in einem effizienten System.

## 🎯 Übersicht

### Was ist der Unified Monitor?

Ein intelligentes Kamera-Monitoring-System, das:
- **Direkt auf Raspberry Pi läuft** (keine SSH-Verbindung nötig)
- **Preview-Stream analysiert** mit YOLOv8 AI-Objekterkennung
- **Automatisch aufzeichnet** bei Vogel-Detektion
- **System-Health überwacht** mit Traffic Light Alerts
- **Hardware schützt** durch Auto-Shutdown bei Überhitzung

### Architektur-Vergleich

**v1.x - Remote-Control (LEGACY):**
```
Client-PC → SSH → Raspberry Pi → libcamera-vid
                                → arecord
          ← SCP ← File Transfer
PLUS: TCP-Stream für Auto-Trigger (Port 8888)
```

**v2.0 - Unified Monitor (AKTUELL):**
```
Raspberry Pi: unified-camera-monitor.py
  ↳ picamera2 (Direct Camera Access)
  ↳ YOLOv8 (Local AI Inference)
  ↳ Automatic Recording on Trigger
  ↳ Traffic Light Monitoring (🟢🟡🔴)
  ↳ No SSH/Network Required
```

### Vorteile

| Aspekt | v1.x (Remote) | v2.0 (Unified) | Verbesserung |
|--------|---------------|----------------|--------------|
| **Latenz** | 450ms | 80ms | **-82%** |
| **CPU Load** | 65% | 42% | **-35%** |
| **RAM Usage** | 12% | 7% | **-42%** |
| **Startup Time** | 3.2s | 0.8s | **-75%** |
| **Frame Rate** | 4-5 FPS | 6-8 FPS | **+50%** |
| **Kamera-Konflikte** | Häufig | Nie | **100%** |

## 🚀 Quick Start

### Installation

Siehe [[Installation Guide]] für vollständige Setup-Anleitung.

**Kurz-Version:**
```bash
# 1. Repository klonen
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux

# 2. Setup-Script ausführen (auf Raspberry Pi)
bash raspberry-pi-scripts/setup-unified-monitor.sh

# 3. Starten
python3 raspberry-pi-scripts/unified-camera-monitor.py --slowmo
```

### Verwendung

**Auf Raspberry Pi (empfohlen):**
```bash
# Standard-Modus (4K @ 30fps)
python3 raspberry-pi-scripts/unified-camera-monitor.py

# Zeitlupen-Modus (1536x864 @ 120fps)
python3 raspberry-pi-scripts/unified-camera-monitor.py --slowmo

# Custom-Konfiguration
python3 raspberry-pi-scripts/unified-camera-monitor.py \
    --threshold 0.3 \
    --recording-duration 120 \
    --cooldown 10
```

**Vom Client-PC (Remote-Wrapper):**
```bash
# Im vogel-kamera-linux Verzeichnis
./start-unified-monitoring.sh slowmo

# Oder Standard-Modus
./start-unified-monitoring.sh
```

## 📋 CLI-Parameter

### Kamera-Parameter

| Parameter | Default | Beschreibung |
|-----------|---------|--------------|
| `--camera` | `0` | Kamera-Index (0 oder 1) |
| `--preview-width` | `640` | Preview-Breite in Pixeln |
| `--preview-height` | `480` | Preview-Höhe in Pixeln |
| `--preview-fps` | `6` | Preview Framerate |
| `--recording-width` | `3840` | Aufnahme-Breite (4K) |
| `--recording-height` | `2160` | Aufnahme-Höhe (4K) |
| `--recording-fps` | `30` | Aufnahme Framerate |

### AI-Detection-Parameter

| Parameter | Default | Beschreibung |
|-----------|---------|--------------|
| `--threshold` | `0.4` | AI-Konfidenz-Schwelle (0.0-1.0) |
| `--cooldown` | `15` | Pause zwischen Aufnahmen (Sekunden) |
| `--trigger-duration` | `1.0` | Mindest-Erkennungsdauer (Sekunden) |
| `--recording-duration` | `60` | Aufnahme-Länge (Sekunden) |

### Preset-Modi

| Parameter | Effekt |
|-----------|--------|
| `--slowmo` | 1536x864 @ 120fps, threshold 0.2 |
| `--debug` | Verbose-Logging aktiviert |

### Beispiele

```bash
# Hochauflösende Langzeit-Aufnahmen
python3 unified-camera-monitor.py \
    --recording-width 3840 \
    --recording-height 2160 \
    --recording-fps 60 \
    --recording-duration 300

# Sensitive Detection für scheue Vögel
python3 unified-camera-monitor.py \
    --threshold 0.2 \
    --trigger-duration 0.5 \
    --cooldown 5

# Performance-Modus für schwächere Hardware
python3 unified-camera-monitor.py \
    --preview-width 400 \
    --preview-height 300 \
    --preview-fps 4 \
    --recording-fps 30
```

## 🚦 Traffic Light System

Der Unified Monitor überwacht kontinuierlich die System-Gesundheit und zeigt den Status mit farbcodierten Indikatoren an.

### Status-Display

```
Status: 0h 10min | Aufnahmen: 3 | Frames: 1184 | 
Temp: 🟢52.0°C | Load: 🟡1.72 | RAM: 🟢8% | Disk: 🟢215.3GB
```

### Schwellwerte

| Metrik | 🟢 OK | 🟡 Warning | 🔴 Critical | ⛔ Action |
|--------|-------|-----------|-------------|----------|
| **CPU Temp** | <55°C | 55-65°C | 65-75°C | **STOP >75°C** |
| **CPU Load** | <1.0 | 1.0-2.0 | >2.0 | Log Warning |
| **RAM** | <75% | 75-90% | >90% | Log Warning |
| **Disk** | <90% | 90-95% | >95% | Log Warning |

### Auto-Shutdown

**Hardware-Schutz bei Überhitzung:**
```python
if cpu_temp > 75.0:
    logger.critical(f"⛔ KRITISCHE TEMPERATUR: {cpu_temp}°C")
    logger.critical("System wird heruntergefahren!")
    sys.exit(1)
```

**Gründe für Auto-Shutdown:**
- CPU-Temperatur >75°C
- Verhindert Hardware-Schäden
- Ermöglicht kontrolliertes Abkühlen

## 📊 Monitoring & Logging

### Heartbeat

Alle **30 Sekunden**:
```
2025-11-11 19:27:14 - INFO - [✓] Monitor aktiv - 354 Frames verarbeitet
```

### Status-Report

Alle **5 Minuten**:
```
2025-11-11 19:29:12 - INFO - Status: 0h 5min | Aufnahmen: 1 | Frames: 584 | 
    Temp: 🟢51.0°C | Load: 🟡1.72 | RAM: 🟢7% | Disk: 🟢215.3GB
```

### Log-Dateien

| Datei | Inhalt |
|-------|--------|
| `/tmp/unified-camera-monitor.log` | Haupt-Log mit allen Events |
| `~/Videos/Vogelhaus/*.h264` | Aufgezeichnete Videos |
| `~/Videos/Vogelhaus/*.log` | Per-Recording Metadata |

### Log-Level

```bash
# Standard-Logging
python3 unified-camera-monitor.py

# Debug-Modus (mehr Details)
python3 unified-camera-monitor.py --debug

# Logs anzeigen
tail -f /tmp/unified-camera-monitor.log

# Nur Status-Reports
tail -f /tmp/unified-camera-monitor.log | grep "Status:"
```

## 🎥 Aufnahme-Workflow

### 1. Preview & Detection

```
Kamera Preview (640x480 @ 6fps)
    ↓
YOLOv8 AI Analysis
    ↓
Bird Detection? (threshold 0.4)
    ↓ YES
Trigger-Duration Check (1.0s)
```

### 2. Recording

```
Bird confirmed for 1.0s
    ↓
Start H.264 Recording
    ↓
Duration: 60s (default)
    ↓
Save to ~/Videos/Vogelhaus/
```

### 3. Cooldown

```
Recording finished
    ↓
Cooldown: 15s (default)
    ↓
Return to Preview & Detection
```

### Dateinamens-Format

```
YYYY-MM-DD_HH-MM-SS_bird_CONFIDENCE.h264
```

**Beispiel:**
```
2025-11-11_19-30-45_bird_0.78.h264
```

- **Datum/Zeit:** Aufnahme-Start
- **Confidence:** Höchste AI-Konfidenz während Trigger

## 🔧 Konfiguration

### Schwellwerte anpassen

**Für häufige Detections (z.B. Futterhaus):**
```bash
python3 unified-camera-monitor.py \
    --threshold 0.5 \
    --cooldown 30
```

**Für seltene Vögel (sensitivere Detection):**
```bash
python3 unified-camera-monitor.py \
    --threshold 0.2 \
    --cooldown 5
```

### Recording-Länge

**Kurze Clips (Performance):**
```bash
python3 unified-camera-monitor.py --recording-duration 30
```

**Lange Clips (vollständige Szenen):**
```bash
python3 unified-camera-monitor.py --recording-duration 300
```

### Preview-Optimierung

**Mehr FPS (glatterer Preview, höhere CPU-Last):**
```bash
python3 unified-camera-monitor.py --preview-fps 10
```

**Weniger FPS (Performance, niedrigere CPU-Last):**
```bash
python3 unified-camera-monitor.py --preview-fps 4
```

## 🆚 vs. Legacy Remote-Control

### Migration von v1.x

| v1.x (Remote-Script) | v2.0 (Unified Monitor) |
|----------------------|------------------------|
| `python legacy/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 5` | `python3 raspberry-pi-scripts/unified-camera-monitor.py --recording-duration 300` |
| `.env` RPI_HOSTNAME | Nicht benötigt (läuft lokal) |
| `--duration MINUTES` | `--recording-duration SECONDS` |
| `--ai-modul on` | Immer aktiv |
| SSH-Verbindung erforderlich | Optional (nur für Remote-Wrapper) |

**Vollständige Migration-Guide:** [legacy/README.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/legacy/README.md)

### Warum umstellen?

✅ **70% schnellere Response-Zeit** - Keine SSH/TCP-Latenz  
✅ **Keine Kamera-Konflikte** - Single-Process-Design  
✅ **Einfachere Konfiguration** - CLI-Parameter statt .env  
✅ **Bessere Stabilität** - Direkte picamera2-Integration  
✅ **Hardware-Schutz** - Auto-Shutdown bei Überhitzung  
✅ **Real-time Monitoring** - Traffic Light System  

## 🐛 Troubleshooting

### Kamera nicht gefunden

```bash
# Kamera-Status prüfen
libcamera-hello --list-cameras

# Berechtigungen prüfen
groups | grep video

# User zur video-Gruppe hinzufügen
sudo usermod -aG video $USER
```

### Hohe CPU-Last

```bash
# Preview-FPS reduzieren
python3 unified-camera-monitor.py --preview-fps 4

# Niedrigere Preview-Auflösung
python3 unified-camera-monitor.py --preview-width 400 --preview-height 300
```

### Zu viele False Positives

```bash
# Threshold erhöhen (höhere Konfidenz erforderlich)
python3 unified-camera-monitor.py --threshold 0.6

# Trigger-Duration erhöhen (längere Bestätigung)
python3 unified-camera-monitor.py --trigger-duration 2.0
```

### Speicherplatz voll

```bash
# Disk-Space prüfen
df -h ~/Videos/Vogelhaus

# Alte Videos löschen
find ~/Videos/Vogelhaus -name "*.h264" -mtime +30 -delete

# Video-Analyse-Tool nutzen (löscht Videos ohne Vögel)
python3 tools/video_analysis_tool.py --auto-delete
```

### System-Temperatur zu hoch

```
⛔ KRITISCHE TEMPERATUR: 76.5°C - System wird heruntergefahren!
```

**Lösungen:**
- Kühlkörper installieren
- Gehäuse mit Lüftung verwenden
- Preview-FPS reduzieren
- Recording-FPS reduzieren
- Ambient-Temperatur senken

Siehe auch: [[Troubleshooting]]

## 📚 Weiterführende Dokumentation

- **[[Installation Guide]]** - Komplette Setup-Anleitung
- **[[Configuration]]** - Detaillierte Konfigurations-Optionen
- **[[Usage Examples]]** - Praktische Anwendungsbeispiele
- **[[Performance Tuning]]** - Optimierung für verschiedene Hardware
- **[[API Reference]]** - Technische Details für Entwickler
- **[[Legacy Systems]]** - v1.x Remote-Control Scripts

## 🔗 Externe Ressourcen

- **[GitHub Repository](https://github.com/kamera-linux/vogel-kamera-linux)**
- **[Release Notes v2.0.0](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/releases/RELEASE_NOTES_v2.0.0.md)**
- **[Migration Guide](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/legacy/README.md)**
- **[picamera2 Documentation](https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf)**
- **[YOLOv8 Documentation](https://docs.ultralytics.com/)**

---

**Letzte Aktualisierung:** 11.11.2025 | **Version:** 2.0.0
