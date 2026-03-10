# ⚙️ Configuration v2.1.1

Konfiguration und CLI-Parameter für vogel-kamera-linux v2.1.1 Python-basierte Client-Orchestrierung.

> ℹ️ **v2.1.1:** Neuer unified_monitor_client.py mit Detect-and-Record Mode.  
> Befehle laufen auf deinem PC/Laptop, nicht auf dem Raspberry Pi.

---

## 🆕 DETECT-AND-RECORD Mode (v2.1.1 - EMPFOHLEN!)

Zwei-Phasen: Vogelerkennung → automatische Aufnahme.

### Grundlegende Verwendung
```bash
cd ~/vogel-kamera-linux/unified-monitor-client
python3 unified_monitor_client.py normal --detect-and-record [OPTIONS]
```

### Verfügbare Parameter

| Parameter | Standard | Range | Beschreibung |
|-----------|----------|-------|--------------|
| `--threshold` | 0.5 | 0.1-1.0 | KI-Confidence Schwellenwert (höher = strengere Filterung) |
| `--cooldown` | 15 | 1-300 | Sekunden zwischen Aufnahmen |
| `--trigger` | 1.0 | 0.1-10.0 | Sekunden Vogel sichtbar zum Triggern |
| `--duration` | 30 | 1-3600 | Aufnahmedauer pro Vogel (Sekunden) |
| `--repeat` | false | true | Endlosschleife (drücke Ctrl+C zum Beenden) |
| `--verbose` | false | true | Debug-Output |

### Praktische Beispiele

```bash
# Standard: Einmalige Session
python3 unified_monitor_client.py normal --detect-and-record

# Mit Schleife: Endlosbeobachtung
python3 unified_monitor_client.py normal --detect-and-record --repeat

# Empfindlicher (mehr Detektionen)
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.3 \
  --cooldown 5 \
  --trigger 0.5 \
  --duration 60 \
  --repeat

# Selektiv (nur starke Erkennungen)
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.7 \
  --cooldown 30 \
  --trigger 2.0 \
  --duration 45 \
  --repeat

# 4K Version
python3 unified_monitor_client.py 4k \
  --detect-and-record \
  --threshold 0.4 \
  --duration 30 \
  --repeat

# Slow-Motion
python3 unified_monitor_client.py slowmo \
  --detect-and-record \
  --threshold 0.4 \
  --duration 30 \
  --repeat
```

---

## 🔍 AUTO-RECORD Mode (Legacy - veraltet)

⚠️ Älter, kann zu Verarbeitungsproblemen führen. Nutze stattdessen `--detect-and-record`.

```bash
python3 unified_monitor_client.py normal --auto-record --threshold 0.5 --repeat
```

---

## 📹 MANUAL-RECORD Mode

Direkte Aufnahmen ohne AI.

### Grundlegende Verwendung
```bash
python3 unified_monitor_client.py [MODE] --manual-record [OPTIONS]
```

### Verfügbare Parameter

| Parameter | Standard | Range | Beschreibung |
|-----------|----------|-------|--------------|
| `--duration` | 60 | 1-3600 | Aufnahme-Dauer in Sekunden |
| `--resolution` | 1080p | 480p/720p/1080p/2k/4k | Video-Auflösung |
| `--fps` | 30 | 1-120 | Frames per Second |
| `--bitrate` | auto | 1000-15000 | Bitrate in kbps |
| `--audio-only` | false | true | Nur Audio aufnehmen |

### Praktische Beispiele

```bash
# Quick Test (5 Sekunden)
python3 unified_monitor_client.py normal --manual-record --duration 5

# Standard 1 Minute
python3 unified_monitor_client.py normal --manual-record --duration 60

# 4K Cinema (30s hochwertig)
python3 unified_monitor_client.py 4k --manual-record --duration 30

# Slow-Motion (120fps)
python3 unified_monitor_client.py slowmo --manual-record --duration 20 --fps 120

# Nur Audio (Vogelgesang)
python3 unified_monitor_client.py normal --manual-record --duration 600 --audio-only

# Lange Session (1 Stunde)
python3 unified_monitor_client.py normal --manual-record --duration 3600
```

