# ❓ FAQ

Häufig gestellte Fragen zum Vogel-Kamera-Linux System.

## 🚀 Installation & Setup

### ❓ Welche Hardware benötige ich mindestens?
**Minimum:**
- Raspberry Pi 4B mit 4GB RAM
- Raspberry Pi Camera Module oder USB-Kamera
- microSD 32GB (Klasse 10)
- USB-Mikrofon für Audio

**Empfohlen:**
- Raspberry Pi 5 mit 8GB RAM
- Camera Module 3 (bessere Bildqualität)
- microSD 64GB+ (U3 für 4K)
- Externes USB-SSD für Speicher

### ❓ Funktioniert das System auch mit USB-Kameras?
✅ **Ja**, aber mit Einschränkungen:
- Weniger Kontrolle über Kamera-Parameter
- Möglicherweise niedrigere Auflösungen
- libcamera-Parameter funktionieren nur mit Pi-Kameras
- USB-Kameras: Standard-v4l2-Tools verwenden

### ❓ Kann ich das System ohne Raspberry Pi verwenden?
⚠️ **Teilweise möglich:**
- Skripte sind Linux-spezifisch
- libcamera ist Raspberry Pi-spezifisch
- Für andere Linux-Systeme: ffmpeg/v4l2 anpassen
- Windows/macOS: Komplette Neuentwicklung nötig

### ❓ Wie viel Speicherplatz brauche ich?
**Speicher-Richtwerte:**
- 1080p@30fps: ~100MB/Min
- 4K@15fps: ~200MB/Min  
- Zeitlupe@120fps: ~300MB/Min
- Audio: ~5MB/Min

**Beispiel:** 1 Stunde 4K täglich = ~12GB/Tag = ~360GB/Monat

---

## 🔧 Konfiguration

### ❓ Wo finde ich die .env-Datei?
```bash
# .env-Datei erstellen aus Vorlage
cp .env.example .env

# Bearbeiten
nano .env

# Prüfen ob geladen
python -c "from config import config; print(config.validate_config())"
```

### ❓ SSH-Verbindung funktioniert nicht - was tun?
**Schritt-für-Schritt Diagnose:**
```bash
# 1. SSH-Service prüfen
sudo systemctl status ssh

# 2. Firewall prüfen
sudo ufw status

# 3. Netzwerk-Verbindung testen
ping RASPBERRY_PI_IP

# 4. SSH-Key prüfen
ssh-copy-id pi@RASPBERRY_PI_IP

# 5. Verbose SSH-Test
ssh -v pi@RASPBERRY_PI_IP
```

### ❓ Kamera wird nicht erkannt - Hilfe!
**Diagnose-Schritte:**
```bash
# 1. Kamera-Status prüfen
libcamera-hello --list-cameras

# 2. Hardware-Verbindung
# Ribbon-Kabel fest eingesteckt?
# Kamera-Port am richtigen Anschluss?

# 3. Kamera aktivieren
sudo raspi-config
# Interface Options > Camera > Enable

# 4. Neustarten
sudo reboot

# 5. dmesg prüfen
dmesg | grep -i camera
```

### ❓ Audio-Aufnahme funktioniert nicht?
**Audio-Troubleshooting:**
```bash
# 1. Audio-Geräte anzeigen
arecord -l

# 2. Test-Aufnahme
arecord -D hw:1,0 -f cd test.wav -d 5
aplay test.wav

# 3. ALSA konfigurieren
sudo nano /etc/asound.conf
# [Hardware-Setup-Guide befolgen]

# 4. USB-Audio neu erkennen
sudo modprobe snd-usb-audio
```

---

## 🎥 Aufnahme & Video

### ❓ Warum sind meine Videos so groß?
**Dateigrößen reduzieren:**
```bash
# 1. Niedrigere Auflösung
--width 1920 --height 1080  # Statt 4K

# 2. ROI verwenden
--roi 400,200,1120,680  # Nur wichtigen Bereich

# 3. Niedrigere FPS
--fps 15  # Statt 30

# 4. Kürzere Aufnahmen
--duration 3  # Statt 10 Minuten
```

### ❓ Video ist unscharf oder verwackelt?
**Bildqualität verbessern:**
```bash
# 1. Autofokus optimieren
--autofocus_mode continuous --autofocus_range macro

# 2. Stabilisierung aktivieren
# (Hardware-abhängig)

# 3. Kürzere Belichtung bei Bewegung
# Bessere Lichtverhältnisse schaffen

# 4. Kamera-Halterung stabiler montieren
```

