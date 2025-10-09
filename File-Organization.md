# 📁 File Organization

Automatische Dateiorganisation und Strukturierung des Vogel-Kamera-Systems.

> **🆕 Version 1.1.8:** Projekt wurde komplett reorganisiert! Siehe [Projekt-Reorganisation](../PROJEKT-REORGANISATION.md) für Details.

## 🗂️ Ordnerstruktur

Das System organisiert alle Aufnahmen automatisch in einer logischen, zeitbasierten Struktur:

```
📁 [Basis-Pfad]/
├── 📁 2025/                          # Jahr
│   ├── 📁 KW_01/                     # Kalenderwoche
│   │   ├── 📁 Montag__2025-01-06__08-30-15_Video/
│   │   │   ├── 🎥 aufnahme.h264      # Video-Datei
│   │   │   ├── 📊 qr_code.png        # QR-Code für YouTube
│   │   │   └── 📝 upload_info.txt    # Upload-Informationen
│   │   ├── 📁 Dienstag__2025-01-07__14-22-03_Audio/
│   │   │   ├── 🎵 aufnahme.wav       # Audio-Datei
│   │   │   └── 📊 qr_code.png        # QR-Code
│   │   └── 📁 Mittwoch__2025-01-08__09-15-45_Zeitlupe/
│   │       ├── 🎬 aufnahme.h264      # Zeitlupe-Video
│   │       └── 📊 qr_code.png        # QR-Code
│   └── 📁 KW_02/
│       └── ...
└── 📁 2024/
    └── ...
```

## 🎯 Namenskonvention

### 📅 Ordner-Benennung
```
[Wochentag]__[YYYY-MM-DD]__[HH-MM-SS]_[Typ]/
```

**Beispiele:**
- `Montag__2025-01-06__08-30-15_Video/`
- `Freitag__2025-01-10__14-22-03_Audio/`
- `Sonntag__2025-01-12__09-15-45_Zeitlupe/`

### 📝 Datei-Benennung
| Typ | Dateiname | Format |
|-----|-----------|--------|
| **Video** | `aufnahme.h264` | H.264 Video |
| **Audio** | `aufnahme.wav` | WAV Audio |
| **Zeitlupe** | `aufnahme.h264` | H.264 High-FPS |
| **QR-Code** | `qr_code.png` | PNG Bild |
| **Info** | `upload_info.txt` | Text-Datei |

## ⚙️ Konfiguration der Pfade

### 🔧 .env-Konfiguration
```bash
# .env Datei
BASE_VIDEO_PATH=/media/external/vogel-aufnahmen
YOUTUBE_CHANNEL_URL=https://www.youtube.com/@vogel-kamera-linux
```

### 📊 Pfad-Generierung
```python
# Aus config.py
def get_video_path(year, week_number, timestamp, recording_type):
    """
    Generiert automatisch den vollständigen Pfad
    
    Args:
        year: Jahreszahl (2025)
        week_number: Kalenderwoche (1-52)
        timestamp: Zeitstempel mit Wochentag
        recording_type: "Video", "Audio", "Zeitlupe"
    
    Returns:
        Vollständiger Pfad zum Aufnahme-Ordner
    """
    return f"{BASE_PATH}/{year}/KW_{week_number:02d}/{timestamp}_{recording_type}"
```

## 📊 Aufnahme-Typen

### 🎥 Video-Aufnahmen
```python
# Typ: "Video"
timestamp = "Montag__2025-01-06__08-30-15"
path = "/media/external/vogel-aufnahmen/2025/KW_01/Montag__2025-01-06__08-30-15_Video/"

# Enthält:
├── aufnahme.h264         # Haupt-Video
├── qr_code.png          # YouTube QR-Code
└── upload_info.txt      # Upload-Details
```

