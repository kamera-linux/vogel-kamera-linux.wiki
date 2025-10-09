# 🔧 Troubleshooting

Lösungen für häufige Probleme bei Vogel-Kamera-Linux.

## 🚨 Häufige Probleme

### ❌ "Hostname nicht konfiguriert"

**Problem:** `.env`-Datei fehlt oder ist nicht korrekt konfiguriert.

**Lösung:**
```bash
# 1. Prüfen ob .env existiert
ls -la python-skripte/.env

# 2. Falls nicht vorhanden, erstellen
cp python-skripte/.env.example python-skripte/.env

# 3. Konfiguration bearbeiten
nano python-skripte/.env

# 4. Konfiguration testen
python python-skripte/config.py
```

### ❌ SSH-Verbindung fehlgeschlagen

**Symptome:**
- "Permission denied (publickey)"
- "Connection refused"
- "No route to host"

**Diagnose:**
```bash
# SSH-Verbindung mit Debug-Informationen testen
ssh -v -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname

# Ping-Test
ping your-raspberry-pi-hostname

# Port-Test
nc -zv your-raspberry-pi-hostname 22
```

**Lösungen:**

1. **SSH-Schlüssel-Berechtigung:**
```bash
chmod 600 ~/.ssh/id_rsa_rpi
chmod 644 ~/.ssh/id_rsa_rpi.pub
```

2. **SSH-Service auf Raspberry Pi prüfen:**
```bash
sudo systemctl status ssh
sudo systemctl enable ssh
sudo systemctl start ssh
```

3. **Firewall prüfen:**
```bash
# Auf dem Raspberry Pi
sudo ufw status
sudo ufw allow ssh
```

### ❌ "python-dotenv not found"

**Problem:** Python-Abhängigkeiten nicht installiert.

**Lösung:**
```bash
# Virtuelle Umgebung erstellen (empfohlen)
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# oder: venv\Scripts\activate  # Windows

# Alle Abhängigkeiten installieren
pip install -r requirements.txt

# Oder einzeln:
pip install python-dotenv paramiko scp tqdm qrcode[pil]

# Python-Version prüfen
python3 --version  # Sollte >= 3.8 sein
```

### ❌ Kamera nicht gefunden

**Symptome:**
- "No cameras available"
- "Camera initialization failed"

**Diagnose:**
```bash
# Auf dem Raspberry Pi:
rpicam-hello --list-cameras
lsusb  # Für USB-Kameras
```

**Lösungen:**

1. **Kamera-Interface aktivieren:**
```bash
sudo raspi-config
# → Interface Options → Camera → Enable
sudo reboot
```

2. **USB-Kamera-Test:**
```bash
# Verfügbare Video-Geräte anzeigen
ls /dev/video*

# Test mit v4l2
v4l2-ctl --list-devices
```

### ❌ Audio-Gerät nicht gefunden

**Diagnose:**
```bash
# Auf dem Raspberry Pi:
arecord -l
arecord -L
```

**Lösung:**
```bash
# USB-Audio-Interface verwenden
sudo nano /etc/asound.conf

# Inhalt:
pcm.!default {
    type hw
    card 1  # USB-Audio-Karte
}
ctl.!default {
    type hw
    card 1
}
```

## 🐛 Spezifische Fehlermeldungen

### "Remote directory does not exist"

**Lösung:**
```bash
# Verzeichnisse auf Raspberry Pi erstellen
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname \
    "mkdir -p ~/Videos/Vogelhaus/{AI-HAD,Audio,Zeitlupe} ~/Audio/Kamerawagen"
```

### "SCP transfer failed"

**Ursachen:**
- Speicherplatz voll
- Berechtigungsfehler
- Netzwerkprobleme

**Diagnose:**
```bash
# Speicherplatz prüfen
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "df -h"

# Berechtigungen prüfen
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "ls -la ~/Videos/"
```

### "Command timed out"

**Problem:** Netzwerk-Timeout oder überlasteter Raspberry Pi.

**Lösungen:**
```bash
# SSH-Timeout erhöhen in ~/.ssh/config
Host vogelkamera
    ServerAliveInterval 60
    ServerAliveCountMax 3
    ConnectTimeout 30

# Oder im Skript:
# Kürzere Aufnahmen verwenden
--duration 1  # Statt --duration 60
```

