# 🛠️ Installation Guide v2.1.1

Komplette Anleitung zur Installation von Vogel-Kamera-Linux v2.1.1 (Graceful Shutdown & Zwei-Phasen-Detection) auf Ihrem System.

> ℹ️ **Version Hinweis:**  
> Dieses Guide ist für **v2.1.1** (mit Detect-and-Record Mode, Graceful Shutdown, Process Diagnostics).  
> Für ältere Versionen siehe [[Changelog]].

## 📋 Anforderungen

### Hardware

**Minimal (MANUAL-RECORD nur):**
- Raspberry Pi 4B+ (4GB RAM minimum)
- 64GB MicroSD oder 128GB SSD
- 1× Libcamera-kompatible Kamera

**Empfohlen (AUTO-RECORD + 4K):**
- **Raspberry Pi 5** ⭐ (8GB RAM)
- **256GB SSD via USB3** (für 4K Cinema Mode)
- **1× Libcamera-kompatible Kamera** (z.B. IMX708)
- **USB-Soundkarte/Mikrofon** (optional, für Audio)
- **Gigabit LAN / WiFi** (SSH + Monitoring)

### Software (Raspberry Pi)

**Betriebssystem:**
- **Raspberry Pi OS (Bookworm oder Trixie)** 64-bit
- **Git** vorinstalliert
- **SSH aktiviert**

**Python & Tools:**
- **Python 3.13+** (Trixie Standard, erforderlich für v2.1.1)
- **picamera2** (AUTO-RECORD Backend)
- **rpicam-vid** (MANUAL-RECORD Backend) 
- **FFmpeg** (mit libopus für Audio)
- **YOLO26n Modell** (Auto-Downloader beim ersten Start)

**Audio-Tools (optional):**
- **ffmpeg** (für paralleles Audio + H264→MP4 Merge)
- **alsa-utils** (arecord, als Fallback)

### Software (Client-PC)

- **Python 3.8+** (für SSH Orchestration)
- **SSH-Client** (OpenSSH)
- **.env Konfiguration** verwaltet

## 🚀 Quick Installation (5 Minuten)

### Auf Raspberry Pi:
```bash
# 1. Repository klonen
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux

# 2. Abhängigkeiten installieren
pip install -r raspberry-pi-scripts/requirements-pi.txt

# 3. Testen (wähle einen Modus):
# AUTO-RECORD (mit YOLO26n Vogelerkennung)
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py

# ODER: MANUAL-RECORD (reine Video-Aufnahme)
python3 raspberry-pi-scripts/unified-camera-monitor.py --duration 60
```

### Vom Client-PC (Optional):
```bash
# 1. Client-Setup
cd unified-monitor-client
pip install -r requirements.txt

# 2. SSH Orchestration
./start-unified-monitoring.sh
```

---

## 📖 Detaillierte Installation

### 1. Repository klonen

```bash
# Auf Raspberry Pi ODER Client-PC:
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux

# Version überprüfen:
cat VERSION  # Sollte v2.1.0 sein
python3 scripts/version.py  # Prüft Installation
```

### 2. Raspberry Pi Setup - `Abhängigkeiten installieren

```bash
# Python 3.11+ Check
python3 --version  # Min. 3.11 erforderlich

# Optional: Python 3.11+ manuell installieren (Bookworm)
sudo apt-get update
sudo apt-get install -y python3.11 python3.11-venv python3.11-dev

# System-Pakete installieren
sudo apt-get install -y \
    git \
    ffmpeg \
    alsa-utils \
    libopus-dev \
    libcamera-tools

# Picamera2 + rpicam-vid (meist vorinstalliert)
sudo apt-get install -y \
    python3-picamera2 \
    rpicam-apps

# Python-Abhängigkeiten installieren
cd ~/vogel-kamera-linux
pip3 install -r raspberry-pi-scripts/requirements-pi.txt

# Key dependencies:
# - click (CLI Framework)
# - Pillow (Image Processing)
# - numpy (Array Math)
# - opencv-python (Optional, für Video-Analyse)
# - ultralytics (YOLO26n Model für AUTO-RECORD)
```

### 3. Verzeichnisse erstellen

```bash
# Auf Raspberry Pi:
mkdir -p ~/Videos/vogel-kamera-linux
mkdir -p ~/Videos/vogel-kamera-linux/auto-record  # für AUTO-RECORD
mkdir -p ~/Videos/vogel-kamera-linux/manual-record  # für MANUAL-REC
mkdir -p ~/Logs/vogel-kamera-linux

# Berechtigungen setzen:
chmod 755 ~/Videos/vogel-kamera-linux
```

### 4. Kamera testen

```bash
# Libcamera testen:
libcamera-hello --list-cameras

# Ausgabe sollte sein:
# Camera 0 : imx708 [4608x3456] (/base/soc/i2c@88000/imx708@1a)

# Oder direkt Video aufnehmen testen:
rpicam-vid -t 10000 --width 1920 --height 1080 -o test.h264
```

### 5. SSH-Zugang (für Remote-Monitoring vom Client)

