# ⚠️ Known Issues

Bekannte Probleme und Workarounds für das Vogel-Kamera-Linux System.

## 🎯 Übersicht

Diese Seite dokumentiert:
- 🐛 **Aktuelle bekannte Probleme**
- 🔧 **Temporäre Workarounds**
- 📊 **Status der Behebung**
- 🔄 **Geplante Fixes**

> 📌 **Version-spezifische Issues:**  
> - **v1.3.0 (Trixie):** Siehe [Trixie-spezifische Issues](#trixie-v130)  
> - **v1.2.x (Bookworm):** Siehe [Legacy Issues](#legacy-v12x)

## 🔴 Kritische Issues (v1.3.0 Trixie)

### ❌ Issue #T001: Hailo AI HAT nicht funktional auf Trixie
**Status:** 🔴 Offen | **Priorität:** Mittel | **Betrifft:** v1.3.0 (Trixie)

**Problem:**
```
Hailo AI HAT funktioniert nicht auf Raspberry Pi OS Trixie.
DKMS-Treiber für Trixie noch nicht verfügbar.
```

**Betroffene Komponenten:**
- Hailo-8L AI HAT
- Hardware-beschleunigte AI-Inferenz
- Nur Trixie betroffen (Bookworm funktioniert)

**Workaround:**
```bash
# CPU-basiertes YOLO verwenden (funktioniert einwandfrei)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 \
    --ai-modul on \
    --ai-model yolov8
```

**Impact:** Mittel - CPU-Inferenz funktioniert als Alternative

**Status:** Warte auf Hailo-Treiber-Update für Trixie

---

### ⚠️ Issue #T002: libcamera Single-Session Limitierung
**Status:** 🟢 Gelöst via On-Demand | **Priorität:** Hoch | **Betrifft:** v1.3.0 (Trixie)

**Problem:**
```
Raspberry Pi 5 kann nur eine libcamera-Session gleichzeitig ausführen.
Paralleler Betrieb: Preview + Aufnahme = Exit Code 139
```

**Betroffene Komponenten:**
- Dual-Kamera-Setup
- Preview-Stream während Aufnahmen
- Auto-Trigger System

**Lösung (v1.3.0):**
```yaml
# MediaMTX On-Demand Modus in /etc/mediamtx/mediamtx.yml:
paths:
  cam:
    sourceOnDemand: yes  # Stream stoppt ohne Client
```

**Resultat:**
- ✅ Kamera wird automatisch freigegeben
- ✅ Aufnahmen starten ohne Konflikte
- ✅ Stream startet on-demand bei Bedarf

**Status:** ✅ Gelöst in v1.3.0 via MediaMTX On-Demand

---

### ⚠️ Issue #T003: H.264 stderr Warnungen
**Status:** 🟡 Kosmetisch | **Priorität:** Niedrig | **Betrifft:** v1.3.0 (Trixie)

**Problem:**
```bash
[h264 @ 0xaaaacdc42ba0] error while decoding MB 38 20, bytestream 12372
[h264 @ 0xaaaacdc42ba0] concealing 7891 DC, 7891 AC, 7891 MV errors
```

**Betroffene Komponenten:**
- RTSP-Stream Decoding
- FFmpeg H.264 Decoder

**Workaround:**
```bash
# Warnungen filtern in Scripts:
python script.py 2>&1 | grep -v '\[h264'
```

**Impact:** Niedrig - Funktioniert einwandfrei trotz Warnungen

**Status:** Kosmetisches Problem, kein funktionaler Einfluss

---

## 🔴 Kritische Issues (Legacy v1.2.x Bookworm)

### ❌ Issue #001: SSH-Verbindung bricht bei langen Aufnahmen ab
**Status:** 🔴 Offen | **Priorität:** Hoch | **Betrifft:** Alle Versionen

**Problem:**
```
Bei Aufnahmen >30 Minuten bricht die SSH-Verbindung sporadisch ab.
Führt zu unvollständigen Aufnahmen und Datenverlusten.
```

**Betroffene Komponenten:**
- SSH-Verbindungsmanagement
- Lange Video-Aufnahmen
- Audio-Langzeit-Monitoring

**Workaround:**
```bash
# 1. SSH-KeepAlive aktivieren
echo "ServerAliveInterval 60" >> ~/.ssh/config
echo "TCPKeepAlive yes" >> ~/.ssh/config

# 2. Aufnahmen in Segmente aufteilen
# Statt 60 Minuten -> 4x 15 Minuten
for i in {1..4}; do
    python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 15
    sleep 60  # Pause zwischen Segmenten
done

# 3. Automatisches Reconnect implementieren
# (Siehe Workaround-Script unten)
```

**Geplanter Fix:** v1.2.0 - Robustes Connection-Management

---

### ❌ Issue #002: Libcamera-Fehler bei Pi 5 mit bestimmten Auflösungen
**Status:** 🔴 Offen | **Priorität:** Mittel | **Betrifft:** Raspberry Pi 5

**Problem:**
```
4K@60fps führt zu "Failed to configure streams" Fehlern auf Pi 5.
Betrifft nur spezifische Auflösungs-/FPS-Kombinationen.
```

**Betroffene Konfigurationen:**
- 4096×2160 @ 60fps
- 3840×2160 @ 120fps (Zeitlupe)
- Dual-Kamera bei hohen Auflösungen

**Workaround:**
```bash
# Sichere Kombinationen verwenden:
# 4K: max 30fps
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 4096 --height 2160 --fps 15

# Zeitlupe: reduzierte Auflösung
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 3 --width 1920 --height 1080 --fps 100 --slowmotion

# GPU Memory erhöhen
echo 'gpu_mem=256' | sudo tee -a /boot/config.txt
sudo reboot
```

**Status:** Upstream-Issue bei libcamera, Fix erwartet Q2/2025

---

### ❌ Issue #003: QR-Code Generation schlägt bei fehlender PIL fehl
**Status:** 🔴 Offen | **Priorität:** Niedrig | **Betrifft:** Frische Installationen

**Problem:**
```
ModuleNotFoundError: No module named 'PIL'
QR-Code wird nicht generiert, Aufnahme läuft aber weiter.
```

**Ursache:**
- `qrcode[pil]` Installation unvollständig
- PIL/Pillow-Abhängigkeiten fehlen

**Workaround:**
```bash
# Virtual Environment aktivieren
source venv/bin/activate

# PIL explizit installieren
pip install Pillow

# Oder qrcode neu installieren
pip uninstall qrcode
pip install "qrcode[pil]"

# System-Dependencies für Pillow
sudo apt install libjpeg-dev zlib1g-dev
```

**Geplanter Fix:** v1.1.2 - Bessere Dependency-Validierung

## 🟡 Mittlere Issues

### ⚠️ Issue #004: Audio-Latenz bei USB-Mikrofonen
**Status:** 🟡 Teilweise behoben | **Priorität:** Mittel

**Problem:**
```
Merkbare Audio-Latenz (>500ms) bei bestimmten USB-Mikrofonen.
Betrifft Synchronisation bei Video+Audio-Aufnahmen.
```

**Betroffene Hardware:**
- Günstige USB-Mikrofone ohne Low-Latency-Modus
- USB-Hubs (erhöhen Latenz zusätzlich)

**Workaround:**
```bash
# ALSA-Buffer optimieren
sudo nano /etc/asound.conf

# Inhalt:
pcm.!default {
    type hw
    card 1
    device 0
    period_size 512
    buffer_size 2048
}

# USB-Audio-Optimierungen
echo 'options snd-usb-audio nrpacks=1' | sudo tee -a /etc/modprobe.d/alsa-base.conf
```

**Teilweise behoben:** v1.1.1 - Verbesserte ALSA-Konfiguration

---

### ⚠️ Issue #005: YOLOv8 Performance-Probleme auf Pi 4B <8GB
**Status:** 🟡 Workaround verfügbar | **Priorität:** Mittel

**Problem:**
```
YOLOv8 läuft sehr langsam (<0.5fps) auf Pi 4B mit 4GB RAM.
Memory-Overflow bei größeren Modellen.
```

**Betroffene Konfiguration:**
- Raspberry Pi 4B mit 4GB oder weniger RAM
- YOLOv8s/m/l/x Modelle
- Gleichzeitige Video-Aufnahme + KI

**Workaround:**
```bash
# Nano-Modell verwenden
export YOLO_MODEL=yolov8n.pt

# Input-Size reduzieren
# In den Skripten: model(image, imgsz=320)

# CPU-Threads begrenzen
export OMP_NUM_THREADS=2

# Memory-mapped Modus
# Modell nur bei Bedarf laden, nach Analyse wieder freigeben
```

**Optimierung:** v1.2.0 - Adaptive Modell-Auswahl basierend auf Hardware

---

### ⚠️ Issue #006: Zeitstempel-Probleme bei Zeitzonenwechsel
**Status:** 🟡 Workaround verfügbar | **Priorität:** Niedrig

**Problem:**
```
Falsche Zeitstempel bei Sommerzeit/Winterzeit-Wechsel.
Betrifft Datei-Organisation und Metadaten.
```

**Workaround:**
```bash
# UTC als System-Zeit verwenden
sudo timedatectl set-timezone UTC

# Oder explizit deutsche Zeit
sudo timedatectl set-timezone Europe/Berlin

# NTP aktivieren für automatische Zeit-Synchronisation
sudo timedatectl set-ntp true
```

## 🟢 Gelöste Issues (Historisch)

### ✅ Issue #007: .env-Datei wird versehentlich committed (GELÖST)
**Status:** ✅ Behoben in v1.1.1

**Problem:** Persönliche Daten in .env landeten im Git-Repository

**Lösung:** 
- .env zu .gitignore hinzugefügt
- Git-History bereinigt
- .env.example als Template bereitgestellt

---

### ✅ Issue #008: Hardcodierte Pfade in Skripten (GELÖST)
**Status:** ✅ Behoben in v1.1.0

**Problem:** Persönliche Pfade waren fest im Code eingebaut

**Lösung:**
- Zentrale config.py implementiert
- Alle Pfade über .env konfigurierbar
- Automatische Pfad-Generierung

## 🛠️ Workaround-Scripts

### 🔄 SSH-Reconnect Script
```bash
#!/bin/bash
# ssh_robust_recording.sh
# Robuste Aufnahme mit automatischem SSH-Reconnect

SCRIPT_NAME="$1"
DURATION="$2"
MAX_RETRIES=3
RETRY_COUNT=0

while [ $RETRY_COUNT -lt $MAX_RETRIES ]; do
    echo "🔄 Versuch $((RETRY_COUNT + 1))/$MAX_RETRIES"
    
    # SSH-Verbindung testen
    if ssh -o ConnectTimeout=10 pi@192.168.1.100 'echo "SSH OK"' >/dev/null 2>&1; then
        echo "✅ SSH-Verbindung OK"
        
        # Aufnahme starten
        if python "$SCRIPT_NAME" --duration "$DURATION"; then
            echo "✅ Aufnahme erfolgreich"
            exit 0
        else
            echo "❌ Aufnahme fehlgeschlagen"
        fi
    else
        echo "❌ SSH-Verbindung fehlgeschlagen"
    fi
    
    RETRY_COUNT=$((RETRY_COUNT + 1))
    
    if [ $RETRY_COUNT -lt $MAX_RETRIES ]; then
        echo "⏳ Warte 30 Sekunden vor erneutem Versuch..."
        sleep 30
    fi
done

echo "❌ Alle Versuche fehlgeschlagen"
exit 1
```

### 🧠 Adaptive YOLOv8 Script
```python
#!/usr/bin/env python3
# adaptive_yolo.py
"""Adaptive YOLO-Konfiguration basierend auf verfügbarer Hardware"""

import psutil
import torch
from ultralytics import YOLO

def get_optimal_yolo_config():
    """Bestimme optimale YOLO-Konfiguration für Hardware"""
    
    # RAM prüfen
    total_ram_gb = psutil.virtual_memory().total / (1024**3)
    
    # CPU-Cores prüfen
    cpu_cores = psutil.cpu_count()
    
    if total_ram_gb < 2:
        # Sehr limitierte Hardware
        return {
            'model': 'yolov8n.pt',
            'imgsz': 224,
            'threads': 1,
            'batch_size': 1
        }
    elif total_ram_gb < 4:
        # Begrenzte Hardware (Pi 4B 4GB)
        return {
            'model': 'yolov8n.pt',
            'imgsz': 320,
            'threads': min(2, cpu_cores),
            'batch_size': 1
        }
    elif total_ram_gb < 8:
        # Standard Hardware
        return {
            'model': 'yolov8s.pt',
            'imgsz': 416,
            'threads': min(4, cpu_cores),
            'batch_size': 2
        }
    else:
        # Leistungsstarke Hardware
        return {
            'model': 'yolov8m.pt',
            'imgsz': 640,
            'threads': cpu_cores,
            'batch_size': 4
        }

def setup_adaptive_yolo():
    """YOLO mit adaptiver Konfiguration einrichten"""
    config = get_optimal_yolo_config()
    
    # PyTorch-Threads setzen
    torch.set_num_threads(config['threads'])
    
    # Modell laden
    model = YOLO(config['model'])
    
    print(f"🤖 YOLO-Konfiguration:")
    print(f"   Modell: {config['model']}")
    print(f"   Input-Size: {config['imgsz']}")
    print(f"   Threads: {config['threads']}")
    print(f"   RAM: {psutil.virtual_memory().total / (1024**3):.1f}GB")
    
    return model, config

if __name__ == "__main__":
    model, config = setup_adaptive_yolo()
```

### 🎥 Segmented Recording Script
```bash
#!/bin/bash
# segmented_recording.sh
# Teile lange Aufnahmen in Segmente auf

TOTAL_DURATION="$1"  # Gesamtdauer in Minuten
SEGMENT_LENGTH=15    # Segment-Länge in Minuten
SCRIPT_TYPE="$2"     # video, audio, oder slowmo

if [ -z "$TOTAL_DURATION" ] || [ -z "$SCRIPT_TYPE" ]; then
    echo "Usage: $0 <total_duration_minutes> <script_type>"
    echo "script_type: video, audio, slowmo"
    exit 1
fi

# Script-Namen zuordnen
case $SCRIPT_TYPE in
    "video")
        SCRIPT_NAME="ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py"
        EXTRA_ARGS="--width 1920 --height 1080"
        ;;
    "audio")
        SCRIPT_NAME="ai-had-audio-remote-param-vogel-libcamera-single.py"
        EXTRA_ARGS=""
        ;;
    "slowmo")
        SCRIPT_NAME="ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py"
        EXTRA_ARGS="--slowmotion"
        ;;
    *)
        echo "❌ Unbekannter Script-Typ: $SCRIPT_TYPE"
        exit 1
        ;;
esac

# Berechne Anzahl Segmente
SEGMENTS=$(( (TOTAL_DURATION + SEGMENT_LENGTH - 1) / SEGMENT_LENGTH ))
REMAINING_DURATION=$TOTAL_DURATION

echo "🎬 Starte segmentierte Aufnahme:"
echo "   Gesamtdauer: ${TOTAL_DURATION} Minuten"
echo "   Segment-Länge: ${SEGMENT_LENGTH} Minuten"
echo "   Anzahl Segmente: ${SEGMENTS}"

for i in $(seq 1 $SEGMENTS); do
    # Aktuelle Segment-Länge berechnen
    if [ $REMAINING_DURATION -gt $SEGMENT_LENGTH ]; then
        CURRENT_DURATION=$SEGMENT_LENGTH
    else
        CURRENT_DURATION=$REMAINING_DURATION
    fi
    
    echo -e "\n📹 Segment $i/$SEGMENTS (${CURRENT_DURATION} Min)..."
    
    # Aufnahme starten
    if python "$SCRIPT_NAME" --duration "$CURRENT_DURATION" $EXTRA_ARGS; then
        echo "✅ Segment $i abgeschlossen"
    else
        echo "❌ Segment $i fehlgeschlagen"
        exit 1
    fi
    
    REMAINING_DURATION=$((REMAINING_DURATION - CURRENT_DURATION))
    
    # Kurze Pause zwischen Segmenten (außer beim letzten)
    if [ $i -lt $SEGMENTS ]; then
        echo "⏳ Pause 30 Sekunden..."
        sleep 30
    fi
done

echo -e "\n✅ Segmentierte Aufnahme abgeschlossen!"
```

## 📊 Issue-Tracking

### 🔍 Monitoring & Reporting
```bash
#!/bin/bash
# issue_detector.sh
# Automatische Erkennung bekannter Probleme

echo "🔍 Suche nach bekannten Problemen..."

# Issue #001: SSH-Verbindung
if ! ssh -o ConnectTimeout=5 pi@192.168.1.100 'echo test' >/dev/null 2>&1; then
    echo "⚠️ Issue #001: SSH-Verbindung nicht erreichbar"
fi

# Issue #002: Libcamera-Verfügbarkeit
if ! ssh pi@192.168.1.100 'libcamera-hello --list-cameras' >/dev/null 2>&1; then
    echo "⚠️ Issue #002: Libcamera-Problem erkannt"
fi

# Issue #003: PIL-Installation
if ! python -c "from PIL import Image" 2>/dev/null; then
    echo "⚠️ Issue #003: PIL/Pillow nicht verfügbar"
fi

# Issue #005: RAM für YOLO
RAM_GB=$(free -g | grep Mem | awk '{print $2}')
if [ "$RAM_GB" -lt 6 ]; then
    echo "⚠️ Issue #005: Wenig RAM für YOLO ($RAM_GB GB)"
fi

echo "✅ Problem-Scan abgeschlossen"
```

## 📋 Meldung neuer Issues

### 🐛 Issue-Report Template
Neue Probleme können Sie über [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues) melden:

```markdown
## 🐛 Problem-Beschreibung
[Kurze Beschreibung des Problems]

## 🔄 Reproduktion
1. Schritt 1...
2. Schritt 2...
3. Problem tritt auf

## 💻 System-Informationen
- **Hardware:** Raspberry Pi 4B/5, RAM: XGB
- **OS:** Raspberry Pi OS (Version)
- **Python:** X.X.X
- **Vogel-Kamera-Linux:** vX.X.X

## 📋 Logs
```
[Relevante Log-Ausgaben einfügen]
```

## 🎯 Erwartetes Verhalten
[Was sollte passieren]

## 🔧 Aktuelles Verhalten
[Was passiert stattdessen]

## 🛠️ Workaround (falls bekannt)
[Temporäre Lösung, falls vorhanden]
```

## 📈 Issue-Status Legende

| Status | Symbol | Bedeutung |
|--------|--------|-----------|
| **Offen** | 🔴 | Problem besteht, kein Fix verfügbar |
| **In Bearbeitung** | 🟡 | Fix wird entwickelt |
| **Workaround** | 🟡 | Temporäre Lösung verfügbar |
| **Behoben** | ✅ | Problem gelöst, Fix verfügbar |
| **Bestätigt** | 🔵 | Problem reproduziert, wartet auf Fix |

---

**💡 Hilfe benötigt?**
- [[Troubleshooting]] - Allgemeine Problemlösung
- [[FAQ]] - Häufige Fragen
- [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues) - Neue Probleme melden