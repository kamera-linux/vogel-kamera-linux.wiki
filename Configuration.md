# ⚙️ Configuration

Detaillierte Anleitung zur Konfiguration von Vogel-Kamera-Linux.

## 📄 .env-Datei Konfiguration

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