### ❓ Zeitlupe funktioniert nicht richtig?
**Zeitlupe-Probleme lösen:**
```bash
# 1. Niedrigere Auflösung für höhere FPS
--width 1280 --height 720 --fps 120

# 2. --slowmotion Flag verwenden
--slowmotion

# 3. Ausreichende SD-Karten-Geschwindigkeit
# Mindestens U3 für High-FPS

# 4. Performance prüfen
vcgencmd measure_temp
```

### ❓ Warum bricht die Aufnahme ab?
**Häufige Ursachen:**
1. **Speicherplatz voll:** `df -h` prüfen
2. **Überhitzung:** `vcgencmd measure_temp`
3. **SD-Karte zu langsam:** U3-Karte verwenden
4. **Stromversorgung:** Offizielles Netzteil verwenden
5. **SSH-Verbindung:** Netzwerk-Stabilität prüfen

---

## 🤖 KI & Objekterkennung

### ❓ YOLO ist zu langsam auf meinem Pi?
**AI-Performance optimieren:**
```python
# 1. Kleineres Modell verwenden
YOLO('yolov8n.pt')  # Statt yolov8s.pt

# 2. Eingabe-Auflösung reduzieren
results = model(image, imgsz=320)  # Statt 640

# 3. CPU-Threads begrenzen
torch.set_num_threads(2)

# 4. Seltener analysieren
detection_interval = 10  # Statt 5 Sekunden
```

### ❓ Vögel werden nicht erkannt?
**Erkennungs-Probleme:**
```python
# 1. Konfidenz-Schwelle senken
confidence_threshold = 0.3  # Statt 0.5

# 2. Bild-Qualität prüfen
# Gute Beleuchtung, scharfe Bilder

# 3. Objektgröße beachten
# Vögel müssen ausreichend groß im Bild sein

# 4. Verschiedene Modelle testen
YOLO('yolov8s.pt')  # Bessere Genauigkeit
```

### ❓ Zu viele False-Positive Erkennungen?
**Genauigkeit verbessern:**
```python
# 1. Höhere Konfidenz-Schwelle
confidence_threshold = 0.7

# 2. Mindest-Objektgröße definieren
min_bbox_area = 1000  # Pixel

# 3. ROI einschränken
--roi 200,100,1520,880  # Nur relevanten Bereich

# 4. Zeitliche Filterung
# Nur bei mehreren Erkennungen aufnehmen
```

---

## 🌐 Netzwerk & Remote

### ❓ Upload zu YouTube funktioniert nicht?
YouTube-Upload ist **nicht automatisch** implementiert. QR-Codes enthalten nur:
- Link zum YouTube-Kanal
- Projekt-Repository
- Aufnahme-Informationen

**Manueller Upload:**
1. Dateien vom Pi herunterladen
2. Manuell zu YouTube hochladen
3. QR-Code auf Kanallink zeigt

### ❓ Kann ich mehrere Kameras gleichzeitig verwenden?
✅ **Ja, mit Einschränkungen:**
```bash
# Kamera 0 und 1 gleichzeitig
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --cam 0 &

python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --cam 1 &

wait  # Warten bis beide fertig
```

**Limitierungen:**
- Performance-Impact bei parallelen Aufnahmen
- GPU-Memory wird aufgeteilt
- Separate Ordner-Struktur

### ❓ Remote-Verbindung bricht ständig ab?
**Netzwerk-Stabilität:**
```bash
# 1. WLAN-Signal prüfen
iwconfig wlan0

# 2. Powerline/Ethernet bevorzugen
# Stabilere Verbindung als WLAN

# 3. SSH-KeepAlive aktivieren
# ~/.ssh/config:
ServerAliveInterval 60
TCPKeepAlive yes

# 4. Automatisches Reconnect
# Retry-Logik in Skripten implementiert
```

---

## 📊 Performance & Optimierung

### ❓ System läuft langsam - was tun?
**Performance-Optimierung:**
```bash
# 1. Temperatur prüfen
vcgencmd measure_temp
# >70°C = Kühlung verbessern

# 2. SD-Karte prüfen
sudo hdparm -t /dev/mmcblk0
# <20MB/s = bessere Karte verwenden

# 3. RAM-Verbrauch
free -h
# Wenig frei = Prozesse beenden

# 4. CPU-Governor
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

### ❓ Speicherplatz geht zu schnell voll?
**Speicher-Management:**
```bash
# 1. Aufnahme-Qualität reduzieren
--width 1280 --height 720  # Statt 4K

