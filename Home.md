# 🐦 Vogel-Kamera-Linux v2.1.1

Willkommen im Wiki für **vogel-kamera-linux v2.1.1** - Professionelle Vogelbeobachtung mit Raspberry Pi!

## 📊 Projekt-Status

- **Aktuelle Version:** v2.1.1 🚀 **Graceful Shutdown & Zwei-Phasen-Detection**
- **Python:** 3.13+ erforderlich
- **Unterstützte Hardware:** Raspberry Pi 5 + Libcamera-Kamera
- **Storage:** 256GB SSD empfohlen
- **Lizenz:** MIT
- **Letztes Update:** März 2026

## ✨ Was ist neu in v2.1.1?

> 🎯 **Graceful Shutdown & Intelligente Zwei-Phasen-Detection:** Sauberes Cleanup, Detect-and-Record Mode und Process Diagnostics

### 🎬 Dual-Architektur-System

| Feature | AUTO-RECORD | MANUAL-RECORD |
|---------|-------------|---------------|
| **Encoder** | picamera2 Dual-Stream | rpicam-vid Single-Stream |
| **KI-Detektion** | ✅ YOLO26n Vogerkennung | ❌ (Pure Recording) |
| **Auflösung** | 4096x2160 @ 25fps | Flexible Modi |
| **Overhead** | 178% CPU, 6.3% RAM | 60-85% CPU, niedrig |
| **Ideal für** | 24/7 Vogeldetection | Einfache Aufnahmen |
| **Audio** | ✅ Parallel ffmpeg/arecord | ✅ Optional |

### 🚀 Performance-Highlights

- ✅ **Threading-Optimiert** - 3 parallele Task-Worker (Video + Audio + Konversion)
- ✅ **Smart Audio-Merge** - H264→MP4 mit automatischer Audiointegration
- ✅ **Fallback-Kette** - Video-only wenn Audio-Tools fehlen
- ✅ **4K Unterstützung** - Cinema 4K (4096x2160) bis 25fps
- ✅ **Timeouts** - Alle Prozesse haben Shutdown-Timer (300-600s)
- ✅ **Stabil unter Last** - 2272+ Frames über 15 Minuten bei 4K

### � Kritische Verbesserungen v2.1.1

- **Graceful Shutdown** - Kontrollierter Shutdown statt abruptem Kill
- **Zombie-Prozess Elimination** - Keine Prozesse mehr nach Ctrl+C
- **Device-Lock Freigabe** - V4L2 Device wird sauber freigegeben
- **Targeted Process Killing** - Nur relevante Prozesse killen, nicht alle python3
- **Visual Feedback** - Farbige Output für Shutdown-Phasen
- **Error Recovery** - Bessere Fehlerbehandlung bei blockierten Prozessen

## 🎯 Anforderungen

### Hardware
- **Raspberry Pi 5** (empfohlen)
- **256GB SSD** via USB3
- **Libcamera-unterstützte Kamera**
- **USB-Soundkarte** (optional, für Audio)

### Software
- **Python 3.11+**
- **FFmpeg** mit H.264/AAC Support
- **picamera2** für AUTO-RECORD
- **rpicam-vid** für MANUAL-RECORD

## 🚀 Schnellstart

### AUTO-RECORD (Mit YOLO-Vogeldetection)
```bash
# Pi: Direkt starten
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py

# Client: Remote SSH
./start-unified-monitoring.sh
```

### MANUAL-RECORD (Pure Video)
```bash
# Pi: Standard-Modus
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py

# Mit Audio
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py --enable-audio
```

## 📖 Dokumentation

### 🛠️ Setup & Installation
- **[[Installation-Guide]]** - Schritt-für-Schritt Einrichtung
- **[[Hardware-Setup]]** - Pi & Kamera-Konfiguration
- **[[Configuration]]** - CLI-Parameter und Einstellungen

### 🎥 Verwendung
- **[[Usage-Examples]]** - Praktische Beispiele
- **[[Recording-Modes]]** - AUTO vs MANUAL Detail-Vergleich
- **[[Command-Reference]]** - Alle Befehle und Optionen

### 🔧 Problemlösung
- **[[Troubleshooting]]** - Häufige Probleme & Lösungen
- **[[Known-Issues]]** - Bekannte Limitierungen

### 📊 Sonstiges
- **[[Changelog]]** - Versionshistorie
- **[[Hardware-Setup]]** - 3D-Druck CAD-Dateien
- **[Lizenz](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/LICENSE)** - MIT License

## 📊 Performance-Metriken (4K Mode - 2272 Frames/15min)

```
🎥 Video:  4096x2160 @ 25fps
💻 CPU:    178% (Dual-Stream YOLO)
🧠 RAM:    6.3%
🌡️ Temp:   58.2°C
⏱️ Uptime: 15+ Minutes stabil
🐦 Vögel:  In Echtzeit erkannt
```

## ⚠️ Bekannte Limitierungen

- **SSH Timeout** (>15min): Erfordert SSH-Hardening auf Pi
- **Audio Fallback** : Funktioniert auch ohne arecord/ffmpeg
- **Remote Sync** : Audio-Feature erfordert manuellen git pull auf Pi

## 📞 Support & Links

- **GitHub:** [vogel-kamera-linux](https://github.com/kamera-linux/vogel-kamera-linux)
- **Issues:** [Bug Reports](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- **Discussions:** [Q&A Community](https://github.com/kamera-linux/vogel-kamera-linux/discussions)

---

💡 **Tipp:** Verwenden Sie [[Recording-Modes]] um AUTO vs MANUAL Mode zu verstehen!