---

## 🎬 Aufnahme-Modi (Kamera-Profile)

Der erste Parameter definiert die Kamera-Einstellungen:

### mode: `normal` (Standard)
```bash
python3 unified_monitor_client.py normal ...
```
- **Auflösung:** 1920x1080 (FHD)
- **FPS:** 30
- **Use-Case:** Allgemeine Vogelaufnahmen

### mode: `slowmo` (Zeitlupe)
```bash
python3 unified_monitor_client.py slowmo ...
```
- **Auflösung:** 1536x864
- **FPS:** 60
- **Use-Case:** Flugbewegungen analysieren

### mode: `4k` (Cinema)
```bash
python3 unified_monitor_client.py 4k ...
```
- **Auflösung:** 4096x2160
- **FPS:** 25 (bei 4K empfohlen)
- **Use-Case:** YouTube/Publikation

### mode: `test` (Test)
```bash
python3 unified_monitor_client.py test
```
- **Dauer:** 5 Sekunden
- **Use-Case:** Verbindung testen

---

## 🔐 SSH Client-Konfiguration

Die `unified_monitor_client/.env` Datei auf **deinem PC** verwenden:

### Setup

Datei erstellen: `unified-monitor-client/.env`
```bash
# SSH-Verbindung zu deinem Raspberry Pi
SSH_KEY=~/.ssh/id_rsa_pi              # Dein SSH Private-Key
SSH_USER=<your-username>              # Benutzername auf Pi
SSH_HOST=your-raspberry-pi            # Hostname oder IP

# Remote Pfade auf dem Pi
SCRIPT_PATH=/home/<your-username>/vogel-kamera-linux/

# Local Pfade auf deinem PC
VIDEO_OUTPUT_PATH=~/Videos/Vogelhaus
LOG_OUTPUT_PATH=~/Logs/vogel-kamera
```

### ~/.ssh/config (Optional, für SSH-Aliase)

```bash
Host vogel-pi
    HostName your-raspberry-pi
    User <your-username>
    Port 22
    IdentityFile ~/.ssh/id_rsa_pi
    ServerAliveInterval 5
    ServerAliveCountMax 10
```

### Berechtigungen setzen
```bash
chmod 600 unified-monitor-client/.env  # .env ist sensitiv!
chmod 600 ~/.ssh/id_rsa_pi             # Private-Key schützen
chmod 644 ~/.ssh/id_rsa_pi.pub
```

---

## 🎯 Empfohlene Konfigurationen

### 24/7 Vogelbeobachtung (Detect-and-Record Loop)
```bash
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.5 \
  --cooldown 15 \
  --trigger 1.0 \
  --duration 30 \
  --repeat
```
**Für:** Kontinuierliche Überwachung  
**Video-Größe:** ~1-2MB pro 30s Aufnahme

### Morgen Session (Sensitive)
```bash
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.3 \
  --cooldown 5 \
  --trigger 0.5 \
  --duration 60 \
  --repeat
```
**Für:** 6-10 Uhr Morning Activity  
**Videos:** Viele, auch kleinere Vögel

### Nacht Session (Konservativ)
```bash
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.7 \
  --cooldown 30 \
  --trigger 2.0 \
  --duration 45 \
  --repeat
```
**Für:** Night-Monitoring  
**Fehler:** Weniger False Positives

### 4K Publication Quality
```bash
python3 unified_monitor_client.py 4k \
  --detect-and-record \
  --threshold 0.4 \
  --cooldown 20 \
  --trigger 1.0 \
  --duration 60 \
  --repeat
```
**Für:** YouTube/Social Media  
**Video-Größe:** ~50-100MB pro 60s

