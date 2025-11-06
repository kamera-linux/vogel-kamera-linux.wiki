# 🔍 Video-Analyse-Tool

> **Neu in v1.3.2:** Automatische Nachbearbeitung aufgezeichneter Videos mit YOLOv8 für Vogelinhalt-Erkennung

## 📖 Überblick

Das Video-Analyse-Tool (`tools/analyze_video_bird_content.py`) analysiert aufgezeichnete Videos automatisch auf Vogelinhalte und liefert detaillierte Statistiken über erkannte Vogel-Segmente.

### ✨ Hauptfunktionen

- **🤖 YOLOv8-basierte Erkennung:** Präzise Vogel-Detection in jedem Frame
- **📊 Segment-Detection:** Findet zusammenhängende Zeitabschnitte mit Vogel-Präsenz
- **⚡ Performance-Optimierung:** Konfigurierbare Sample-Rate für schnellere Analyse
- **📄 Flexible Ausgabe:** Terminal-Report und/oder JSON-Export
- **🗑️ Auto-Delete:** Automatisches Löschen von Videos ohne Vogelinhalt
- **📝 Strukturiertes Logging:** Alle Analysen werden protokolliert

---

## 🚀 Schnellstart

### Installation

```bash
# Dependencies installieren
pip install -r tools/requirements.txt

# Oder manuell:
pip install opencv-python>=4.8.0 ultralytics>=8.0.0 numpy>=1.24.0
```

### Erste Analyse

```bash
# Einzelnes Video analysieren
python tools/analyze_video_bird_content.py /pfad/zu/video.mp4

# Mit allen Features
python tools/analyze_video_bird_content.py video.mp4 \
    --sample-rate 10 \
    --threshold 0.4 \
    --output report.json \
    --delete \
    --log
```

---

## 📊 Verwendungsbeispiele

### 1. Einfache Analyse

```bash
python tools/analyze_video_bird_content.py video.mp4
```

**Ausgabe:**
```
🎬 Video Analysis Report
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📁 File: video.mp4
📊 Total Frames: 450 (analyzed: 90)
⏱️  Duration: 15.0 seconds
🐦 Bird Frames: 72 (80.0%)
🎯 Bird Segments: 2

📍 Detected Segments:
  ┌ Segment 1: 00:00:02 - 00:00:08 (72% bird frames)
  └ Segment 2: 00:00:11 - 00:00:14 (89% bird frames)

✅ Status: Significant bird activity detected
```

### 2. Batch-Processing für Verzeichnis

```bash
# Alle Videos eines Tages analysieren
for video in /media/extern/aufnahmen/2025/KW45/*.mp4; do
    python tools/analyze_video_bird_content.py "$video" \
        --sample-rate 5 \
        --delete \
        --log
done
```

### 3. JSON-Export für Archivierung

```bash
# Detaillierte Reports erstellen
python tools/analyze_video_bird_content.py video.mp4 \
    --output analysis_report.json \
    --log
```

**JSON-Struktur:**
```json
{
  "file": "/pfad/zu/video.mp4",
  "analysis_date": "2025-11-06T19:30:45",
  "total_frames": 450,
  "analyzed_frames": 90,
  "sample_rate": 5,
  "duration_seconds": 15.0,
  "bird_frames": 72,
  "bird_percentage": 80.0,
  "segments": [
    {
      "start_time": "00:00:02",
      "end_time": "00:00:08",
      "bird_percentage": 72.0
    }
  ]
}
```

### 4. Qualitätskontrolle nach Aufnahme

```bash
# Prüfen ob Aufnahmen Vogelinhalt haben (Threshold 50%)
python tools/analyze_video_bird_content.py latest_recording.mp4 \
    --threshold 0.5 \
    --delete
```

### 5. Schnelle Analyse mit hoher Sample-Rate

```bash
# Nur jeden 20. Frame analysieren (sehr schnell)
python tools/analyze_video_bird_content.py video.mp4 --sample-rate 20
```

---

## ⚙️ Parameter-Referenz

| Parameter | Beschreibung | Standard | Beispiele |
|-----------|--------------|----------|-----------|
| `video_path` | Pfad zum Video (Positional) | **erforderlich** | `video.mp4` |
| `--sample-rate` | Analysiert jeden n-ten Frame | 5 | `1`, `5`, `10`, `20` |
| `--threshold` | Erkennungsschwelle (0.0-1.0) | 0.3 | `0.3`, `0.5`, `0.7` |
| `--output` | JSON-Report speichern | - | `report.json` |
| `--delete` | Löscht Videos mit 0% Bird Content | False | Flag (ohne Wert) |
| `--log` | Aktiviert Logging | False | Flag (ohne Wert) |

