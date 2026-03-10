# ⚙️ Configuration v2.1.0

Konfiguration und CLI-Parameter für vogel-kamera-linux v2.1.0 Dual-Architecture System.

> ℹ️ **v2.1.0:** Zwei spezialisierte Modi mit unterschiedlichen Parametern.  
> AUTO-RECORD verwendet Picamera2 + YOLO26n, MANUAL-RECORD nutzt rpicam-vid pure Video.

---

## 🤖 AUTO-RECORD CLI-Parameter

Für `unified-camera-monitor-auto.py` (Mit YOLO26n Vogeldetection + Threading).

### Grundlegende Verwendung
```bash
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py [OPTIONS]
```

### Verfügbare Parameter

| Parameter | Standard | Range | Beschreibung |
|-----------|----------|-------|--------------|
| `--threshold` | 0.5 | 0.1-1.0 | KI-Confidence Schwellenwert (höher = strengere Filterung) |
| `--cooldown` | 10 | 1-300 | Sekunden zwischen Erkennungen |
| `--trigger` | 10 | 1-300 | Sekunden VOR erkanntem Vogel aufnehmen |
| `--enable-audio` | false | true/false | Audio parallel ffmpeg/arecord aufnehmen |
| `--help` | - | - | Hilfe anzeigen |

### Praktische Beispiele

```bash
# Standard (0.5 threshold, 10s cooldown)
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py

# Empfindlicher (mehr falsche Positive, aber weniger verpasste Vögel)
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py --threshold 0.3 --cooldown 3

# Selektiv (weniger Aufnahmen, aber höhere Qualität)
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py --threshold 0.7 --cooldown 15

# Mit Audio + Custom Parameter
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py --enable-audio --threshold 0.5 --trigger 5

# Nur Tests (zeigt Detections, recordings deaktiviert)
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py --threshold 0.5 --dry-run
```

### Parameter-Erklärungen

**`--threshold VALUE`**
- **0.3**: Sehr empfindlich, viele False Positives, aber weniger verpasste Vögel
- **0.5**: Empfohlen für die meisten Fälle (balanciert)
- **0.7**: Selektiv, nur starke Erkennungen, weniger Aufnahmen
- **0.9**: Sehr selektiv, nur sehr sichere Erkennungen

**`--cooldown SECONDS`**
- Zeit, die das System "abwartet" nach erfolgreicher Erkennung, bevor es wieder aktiv sucht
- Höher = weniger Aufnahmen, weniger Speicher-Stress
- Niedriger = mehr Aufnahmen, könnte mehrere Vögel gleichzeitig aufnehmen

**`--trigger SECONDS`**
- Wieviele Sekunden **VOR** erkanntem Vogel das Recording startet
- Höher = mehr Kontext vor Erkennung, mehr Speicher
- Niedriger = weniger "Leerlauf"-Time

**`--enable-audio`**
- Startet parallele Audio-Aufnahme mit ffmpeg/arecord
- Merged automatisch Audio mit Video (H264 + WAV → MP4)
- Fallback: Video-only wenn Audio-Tools fehlen

---

## 📹 MANUAL-RECORD CLI-Parameter

Für `unified-camera-monitor.py` (Pure Video ohne KI).

### Grundlegende Verwendung
```bash
python3 raspberry-pi-scripts/unified-camera-monitor.py [OPTIONS]
```

### Verfügbare Parameter

| Parameter | Standard | Range | Beschreibung |
|-----------|----------|-------|--------------|
| `--duration` | 60 | 1-3600 | Aufnahme-Dauer in Sekunden |
| `--enable-audio` | false | true/false | Audio-Aufnahme aktivieren |
| `--width` | 1920 | 320-4096 | Video-Breite in Pixel |
| `--height` | 1080 | 240-2160 | Video-Höhe in Pixel |
| `--fps` | 30 | 1-60 | Frames per Second |
| `--quality` | auto | auto/high/medium/low | Video-Qualität Preset |
| `--help` | - | - | Hilfe anzeigen |

### Praktische Beispiele

