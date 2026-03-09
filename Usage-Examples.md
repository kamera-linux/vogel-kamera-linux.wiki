# 🎥 Usage Examples v2.1.0

Praktische Anwendungsbeispiele für vogel-kamera-linux v2.1.0 Dual-Architecture System.

> ℹ️ **v2.1.0:** Zwei spezialisierte Modi - AUTO-RECORD (KI) vs MANUAL-RECORD (Video only).  
> Wählen Sie den Modus je nach Anforderung.

---

## 🤖 AUTO-RECORD Beispiele (Mit YOLO26n Vogeldetection)

### Einfacher Start
```bash
# Standard 24/7 Vogelbeobachtung
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py
```

### Mit unterschiedlichen Sensitivitäten

#### Empfindlich (mehr False Positives, aber weniger verpasste Vögel)
```bash
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --threshold 0.3 \
    --cooldown 3 \
    --trigger 5
```

#### Balanced (empfohlen)
```bash
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --threshold 0.5 \
    --cooldown 10 \
    --trigger 8
```

#### Selektiv (nur starke Erkennungen)
```bash
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --threshold 0.7 \
    --cooldown 15 \
    --trigger 10
```

### Mit Audio-Aufnahme

#### 24/7 mit Audio für Vogelgesang
```bash
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --enable-audio \
    --threshold 0.5 \
    --cooldown 10

# Output: MP4 mit Video + Audio Track
# Dateiname: /home/pi/Videos/vogel-kamera-linux/auto-record/*_merged.mp4
```

#### Morning Beobachtung (empfindlich + Audio)
```bash
# 6:00-10:00 Uhr, sensibler für mehr Vögel
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --enable-audio \
    --threshold 0.4 \
    --cooldown 5 \
    --trigger 5

# Aktualisiert jeden erkannten Vogel live in Video-Outputs
```

#### Nacht-Monitoring (konservativ)
```bash
# Nachts: weniger False Positives (Insekten/Wind)
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --threshold 0.8 \
    --cooldown 20 \
    --trigger 15

# Nur sehr sichere Erkennungen
```

### Längere Sessions mit Logging
```bash
# Terminal-Ausgabe + Datei-Logging
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
    2>&1 | tee ~/Logs/vogel-kamera-linux/auto-record-$(date +%Y%m%d_%H%M%S).log

# Logdatei: ~/Logs/vogel-kamera-linux/auto-record-20250309_143000.log
```

---

## 📹 MANUAL-RECORD Beispiele (Pure Video ohne KI)

### Quick Test (30 Sekunden HD)
```bash
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py \
    --width 1920 \
    --height 1080 \
    --fps 30 \
    --duration 30
```

### Standard Aufnahme (1 Minute)
```bash
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py \
    --duration 60
```

### Mit Audio
```bash
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py \
    --enable-audio \
    --duration 60

# Output: .mp4 mit Video + Audio Track
```

### Cinema 4K Aufnahme (Lange Session)
```bash
# 4096x2160 @ 25fps, 10 Minuten, mit Audio
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py \
    --width 4096 \
    --height 2160 \
    --fps 25 \
    --duration 600 \
    --enable-audio

# Dateisize: ~2.5GB für 10 Minuten
# Speicherort: /home/pi/Videos/vogel-kamera-linux/manual-record/*.mp4
```

### Low-Bandwidth Streaming Format
```bash
# HD Ready, niedrig-bitrate für Updates
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py \
    --width 1280 \
    --height 720 \
    --fps 24 \
    --quality low \
    --duration 300
```

### Dokumentation-Quality
```bash
# Höchste Qualität für Publishing
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py \
    --width 1920 \
    --height 1080 \
    --fps 60 \
    --quality high \
    --enable-audio \
    --duration 120
```

---

## 💻 Client-PC SSH Remote Control

Vom Client-PC aus über SSH Orchestration:

### Starten
```bash
cd ~/vogel-kamera-linux/unified-monitor-client

# AUTO-RECORD (Standard)
./start-unified-monitoring.sh auto

# MANUAL-RECORD
./start-unified-monitoring.sh manual --duration 300

# Mit Custom Parameter
./start-unified-monitoring.sh auto --threshold 0.6 --cooldown 5
```

### Status prüfen
```bash
./monitor-status.sh

# Ausgabe:
# Monitor Status: RUNNING (PID: 2345)
# CPU: 45.2% | RAM: 6.3% | Temp: 52.1°C
# Videos: 15 aufgezeichnet | Gesamtgröße: 3.2GB
```

### Beobachtungen anschauen (SSH Sync)
```bash
# Videos den letzten 10 Minuten sync
./sync-videos.sh --recent 10

# Lokale Video-Liste
ls -lh ~/Videos/vogel-kamera-sync/*.mp4 | head -5
```

### Beenden
```bash
./stop-unified-monitoring.sh

# Warte auf sauberen Shutdown (max 30s)
```

---

## 🎯 Use-Case Szenarien

### Szenario 1: Langzeit 24/7 Monitoring

**Anforderung:** Kontinuierliche Vogelbeobachtung mit Speicher-Effizienz

