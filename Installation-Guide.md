# 🛠️ Installation Guide

Komplette Anleitung zur Installation von Vogel-Kamera-Linux auf Ihrem System.

## 📋 Voraussetzungen

### Hardware
- **Raspberry Pi 5** (empfohlen) oder Pi 4
- **Kamera-Modul** (Pi Camera oder USB-Kamera)
- **USB-Mikrofon** für Audioaufnahmen
- **MicroSD-Karte** (min. 32GB, Klasse 10)
- **Stabile Netzwerkverbindung** (Ethernet oder WLAN)
- **🆕 3D-gedruckte Gehäuse** (optional) - Siehe [[3D Konstruktion]] für CAD-Dateien

### Software
- **Raspberry Pi OS** (aktuelle Version)
- **Python 3.11+** (erforderlich für zoneinfo-Modul)
- **SSH aktiviert** auf dem Raspberry Pi
- **Git** für das Klonen des Repositories

## 🚀 Schritt-für-Schritt Installation

### 1. Repository klonen
```bash
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux
```

### 2. Version prüfen
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --version
# Ausgabe: Vogel-Kamera-Linux v1.2.0 (06.10.2025)
```

### 3. Virtuelle Umgebung erstellen (empfohlen)
```bash
# Virtuelle Umgebung erstellen
python3 -m venv venv

# Virtuelle Umgebung aktivieren
source venv/bin/activate  # Linux/macOS
# oder: venv\Scripts\activate  # Windows
```

### 3. Python-Abhängigkeiten installieren
```bash
# Alle Pakete auf einmal installieren (empfohlen)
pip install -r requirements.txt

# Oder manuell einzeln (v1.2.0 Dependencies):
pip install paramiko scp tqdm python-dotenv qrcode[pil]
pip install opencv-python ultralytics  # Für Auto-Trigger System
pip install google-api-python-client  # Für YouTube-Stats (optional)

# Python 3.11+ beinhaltet zoneinfo bereits (Standard-Bibliothek)
```

### 4. Konfiguration erstellen
```bash
# Kopiere die Beispiel-Konfiguration
cp python-skripte/.env.example python-skripte/.env

# Bearbeite die Konfiguration mit deinen Daten
nano python-skripte/.env
```

### 5. Konfiguration testen
```bash
python python-skripte/config.py
```

**Erfolgreiche Ausgabe:**
```
✅ Konfiguration erfolgreich geladen
✅ SSH-Verbindung erfolgreich getestet
✅ Remote-Pfade existieren
```

## ⚙️ Raspberry Pi Setup

### SSH aktivieren
```bash
# Auf dem Raspberry Pi:
sudo systemctl enable ssh
sudo systemctl start ssh
```

### Kamera aktivieren
```bash
# Kamera-Interface aktivieren
sudo raspi-config
# → Interface Options → Camera → Enable
```

### Verzeichnisse erstellen
```bash
# Auf dem Raspberry Pi:
mkdir -p ~/Videos/Vogelhaus/AI-HAD
mkdir -p ~/Videos/Vogelhaus/Zeitlupe
mkdir -p ~/Audio/Kamerawagen
```

## 🔑 SSH-Schlüssel Setup

### 1. SSH-Schlüssel generieren
```bash
# Auf dem lokalen Computer:
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_rpi
```

### 2. Öffentlichen Schlüssel übertragen
```bash
# Schlüssel auf Raspberry Pi kopieren:
ssh-copy-id -i ~/.ssh/id_rsa_rpi.pub pi@your-raspberry-pi-hostname
```

### 3. Verbindung testen
```bash
ssh -i ~/.ssh/id_rsa_rpi pi@your-raspberry-pi-hostname
```

## 🧪 Erste Testaufnahme

### Audio-Test (1 Minute)
```bash
python python-skripte/ai-had-audio-remote-param-vogel-libcamera-single.py --duration 1
```

### Video-Test mit KI (1 Minute, HD)
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 1 \
    --width 1920 \
    --height 1080
```

### Version prüfen
```bash
python python-skripte/ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --version
# Ausgabe: Vogel-Kamera-Linux v1.2.0 (06.10.2025)
```

## ✅ Installation verifizieren

### Checkliste
- [ ] Repository erfolgreich geklont
- [ ] Alle Python-Abhängigkeiten installiert
- [ ] .env-Datei konfiguriert
- [ ] SSH-Verbindung funktioniert
- [ ] Kamera-Test erfolgreich
- [ ] Audio-Test erfolgreich

## 🐛 Häufige Installationsprobleme

### Python-Pakete fehlen
```bash
# Python-Version prüfen (min. 3.11 erforderlich)
python3 --version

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