### Sample-Rate Empfehlungen

| Video FPS | Sample-Rate | Analysierte Frames | Performance |
|-----------|-------------|-------------------|-------------|
| 30 fps | 1 | 100% (alle Frames) | Langsam, höchste Präzision |
| 30 fps | 5 | 20% | ⭐ **Empfohlen** - Gutes Balance |
| 30 fps | 10 | 10% | Schnell, ausreichend |
| 30 fps | 20 | 5% | Sehr schnell, Basis-Check |

### Threshold-Werte

| Threshold | Beschreibung | Verwendung |
|-----------|--------------|------------|
| 0.2 | Sehr sensitiv | Erkennt auch unscharfe/teilweise verdeckte Vögel |
| 0.3 | **Standard** | Ausgewogene Erkennung |
| 0.5 | Konservativ | Nur deutlich erkennbare Vögel |
| 0.7 | Sehr strikt | Nur perfekte Detections |

---

## 🔍 Technische Details

### Architektur

```
VideoAnalyzer Class
├── __init__() - Initialisiert YOLOv8-Modell
├── analyze_video() - Hauptanalyse-Loop
│   ├── Frame-Extraktion mit OpenCV
│   ├── YOLOv8-Inferenz (nur bird class: 14)
│   └── Frame-Skip gemäß sample_rate
├── _find_bird_segments() - Segment-Detection
│   ├── Gruppiert aufeinanderfolgende Bird-Frames
│   └── Toleriert kleine Lücken (3 Frames)
├── print_report() - Terminal-Ausgabe
│   └── Formatiertes Report mit Emojis
└── save_report() - JSON-Export
    └── Strukturierte Daten für Archivierung
```

### Model-Suche-Hierarchie

1. **Lokales Verzeichnis:** `models/yolov8n.pt`
2. **Config-Verzeichnis:** `config/models/yolov8n.pt`
3. **Auto-Download:** Ultralytics Hub (Fallback)

### Segment-Detection-Algorithmus

```python
# Gruppiert Bird-Frames mit max. 3 Frames Lücke
segments = []
current_segment = []

for frame_idx, has_bird in bird_detections:
    if has_bird:
        current_segment.append(frame_idx)
    elif len(current_segment) > 0:
        gap = frame_idx - current_segment[-1]
        if gap <= 3:  # Toleriert kleine Lücken
            current_segment.append(frame_idx)
        else:
            segments.append(current_segment)
            current_segment = []
```

---

## 📝 Logging

### Log-Verzeichnisstruktur

```
/var/log/vogel-kamera-linux/
└── 2025/
    └── KW45/
        ├── 20251106_193045_analyse.log
        ├── 20251106_194523_analyse.log
        └── 20251106_201138_analyse.log
```

### Log-Format

```
2025-11-06 19:30:45,123 - INFO - Starting video analysis: video.mp4
2025-11-06 19:30:45,234 - INFO - Video info: 450 frames, 15.0s duration
2025-11-06 19:30:46,456 - INFO - Model loaded: models/yolov8n.pt
2025-11-06 19:30:50,789 - INFO - Analysis complete: 72/90 frames with birds (80.0%)
2025-11-06 19:30:50,790 - INFO - Found 2 bird segments
2025-11-06 19:30:50,791 - INFO - Report saved: report.json
```

---

## 🗑️ Auto-Delete-Feature

### Funktionsweise

- **Bedingung:** Video hat **exakt 0%** Bird Content
- **Aktion:** Löscht Video-Datei und leere Eltern-Verzeichnisse
- **Sicherheit:** Nur mit `--delete` Flag aktiv

### Beispiel

```bash
# Video ohne Vogelinhalt wird gelöscht
python tools/analyze_video_bird_content.py empty_video.mp4 --delete

# Ausgabe:
❌ Status: No bird content detected (0.0%)
🗑️  Deleted: empty_video.mp4 (no bird content)
🗑️  Deleted empty directory: /media/extern/aufnahmen/2025/KW45/Montag__2025-11-06__14-30-00/
```

### Batch-Cleanup

```bash
# Bereinigt alle Videos ohne Vogelinhalt
find /media/extern/aufnahmen/2025/KW45/ -name "*.mp4" | while read video; do
    python tools/analyze_video_bird_content.py "$video" --delete --log
done
```

---

## 🎯 Anwendungsfälle

### 1. Post-Recording Qualitätskontrolle

Nach automatischen Aufnahmen prüfen welche Videos tatsächlich Vögel enthalten:

```bash
# In Cronjob oder nach Auto-Trigger
python tools/analyze_video_bird_content.py /media/extern/aufnahmen/latest.mp4 \
    --threshold 0.4 \
    --output /media/extern/reports/$(date +%Y%m%d_%H%M%S).json \
    --log
```