```bash
# Standard 1920x1080 @ 30fps, 60 Sekunden
python3 raspberry-pi-scripts/unified-camera-monitor.py

# Mit Audio
python3 raspberry-pi-scripts/unified-camera-monitor.py --enable-audio

# 4K Cinema Mode (Pi 5 only)
python3 raspberry-pi-scripts/unified-camera-monitor.py --width 4096 --height 2160 --fps 25

# Schnelle HD für Tests
python3 raspberry-pi-scripts/unified-camera-monitor.py --width 1280 --height 720 --fps 30 --duration 30

# Langzeit Low-Quality (Speicher sparen)
python3 raspberry-pi-scripts/unified-camera-monitor.py --quality low --duration 3600

# 4K + Audio + Long Aufnahme
python3 raspberry-pi-scripts/unified-camera-monitor.py \
    --width 4096 --height 2160 --fps 25 \
    --enable-audio \
    --duration 600
```

### Auflösungs-Presets

| Preset | Auflösung | Use Case | CPU | Speicher/min |
|--------|-----------|----------|-----|--------------|
| `qvga` | 320x240 | Testing only | <30% | ~20MB |
| `vga` | 640x480 | Low-bandwidth | ~40% | ~50MB |
| `hd` | 1280x720 | Mobile Sharing | ~55% | ~100MB |
| `fhd` | 1920x1080 | Default Standard | ~70% | ~180MB |
| `4k` | 4096x2160 | Cinema (Pi 5) | ~85% | ~280MB |

---

## 📊 .env Umgebungsvariablen (Optional)

Erstellen Sie `~/.env` auf Raspberry Pi für Default-Overrides:

```bash
# AUTO-RECORD Defaults
AUTO_RECORD_THRESHOLD=0.5
AUTO_RECORD_COOLDOWN=5
AUTO_RECORD_TRIGGER=8
AUTO_RECORD_ENABLE_AUDIO=true

# MANUAL-RECORD Defaults
MANUAL_RECORD_DURATION=60
MANUAL_RECORD_WIDTH=1920
MANUAL_RECORD_HEIGHT=1080
MANUAL_RECORD_FPS=30
MANUAL_RECORD_ENABLE_AUDIO=false

# Paths
VIDEO_DIR=/home/pi/Videos/vogel-kamera-linux
LOG_DIR=/home/pi/Logs/vogel-kamera-linux
YOLO_MODEL_DIR=~/.cache/ultralytics/models

# Timeouts (Sekunden)
CONVERSION_TIMEOUT=600
AUDIO_TIMEOUT=300

# Threading
THREAD_POOL_WORKERS=3
```

Beispiel ~/.env Datei:
```bash
# ~/.env auf Raspberry Pi
AUTO_RECORD_THRESHOLD=0.6
AUTO_RECORD_ENABLE_AUDIO=true
VIDEO_DIR=/mnt/ssd/Videos/vogel-kamera-linux
```

---

## 🔐 SSH Client-Konfiguration

Für Remote Monitoring (`unified_monitor_client.py`).

### ~/.ssh/config Entry

```bash
Host vogel-pi
    HostName raspberrypi-5-ai-had
    User pi
    Port 22
    IdentityFile ~/.ssh/id_vogel_rpi
    ServerAliveInterval 5
    ServerAliveCountMax 10
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
```

### Client-Setup

Datei: `unified_monitor_client/.env`
```bash
SSH_HOST=vogel-pi
SSH_USER=pi
SSH_PORT=22
SSH_KEY=/home/user/.ssh/id_vogel_rpi

# Remote Paths
SCRIPT_PATH=/home/pi/vogel-kamera-linux/raspberry-pi-scripts/
VIDEO_OUTPUT_PATH=/home/user/Videos/vogel-kamera-sync

# Connection Parameters
SSH_CONNECT_TIMEOUT=10
SSH_COMMAND_TIMEOUT=30
```

---

## 🎯 Empfohlene Konfigurationen

### Zur 24/7 Vogelbeobachtung (AUTO-RECORD)
```bash
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --threshold 0.5 \
    --cooldown 10 \
    --trigger 5 \
    --enable-audio
```
- Balanced detection
- 10s cooldown vermeidet Video-Spam
- 5s pre-trigger für Kontext

### Für Natur-Dokumentation (MANUAL-RECORD 4K)
```bash
python3 raspberry-pi-scripts/unified-camera-monitor.py \
    --width 4096 \
    --height 2160 \
    --fps 25 \
    --enable-audio \
    --duration 600
```
- Highest quality Cinema 4K
- 10 Minuten Aufnahme
- Audio für Vogelgesang

