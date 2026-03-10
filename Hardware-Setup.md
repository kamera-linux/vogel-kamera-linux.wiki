# 🔧 Hardware Setup

Komplette Anleitung für die Hardware-Einrichtung Ihres Vogel-Kamera-Systems.

## 📋 Benötigte Hardware

### 🖥️ Hauptkomponenten
| Komponente | Modell | Beschreibung |
|------------|--------|--------------|
| **Computer** | Raspberry Pi 5 (empfohlen) | Minimum: Raspberry Pi 4B mit 4GB RAM |
| **Kamera** | Raspberry Pi Camera Module 3 | Oder kompatible USB-Kamera |
| **Audio** | USB-Mikrofon | Für Audioaufnahmen |
| **Speicher** | microSD (32GB+) | Schnelle Klasse 10 oder besser |
| **Stromversorgung** | USB-C 5V/3A | Offizielle Raspberry Pi Stromversorgung |

### 🔌 Zusätzliche Hardware
- **Ethernet-Kabel** oder **WLAN-Adapter**
- **HDMI-Kabel** für initiale Einrichtung
- **Tastatur & Maus** für Setup
- **Gehäuse** für Raspberry Pi (wetterfest für Außeneinsatz)
- **microSD-Kartenleser**

### 🔧 3D-Gedruckte Komponenten ⭐ **Neu in v1.1.7**
- **Vogelhaus mit Kamera + Raspi** - All-in-One Komplettlösung
- **Vogelhaus mit Kamera** - Modulare Kamera-Integration
- **CAD-Dateien:** [Verfügbar im 3D-Konstruktion Ordner](https://github.com/kamera-linux/vogel-kamera-linux/tree/main/3d-konstruktion)
- **Material:** PETG oder ABS für Außeneinsatz empfohlen
- **3D-Drucker:** Standard FDM-Drucker ausreichend

## 🛠️ Raspberry Pi Einrichtung

### 1️⃣ Betriebssystem Installation
```bash
# Raspberry Pi Imager herunterladen
# https://www.raspberrypi.com/software/

# Empfohlenes OS: Raspberry Pi OS (64-bit)
# SSH aktivieren während der Installation
```

### 2️⃣ Erste Konfiguration
```bash
# Nach dem ersten Boot
sudo raspi-config

# Wichtige Einstellungen:
# - SSH aktivieren (Interface Options > SSH > Enable)
# - Kamera aktivieren (Interface Options > Camera > Enable)
# - GPU Memory auf 128MB setzen (Advanced Options > Memory Split)
# - VNC aktivieren für Remote-Desktop (Interface Options > VNC)
```

### 3️⃣ System aktualisieren
```bash
sudo apt update && sudo apt upgrade -y
sudo reboot
```

## 📷 Kamera-Setup

### 🎥 Raspberry Pi Camera Module
```bash
# Kamera-Status prüfen
libcamera-hello --list-cameras

# Test-Aufnahme
libcamera-still -o test.jpg
libcamera-vid -t 10000 -o test.h264

# Kamera-Konfiguration überprüfen
vcgencmd get_camera
```

### 📊 Kamera-Auflösungen
| Modus | Auflösung | FPS | Verwendung |
|-------|-----------|-----|------------|
| **4K** | 3840×2160 | 30 | Hohe Qualität |
| **1080p** | 1920×1080 | 60 | Standard Video |
| **720p** | 1280×720 | 120 | Zeitlupe |
| **480p** | 640×480 | 200+ | Test/Debug |

### 🔧 Kamera-Optimierung
```bash
# GPU Memory für bessere Performance
echo 'gpu_mem=128' | sudo tee -a /boot/config.txt

# Kamera-spezifische Einstellungen
echo 'camera_auto_detect=1' | sudo tee -a /boot/config.txt
echo 'dtoverlay=imx708' | sudo tee -a /boot/config.txt  # Für Camera Module 3

sudo reboot
```

## 🎙️ Audio-Setup

### 🔌 USB-Mikrofon konfigurieren
```bash
# Audio-Geräte anzeigen
arecord -l

# Audio-Test
arecord -D hw:1,0 -f cd test.wav -d 5
aplay test.wav

# Audio-Qualität einstellen
# 44.1kHz, 16-bit, Mono für Vogelaufnahmen optimal
```

### 🎛️ Audio-Optimierung
```bash
# ALSA-Konfiguration
sudo nano /etc/asound.conf

# Inhalt:
pcm.!default {
    type hw
    card 1
    device 0
}
ctl.!default {
    type hw
    card 1
}
```

## 🌐 Netzwerk-Setup

### 📡 WLAN-Konfiguration
```bash
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

# Inhalt:
network={
    ssid="IhrWLANName"
    psk="IhrWLANPasswort"
}
```

### 🔒 SSH-Konfiguration
```bash
# SSH-Schlüssel generieren (auf Client-Computer)
ssh-keygen -t rsa -b 4096 -C "vogel-kamera"

# Öffentlichen Schlüssel auf Raspberry Pi kopieren
ssh-copy-id pi@RASPBERRY_PI_IP

# SSH-Konfiguration testen
ssh pi@RASPBERRY_PI_IP
```

## 🏠 Gehäuse & Montage

### 🌧️ Wetterschutz
- **IP65-Gehäuse** für Außenmontage
- **Belüftung** gegen Kondensation
- **Kabel-Durchführungen** wasserdicht
- **Stromversorgung** über PoE oder langes USB-C Kabel

### 📐 Montage-Tipps
```bash
# Kamera-Position optimieren
# - 2-3 Meter Abstand zum Vogelhaus
# - 45° Winkel nach unten
# - Schutz vor direkter Sonneneinstrahlung
# - Freie Sicht ohne Hindernisse
```

## 🔍 Hardware-Tests

### ⚡ Performance-Test
```bash
# CPU-Temperatur prüfen
vcgencmd measure_temp

# GPU-Speicher prüfen
vcgencmd get_mem gpu

# System-Auslastung
htop

# Speicher-Performance
sudo hdparm -t /dev/mmcblk0
```

### 📊 Benchmark-Script
```bash
# Erstelle Test-Script
cat > hardware_test.sh << 'EOF'
#!/bin/bash
echo "=== Hardware-Test ==="
echo "CPU Temperatur: $(vcgencmd measure_temp)"
echo "GPU Speicher: $(vcgencmd get_mem gpu)"
echo "Kamera Status: $(vcgencmd get_camera)"
echo "Netzwerk IP: $(hostname -I)"
echo "Freier Speicher: $(df -h / | tail -1 | awk '{print $4}')"

# Kamera-Test
echo "Teste Kamera..."
libcamera-still -o /tmp/test.jpg --immediate
if [ -f /tmp/test.jpg ]; then
    echo "✅ Kamera funktioniert"
    rm /tmp/test.jpg
else
    echo "❌ Kamera-Problem"
fi

# Audio-Test
echo "Teste Audio..."
timeout 2 arecord -D hw:1,0 -f cd /tmp/test.wav 2>/dev/null
if [ -f /tmp/test.wav ]; then
    echo "✅ Audio funktioniert"
    rm /tmp/test.wav
else
    echo "❌ Audio-Problem"
fi
EOF

chmod +x hardware_test.sh
./hardware_test.sh
```

## 🚨 Fehlerbehebung

### 🎥 Kamera-Probleme
```bash
# Kamera wird nicht erkannt
sudo dmesg | grep -i camera
sudo lsusb  # für USB-Kameras

# Neustart des Kamera-Dienstes
sudo systemctl restart raspberrypi-kernel

# Ribbon-Kabel prüfen (fest eingesteckt?)
```

### 🎙️ Audio-Probleme
```bash
# USB-Audio wird nicht erkannt
sudo dmesg | grep -i audio
sudo lsusb

# Audio-Treiber neu laden
sudo modprobe snd-usb-audio
```

### 🌡️ Überhitzung vermeiden
```bash
# Passive Kühlung
# - Kühlkörper auf CPU
# - Gehäuse mit Belüftung
# - Schatten-Position

# Aktive Kühlung (optional)
echo 'dtoverlay=gpio-fan,gpiopin=18,temp=65000' | sudo tee -a /boot/config.txt
```

## ✅ Checkliste Hardware-Setup

- [ ] Raspberry Pi OS installiert und aktualisiert
- [ ] SSH aktiviert und Schlüssel konfiguriert
- [ ] Kamera erkannt und getestet
- [ ] Audio-Gerät funktioniert
- [ ] Netzwerk-Verbindung stabil
- [ ] GPU-Speicher auf 128MB gesetzt
- [ ] Gehäuse montiert und wetterfest
- [ ] Performance-Test erfolgreich
- [ ] Alle Tests bestanden

---

**📖 Weiter mit:** [[Configuration]] - Software-Konfiguration
**🔙 Zurück zu:** [[Installation-Guide]] - Haupt-Installation