## ⚡ Performance-Probleme

### Langsame Übertragung

**Optimierungen:**
```bash
# SSH-Kompression aktivieren
ssh -C -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname

# Niedrigere Qualität verwenden
--width 1280 --height 720  # Statt 4K
--fps 15  # Statt 30
--codec h264  # Statt h265
```

### Hohe CPU-Last

**Raspberry Pi entlasten:**
```bash
# GPU-Split erhöhen
sudo raspi-config
# → Advanced Options → Memory Split → 128

# CPU-Taktung prüfen
vcgencmd measure_clock arm
vcgencmd measure_temp
```

## 🔍 Debug-Techniken

### Logging aktivieren
```bash
# Detaillierte Ausgabe
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 1 \
    --width 1920 \
    --height 1080 \
    --verbose  # Falls verfügbar

# Oder mit Python-Logging:
python -v python-skripte/config.py
```

### Netzwerk-Diagnose
```bash
# Latenz messen
ping -c 10 your-raspberry-pi-hostname

# Bandbreite testen
iperf3 -c your-raspberry-pi-hostname

# SSH-Verbindung überwachen
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "top"
```

### Konfiguration prüfen
```bash
# Umgebungsvariablen anzeigen
python -c "from python-skripte.config import Config; c=Config(); print(vars(c))"

# SSH-Konfiguration testen
ssh -T -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname
```

## 🛠️ System-Diagnose

### Python-Umgebung
```bash
# Python-Version und Pakete
python --version
pip list | grep -E "(paramiko|scp|tqdm|dotenv|qrcode)"

# Virtual Environment Status
which python
echo $VIRTUAL_ENV
```

### Raspberry Pi Status
```bash
# System-Info
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "uname -a"

# Temperatur und Spannung
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "vcgencmd measure_temp && vcgencmd measure_volts"

# Speicher-Status
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "free -h"
```

## 📊 Log-Analyse

### SSH-Logs
```bash
# Auf dem Raspberry Pi:
sudo tail -f /var/log/auth.log | grep ssh

# Fehlgeschlagene Verbindungen
sudo grep "authentication failure" /var/log/auth.log
```

### System-Logs
```bash
# Kernel-Messages
dmesg | grep -i camera

# Service-Status
journalctl -u ssh.service
```

## 🆘 Notfall-Kommandos

### System zurücksetzen
```bash
# SSH-Konfiguration zurücksetzen
rm ~/.ssh/known_hosts
ssh-keygen -R your-raspberry-pi-hostname

# .env-Datei neu erstellen
rm python-skripte/.env
cp python-skripte/.env.example python-skripte/.env
```

### Emergency-Zugang
```bash
# Passwort-Authentifizierung temporär aktivieren
# Auf dem Raspberry Pi:
sudo nano /etc/ssh/sshd_config
# PasswordAuthentication yes
sudo systemctl restart ssh
```

## 📞 Support-Informationen sammeln

### Diagnose-Skript
```bash
#!/bin/bash
# debug_info.sh

echo "=== Vogel-Kamera-Linux Debug Info ==="
echo "Datum: $(date)"
echo

echo "=== Python-Umgebung ==="
python --version
pip list | grep -E "(paramiko|scp|tqdm|dotenv|qrcode)"
echo

echo "=== Konfiguration ==="
python python-skripte/config.py 2>&1
echo

echo "=== SSH-Test ==="
ssh -o ConnectTimeout=5 -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname "echo 'SSH OK'" 2>&1
echo

echo "=== System-Info ==="
uname -a
df -h
```

## 📚 Weiterführende Links

- **[[Installation Guide]]** - Neuinstallation
- **[[Configuration]]** - Konfiguration überprüfen
- **[[FAQ]]** - Frequently Asked Questions
- **[[GitHub Issues]](https://github.com/kamera-linux/vogel-kamera-linux/issues)** - Community-Support

---

💡 **Tipp:** Bei hartnäckigen Problemen erstellen Sie ein [GitHub Issue](https://github.com/kamera-linux/vogel-kamera-linux/issues) mit den Debug-Informationen!