### Für Tests & Development (MANUAL-RECORD Quick)
```bash
python3 raspberry-pi-scripts/unified-camera-monitor.py \
    --width 1920 \
    --height 1080 \
    --fps 30 \
    --duration 30
```
- Fast HD, schnelle Ergebnisse
- 30 Sekunden Test
- Minimal speicher/CPU

### Für energie-bewusste Systeme (MANUAL-RECORD Low-Power)
```bash
python3 raspberry-pi-scripts/unified-camera-monitor.py \
    --width 1280 \
    --height 720 \
    --fps 24 \
    --quality low
```
- Mid-resolution
- 24fps (30% weniger frames)
- Low-Quality compression

---

## 🔄 Client SSH Orchestration

Vom Client-PC aus via `unified_monitor_client/`:

```bash
# AUTO-RECORD starten
./start-unified-monitoring.sh auto

# MANUAL-RECORD mit custom Duration
./start-unified-monitoring.sh manual --duration 300

# Mit threshold Parameter
./start-unified-monitoring.sh auto --threshold 0.6 --cooldown 5

# Monitoring beenden
./stop-unified-monitoring.sh

# Status prüfen
./monitor-status.sh
```

---

## 📝 Configuration Debugging

```bash
# Pi: Alle Defaults prüfen
python3 -c "from unified_camera_monitor_auto import Monitor; m = Monitor(); print(m.__dict__)"

# Pi: Video-Pfad prüfen
echo $VIDEO_DIR
ls -lh ~/Videos/vogel-kamera-linux/

# Pi: YOLO-Modell prüfen
ls -lh ~/.cache/ultralytics/models/

# Logs prüfen
tail -f ~/Logs/vogel-kamera-linux/monitor.log
```

---

## 🆘 Troubleshooting

**Parameter werden ignoriert:**
```bash
# Check CLI Parsing:
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py --help
# Alle Parameter sollten rot in Help gelistet sein
```

**Threshold funktioniert nicht:**
- YOLO-Modell nicht geladen? `ls ~/.cache/ultralytics/models/`
- Modell zu alt? Download neu: `pip install --upgrade ultralytics`

**Audio wird nicht aufgezeichnet trotz `--enable-audio`:**
- ffmpeg/arecord nicht installiert: `which ffmpeg`
- Audio-Device nicht verfügbar: `arecord -l`

---

**📖 Mehr Infos:** → [[Usage-Examples]] für praktische Anwendungsfälle

### SSH-Konfiguration

| Parameter | Beschreibung | Beispiel |
|-----------|--------------|----------|
| `RPI_HOSTNAME` | IP-Adresse oder Hostname des Raspberry Pi | `192.168.1.100` oder `raspberrypi.local` |
| `RPI_USERNAME` | Benutzername auf dem Raspberry Pi | `pi` (Standard) |
| `SSH_KEY_PATH` | Pfad zum privaten SSH-Schlüssel | `~/.ssh/id_rsa_rpi` |

### Pfad-Konfiguration

| Parameter | Beschreibung | Standard |
|-----------|--------------|----------|
| `BASE_VIDEO_PATH` | Lokaler Pfad für heruntergeladene Videos | `~/Videos/Vogelhaus` |
| `REMOTE_VIDEO_PATH` | Video-Pfad auf dem Raspberry Pi | `/home/pi/Videos/Vogelhaus` |
| `REMOTE_AUDIO_PATH` | Audio-Pfad auf dem Raspberry Pi | `/home/pi/Audio/Kamerawagen` |

## 🌐 Netzwerk-Konfiguration

### Statische IP-Adresse (empfohlen)
```bash
# /etc/dhcpcd.conf auf dem Raspberry Pi
interface eth0
static ip_address=192.168.1.100/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1 8.8.8.8
```

### Hostname einrichten
```bash
# Auf dem lokalen Computer: /etc/hosts
192.168.1.100 raspberrypi-vogelkamera
```

### SSH-Konfiguration (~/.ssh/config)
```bash
Host vogelkamera
    HostName 192.168.1.100
    User pi
    IdentityFile ~/.ssh/id_rsa_rpi
    ServerAliveInterval 60
```

## 🔑 SSH-Sicherheit