```bash
# Auf Raspberry Pi - SSH aktivieren (falls noch nicht aktiv):
sudo systemctl enable ssh
sudo systemctl start ssh

# SSH testen vom Client-PC:
ssh pi@raspberrypi-5-ai-had  # oder deine Pi IP

# SSH-Schlüssel-Auth (empfohlen für Automation):
# Auf Client-PC:
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_vogel_rpi
ssh-copy-id -i ~/.ssh/id_vogel_rpi.pub pi@raspberrypi-5-ai-had

# In ~/.ssh/config eintragen:
# Host vogel-pi
#     HostName raspberrypi-5-ai-had
#     User pi
#     IdentityFile ~/.ssh/id_vogel_rpi
```

---

## 🤖 AUTO-RECORD Setup (Mit YOLO26n Vogelerkennung)

Nur auf **Raspberry Pi** - picamera2 + YOLO erforderlich.

### 1. YOLO26n Modell herunterladen

```bash
# Automatisch beim ersten Start heruntergeladen, ABER:
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py --help

# First Run: Downloadt 88MB YOLO26n.pt Modell
# Speicherort: ~/.cache/ultralytics/models/yolov8n.pt

# Template Check:
ls ~/.cache/ultralytics/models/ | grep yolo
```

### 2. Autostart konfigurieren (Optional)

```bash
# Systemd Service erstellen:
sudo nano /etc/systemd/system/vogel-kamera-auto.service
```

Inhalt:
```ini
[Unit]
Description=Vogel-Kamera AUTO-RECORD (YOLO26n Detection)
After=network.target
StartLimitInterval=60
StartLimitBurst=3

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/vogel-kamera-linux
ExecStart=/usr/bin/python3 /home/pi/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Aktivieren:
```bash
sudo systemctl daemon-reload
sudo systemctl enable vogel-kamera-auto.service
sudo systemctl start vogel-kamera-auto.service
sudo systemctl status vogel-kamera-auto.service
```

### 3. Parameter konfigurieren

```bash
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py \
    --threshold 0.5 \
    --cooldown 5 \
    --trigger 8 \
    --enable-audio

# Parameter Bedeutung:
# --threshold: KI-Confidence (0.1-1.0, höher = strengere Filterung)
# --cooldown: Sekunden zwischen Erkennungen
# --trigger: Sekunden VOR erkanntem Vogel aufnehmen
# --enable-audio: Audio parallel zu Video aufnehmen
```

---

## 📹 MANUAL-RECORD Setup (Pure Video)

Einfache Video-Aufnahme ohne KI, auch auf Pi 4 möglich.

### 1. Einfacher Start

```bash
# Standard 1920x1080 @ 30fps:
python3 raspberry-pi-scripts/unified-camera-monitor.py --duration 60

# Mit Audio:
python3 raspberry-pi-scripts/unified-camera-monitor.py \
    --duration 60 \
    --enable-audio

# 4K Cinema Mode (nur Pi 5):
python3 raspberry-pi-scripts/unified-camera-monitor.py \
    --duration 60 \
    --width 4096 \
    --height 2160
```

### 2. Autostart für kontinuierliche Aufnahmen

```bash
sudo nano /etc/systemd/system/vogel-kamera-manual.service
```

Inhalt:
```ini
[Unit]
Description=Vogel-Kamera MANUAL-RECORD (Pure Video)
After=network.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/vogel-kamera-linux
ExecStart=/usr/bin/python3 /home/pi/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py --enable-audio
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

---

## 💻 Client-PC Setup (Remote Monitoring)

Optional: SSH-basierte Remote-Kontrolle vom Client-PC.

### 1. Client-Installation

```bash
# Auf Client-PC:
cd unified-monitor-client
python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

### 2. Config Datei erstellen

```bash
cp unified_monitor_client/.env.example .env
nano .env

# Eintragen:
# SSH_HOST=raspberrypi-5-ai-had
# SSH_USER=pi
# SSH_PORT=22
# SCRIPT_PATH=/home/pi/vogel-kamera-linux/raspberry-pi-scripts/
```

### 3. Starten

```bash
# AUTO-RECORD starten:
./start-unified-monitoring.sh auto

# MANUAL-RECORD starten:
./start-unified-monitoring.sh manual

# Monitoring beenden:
./stop-unified-monitoring.sh
```

---

## 🧪 Erste Tests

### Test 1: Kamera-OK?

```bash
# Auf Raspberry Pi:
libcamera-hello -t 5000
# Sollte 5 Sekunden Kamera-Preview zeigen
```

### Test 2: AUTO-RECORD Mode

```bash
# 30 Sekunden Test:
python3 raspberry-pi-scripts/unified-camera-monitor-auto.py

# Logs prüfen:
tail -f /tmp/monitor.log
```

### Test 3: MANUAL-RECORD Mode

```bash
# 1 Minute Video-Test:
python3 raspberry-pi-scripts/unified-camera-monitor.py --duration 60

