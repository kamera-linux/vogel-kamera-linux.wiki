# 📋 Command Reference

Komplette Referenz aller Parameter und Optionen für die Vogel-Kamera-Skripte.

## 🎬 Übersicht der Skripte

| Skript | Zweck | Hauptfunktion |
|--------|-------|---------------|
| **ai-had-kamera-auto-trigger.py** | Auto-Trigger | Automatische Vogelerkennung (v1.2.0) ⭐ |
| **ai-had-audio-remote-param-vogel-libcamera-single.py** | Audio-Aufnahmen | Nur Audio vom Remote-System |
| **ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py** | Standard-Video | 4K Video mit KI-Erkennung |
| **ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py** | Zeitlupe-Video | Hochgeschwindigkeits-Video |

## 🎯 Auto-Trigger-Skript (v1.2.0)

### 📝 Datei: `kamera-auto-trigger/scripts/ai-had-kamera-auto-trigger.py`

#### 🚀 Basis-Verwendung
```bash
# Empfohlen: Über Wrapper-Skript starten
cd kamera-auto-trigger
./start-vogel-beobachtung.sh

# Oder direkt mit Python
python scripts/ai-had-kamera-auto-trigger.py
```

#### 📊 Parameter

| Parameter | Typ | Erforderlich | Standard (v1.2.0) | Beschreibung |
|-----------|-----|--------------|-------------------|--------------|
| `--trigger-duration` | `float` | ❌ Nein | `1.0` | Sekunden bis Aufnahme startet (vorher 2.0) ⚡ |
| `--trigger-threshold` | `float` | ❌ Nein | `0.50` | Confidence-Schwellwert 0.0-1.0 (vorher 0.40) 🎯 |
| `--detection-rate` | `float` | ❌ Nein | `0.55` | Konsistenz-Check 0.0-1.0 (vorher 0.65) |
| `--cooldown` | `int` | ❌ Nein | `15` | Wartezeit zwischen Aufnahmen in Sekunden (vorher 30) ⏱️ |
| `--preview-fps` | `int` | ❌ Nein | `5` | Preview-Bildrate (vorher 4) 📺 |
| `--preview-width` | `int` | ❌ Nein | `640` | Preview-Breite in Pixeln (vorher 400) |
| `--preview-height` | `int` | ❌ Nein | `480` | Preview-Höhe in Pixeln (vorher 300) |
| `--max-cpu-load` | `float` | ❌ Nein | `5.0` | Maximale CPU-Last-Grenze (vorher 4.0) |
| `--recording-duration` | `int` | ❌ Nein | `60` | Video-Länge in Sekunden |
| `--no-stream-restart` | `flag` | ❌ Nein | `false` | Verhindert Stream-Restart bei Performance-Problemen |
| `--version` | - | ❌ Nein | - | Zeigt Versionsinformation |

#### 🎛️ Parameter-Erklärungen

**--trigger-duration** (⚡ NEU: 1.0s)
- Wie lange ein Vogel sichtbar sein muss, bevor Aufnahme startet
- `0.5` = Sehr schnell, mehr Fehlalarme
- `1.0` = ✅ **Standard (v1.2.0)** - Optimale Balance
- `2.0` = Langsamer, aber sicherer
- Vorher: 2.0s (jetzt 50% schneller!)

**--trigger-threshold** (🎯 NEU: 0.50)
- Minimale Confidence für Vogel-Erkennung
- `0.30` = Sehr sensitiv, viele Fehlalarme
- `0.50` = ✅ **Standard (v1.2.0)** - Hohe Genauigkeit
- `0.70` = Sehr streng, wenig Aufnahmen
- Vorher: 0.40 (jetzt 25% genauer!)

**--detection-rate** (NEU: 0.55)
- Prozentsatz der Frames mit Vogel für Konsistenz-Check
- `0.40` = Niedrig, akzeptiert flüchtige Detections
- `0.55` = ✅ **Standard (v1.2.0)** - Optimierte Konsistenz
- `0.80` = Hoch, nur sehr sichere Detections
- Vorher: 0.65 (um 15% reduziert für weniger Fehlalarme)

**--cooldown** (⏱️ NEU: 15s)
- Wartezeit nach jeder Aufnahme
- `5` = Sehr kurz, viele Aufnahmen
- `15` = ✅ **Standard (v1.2.0)** - Schnelle Reaktion
- `60` = Lang, reduziert Speicherverbrauch
- Vorher: 30s (jetzt 50% kürzer!)

