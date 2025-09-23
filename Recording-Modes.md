# 🎬 Recording Modes

Detaillierte Erklärung aller Aufnahme-Modi des Vogel-Kamera-Systems.

## 📊 Modi-Übersicht

| Modus | Auflösung | FPS | Dateigröße/Min | Verwendung |
|-------|-----------|-----|----------------|------------|
| **🎙️ Audio** | - | 44.1kHz | ~5MB | Vogelgesang, Umgebungsgeräusche |
| **📹 Standard 4K** | 4096×2160 | 15-30 | ~200-400MB | Hohe Bildqualität |
| **📺 1080p** | 1920×1080 | 30-60 | ~100-200MB | Standard-Überwachung |
| **⚡ Zeitlupe** | 1536×864 | 120 | ~300MB | Flugbewegungen |
| **🔍 ROI** | Variabel | Variabel | Reduziert | Fokussierte Bereiche |

## 🎙️ Audio-Modus

### 🎵 Zweck
- **Vogelgesang** aufnehmen ohne Video-Overhead
- **Umgebungsgeräusche** für Langzeit-Monitoring
- **Platzsparend** für Dauerbetrieb

### ⚙️ Technische Details
```bash
# Audio-Konfiguration
Samplerate: 44.1 kHz
Bit-Tiefe: 16-bit
Kanäle: Mono/Stereo
Format: WAV
```

### 💡 Optimale Verwendung
```bash
# Kurze Aufnahmen (5-10 Min)
python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 5

# Langzeit-Monitoring (60 Min)
python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 60

# Nächtliche Aufnahmen
python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 480  # 8 Stunden
```

### 🔊 Audio-Qualität
| Zweck | Empfehlung | Grund |
|-------|------------|-------|
| **Vogelgesang** | 44.1kHz, 16-bit | Gute Qualität, moderate Dateigröße |
| **Umgebung** | 22kHz, 16-bit | Ausreichend für Naturgeräusche |
| **Analyse** | 48kHz, 24-bit | Höchste Qualität für Spektrum-Analyse |

## 📹 Standard Video-Modus

### 🎯 4K Ultra HD (4096×2160)
```bash
# Maximale Qualität
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 4096 --height 2160 --fps 15
```

**Vorteile:**
- ✅ Höchste Bildqualität
- ✅ Zoom ohne Qualitätsverlust
- ✅ Professionelle Aufnahmen

**Nachteile:**
- ❌ Große Dateien (200-400MB/Min)
- ❌ Langsame Übertragung
- ❌ Hohe SD-Karten-Anforderungen

### 📺 Full HD (1920×1080)
```bash
# Ausgewogene Qualität
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 --width 1920 --height 1080 --fps 30
```

**Vorteile:**
- ✅ Gute Qualität
- ✅ Moderate Dateigröße
- ✅ Schnelle Verarbeitung
- ✅ Standard für Streaming

**Empfohlen für:**
- 🐦 Tägliche Vogelbeobachtung
- 📱 Social Media
- 🌐 Web-Upload

### 📱 HD Ready (1280×720)
```bash
# Kompakte Aufnahmen
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 15 --width 1280 --height 720 --fps 60
```

**Verwendet für:**
- 💾 Langzeit-Monitoring
- 📶 Begrenzte Bandbreite
- ⚡ Schnelle Vorschau

## ⚡ Zeitlupe-Modus

### 🎯 High-Speed Aufnahmen (120fps)
```bash
# Standard-Zeitlupe
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 2 --slowmotion
```

### 📊 Zeitlupe-Konfigurationen

| Auflösung | FPS | Zeitlupe-Faktor | Verwendung |
|-----------|-----|-----------------|------------|
| 1536×864 | 120 | 4× (30fps → 120fps) | Standard-Zeitlupe |
| 1280×720 | 200 | 6.7× | Schnelle Bewegungen |
| 1920×1080 | 100 | 3.3× | HD-Zeitlupe |

### 🐦 Anwendungsfälle
```bash
# Vogelflug analysieren
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 3 --slowmotion --autofocus_mode continuous

# Futteraufnahme im Detail
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 1 --slowmotion --roi 400,300,800,600

# Landeanflug dokumentieren
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 5 --fps 150 --width 1280 --height 720 --slowmotion
```

### ⚙️ Zeitlupe-Optimierung
```bash
# Speicher-optimiert
--width 1280 --height 720 --fps 120

# Qualitäts-optimiert
--width 1920 --height 1080 --fps 100

# Performance-optimiert
--width 1536 --height 864 --fps 200
```

## 🔍 ROI (Region of Interest)

### 🎯 Fokussierte Bereiche
```bash
# Vogelhaus fokussieren (Zentrum)
--roi 960,540,960,540  # Zentrale Hälfte bei 1920x1080

# Futterplatz beobachten
--roi 100,100,800,600

# Anflugschneise erfassen
--roi 0,0,1920,400     # Obere Bildschirmhälfte
```

