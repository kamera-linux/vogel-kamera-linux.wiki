# 🐦 Vogel-Kamera-Linux v2.3.4

Willkommen im Wiki für **vogel-kamera-linux v2.3.4** - Professionelle Vogelbeobachtung mit Raspberry Pi, Docker & Web-GUI!

## 📊 Projekt-Status

- **Aktuelle Version:** v2.3.4 🎤 **Audio-Qualität Upgrade · Professional Recording**
- **Python:** 3.13+ (im Docker-Container)
- **Unterstützte Hardware:** Raspberry Pi 5 + Libcamera-Kamera (optional: Hailo-8 NPU)
- **Storage:** 256GB SSD empfohlen
- **Lizenz:** MIT
- **Letztes Update:** Mai 2026

## ✨ Was ist neu in v2.3.4?

> 🎤 **Audio-Qualität Upgrade:** Professionelle Audio-Aufnahme mit ffmpeg (48kHz), Audio-Filter (Hochpass @ 80Hz + Volume 1.5x), automatisches Fallback und robustere Fehlerbehandlung für alle Aufnahme-Modi.

### 🎤 Neu in v2.3.4

| Feature | Status |
|---------|--------|
| **48kHz Audio überall** | ✅ Video+Audio, Audio-only, Fallback |
| **ffmpeg Audio-Aufnahme** | ✅ Statt arecord (professioneller) |
| **Audio-Filter** | ✅ Hochpass @ 80Hz + Volume 1.5x |
| **Automatisches Fallback** | ✅ Arecord wenn ffmpeg fehlt |
| **Robuste Fehlerbehandlung** | ✅ Non-blocking I/O, besseres Logging |
| **Dokumentation** | ✅ AUDIO_QUALITY_IMPROVEMENTS.md + Checkliste |

### 🖥️ Web-GUI Features (aktuell)

| Feature | Status |
|---------|--------|
| **HTTPS Web-Dashboard** | ✅ Port 8443 |
| **Live-Vorschau** | ✅ Snapshot-Polling (250 ms) |
| **Hailo-8 NPU Detection** | ✅ Engine-Switcher (hailo / cpu_yolo) |
| **Erkennungsziele** | ✅ Vogel / Mensch / Hund / Katze / Alle 4 |
| **Manueller Fokus-Slider** | ✅ lens_position 0.5–10.0 |
| **EV / AWB** | ✅ Belichtung & Weißabgleich |
| **Bildqualität-Sliders** | ✅ Brightness, Contrast, Saturation, Sharpness, Gain |
| **Aufnahmen-Tageszähler** | ✅ „Aufnahmen heute"-Karte im Dashboard |
| **Audio-Aufnahmen (manuell)** | ✅ 🎤 Button mit 48kHz Qualität |
| **Ansible Build + Deploy** | ✅ --build / --update / --hotpatch |

### 🚀 Performance-Highlights

- ✅ **Hailo-8 NPU** – 25 fps YOLOv8-Inferenz bei < 5 % CPU
- ✅ **Docker-Container** – Isolation, einfaches Update via Ansible
- ✅ **Kamera-Einstellungen persistent** – Fokus, EV, AWB & Bildqualität überleben Container-Neustart
- ✅ **Hotpatch** – Dateien ohne vollständigen Rebuild in Container kopieren

## 🎯 Anforderungen

### Hardware
- **Raspberry Pi 5** (empfohlen)
- **256GB SSD** via USB3
- **Libcamera-unterstützte Kamera** (z. B. IMX708)
- **Hailo-8 KI-HAT** (optional, für NPU-Beschleunigung)
- **USB-Soundkarte** (optional, für Audio)

### Software
- **Docker CE** auf dem Pi (wird via Ansible eingerichtet)
- **Ansible** auf dem Build-Rechner
- **Docker buildx** mit QEMU aarch64 (Cross-Compilation für aarch64)

## 🚀 Schnellstart

### Deploy mit Ansible
```bash
# Einmalig: Build-Rechner einrichten (Gentoo)
bash ansible/build_and_deploy.sh --setup-host

# Image bauen und auf Pi deployen
bash ansible/build_and_deploy.sh --build

# Nur geänderte Dateien hotpatchen (schnell)
python3 ansible/build_and_deploy.py --hotpatch
```

### Web-GUI öffnen
```
https://<pi-hostname>:8443
```
SSL-Zertifikat beim ersten Besuch herunterladen und in Chrome importieren.

## 📖 Dokumentation

### 🛠️ Setup & Installation
- **[[Installation-Guide]]** - Schritt-für-Schritt Einrichtung (Docker + Ansible)
- **[[Hardware-Setup]]** - Pi & Kamera-Konfiguration
- **[[Configuration]]** - Web-GUI & Systemkonfiguration

### 🎥 Verwendung
- **[[Usage-Examples]]** - Praktische Beispiele (Web-GUI)
- **[[Recording-Modes]]** - Aufnahme-Modi im Überblick
- **[[Command-Reference]]** - API-Endpunkte & Befehle

### 🔧 Problemlösung
- **[[Troubleshooting]]** - Häufige Probleme & Lösungen
- **[[Known-Issues]]** - Bekannte Limitierungen

### 📊 Sonstiges
- **[[Changelog]]** - Versionshistorie
- **[Lizenz](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/LICENSE)** - MIT License

## 📞 Support & Links

- **GitHub:** [vogel-kamera-linux](https://github.com/kamera-linux/vogel-kamera-linux)
- **Issues:** [Bug Reports](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- **Discussions:** [Q&A Community](https://github.com/kamera-linux/vogel-kamera-linux/discussions)

---

💡 **Tipp:** Bei Problemen mit dem HTTPS-Zertifikat → [[Installation-Guide]] Abschnitt „SSL-Zertifikat importieren".