**--preview-fps** (📺 NEU: 5fps)
- Bildrate des Preview-Streams für Detection
- `3` = Energiesparend, weniger CPU
- `5` = ✅ **Standard (v1.2.0)** - Flüssig & effizient
- `10` = Sehr flüssig, mehr CPU-Last
- Vorher: 4fps (jetzt 25% flüssiger!)

**--preview-width/height** (📺 NEU: 640x480)
- Auflösung des Preview-Streams
- `400x300` = Niedrig, schnell
- `640x480` = ✅ **Standard (v1.2.0)** - Verbesserte Qualität
- `1280x720` = Hoch, sehr CPU-intensiv
- Vorher: 400x300 (jetzt 2,56x mehr Pixel!)

**--max-cpu-load** (NEU: 5.0)
- Maximale CPU-Last-Grenze für Stream-Restart-Check
- `3.0` = Niedrig, häufige Restarts
- `5.0` = ✅ **Standard (v1.2.0)** - Tolerante Grenze
- `8.0` = Sehr tolerant, keine Restarts
- Vorher: 4.0 (jetzt 25% toleranter!)

#### 💡 Beispiele

```bash
# Standard-Betrieb mit v1.2.0 Defaults
python scripts/ai-had-kamera-auto-trigger.py

# Maximale Genauigkeit (seltene Vögel)
python scripts/ai-had-kamera-auto-trigger.py \
    --trigger-threshold 0.70 \
    --detection-rate 0.70 \
    --cooldown 30

# Maximale Geschwindigkeit (schnelle Vögel)
python scripts/ai-had-kamera-auto-trigger.py \
    --trigger-duration 0.5 \
    --cooldown 5 \
    --trigger-threshold 0.40

# Energie-Sparmodus (24/7 Betrieb)
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 3 \
    --preview-width 400 \
    --preview-height 300 \
    --max-cpu-load 3.0

# Hochauflösender Preview (mehr CPU-Last)
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 10 \
    --preview-width 1280 \
    --preview-height 720

# Lange Videos mit Stream-Restart-Prävention
python scripts/ai-had-kamera-auto-trigger.py \
    --recording-duration 300 \
    --no-stream-restart
```

#### 📊 Performance-Vergleich v1.1.9 vs v1.2.0

| Metrik | v1.1.9 | v1.2.0 | Verbesserung |
|--------|--------|--------|--------------|
| **Reaktionszeit** | 2.0s | 1.0s | ⚡ 50% schneller |
| **Preview-Auflösung** | 400x300 | 640x480 | 📺 2,56x mehr Pixel |
| **Preview-FPS** | 4 fps | 5 fps | 25% flüssiger |
| **Threshold** | 0.40 | 0.50 | 🎯 25% genauer |
| **Cooldown** | 30s | 15s | ⏱️ 50% kürzer |
| **Max CPU Load** | 4.0 | 5.0 | 25% toleranter |
| **CPU-Auslastung** | 82.6% | 50-60% | 📉 ~35% Reduktion |
| **Frames/Trigger** | 4×2s=8 | 5×1s=5 | 37,5% effizienter |
| **Pixel/Frame** | 120.000 | 307.200 | 2,56x mehr Details |

## 🎙️ Audio-Skript

### 📝 Datei: `ai-had-audio-remote-param-vogel-libcamera-single.py`

#### 🚀 Basis-Verwendung
```bash
python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 10
```

#### 📊 Parameter

| Parameter | Typ | Erforderlich | Standard | Beschreibung |
|-----------|-----|--------------|----------|--------------|
| `--duration` | `int` | ✅ Ja | - | Aufnahmedauer in Minuten |
| `--version` | - | ❌ Nein | - | Zeigt Versionsinformation |

#### 💡 Beispiele
```bash
# 5 Minuten Audio aufnehmen
python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 5

# 30 Minuten für Langzeit-Monitoring
python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 30

# Version anzeigen
python ai-had-audio-remote-param-vogel-libcamera-single.py --version
```

## 🎥 Standard-Video-Skript

### 📝 Datei: `ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py`

#### 🚀 Basis-Verwendung
```bash
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 3
```