### SSH-Schlüssel erstellen
```bash
# RSA-4096 Schlüssel (empfohlen)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_rpi -C "vogelkamera-$(date +%Y%m%d)"

# Ed25519 Schlüssel (modern, aber nicht überall unterstützt)
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_rpi -C "vogelkamera-$(date +%Y%m%d)"
```

### SSH-Server härten
```bash
# /etc/ssh/sshd_config auf dem Raspberry Pi
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
AllowUsers pi
Protocol 2
```

## 📁 Verzeichnisstruktur

### Lokale Struktur
```
~/Videos/Vogelhaus/
├── AI-HAD/           # KI-Erkennungs-Videos
├── Audio/            # Audio-Aufnahmen
└── Zeitlupe/         # Slow-Motion Videos
    └── 2025/
        └── 38/       # Kalenderwoche
            └── Montag__2025-09-23__14-30-15/
                └── video.mp4
```

### Remote-Struktur (Raspberry Pi)
```
/home/pi/
├── Videos/Vogelhaus/
│   ├── AI-HAD/
│   ├── Audio/
│   └── Zeitlupe/
└── Audio/Kamerawagen/
```

## ✅ Konfiguration testen

### Automatische Validierung
```bash
python python-skripte/config.py
```

**Erfolgreiche Ausgabe:**
```
🔧 Lade Konfiguration...
✅ .env-Datei gefunden und geladen
✅ Alle erforderlichen Parameter gesetzt
✅ SSH-Verbindung erfolgreich
✅ Remote-Verzeichnisse existieren
✅ Konfiguration ist vollständig und gültig

📊 Konfiguration:
   Hostname: raspberrypi-vogelkamera
   Username: pi
   SSH-Key: ~/.ssh/id_rsa_rpi
   Lokaler Pfad: /home/user/Videos/Vogelhaus
   Remote Video: /home/pi/Videos/Vogelhaus
   Remote Audio: /home/pi/Audio/Kamerawagen
```

### Manuelle SSH-Tests
```bash
# Verbindung testen
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname

# Verzeichnisse prüfen
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "ls -la ~/Videos/Vogelhaus"

# Kamera testen
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "rpicam-hello --list-cameras"
```

## 🚨 Troubleshooting

### .env-Datei wird nicht gefunden
```bash
# Prüfen ob .env existiert
ls -la python-skripte/.env

# Falls nicht vorhanden:
cp python-skripte/.env.example python-skripte/.env
```

### SSH-Verbindung schlägt fehl
```bash
# SSH-Konfiguration testen
ssh -v -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname

# Schlüssel-Berechtigung prüfen
chmod 600 ~/.ssh/id_rsa_rpi
chmod 644 ~/.ssh/id_rsa_rpi.pub
```

### Remote-Verzeichnisse fehlen
```bash
# Verzeichnisse auf Raspberry Pi erstellen
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "mkdir -p ~/Videos/Vogelhaus/{AI-HAD,Audio,Zeitlupe} ~/Audio/Kamerawagen"
```

## 🎯 Auto-Trigger Konfiguration (v1.2.0)

### ⚙️ Start-Skript Konfiguration
Die Auto-Trigger Parameter können direkt im Wrapper-Skript angepasst werden:

```bash
# kamera-auto-trigger/start-vogel-beobachtung.sh bearbeiten
nano kamera-auto-trigger/start-vogel-beobachtung.sh
```

**Empfohlene Parameter-Sets:**

#### 🎯 Standard-Betrieb (v1.2.0 Defaults)
```bash
python scripts/ai-had-kamera-auto-trigger.py \
    --trigger-duration 1.0 \
    --trigger-threshold 0.50 \
    --detection-rate 0.55 \
    --cooldown 15 \
    --preview-fps 5 \
    --preview-width 640 \
    --preview-height 480 \
    --max-cpu-load 5.0
```

#### ⚡ Maximale Geschwindigkeit
```bash
# Für schnelle Vögel (Kolibris, Mauersegler)
python scripts/ai-had-kamera-auto-trigger.py \
    --trigger-duration 0.5 \
    --trigger-threshold 0.40 \
    --cooldown 5 \
    --preview-fps 8
```

#### 🎯 Maximale Genauigkeit
```bash
# Für seltene Vögel, weniger Fehlalarme
python scripts/ai-had-kamera-auto-trigger.py \
    --trigger-duration 2.0 \
    --trigger-threshold 0.70 \
    --detection-rate 0.70 \
    --cooldown 30
```