```bash
# Auf Raspberry Pi - Systemd Service
sudo systemctl start vogel-kamera-auto.service

# oder manuell mit nohup:
nohup python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --threshold 0.6 \
    --cooldown 10 \
    > ~/Logs/vogel-kamera-linux/auto-24h.log 2>&1 &
```

**Parameter:**
- `threshold 0.6`: Balance zwischen Erkennungen und False Positives
- `cooldown 10`: 10s Pause zwischen Aufnahmen (Speicher sparen)
- `enable-audio`: Ja, für Vogelgesang-Dokumentation

---

### Szenario 2: Dokumentations-Projekt (4K Cinema)

**Anforderung:** Hochwertige 4K Aufnahmen für YouTube/Publikation

```bash
# Beste Qualität, mehrere Sessions
for i in {1..12}; do
  python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py \
    --width 4096 \
    --height 2160 \
    --fps 25 \
    --duration 600 \
    --quality high \
    --enable-audio
  echo "Session $i complete. Warte 5min..."
  sleep 300
done
```

**Ergebnis:** 
- 12×10min = 2 Stunden 4K Video
- Mit Audio-Track für Vogelgesänge
- ~3GB pro Session

---

### Szenario 3: Wissenschaftliche Analyse (AUTO-RECORD)

**Anforderung:** Maximale Detektion für Analyse-Daten

```bash
# Empfindlich, alle Erkennungen erfassen
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --threshold 0.3 \
    --cooldown 3 \
    --trigger 3 \
    --enable-audio \
    2>&1 | tee ~/Logs/vogel-kamera-linux/research-session-$(date +%Y%m%d).log

# Output:
# - Viele Videos (auch kleinere Vögel)
# - Detaillierte Logs mit Erkennungsscores
# - Audio für Gesang-Analyse
```

**Export & Analyse:**
```bash
# Videos auflisten mit Größe
find ~/Videos/vogel-kamera-linux/auto-record -type f -name "*.mp4" \
  -exec ls -lh {} \; | awk '{print $9, $5}'

# Statistiken erstellen
find ~/Videos/vogel-kamera-linux/auto-record -type f -name "*.mp4" | wc -l
du -sh ~/Videos/vogel-kamera-linux/auto-record
```

---

### Szenario 4: Mobile Quick-Test

**Anforderung:** Schnelle Test-Aufnahme für System-Check

```bash
# Einfach nur testen ob System läuft
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py \
    --duration 30 \
    --width 1280 \
    --height 720

# Result: 30-Sekunden Video für Quick-Check
```

---

## 🔧 Bash-Wrapper für Automation

### Einfacher Starter-Script

Datei: `~/start-bird-camera.sh`
```bash
#!/bin/bash

MODE=${1:-auto}
DURATION=${2:-0}  # 0 = infinite

case $MODE in
  auto)
    python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
      --threshold 0.5 --cooldown 10 --enable-audio
    ;;
  manual)
    if [ "$DURATION" -gt 0 ]; then
      python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py \
        --duration $DURATION --enable-audio
    else
      python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py --enable-audio
    fi
    ;;
  *)
    echo "Usage: $0 {auto|manual} [duration_seconds]"
    ;;
esac
```

Usage:
```bash
chmod +x ~/start-bird-camera.sh

# AUTO-RECORD starten
~/start-bird-camera.sh auto

# MANUAL-RECORD für 5 Minuten
~/start-bird-camera.sh manual 300
```

---

## 📊 Monitoring & Logfile-Analyse

### Live-Monitoring
```bash
# Log-Datei live anschauen
tail -f ~/Logs/vogel-kamera-linux/monitor.log

# Mit Highlighting der Erkennungen
tail -f ~/Logs/vogel-kamera-linux/monitor.log | grep --color=auto "DETECTION"
```

### Statistiken erstellen
```bash
# Anzahl Erkennungen pro Stunde
grep "DETECTION" ~/Logs/vogel-kamera-linux/monitor.log | \
  awk '{print $1 " " substr($2,1,2)}' | \
  sort | uniq -c

# Durchschnittliche Confidence der Erkennungen
grep "DETECTION" ~/Logs/vogel-kamera-linux/monitor.log | \
  grep -oP 'confidence: \K[0-9.]+' | \
  awk '{sum+=$1; n++} END {print "Average confidence:", sum/n}'
```

---

## 🆘 Troubleshooting & Debug

### Trockentest (Keine Aufnahme)
```bash
# Simuliert Erkennung ohne zu speichern
YOLO_DRY_RUN=1 python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py \
  --threshold 0.5 --duration 30
```

### Verbose Logging
```bash
# Detaillierte Debug-Ausgaben
DEBUG=1 python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py --enable-audio
```

### Nur Audio Test
```bash
# Testet Audio-Recording separat
arecord -f CD -r 44100 -d 10 ~/test-audio.wav
ffplay ~/test-audio.wav
```

---

**📖 Mehr Infos:** → [[Configuration]] für detaillierte Parameterinformationen  
**📖 Mehr Infos:** → [[Recording Modes]] für AUTO vs MANUAL Vergleich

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