### Geplante tägliche Aufnahme (Manual)
```bash
python3 unified_monitor_client.py normal \
  --manual-record \
  --duration 3600
```
**Für:** Jeden Tag 1 Stunde aufnehmen  
**Time:** Cron-Job für Automation

---

## 🔧 Environment Variablen (.env)

Vollständige `.env` Template für `unified-monitor-client/`:

```bash
# === SSH CONFIGURATION ===
SSH_KEY=~/.ssh/your-ssh-key
SSH_USER=<your-username>
SSH_HOST=your-raspberry-pi
SSH_PORT=22

# === REMOTE PATHS (auf dem Pi) ===
REMOTE_SCRIPT_DIR=/home/<your-username>/vogel-kamera-linux/unified-monitor-client/
REMOTE_VIDEO_DIR=/home/<your-username>/Videos/Vogelhaus
REMOTE_LOG_DIR=/home/<your-username>/Logs/vogel-kamera

# === LOCAL PATHS (auf deinem PC) ===
LOCAL_VIDEO_DIR=~/Videos/Vogelhaus
LOCAL_LOG_DIR=~/Logs/vogel-kamera

# === CONNECTION TIMEOUTS ===
SSH_CONNECT_TIMEOUT=10
SSH_COMMAND_TIMEOUT=600

# === DETECTION DEFAULTS ===
DEFAULT_THRESHOLD=0.5
DEFAULT_COOLDOWN=15
DEFAULT_TRIGGER=1.0
DEFAULT_DURATION=30

# === VIDEO SYNC ===
RSYNC_ENABLED=true
RSYNC_ARGS=-avz --progress
```

---

## 📝 Parameter-Erklärungen

### Detection Parameters

**`--threshold VALUE`** (0.1-1.0)
- **0.3**: Sehr empfindlich → viele False Positives + mehr Vögel
- **0.5**: Balanced (Standard) → guter Mix
- **0.7**: Selektiv → nur sichere Erkennungen
- **0.9**: Sehr selektiv → wenige Videos

**`--cooldown SECONDS`** (1-300)
- Wartezeit nach erfolgreicher Aufnahme
- Höher = weniger Videos, weniger Speicher
- Niedriger = mehr Videos, potentiell mehrere Vögel gleichzeitig

**`--trigger SECONDS`** (0.1-10.0)
- Wie lange Vogel sichtbar sein muss zum Triggern
- Höher = nur längere Erkennungen
- Niedriger = auch kurze Durchflüge erfassen

**`--duration SECONDS`** (1-3600)
- Wie lange pro erkanntem Vogel aufgenommen wird
- Höher = längere Sessions pro Vogel
- Niedriger = kurze Clips, weniger Speicher

**`--repeat`**
- Endlosschleife aktivieren
- Drücke **Ctrl+C** zum sauberen Beenden (v2.1.1!)

---

## 🐛 Troubleshooting

### SSH-Verbindung testen
```bash
# Von deinem PC aus
ssh -i ~/.ssh/your-ssh-key <your-username>@your-raspberry-pi -c "echo OK"
```

### Python Dependencies überprüfen
```bash
cd unified-monitor-client
pip install -r requirements.txt
```

### .env Berechtigungen
```bash
chmod 600 .env  # Nur du kann lesen/schreiben
```

### Logs anschauen (lokal auf PC)
```bash
tail -f ~/Logs/vogel-kamera/unified-monitor.log
```

### Alte Prozesse killen (falls Device busy)
```bash
ssh <your-username>@your-raspberry-pi "ps aux | grep unified-camera-monitor"
```

---

## 📖 Weitere Dokumentation

- **[[Usage-Examples]]** - Praktische Beispiele
- **[[Command-Reference]]** - Vollständige Befehlsliste
- **[Quick Reference v2.1.1](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/QUICK_REFERENCE_v2.1.1.md)** - Schnelle Übersicht

---

**Made with ❤️ for Bird Lovers** 🐦  
Version: 2.1.1 | Configuration für unified_monitor_client.py
