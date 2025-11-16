# 🎥 Usage Examples

Praktische Anwendungsbeispiele für Vogel-Kamera-Linux.

> **📌 v2.0.1+:** Unified Monitoring System (v2.0+) Beispiele am Anfang.  
> Legacy-Skripte (v1.x) weiter unten.

---

## 🚀 Unified Monitor Beispiele (v2.0+)

### Basis-Modi Schnellstart

#### 📹 Normal-Modus (1080p @ 30fps)
```bash
cd auto-start-kamera
./start-unified-monitoring.sh normal
```

#### 🎬 Zeitlupe (120fps, 5 FPS-Varianten)
```bash
./start-unified-monitoring.sh slowmo
```

#### 🎥 Cinema 4K (4096x2160 @ 25fps)
```bash
./start-unified-monitoring.sh 4k
```

#### 🎤 AI-HAD mit Audio
```bash
./start-unified-monitoring.sh ai-had
```

### Parameter-Kombinationen

#### Hoher Threshold für weniger False-Positives
```bash
# Nur sehr sichere Erkennungen
./start-unified-monitoring.sh slowmo --threshold 0.8
```

#### Kürzerer Cooldown für mehr Aufnahmen
```bash
# 5 Sekunden Pause zwischen Aufnahmen
./start-unified-monitoring.sh normal --threshold 0.6 --cooldown 5
```

#### Schnellerer Trigger für reaktive Aufnahmen
```bash
# 0.3s Trigger statt 1.0s
./start-unified-monitoring.sh slowmo --trigger 0.3 --cooldown 10
```

#### AI-HAD mit niedriger Audio-Schwelle
```bash
# Empfindlichere Audio-Erkennung
./start-unified-monitoring.sh ai-had --audio-threshold 0.2 --threshold 0.5
```

### Komplexe Szenarien

#### Morgendliche High-Quality Zeitlupe
```bash
# 6:00 - 10:00 Uhr, hohe Qualität, sensibler
./start-unified-monitoring.sh slowmo \
    --threshold 0.4 \
    --cooldown 20 \
    --trigger 1.0
```

#### Cinema 4K für Presentations
```bash
# Maximale Qualität, konservative Erkennung
./start-unified-monitoring.sh 4k \
    --threshold 0.7 \
    --cooldown 30 \
    --trigger 0.5
```

#### Aggressive Erkennung für Forschung
```bash
# Viele Aufnahmen, niedrige Schwelle
./start-unified-monitoring.sh normal \
    --threshold 0.3 \
    --cooldown 5 \
    --trigger 0.5
```

### Remote Control Beispiele

#### Monitor starten
```bash
./remote-unified-control.sh --start slowmo
```

#### Monitor stoppen
```bash
./remote-unified-control.sh --stop
```

#### Status abfragen
```bash
./remote-unified-control.sh --status
```

#### Logs anzeigen
```bash
# Letzte 100 Zeilen
./remote-unified-control.sh --logs 100

# Live-Logs folgen
./remote-unified-control.sh --follow-logs
```

#### Neustart mit anderem Modus
```bash
./remote-unified-control.sh --restart 4k
```

---

## 🔧 Legacy Skripte Beispiele (v1.x)

### Basis-Videoaufnahme (5 Minuten, HD)
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 \
    --width 1920 \
    --height 1080
```

### Audio-Aufnahme (10 Minuten)
```bash
python python-skripte/ai-had-audio-remote-param-vogel-libcamera-single.py \
    --duration 10
```

### Zeitlupe-Aufnahme (2 Minuten, 120fps)
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 2 \
    --fps 120
```

## 📊 Parameter-Kombinationen

### 🏆 Beste Qualität (4K, H.265)
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 \
    --width 4096 \
    --height 2160 \
    --codec h265 \
    --fps 30 \
    --autofocus_mode continuous
```

### ⚡ Schnelle Aufnahme (HD, H.264)
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 \
    --width 1920 \
    --height 1080 \
    --codec h264 \
    --fps 15
```

### 🔍 Nahaufnahmen (Makro-Fokus)
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 3 \
    --width 2560 \
    --height 1440 \
    --autofocus_range macro \
    --fps 24
```

## 🎯 Spezielle Anwendungsfälle

### Morgendliche Vogelbeobachtung (6-8 Uhr)
```bash
# Längere Aufnahme mit mittlerer Qualität
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 120 \
    --width 2560 \
    --height 1440 \
    --fps 20 \
    --codec h264
```

### Schnelle Bewegungen erfassen (Zeitlupe)
```bash
# Kurze Zeitlupe-Sequenzen
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 1 \
    --width 1920 \
    --height 1080 \
    --fps 120