### 🎵 Audio-Aufnahmen
```python
# Typ: "Audio" 
timestamp = "Dienstag__2025-01-07__14-22-03"
path = "/media/external/vogel-aufnahmen/2025/KW_01/Dienstag__2025-01-07__14-22-03_Audio/"

# Enthält:
├── aufnahme.wav         # Audio-Datei
├── qr_code.png          # YouTube QR-Code
└── upload_info.txt      # Upload-Details
```

### ⚡ Zeitlupe-Aufnahmen
```python
# Typ: "Zeitlupe"
timestamp = "Mittwoch__2025-01-08__09-15-45"
path = "/media/external/vogel-aufnahmen/2025/KW_01/Mittwoch__2025-01-08__09-15-45_Zeitlupe/"

# Enthält:
├── aufnahme.h264        # High-FPS Video
├── qr_code.png          # YouTube QR-Code
└── upload_info.txt      # Upload-Details
```

## 🗓️ Zeitstempel-Format

### 📅 Deutsche Wochentage
Das System verwendet deutsche Wochentagsnamen:
- `Montag`, `Dienstag`, `Mittwoch`, `Donnerstag`
- `Freitag`, `Samstag`, `Sonntag`

### ⏰ Zeitformat
```python
# Zeitstempel-Generierung
timestamp = datetime.now().strftime("%A__%Y-%m-%d__%H-%M-%S")

# Beispiele:
"Montag__2025-01-06__08-30-15"
"Freitag__2025-01-10__14-22-03"
"Sonntag__2025-01-12__09-15-45"
```

### 📊 Kalenderwochen
```python
# KW-Berechnung
week_number = datetime.now().isocalendar()[1]

# KW-Formatierung
folder_name = f"KW_{week_number:02d}"  # KW_01, KW_02, ..., KW_52
```

## 📁 Ordner-Management

### 🔄 Automatische Erstellung
```python
# Aus den Skripten
base_path = config.get_video_path(year, week_number, timestamp, "Video")
os.makedirs(base_path, exist_ok=True)
```

Das System erstellt automatisch:
1. **Jahr-Ordner** (z.B. `2025/`)
2. **Wochen-Ordner** (z.B. `KW_01/`)
3. **Aufnahme-Ordner** (z.B. `Montag__2025-01-06__08-30-15_Video/`)

### 🧹 Ordner-Struktur prüfen
```bash
#!/bin/bash
# check_structure.sh

BASE_PATH="/media/external/vogel-aufnahmen"

echo "📁 Ordnerstruktur-Übersicht:"
tree -L 3 "$BASE_PATH" 2>/dev/null || find "$BASE_PATH" -type d | head -20

echo -e "\n📊 Statistiken:"
echo "Jahre: $(find "$BASE_PATH" -maxdepth 1 -type d -name "20*" | wc -l)"
echo "Wochen: $(find "$BASE_PATH" -name "KW_*" -type d | wc -l)"
echo "Aufnahmen: $(find "$BASE_PATH" -name "*_Video" -o -name "*_Audio" -o -name "*_Zeitlupe" | wc -l)"

echo -e "\n💾 Speicherverbrauch:"
du -sh "$BASE_PATH"/* 2>/dev/null | sort -hr | head -10
```

## 🔍 Datei-Suche

### 📅 Nach Datum suchen
```bash
# Alle Aufnahmen von einem bestimmten Tag
find /media/external/vogel-aufnahmen -name "*2025-01-06*" -type d

# Alle Videos einer Woche
find /media/external/vogel-aufnahmen -path "*/KW_01/*" -name "*_Video" -type d

# Audio-Aufnahmen vom Wochenende
find /media/external/vogel-aufnahmen -name "*Samstag*" -o -name "*Sonntag*" | grep Audio
```

### 🎯 Nach Typ filtern
```bash
# Nur Video-Aufnahmen
find /media/external/vogel-aufnahmen -name "*_Video" -type d

# Nur Audio-Aufnahmen
find /media/external/vogel-aufnahmen -name "*_Audio" -type d

# Nur Zeitlupe-Aufnahmen
find /media/external/vogel-aufnahmen -name "*_Zeitlupe" -type d
```

