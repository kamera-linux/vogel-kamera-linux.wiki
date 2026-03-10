# 🎬 Recording Modes v2.1.1

v2.1.1 bietet **drei spezialisierte Aufnahme-Architekturen** für unterschiedliche Anforderungen. Die neue **Detect-and-Record Mode** ist EMPFOHLEN!

## 🎯 AUTO-RECORD vs MANUAL-RECORD

| Feature | AUTO-RECORD | MANUAL-RECORD |
|---------|-------------|---------------|
| **Codec** | picamera2 Dual-Stream | rpicam-vid Single-Stream |
| **KI-Detektion** | ✅ YOLO26n Vögel | ❌ (Pure Recording) |
| **Max. Auflösung** | 4096x2160 @ 25fps | Flexibel konfigurierbar |
| **CPU-Last** | 178% (Dual-Stream+AI) | 60-85% (Video only) |
| **RAM-Nutzung** | 6.3% | ~4-5% |
| **Audio** | ✅ Parallel ffmpeg/arecord | ✅ Optional |
| **Ideal für** | 24/7 Vogelbeobachtung | Quick & dirty Aufnahmen |
| **Energieverbrauch** | Höher | Niedriger |
| **Speicher/Min** | ~200-300MB | ~150-250MB |

## 🤖 AUTO-RECORD (Mit KI-Detektion)

### 📝 Beschreibung
Kontinuierliche Vogelbeobachtung mit **REAL-TIME YOLO26n-Detektion**. Der Encoder läuft als Dual-Stream:
- **Hauptstrom:** 4096x2160 für Video-Ausgabe
- **Analyse-Strom:** Niedrigere Auflösung für schnelle KI-Verarbeitung

### 🎬 Technische Spezifikationen

```
Encoder:        picamera2 (libcamera)
Codec:          H.264
Auflösung:      4096x2160 (Cinema 4K) @ 25fps
KI-Backend:     YOLO26n (Vogelerkennung)
Audio:          Parallel ffmpeg/arecord (fallback möglich)
Conversion:     H264→MP4 mit Audio-Merge
Timeout:        300-600s für alle Prozesse
Threading:      3 Worker (Video + Audio + Konversion)
```

### ⚡ Schnellstart

```bash
# Standard-Start auf Raspberry Pi
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py

# Mit Schwellenwert-Parameter
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py --threshold 0.5

# Mit Custom Cooldown (Sekunden zwischen Erkennungen)
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor-auto.py --cooldown 5

# Vom Client: SSH Remote-Ausführung
./start-unified-monitoring.sh
```

### 🔧 Parameter

| Parameter | Standard | Bereich | Bedeutung |
|-----------|----------|---------|-----------|
| `--threshold` | 0.6 | 0.1-1.0 | KI-Confidence-Schwelle |
| `--cooldown` | 10 | 1-300 | Sekunden zwischen Erkennungen |
| `--trigger` | 10 | 1-300 | Sekunden vor erkanntem Vogel aufnehmen |
| `--enable-audio` | false | true/false | Audio-Aufnahme aktivieren |

### 📊 Performance

```
🎥 Video:   4096x2160 @ 25fps
💻 CPU:     178% (bei 15min 4K Aufnahme)
🧠 RAM:     6.3%
🌡️ Temp:    58.2°C
⏱️ Uptime:  15+ min stabil
🎬 Frames:  2272+ frames / 15min
🐦 Vögel:   In Echtzeit erkannt
```

### ✨ Besonderheiten

- ✅ **Smart Audio-Merge**: Automatische Audiointegration mit Video
- ✅ **Fallback-Kette**: Video-only wenn Audio-Tools fehlen
- ✅ **Aggressive Cleanup**: Pipeline-Blockage Prevention
- ✅ **Threading-Optimiert**: -44% Pipeline-Zeit vs. Sequential
- ⚠️ **SSH Timeout >15min**: Bekannte Limitierung

---

## 📹 MANUAL-RECORD (Pure Video)