### 📐 ROI-Berechnung
```bash
# Format: x,y,width,height
# x,y = Startpunkt (links oben)
# width,height = Bereichsgröße

# Beispiel für 1920x1080 Video:
# Linke Hälfte: --roi 0,0,960,1080
# Rechte Hälfte: --roi 960,0,960,1080
# Obere Hälfte: --roi 0,0,1920,540
# Untere Hälfte: --roi 0,540,1920,540
# Zentrum: --roi 480,270,960,540
```

### 💡 ROI-Strategien
| Szene | ROI-Setup | Begründung |
|-------|-----------|------------|
| **Vogelhaus** | Zentrum 800×600 | Fokus auf Aktivität |
| **Futterplatz** | Boden-Bereich | Bodenaktivität |
| **Anflug** | Obere Hälfte | Luftraum beobachten |
| **Multiple Häuser** | Breiter Bereich | Mehrere Points of Interest |

## 🎛️ Erweiterte Modi

### 🌅 HDR-Modus
```bash
# Automatisches HDR
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --hdr auto

# HDR deaktiviert (Standard)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --hdr off
```

**HDR Verwendung:**
- ✅ **Starke Kontraste** (Schatten + Sonne)
- ✅ **Gegenlicht-Situationen**
- ❌ **Bewegte Objekte** (Geister-Effekte)
- ❌ **Zeitlupe** (Performance-Impact)

### 🔄 Multi-Kamera Setup
```bash
# Kamera 0 (Hauptkamera)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --cam 0

# Kamera 1 (Zusatzkamera)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --cam 1
```

### 🎯 Autofokus-Modi

#### 🔄 Continuous (Empfohlen)
```bash
--autofocus_mode continuous --autofocus_range full
```
- **Verwendung:** Bewegte Objekte, Variable Entfernungen
- **Vorteile:** Immer scharfes Bild
- **Nachteile:** Höherer Akkuverbrauch

#### 🎯 Auto (Single-Shot)
```bash
--autofocus_mode auto --autofocus_range normal
```
- **Verwendung:** Statische Szenen, Feste Entfernung
- **Vorteile:** Energiesparend
- **Nachteile:** Kein Nachfokussieren

#### 🔍 Macro (Nahbereich)
```bash
--autofocus_mode continuous --autofocus_range macro
```
- **Verwendung:** Nahaufnahmen (< 50cm)
- **Optimal für:** Futter-Details, Neste

## 📈 Performance-Optimierung

### ⚡ Schnelle Aufnahmen
```bash
# Niedrige Auflösung, hohe FPS
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 --width 1280 --height 720 --fps 60
```

### 💾 Speicher-optimiert
```bash
# ROI + moderate Auflösung
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 30 --width 1920 --height 1080 --fps 15 --roi 400,200,1120,680
```

### 🎯 Qualitäts-optimiert
```bash
# 4K mit niedrigen FPS
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 4096 --height 2160 --fps 15 --hdr auto
```

## 🔄 Kombinierte Modi

### 🎬 Dokumentations-Session
```bash
#!/bin/bash
# Vollständige Vogel-Dokumentation

# 1. Audio-Umgebung erfassen (5 Min)
python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 5

sleep 30

# 2. 4K Übersicht (3 Min)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 3 --width 4096 --height 2160

sleep 30

# 3. Zeitlupe für Details (2 Min)
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 2 --slowmotion --roi 400,200,1200,800
```

### 📊 Monitoring-Zyklus
```bash
#!/bin/bash
# Stündlicher Monitoring-Zyklus

while true; do
    # Audio (10 Min)
    python ai-had-audio-remote-param-vogel-libcamera-single.py --duration 10
    
    # Kurzes Video (2 Min)
    python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
        --duration 2 --width 1920 --height 1080
    
    # Warten bis nächste Stunde
    sleep 2880  # 48 Minuten
done
```

## 📋 Modi-Checkliste

### ✅ Tageszeit-Optimierung
- [ ] **Morgen (6-9 Uhr):** 4K Video, kontinuierlicher Autofokus
- [ ] **Mittag (12-14 Uhr):** HDR-Modus für Kontraste
- [ ] **Abend (18-20 Uhr):** Audio + kurze Videos
- [ ] **Nacht:** Nur Audio-Monitoring

### ✅ Wetter-Anpassung
- [ ] **Sonnig:** HDR aktiviert, ROI für Schatten
- [ ] **Bewölkt:** Standard-Modi, höhere ISO
- [ ] **Windig:** Zeitlupe für Bewegungen
- [ ] **Regen:** Audio-nur-Modus

### ✅ Aktivitäts-basiert
- [ ] **Hohe Aktivität:** Zeitlupe + 4K
- [ ] **Normale Aktivität:** 1080p Standard
- [ ] **Niedrige Aktivität:** Audio + gelegentliche Videos
- [ ] **Keine Aktivität:** Reduzierte Aufnahmefrequenz

---

**📖 Siehe auch:**
- [[Command Reference]] - Alle Parameter im Detail
- [[File Organization]] - Automatische Dateiorganisation
- [[Performance Tuning]] - Optimierung für Ihren Setup