# 2. ROI verwenden
--roi 400,200,1120,680  # 50% weniger Daten

# 3. Automatisches Cleanup
# Alte Aufnahmen >30 Tage löschen

# 4. Externe Festplatte
# USB-SSD für mehr Speicher
```

### ❓ Batterie-Betrieb möglich?
⚠️ **Eingeschränkt möglich:**
- Power-Bank mit 5V/3A für Pi 5
- Reduktion der Performance nötig
- Audio-only Modus für längere Laufzeit
- Solar-Panel für Dauerbetrieb

---

## 🔧 Troubleshooting

### ❓ Skript startet nicht?
**Häufige Fehler:**
```bash
# 1. Virtual Environment erstellen (falls noch nicht vorhanden)
python3 -m venv venv

# 2. Virtual Environment aktivieren
source venv/bin/activate  # Linux/macOS
# oder: venv\Scripts\activate  # Windows

# 3. Dependencies installieren
pip install -r requirements.txt

# 3. .env-Datei prüfen
cp .env.example .env
nano .env

# 4. Konfiguration validieren
python -c "from config import config; print(config.validate_config())"
```

### ❓ ModuleNotFoundError beim Start?
```bash
# Python-Pakete prüfen
pip list | grep -E "(paramiko|scp|tqdm)"

# Fehlende Pakete installieren
pip install paramiko scp tqdm python-dotenv qrcode

# Virtual Environment neu erstellen
rm -rf venv
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### ❓ Kein QR-Code wird generiert?
```bash
# QR-Code Dependencies
pip install "qrcode[pil]"

# PIL/Pillow prüfen
python -c "from PIL import Image; print('OK')"

# Manuelle QR-Code Erstellung testen
python -c "import qrcode; qr = qrcode.make('Test'); qr.save('test.png')"
```

---

## 📚 Erweiterte Nutzung

### ❓ Kann ich das System automatisieren?
✅ **Ja, mit Cron-Jobs:**
```bash
# Crontab bearbeiten
crontab -e

# Täglich um 6 Uhr
0 6 * * * cd /pfad/zum/projekt && source venv/bin/activate && python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 30

# Stündliche Audio-Aufnahme
0 * * * * cd /pfad/zum/projekt && source venv/bin/activate && python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 5
```

### ❓ Integration in Smart-Home-System?
**Mögliche Integrationen:**
- **Home Assistant:** Python-Skripte als Services
- **Node-RED:** HTTP-Calls zu Raspberry Pi
- **MQTT:** Status-Updates und Trigger
- **REST API:** Eigene API um Skripte entwickeln

### ❓ Kommerzielle Nutzung erlaubt?
✅ **Ja, MIT-Lizenz:**
- Kommerzielle Nutzung erlaubt
- Quellcode-Angabe erforderlich
- Keine Gewährleistung
- Modifikationen erlaubt

---

## 🆘 Support & Hilfe

### ❓ Wo finde ich weitere Hilfe?
**Support-Kanäle:**
- 📚 **Wiki:** Umfassende Dokumentation
- 🐛 **GitHub Issues:** Bug-Reports und Feature-Requests
- 💬 **Discussions:** Community-Support
- 📺 **YouTube:** Video-Tutorials und Beispiele

### ❓ Wie kann ich zum Projekt beitragen?
**Contributing:**
- 🐛 Bug-Reports erstellen
- 💡 Feature-Requests vorschlagen
- 📝 Dokumentation verbessern
- 🔧 Code-Beiträge
- 📺 Video-Tutorials erstellen

### ❓ Gibt es eine deutsche Community?
Das Projekt ist primär deutschsprachig:
- 🇩🇪 Deutsche Dokumentation
- 🇩🇪 Deutsche Zeitstempel
- 🇩🇪 Deutsche Wiki-Inhalte
- 🌍 Englische Beiträge willkommen

---

**💡 Ihre Frage nicht dabei?**
- [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues) - Neue Frage stellen
- [GitHub Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions) - Community fragen
- [[Troubleshooting]] - Problemlösungen durchgehen