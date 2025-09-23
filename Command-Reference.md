# 📋 Command Reference

Komplette Referenz aller Parameter und Optionen für die Vogel-Kamera-Skripte.

## 🎬 Übersicht der Skripte

| Skript | Zweck | Hauptfunktion |
|--------|-------|---------------|
| **ai-had-audio-remote-param-vogel-libcamera-single.py** | Audio-Aufnahmen | Nur Audio vom Remote-System |
| **ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py** | Standard-Video | 4K Video mit KI-Erkennung |
| **ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py** | Zeitlupe-Video | Hochgeschwindigkeits-Video |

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
- [[Usage Examples]] - Praktische Anwendungsbeispiele
- [[Recording Modes]] - Detaillierte Modi-Erklärungen
- [[Troubleshooting]] - Bei Problemen
- [[Configuration]] - .env-Konfiguration