### ⏰ Nach Uhrzeit suchen
```bash
# Morgendliche Aufnahmen (06-09 Uhr)
find /media/external/vogel-aufnahmen -name "*__0[6-9]-*" -type d

# Mittags-Aufnahmen (12-14 Uhr)
find /media/external/vogel-aufnahmen -name "*__1[2-4]-*" -type d

# Abend-Aufnahmen (18-20 Uhr)
find /media/external/vogel-aufnahmen -name "*__1[8-9]-*" -o -name "*__20-*" -type d
```

## 📊 QR-Code Integration

### 🔗 QR-Code Generierung
Jede Aufnahme erhält automatisch einen QR-Code mit:
- **YouTube-Kanal Link**
- **Projekt-Repository**
- **Aufnahme-Informationen**

### 📝 QR-Code Inhalt
```text
🐦 Vogel-Kamera-Linux
📅 Aufnahme: Montag, 06.01.2025 08:30
🎥 Typ: Video (4K, 15fps)
⏱️ Dauer: 5 Minuten

🌐 YouTube: https://www.youtube.com/@vogel-kamera-linux
📱 GitHub: https://github.com/kamera-linux/vogel-kamera-linux
```

### 🖼️ QR-Code Datei
```python
# Aus dem System generiert
qr_code_path = os.path.join(base_path, "qr_code.png")
# Größe: 200x200 px
# Format: PNG mit hohem Kontrast
```

## 📋 Upload-Informationen

### 📝 upload_info.txt
```text
# Beispiel-Inhalt
Vogel-Kamera-Linux - Aufnahme-Details
=====================================

Datum: Montag, 06. Januar 2025
Uhrzeit: 08:30:15
Typ: Video
Auflösung: 4096x2160
FPS: 15
Dauer: 5 Minuten
Codec: H.264

Kamera-Einstellungen:
- Autofokus: continuous
- Rotation: 180°
- HDR: off

System-Info:
- Python Version: 3.11.2
- Vogel-Kamera-Linux: v1.1.1
- Raspberry Pi: 5 Model B

YouTube-Kanal: https://www.youtube.com/@vogel-kamera-linux
GitHub-Repository: https://github.com/kamera-linux/vogel-kamera-linux
```

## 🧹 Wartung & Cleanup

### 📅 Alte Aufnahmen archivieren
```bash
#!/bin/bash
# archive_old_recordings.sh

BASE_PATH="/media/external/vogel-aufnahmen"
ARCHIVE_PATH="/media/backup/vogel-archiv"
DAYS_OLD=90

echo "🗂️ Archiviere Aufnahmen älter als $DAYS_OLD Tage..."

# Finde alte Ordner
find "$BASE_PATH" -type d -name "*_Video" -o -name "*_Audio" -o -name "*_Zeitlupe" | while read folder; do
    # Extrahiere Datum aus Ordnername
    date_part=$(basename "$folder" | cut -d'_' -f2)
    
    if [[ $(date -d "$date_part" +%s 2>/dev/null) -lt $(date -d "$DAYS_OLD days ago" +%s) ]]; then
        echo "📦 Archiviere: $folder"
        rsync -av "$folder" "$ARCHIVE_PATH/" && rm -rf "$folder"
    fi
done
```

### 💾 Speicherplatz überwachen
```bash
#!/bin/bash
# monitor_storage.sh

BASE_PATH="/media/external/vogel-aufnahmen"
THRESHOLD=80  # Warnung bei 80% Auslastung

usage=$(df "$BASE_PATH" | tail -1 | awk '{print $5}' | sed 's/%//')

if [ "$usage" -gt "$THRESHOLD" ]; then
    echo "⚠️ Speicherplatz-Warnung: ${usage}% belegt"
    echo "📊 Größte Ordner:"
    du -sh "$BASE_PATH"/* | sort -hr | head -5
    
    echo -e "\n💡 Empfehlungen:"
    echo "  - Alte Aufnahmen archivieren"
    echo "  - Video-Qualität reduzieren"
    echo "  - ROI verwenden für kleinere Dateien"
else
    echo "✅ Speicherplatz OK: ${usage}% belegt"
fi
```

