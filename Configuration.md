# ⚙️ Configuration

Detaillierte Anleitung zur Konfiguration von Vogel-Kamera-Linux.

> **📌 v2.0.1+:** Das Unified Monitoring System nutzt primär **CLI-Parameter** statt .env-Dateien.  
> Legacy-Skripte (v1.x) verwenden weiterhin .env-Konfiguration.

---

## 🎬 Unified Monitor CLI-Parameter (v2.0+)

### Grundlegende Verwendung
```bash
./start-unified-monitoring.sh [MODE] [OPTIONS]
```

### Verfügbare Modi

| Modus | Auflösung | FPS | Beschreibung |
|-------|-----------|-----|--------------|
| `normal` | 1920x1080 | 30 | Standard-Aufnahme (Default) |
| `slowmo` | 1536x864 | 120 | Zeitlupe mit 5 FPS-Varianten (5/10/20/30/120fps) |
| `4k` | 4096x2160 | 25 | Cinema 4K (DCI Standard) |
| `ai-had` | 1920x1080 | 30 | AI-HAD mit Audio-Erkennung |

### CLI-Optionen

| Option | Beschreibung | Standard | Beispiel |
|--------|--------------|----------|----------|
| `-h, --help` | Hilfe anzeigen | - | `./start-unified-monitoring.sh --help` |
| `--threshold VALUE` | Erkennungs-Schwellenwert | 0.5 | `--threshold 0.7` |
| `--cooldown SECONDS` | Cooldown zwischen Aufnahmen | 15 | `--cooldown 5` |
| `--trigger SECONDS` | Trigger-Dauer für Erkennung | 1.0 | `--trigger 0.5` |
| `--audio-threshold VAL` | Audio-Schwellenwert (AI-HAD) | 0.3 | `--audio-threshold 0.25` |

### Umgebungsvariablen (Optional)

| Variable | Beschreibung | Standard |
|----------|--------------|----------|
| `SSH_KEY` | SSH-Schlüssel Pfad | `~/.ssh/id_rsa_ai-had` |
| `SSH_USER` | SSH-Benutzername | `roimme` |
| `SSH_HOST` | Raspberry Pi Hostname | `raspberrypi-5-ai-had` |

### Beispiele
```bash
# Zeitlupe mit höherem Threshold
./start-unified-monitoring.sh slowmo --threshold 0.7 --cooldown 5

# Cinema 4K mit angepassten Parametern
./start-unified-monitoring.sh 4k --threshold 0.6 --trigger 0.3

# AI-HAD mit Audio-Erkennung
./start-unified-monitoring.sh ai-had --audio-threshold 0.25

# Mit alternativer SSH-Konfiguration
SSH_HOST=mein-pi.local ./start-unified-monitoring.sh slowmo
```

---

## 📄 .env-Datei Konfiguration (Legacy v1.x)

Die `.env`-Datei enthält alle wichtigen Konfigurationsparameter für Ihr System.

### Beispiel .env-Datei
```bash
# Raspberry Pi SSH-Verbindungsdetails
RPI_HOSTNAME=your-raspberry-pi-hostname
RPI_USERNAME=pi
SSH_KEY_PATH=~/.ssh/id_rsa_rpi

# Lokale Pfade (~ wird zu Ihrem Home-Verzeichnis expandiert)
BASE_VIDEO_PATH=~/Videos/Vogelhaus

# Remote-Pfade auf dem Raspberry Pi
REMOTE_VIDEO_PATH=/home/pi/Videos/Vogelhaus
REMOTE_AUDIO_PATH=/home/pi/Audio/Kamerawagen
```

## 🔧 Parameter-Referenz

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

- **[[Installation Guide]]** - Grundlegende Installation
- **[[Hardware Setup]]** - Hardware-Konfiguration
- **[[Usage Examples]]** - Konfiguration in der Praxis
- **[[Troubleshooting]]** - Problemlösungen

---

⚠️ **Sicherheitshinweis:** Committen Sie niemals Ihre `.env`-Datei mit echten Zugangsdaten!