### 2. Archiv-Bereinigung

Alte Aufnahmen ohne Vogelinhalt löschen um Speicher freizugeben:

```bash
# Alle Videos aus Oktober 2025 prüfen und ggf. löschen
for video in /media/extern/aufnahmen/2025/KW4*/*.mp4; do
    python tools/analyze_video_bird_content.py "$video" --delete --log
done
```

### 3. Statistik-Sammlung

JSON-Reports sammeln für langfristige Analyse:

```bash
# Alle Videos analysieren und Reports speichern
for video in /media/extern/aufnahmen/2025/KW45/*.mp4; do
    base=$(basename "$video" .mp4)
    python tools/analyze_video_bird_content.py "$video" \
        --output "/media/extern/reports/${base}_report.json" \
        --log
done

# Reports aggregieren
python analyze_reports.py /media/extern/reports/*.json
```

### 4. Integration in Aufnahme-Workflow

```bash
#!/bin/bash
# Nach jeder Aufnahme automatisch analysieren

VIDEO_PATH="$1"

# Analyse durchführen
python tools/analyze_video_bird_content.py "$VIDEO_PATH" \
    --sample-rate 5 \
    --threshold 0.3 \
    --output "${VIDEO_PATH%.mp4}_report.json" \
    --log

# Bei 0% Bird Content löschen
if [ $? -eq 0 ]; then
    echo "✅ Analysis complete, report saved"
else
    echo "⚠️ Analysis failed"
fi
```

---

## 🔧 Troubleshooting

### Modell nicht gefunden

**Problem:**
```
Error: Could not find YOLOv8 model
```

**Lösung:**
```bash
# Modell manuell herunterladen
cd models/
wget https://github.com/ultralytics/assets/releases/download/v0.0.0/yolov8n.pt

# Oder config/models/ verwenden
mkdir -p config/models/
cp models/yolov8n.pt config/models/
```

### OpenCV-Fehler

**Problem:**
```
ImportError: libGL.so.1: cannot open shared object file
```

**Lösung:**
```bash
# Auf Raspberry Pi
sudo apt-get install -y libgl1-mesa-glx

# Oder headless OpenCV
pip install opencv-python-headless>=4.8.0
```

### Video kann nicht geöffnet werden

**Problem:**
```
Error: Could not open video file
```

**Lösung:**
```bash
# Prüfen ob Video existiert und lesbar ist
ls -lh /pfad/zu/video.mp4
file /pfad/zu/video.mp4

# Codec-Informationen prüfen
ffprobe /pfad/zu/video.mp4
```

### Langsame Performance

**Problem:** Analyse dauert sehr lange

**Lösung:**
```bash
# Sample-Rate erhöhen (weniger Frames analysieren)
python tools/analyze_video_bird_content.py video.mp4 --sample-rate 10

# Oder noch schneller
python tools/analyze_video_bird_content.py video.mp4 --sample-rate 20
```

---

## 📚 Weiterführende Dokumentation

- **[tools/README.md](../tools/README.md)** - Tool-Übersicht
- **[Release Notes v1.3.2](../releases/RELEASE_NOTES_v1.3.2.md)** - Vollständige Release-Informationen
- **[Changelog](Changelog.md)** - Versionshistorie
- **[AI Configuration](AI-Configuration.md)** - YOLOv8-Konfiguration

---

## 💡 Best Practices

### Performance-Optimierung

1. **Sample-Rate anpassen:** Für 30fps Videos reicht `--sample-rate 5-10`
2. **Threshold erhöhen:** Bei gutem Licht `--threshold 0.4-0.5` verwenden
3. **Batch-Processing:** Mehrere Videos nachts analysieren (Cronjob)

### Qualitätssicherung

1. **Immer loggen:** `--log` Flag für Nachverfolgbarkeit
2. **JSON-Reports:** Für spätere Analysen aufbewahren
3. **Stichproben:** Vor Auto-Delete manuelle Prüfung durchführen

### Speicher-Management

1. **Auto-Delete:** Nur für Aufnahmen ohne Vogelinhalt verwenden
2. **Threshold-Werte:** Bei niedrigen Werten (< 0.3) kein Auto-Delete
3. **Reports behalten:** JSON-Reports für Statistik aufbewahren

---

## 🤝 Feedback & Support

- **GitHub Issues:** [Bug Reports](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- **Discussions:** [Feature Requests](https://github.com/kamera-linux/vogel-kamera-linux/discussions)
- **Wiki:** [Weitere Dokumentation](Home.md)

---

**Version:** v1.3.2 | **Letztes Update:** 06.11.2025