### 🔍 Defekte Dateien finden
```bash
#!/bin/bash
# check_integrity.sh

BASE_PATH="/media/external/vogel-aufnahmen"

echo "🔍 Prüfe Datei-Integrität..."

# Prüfe Video-Dateien
find "$BASE_PATH" -name "aufnahme.h264" | while read video; do
    if ! ffprobe "$video" >/dev/null 2>&1; then
        echo "❌ Defektes Video: $video"
    fi
done

# Prüfe Audio-Dateien
find "$BASE_PATH" -name "aufnahme.wav" | while read audio; do
    if ! ffprobe "$audio" >/dev/null 2>&1; then
        echo "❌ Defekte Audio: $audio"
    fi
done

# Prüfe QR-Codes
find "$BASE_PATH" -name "qr_code.png" | while read qr; do
    if ! file "$qr" | grep -q "PNG"; then
        echo "❌ Defekter QR-Code: $qr"
    fi
done

echo "✅ Integritätsprüfung abgeschlossen"
```

## 📊 Statistiken & Berichte

### 📈 Aufnahme-Statistiken
```bash
#!/bin/bash
# recording_stats.sh

BASE_PATH="/media/external/vogel-aufnahmen"

echo "📊 Vogel-Kamera Statistiken"
echo "============================"

# Gesamtanzahl
total_video=$(find "$BASE_PATH" -name "*_Video" -type d | wc -l)
total_audio=$(find "$BASE_PATH" -name "*_Audio" -type d | wc -l)
total_slowmo=$(find "$BASE_PATH" -name "*_Zeitlupe" -type d | wc -l)

echo "🎥 Video-Aufnahmen: $total_video"
echo "🎵 Audio-Aufnahmen: $total_audio"
echo "⚡ Zeitlupe-Aufnahmen: $total_slowmo"
echo "📁 Gesamt: $((total_video + total_audio + total_slowmo))"

# Speicherverbrauch
total_size=$(du -sh "$BASE_PATH" | cut -f1)
echo "💾 Gesamtgröße: $total_size"

# Aktivitäts-Verteilung
echo -e "\n📅 Wochentag-Verteilung:"
for day in Montag Dienstag Mittwoch Donnerstag Freitag Samstag Sonntag; do
    count=$(find "$BASE_PATH" -name "*$day*" -type d | wc -l)
    echo "  $day: $count Aufnahmen"
done

# Aktuelle Woche
current_week=$(date +%V)
week_count=$(find "$BASE_PATH" -path "*/KW_$current_week/*" -type d | wc -l)
echo -e "\n🗓️ Diese Woche (KW $current_week): $week_count Aufnahmen"
```

## ✅ Best Practices

### 📁 Ordner-Organisation
- ✅ **Automatische Zeitstempel** verwenden
- ✅ **Deutsche Wochentage** für lokale Zuordnung
- ✅ **Kalenderwochen** für übersichtliche Gruppierung
- ✅ **Typ-Suffix** für schnelle Identifikation

### 💾 Speicher-Management
- ✅ **Regelmäßige Archivierung** (90+ Tage)
- ✅ **Speicherplatz-Monitoring** (80% Threshold)
- ✅ **Datei-Integritätsprüfung** (wöchentlich)
- ✅ **Backup-Strategie** für wichtige Aufnahmen

### 🔍 Suchbarkeit
- ✅ **Konsistente Benennungskonvention**
- ✅ **Metadaten in upload_info.txt**
- ✅ **QR-Codes** für mobile Referenz
- ✅ **Find-Kommandos** für automatisierte Suche

---

**📖 Siehe auch:**
- [[Recording Modes]] - Verschiedene Aufnahme-Modi
- [[Configuration]] - Pfad-Konfiguration in .env
- [[Performance Tuning]] - Speicher-Optimierung