```

### Nachtaufnahmen (HDR)
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 30 \
    --width 1920 \
    --height 1080 \
    --hdr auto \
    --fps 10
```

## 🎬 Automatisierte Aufnahmen

### Cron-Job für regelmäßige Aufnahmen
```bash
# Crontab bearbeiten
crontab -e

# Alle 30 Minuten 5-Minuten-Video
*/30 * * * * cd /path/to/vogel-kamera-linux && python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 5 --width 1920 --height 1080

# Täglich um 6:00 Uhr 2-Stunden-Aufnahme
0 6 * * * cd /path/to/vogel-kamera-linux && python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 120 --width 2560 --height 1440
```

### Batch-Aufnahmen-Skript
```bash
#!/bin/bash
# batch_recording.sh

SCRIPT_DIR="/path/to/vogel-kamera-linux/python-skripte"
DATE=$(date +%Y%m%d_%H%M%S)

echo "[$DATE] Starte Batch-Aufnahmen..."

# Kurze HD-Aufnahme
python "$SCRIPT_DIR/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py" \
    --duration 3 --width 1920 --height 1080

# Audio-Aufnahme parallel
python "$SCRIPT_DIR/ai-had-audio-remote-param-vogel-libcamera-single.py" \
    --duration 3 &

# Zeitlupe-Aufnahme
python "$SCRIPT_DIR/ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py" \
    --duration 1 --fps 120

wait
echo "[$DATE] Batch-Aufnahmen abgeschlossen."
```

## 📋 Parameter-Referenz

### Basis-Parameter

| Parameter | Beschreibung | Werte | Standard |
|-----------|--------------|-------|----------|
| `--duration` | Aufnahmedauer in Minuten | 1-∞ | **erforderlich** |
| `--width` | Video-Breite | 640-4096 | 4096 |
| `--height` | Video-Höhe | 480-2160 | 2160 |
| `--fps` | Bildrate | 1-60 | 15 |
| `--codec` | Video-Codec | h264, h265 | h264 |

### Erweiterte Parameter

| Parameter | Beschreibung | Werte | Standard |
|-----------|--------------|-------|----------|
| `--autofocus_mode` | Autofokus-Modus | continuous, manual | continuous |
| `--autofocus_range` | Autofokus-Bereich | macro, full | macro |
| `--hdr` | HDR-Modus | auto, off | off |
| `--rotation` | Bildrotation | 0, 90, 180, 270 | 180 |
| `--cam` | Kamera-ID | 0, 1 | 1 |
| `--roi` | Region of Interest | x,y,w,h | - |

## 🎨 Kreative Aufnahme-Ideen

### Timelapse-Simulation
```bash
# Alle 5 Minuten eine 10-Sekunden-Aufnahme
for i in {1..12}; do
    python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
        --duration 0.17 \  # ~10 Sekunden
        --width 1920 \
        --height 1080 \
        --fps 30
    sleep 300  # 5 Minuten warten
done
```

### Multi-Auflösungs-Aufnahme
```bash
# HD-Version
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 1920 --height 1080

# 4K-Version
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 4096 --height 2160
```

### Fokus-Stacking
```bash
# Nahbereich
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 2 --autofocus_range macro

# Fernbereich  
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 2 --autofocus_range full
```

## 📊 Leistungsoptimierung

### Raspberry Pi 4
```bash
# Optimiert für Pi 4
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 \
    --width 1920 \
    --height 1080 \
    --fps 15 \
    --codec h264
```

### Raspberry Pi 5
```bash
# Voll ausgenutzt für Pi 5
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 15 \
    --width 4096 \
    --height 2160 \
    --fps 30 \
    --codec h265
```

## 🔍 Monitoring und Logs

### Aufnahme mit Logging
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 \
    --width 1920 \
    --height 1080 \
    2>&1 | tee "recording_$(date +%Y%m%d_%H%M%S).log"
```

### Status überwachen
```bash
# Laufende Python-Prozesse anzeigen
ps aux | grep ai-had

# Netzwerk-Verbindungen prüfen
netstat -an | grep :22
```

## 📚 Weiterführende Links

- **[[Command Reference]]** - Vollständige Parameter-Liste
- **[[Recording Modes]]** - Detaillierte Aufnahme-Modi
- **[[Performance Tuning]]** - Optimierung und Tuning
- **[[Troubleshooting]]** - Problemlösungen

---

💡 **Tipp:** Testen Sie zuerst mit kurzen Aufnahmen (1-2 Minuten), bevor Sie längere Sessions starten!