#### 📊 Parameter

| Parameter | Typ | Erforderlich | Standard | Beschreibung |
|-----------|-----|--------------|----------|--------------|
| `--duration` | `int` | ✅ Ja | - | Aufnahmedauer in Minuten |
| `--width` | `int` | ❌ Nein | `4096` | Video-Breite in Pixeln |
| `--height` | `int` | ❌ Nein | `2160` | Video-Höhe in Pixeln |
| `--codec` | `str` | ❌ Nein | `h264` | Video-Codec |
| `--autofocus_mode` | `str` | ❌ Nein | `continuous` | Autofokus-Modus |
| `--autofocus_range` | `str` | ❌ Nein | `macro` | Autofokus-Bereich |
| `--hdr` | `str` | ❌ Nein | `off` | HDR-Modus (`auto`, `off`) |
| `--roi` | `str` | ❌ Nein | - | Region of Interest (`x,y,w,h`) |
| `--rotation` | `int` | ❌ Nein | `180` | Video-Rotation (0, 90, 180, 270) |
| `--fps` | `int` | ❌ Nein | `15` | Framerate für Video |
| `--cam` | `int` | ❌ Nein | `1` | Kamera-ID (0 oder 1) |
| `--version` | - | ❌ Nein | - | Zeigt Versionsinformation |

#### 🎯 Autofokus-Modi
| Modus | Beschreibung | Verwendung |
|-------|--------------|------------|
| `continuous` | Permanent aktiv | Standard für bewegte Objekte |
| `auto` | Einmal fokussieren | Statische Szenen |
| `manual` | Manueller Fokus | Feste Entfernung |

#### 🎯 Autofokus-Bereiche
| Bereich | Beschreibung | Entfernung |
|---------|--------------|------------|
| `macro` | Nahbereich | 0.1m - 0.5m |
| `normal` | Standard | 0.5m - 3m |
| `full` | Vollbereich | 0.1m - ∞ |

#### 💡 Beispiele
```bash
# Standard 4K Video, 3 Minuten
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 3

# 1080p Video mit 30fps
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 1920 --height 1080 --fps 30

# Mit HDR und ROI (Region of Interest)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 --hdr auto --roi 100,100,800,600

# Kamera 0 verwenden, ohne Rotation
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 2 --cam 0 --rotation 0

# Makro-Fokus für Nahaufnahmen
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --autofocus_range macro --autofocus_mode continuous
```

## ⚡ Zeitlupe-Skript

### 📝 Datei: `ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py`

#### 🚀 Basis-Verwendung
```bash
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py --duration 3 --slowmotion
```

#### 📊 Parameter

| Parameter | Typ | Erforderlich | Standard | Beschreibung |
|-----------|-----|--------------|----------|--------------|
| `--duration` | `int` | ✅ Ja | - | Aufnahmedauer in Minuten |
| `--width` | `int` | ❌ Nein | `1536` | Video-Breite (optimiert für Zeitlupe) |
| `--height` | `int` | ❌ Nein | `864` | Video-Höhe (optimiert für Zeitlupe) |
| `--codec` | `str` | ❌ Nein | `h264` | Video-Codec |
| `--autofocus_mode` | `str` | ❌ Nein | `continuous` | Autofokus-Modus |
| `--autofocus_range` | `str` | ❌ Nein | `full` | Autofokus-Bereich |
| `--hdr` | `str` | ❌ Nein | `off` | HDR-Modus (`auto`, `off`) |
| `--roi` | `str` | ❌ Nein | - | Region of Interest (`x,y,w,h`) |
| `--rotation` | `int` | ❌ Nein | `180` | Video-Rotation (0, 90, 180, 270) |
| `--fps` | `int` | ❌ Nein | `120` | Framerate (120fps für Zeitlupe) |
| `--slowmotion` | `flag` | ❌ Nein | `false` | Aktiviert Zeitlupe-Modus |
| `--version` | - | ❌ Nein | - | Zeigt Versionsinformation |

#### 💡 Beispiele
```bash
# Standard-Zeitlupe, 2 Minuten
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 2 --slowmotion

# Höhere Auflösung für Zeitlupe
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 3 --width 1920 --height 1080 --fps 100 --slowmotion

# Ohne Zeitlupe (normales Video)
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 5 --fps 30

# Mit ROI für spezifischen Bereich
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 1 --slowmotion --roi 200,200,1000,600
```