#### 💚 Energie-Sparmodus
```bash
# Für 24/7 Betrieb mit reduzierter CPU-Last
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 3 \
    --preview-width 400 \
    --preview-height 300 \
    --max-cpu-load 3.0 \
    --cooldown 60
```

### 📺 Preview-Stream Konfiguration

**Auflösungs-Empfehlungen:**

| Szenario | Auflösung | FPS | CPU-Last | Verwendung |
|----------|-----------|-----|----------|------------|
| **Standard (v1.2.0)** | 640x480 | 5 | 50-60% | ✅ Empfohlen |
| **Energie-Spar** | 400x300 | 3 | 30-40% | 24/7 Betrieb |
| **High-Detail** | 1280x720 | 8 | 80-90% | Kurzzeitbetrieb |
| **Minimal** | 320x240 | 2 | 20-30% | Minimal-Hardware |

**Konfiguration:**
```bash
# Anpassung im start-vogel-beobachtung.sh
PREVIEW_FPS=5          # Bildrate (3-10 fps empfohlen)
PREVIEW_WIDTH=640      # Breite in Pixeln
PREVIEW_HEIGHT=480     # Höhe in Pixeln
```

### 🎛️ Trigger-Timing Konfiguration

**trigger-duration** - Konsistenz-Prüfung:
```bash
# Sehr schnell (mehr Fehlalarme)
--trigger-duration 0.5

# Standard v1.2.0 (optimale Balance)
--trigger-duration 1.0

# Konservativ (weniger Fehlalarme)
--trigger-duration 2.0
```

**cooldown** - Wartezeit zwischen Aufnahmen:
```bash
# Häufige Aufnahmen
--cooldown 5

# Standard v1.2.0 (gute Balance)
--cooldown 15

# Speicher-Sparmodus
--cooldown 60
```

### 🕐 YouTube-Stats Zeitzone (v1.2.0)

Die YouTube-Statistik-Updates verwenden jetzt automatisch deutsche Zeitzone mit Sommer-/Winterzeit-Erkennung:

```python
# tools/update_youtube_stats.py
from zoneinfo import ZoneInfo
from datetime import datetime

# Automatische Zeitzone mit DST-Erkennung
now_de = datetime.now(ZoneInfo('Europe/Berlin'))
timezone_name = 'Sommerzeit (MESZ)' if now_de.dst() else 'Winterzeit (MEZ)'
timestamp = now_de.strftime('%d.%m.%Y %H:%M')

# Ausgabe-Format:
# *Automatisch aktualisiert: 06.10.2025 12:13 Uhr (Sommerzeit (MESZ))*
```

**Anforderungen:**
- Python 3.11+ (zoneinfo ist Standard-Bibliothek)
- Zeitzone: Europe/Berlin
- Format: DD.MM.YYYY HH:MM Uhr (Sommerzeit/Winterzeit)

**GitHub Actions Konfiguration:**
```yaml
# .github/workflows/update-youtube-stats.yml
name: Update YouTube Stats
on:
  schedule:
    - cron: '0 */2 * * *'  # Alle 2 Stunden

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'  # Erforderlich für zoneinfo
```

## 🔧 Erweiterte Konfiguration

### Umgebungsvariablen setzen
```bash
# Temporär für eine Session
export RPI_HOSTNAME=192.168.1.100

# Permanent in ~/.bashrc
echo 'export RPI_HOSTNAME=192.168.1.100' >> ~/.bashrc
```

### Konfiguration für mehrere Raspberry Pis
```bash
# .env.pi1
RPI_HOSTNAME=192.168.1.100
# .env.pi2  
RPI_HOSTNAME=192.168.1.101

# Auswahl beim Start
cp .env.pi1 .env
python python-skripte/config.py
```

## 📚 Weiterführende Links

- **[[Installation-Guide]]** - Grundlegende Installation
- **[[Hardware-Setup]]** - Hardware-Konfiguration
- **[[Usage-Examples]]** - Konfiguration in der Praxis
- **[[Troubleshooting]]** - Problemlösungen

---

⚠️ **Sicherheitshinweis:** Committen Sie niemals Ihre `.env`-Datei mit echten Zugangsdaten!