### 📝 Beschreibung
Einfache, unkomplizierte Video-Aufnahme **OHNE KI-Overhead**. Ideal für:
- Schnelle Testaufnahmen
- Gelegentliche Beobachtung
- Energiesparen-Modi
- Basis-Dokumentation

### 🎬 Technische Spezifikationen

```
Encoder:        rpicam-vid (libcamera-vid)
Codec:          H.264
Auflösung:      Flexibel (bis 4K)
FPS:            Flexibel (bis 30fps standard)
KI-Backend:     KEINE
Audio:          Optional (ffmpeg/arecord)
Conversion:     Optional
Overhead:       60-85% CPU
Storage:        Moderat
```

### ⚡ Schnellstart

```bash
# Standard-Aufnahme
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py

# Mit Audio
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py --enable-audio

# Custom Dauer (Sekunden)
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py --duration 300

# Kombiniert
python3 ~/vogel-kamera-linux/raspberry-pi-scripts/unified-camera-monitor.py --enable-audio --duration 600
```

### 🔧 Parameter

| Parameter | Standard | Bereich | Bedeutung |
|-----------|----------|---------|-----------|
| `--enable-audio` | false | true/false | Audio-Aufnahme |
| `--duration` | 60 | 1-3600 | Aufnahme-Dauer in Sekunden |
| `--quality` | auto | auto/high/medium/low | Video-Qualität |

### 📊 Performance

```
🎥 Video:   Flexibel (Standard: 1920x1080 @ 30fps)
💻 CPU:     60-85% (Video only)
🧠 RAM:     4-5%
🌡️ Temp:    ~45-50°C
⏱️ Uptime:  Unbegrenzt stabil
🎬 Frames:  Kontinuierlich
🐦 Vögel:   Nicht erkannt (reine Aufnahme)
```

### ✨ Besonderheiten

- ✅ **Einfach & Zuverlässig**: Minimale Komplexität
- ✅ **Energieeffizient**: Niedrige CPU-Last
- ✅ **Flexible Konfiguration**: Anpassbar an Anforderungen
- ✅ **Fallback-Ready**: Funktioniert auch ohne Audio-Tools
- ✅ **Stabil & SSH-freundlich**: Keine Timeouts

---

## 🎯 Wahl des richtigen Modus

### Verwende AUTO-RECORD wenn...
- ✅ Du Vögel in Echtzeit erkennen möchtest
- ✅ Du 24/7 Monitoring mit Fokus auf Vögel brauchst
- ✅ Die Pi-Leistung verfügbar ist (Pi 5)
- ✅ KI-Daten / Erkennungsstatistiken wertvoll sind

### Verwende MANUAL-RECORD wenn...
- ✅ Du einfach aufnehmen möchtest (ohne KI-Overhead)
- ✅ SSD-Speicher Limitierung ist
- ✅ Längere Aufnahmen (>15min) nötig sind
- ✅ Pi-Ressourcen begrenzt sind (alte Modelle)
- ✅ Reine Video-Dokumentation ausreichend ist

---

## 📊 Ressourcen-Vergleich

```bash
# AUTO-RECORD (4K + YOLO)
CPU:      ████████████████░░  178%
RAM:      ██░░░░░░░░░░░░░░░░  6.3%
Storage:  ████░░░░░░░░░░░░░░  ~250MB/min

# MANUAL-RECORD (Video only)
CPU:      ███████░░░░░░░░░░░  70%
RAM:      ██░░░░░░░░░░░░░░░░  4.5%
Storage:  ███░░░░░░░░░░░░░░░  ~180MB/min
```

---

## 🔄 Wechsel zwischen Modi

Einfach den Script wechseln:
```bash
# Zu AUTO (KI-Detektion)
cd ~/vogel-kamera-linux/raspberry-pi-scripts/
python3 unified-camera-monitor-auto.py

# Zu MANUAL (Pure Video)
cd ~/vogel-kamera-linux/raspberry-pi-scripts/
python3 unified-camera-monitor.py
```

Oder vom Client:
```bash
# AUTO über SSH
./start-unified-monitoring.sh auto

# MANUAL über SSH
./start-unified-monitoring.sh manual
```