## 🎯 Video-Auflösungen

### 📊 Empfohlene Einstellungen

| Zweck | Auflösung | FPS | Skript | Parameter |
|-------|-----------|-----|--------|-----------|
| **4K Qualität** | 4096×2160 | 15-30 | Standard | `--width 4096 --height 2160` |
| **1080p Standard** | 1920×1080 | 30-60 | Standard | `--width 1920 --height 1080` |
| **720p Kompakt** | 1280×720 | 60 | Standard | `--width 1280 --height 720` |
| **Zeitlupe HD** | 1536×864 | 120 | Zeitlupe | `--slowmotion` (Standard) |
| **Zeitlupe 1080p** | 1920×1080 | 100 | Zeitlupe | `--width 1920 --height 1080 --fps 100` |

### ⚙️ Performance-Tipps
- **4K**: Benötigt starke SD-Karte (UHS-I U3)
- **1080p**: Optimal für die meisten Anwendungen
- **Zeitlupe**: Reduzierte Auflösung für höhere FPS
- **ROI**: Verkleinert Dateigröße bei gleicher Qualität

## 🔧 Erweiterte Parameter

### 🎥 Region of Interest (ROI)
```bash
# Format: x,y,width,height (in Pixeln)
--roi 100,100,800,600

# Zentrum fokussieren (bei 1920x1080)
--roi 460,290,1000,500

# Vogelhaus-Position (obere Hälfte)
--roi 0,0,1920,540
```

### 🔄 Rotation
```bash
--rotation 0    # Keine Rotation
--rotation 90   # 90° im Uhrzeigersinn
--rotation 180  # 180° (Kamera kopfüber)
--rotation 270  # 270° im Uhrzeigersinn
```

### 🎬 Codec-Optionen
```bash
--codec h264    # Standard, beste Kompatibilität
--codec h265    # Bessere Kompression, neuere Hardware
```

## 🚀 Batch-Ausführung

### 📝 Automatisierte Aufnahmen
```bash
#!/bin/bash
# batch_recording.sh

# Morgendliche Aufnahme (5 Minuten 4K)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 4096 --height 2160

# Pause von 1 Minute
sleep 60

# Kurze Zeitlupe (2 Minuten)
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 2 --slowmotion

# Audio-Monitoring (10 Minuten)
python ai-had-audio-remote-param-vogel-libcamera-single.py \
    --duration 10
```

### ⏰ Cron-Job Beispiele
```bash
# Bearbeite Crontab
crontab -e

# Täglich um 6:00 Uhr - 30 Minuten Video
0 6 * * * cd /pfad/zum/projekt && python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 30

# Alle 2 Stunden - 5 Minuten Audio
0 */2 * * * cd /pfad/zum/projekt && python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 5

# Sonntags - Zeitlupe-Aufnahme
0 8 * * 0 cd /pfad/zum/projekt && python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py --duration 10 --slowmotion
```

## ❌ Häufige Fehler

### 🐛 Parameter-Probleme
```bash
# ❌ Fehler: Duration vergessen
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py
# Error: the following arguments are required: --duration

# ✅ Richtig:
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 5

# ❌ Fehler: Ungültige Rotation
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 5 --rotation 45
# Error: argument --rotation: invalid choice: 45 (choose from 0, 90, 180, 270)

# ✅ Richtig:
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 5 --rotation 90
```

### 🔧 Performance-Probleme
```bash
# ❌ Zu hohe Auflösung + FPS
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 --width 4096 --height 2160 --fps 60
# Kann zu Frame-Drops führen

# ✅ Realistisch:
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 --width 4096 --height 2160 --fps 15
```

## 📖 Hilfe & Support

### 🆘 Hilfe anzeigen
```bash
# Für jedes Skript
python SKRIPT_NAME.py --help

# Beispiel:
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --help
```

### 🔍 Version prüfen
```bash
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --version
# Output: Vogel-Kamera-Linux v1.1.1
```

---

**📖 Siehe auch:**
- [[Usage-Examples]] - Praktische Anwendungsbeispiele
- [[Recording-Modes]] - Detaillierte Modi-Erklärungen
- [[Troubleshooting]] - Bei Problemen
- [[Configuration]] - .env-Konfiguration