# Videodatei prüfen:
ls -lh ~/Videos/vogel-kamera-linux/manual-record/*.mp4 | head -1
```

### Test 4: Audio Recording

```bash
# Mit Audio (braucht arecord oder ffmpeg):
python3 raspberry-pi-scripts/unified-camera-monitor.py \
    --duration 30 \
    --enable-audio

# Nach Recording: .mp4 mit Audio-Track üprüfen:
ffprobe output.mp4 | grep "Audio"
```

---

## ⚙️ Konfiguration & Parameter

### Wichtige .env Variablen

Erstelle `~/.env` auf Raspberry Pi:

```bash
# Primärer Modus (AUTO oder MANUAL)
RECORDING_MODE=AUTO

# Pfade
VIDEO_DIR=/home/pi/Videos/vogel-kamera-linux
LOG_DIR=/home/pi/Logs/vogel-kamera-linux

# AUTO-RECORD Parameter
YOLO_THRESHOLD=0.5
DETECTION_COOLDOWN=5
TRIGGER_BEFORE_DETECTION=8

# Audio
ENABLE_AUDIO=true
AUDIO_DEVICE=default  # oder alsa device string

# 4K MODE (AUTO-RECORD)
VIDEO_WIDTH=4096
VIDEO_HEIGHT=2160
VIDEO_FPS=25

# Timeouts
CONVERSION_TIMEOUT=600  # 10 min max ffmpeg
ffmpeg_TIMEOUT=300     # 5 min für audio
```

---

## ✅ Verifikations-Checkliste

- [ ] Python 3.11+ installiert
- [ ] Repository geklont
- [ ] Abhängigkeiten installiert (`requirements-pi.txt`)
- [ ] Libcamera Kamera erkannt (`libcamera-hello`)
- [ ] AUTO-RECORD Test erfolgreich (30 sec)
- [ ] MANUAL-RECORD Test erfolgreich (60 sec)
- [ ] Audio-Test erfolgreich (mit `--enable-audio`)
- [ ] SSH funktioniert (wenn Remote-Monitoring gewünscht)
- [ ] Video-Dateien erstellt (`~/Videos/vogel-kamera-linux/`)

## 🐛 Häufige Installationsprobleme

### "No cameras detected"
```bash
# Pi Kamera nicht aktiviert:
sudo raspi-config
# → Interface Options → Legacy Camera → Enable
# Dann reboot:
sudo reboot
```

### "picamera2 not found"
```bash
# Bullseye/Bookworm:
sudo apt-get install -y python3-picamera2

# Oder:
pip install picamera2
```

### "YOLO26n Download fehlgeschlagen"
```bash
# Manueller Download:
mkdir -p ~/.cache/ultralytics/models
cd ~/.cache/ultralytics/models
wget https://github.com/ultralytics/assets/releases/download/v8.1.0/yolov8n.pt

# Check:
ls -lh yolov8n.pt
```

### "FFmpeg Audio-Track leer"
```bash
# Audio-Tools fehlen:
sudo apt-get install -y alsa-utils ffmpeg

# Check:
which ffmpeg
which arecord

# Test:
ffmpeg -f alsa -i default -t 5 test.wav
```

### SSH Timeout bei AUTO-RECORD >15 Min
```bash
# SSH Keep-Alive vom Client erhöhen:
ssh -o ServerAliveInterval=5 -o ServerAliveCountMax=10 pi@raspberrypi-5-ai-had

# Oder in ~/.ssh/config:
Host vogel-pi
    ServerAliveInterval 5
    ServerAliveCountMax 10
```

---

## 📚 Nächste Schritte

Nach erfolgreicher Installation:

1. **Lese [[Configuration]]** - Erweiterte Parameter
2. **Lese [[Recording Modes]]** - AUTO vs MANUAL Vergleich
3. **Lese [[Usage Examples]]** - Praktische Beispiele
4. **Lese [[Troubleshooting]]** - Falls Fehler auftreten

---

**📝 Hinweis:** Dieses Guide ist für v2.1.0. Für ältere Versionen siehe [[Changelog]].

# pip aktualisieren
pip install --upgrade pip

# Einzelne Pakete installieren
pip install paramiko scp tqdm python-dotenv qrcode[pil]
pip install opencv-python ultralytics  # Für Auto-Trigger
pip install google-api-python-client  # Für YouTube-Stats
```

### SSH-Verbindung schlägt fehl
```bash
# SSH-Service prüfen
sudo systemctl status ssh

# Firewall prüfen
sudo ufw status

# IP-Adresse prüfen
ip addr show
```

### Kamera nicht gefunden
```bash
# Kamera-Status prüfen
rpicam-hello --list-cameras

# Kamera-Interface aktivieren
sudo raspi-config
```

## 📚 Weiterführende Links

- **[[Configuration]]** - Detaillierte Konfiguration
- **[[Hardware Setup]]** - Hardware-spezifische Einrichtung
- **[[Troubleshooting]]** - Problemlösungen
- **[[Usage Examples]]** - Erste Schritte nach der Installation

---

💡 **Tipp:** Bei Problemen schauen Sie zuerst in die [[Troubleshooting]]-Seite!