# 🤖 AI Configuration

Konfiguration und Setup der YOLOv8 Objekterkennung für das Vogel-Kamera-System.

> **🆕 Version 1.1.8 - Erweiterte AI-Features:**
> - **Flexible Modell-Auswahl** (YOLOv8, eigene Vogelarten-Modelle)
> - **Komplettes Training-Toolkit** für eigene Modelle
> - **Umfassende Dokumentation** für AI-Training
> 
> 📖 **Neu:** [Anleitung eigenes AI-Modell](../docs/ANLEITUNG-EIGENES-AI-MODELL.md)  
> 🛠️ **Neu:** [AI-Training-Tools](../ai-training-tools/)

## 🎯 Übersicht

Das Vogel-Kamera-System kann mit verschiedenen AI-Modellen erweitert werden für:
- 🐦 **Standard Vogelerkennung** (YOLOv8)
- 🎯 **Vogelarten-spezifische Erkennung** (eigene Modelle)
- 📊 **Objektklassifizierung** mit Confidence-Scores
- 🎯 **Smart-Aufnahme** (nur bei erkannten Vögeln)
- 📈 **Aktivitäts-Monitoring** verschiedener Arten

## 🔄 Automatische bird-species Modellerstellung (v1.1.8+)

**Neue Funktion**: Das System erstellt automatisch ein optimiertes bird-species Modell, falls es nicht vorhanden ist!

### Verwendung
```bash
# Bird-species Modell verwenden (wird automatisch erstellt)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
  --duration 5 --ai-modul on --ai-model bird-species
```

### Was passiert automatisch:
1. **Verfügbarkeitsprüfung**: System prüft `/usr/share/rpi-camera-assets/hailo_bird_species_inference.json`
2. **Automatische Erstellung**: Falls nicht vorhanden, wird das Modell generiert
3. **Optimiert für Vögel**: 
   - Niedrigere Schwelle (0.3) für bessere Sensitivität
   - Fokus nur auf COCO-Klasse 14 ("bird")
   - Temporaler Filter für stabile Erkennungen

### Generierte Konfiguration
```json
{
    "hailo_yolo_inference": {
        "threshold": 0.3,
        "class_filter": [14],
        "temporal_filter": {
            "tolerance": 0.15,
            "factor": 0.8,
            "visible_frames": 8,
            "hidden_frames": 2
        }
    }
}
```

## 📋 Voraussetzungen

### 🖥️ Hardware-Anforderungen
| Komponente | Minimum | Empfohlen | Optimal |
|------------|---------|-----------|---------|
| **RAM** | 4GB | 8GB | 16GB+ |
| **CPU** | Raspberry Pi 4B | Raspberry Pi 5 | x86_64 mit GPU |
| **GPU** | - | - | NVIDIA RTX (CUDA) |
| **Speicher** | 8GB frei | 16GB frei | 32GB+ frei |

### 🐍 Software-Dependencies
```bash
# KI-Pakete installieren
pip install ultralytics opencv-python torch torchvision numpy pillow
```

## 🚀 Installation

### 1️⃣ YOLOv8 installieren
```bash
# Virtual Environment erstellen (falls noch nicht vorhanden)
python3 -m venv venv

# Virtual Environment aktivieren
source venv/bin/activate  # Linux/macOS
# oder: venv\Scripts\activate  # Windows

# Ultralytics installieren (enthält YOLOv8)
pip install ultralytics

# Zusätzliche CV-Dependencies
pip install opencv-python-headless  # Ohne GUI (für Server)
# ODER
pip install opencv-python           # Mit GUI (für Desktop)
```

### 2️⃣ Modell herunterladen
```bash
# YOLOv8 Modelle automatisch herunterladen (beim ersten Start)
python -c "from ultralytics import YOLO; model = YOLO('yolov8n.pt')"

# Verfügbare Modell-Größen:
# yolov8n.pt  - Nano (6MB,   schnellste)
# yolov8s.pt  - Small (22MB, ausgewogen)
# yolov8m.pt  - Medium (52MB, gute Qualität)
# yolov8l.pt  - Large (87MB, hohe Qualität)
# yolov8x.pt  - XLarge (131MB, beste Qualität)
```

### 3️⃣ Konfiguration testen
```bash
# Test-Script erstellen
cat > test_yolo.py << 'EOF'
#!/usr/bin/env python3
"""YOLOv8 Test für Vogel-Erkennung"""

from ultralytics import YOLO
import cv2
import time

def test_yolo_detection():
    """Teste YOLOv8 mit Webcam oder Bild"""
    
    # Modell laden
    print("🤖 Lade YOLOv8 Modell...")
    model = YOLO('yolov8n.pt')  # Nano für Speed
    
    # Test mit Bild (falls verfügbar)
    test_image = '/tmp/test_bird.jpg'
    
    # Oder Kamera-Test
    print("📷 Teste mit libcamera...")
    import subprocess
    
    # Schnelles Test-Foto
    subprocess.run(['libcamera-still', '-o', test_image, '--immediate'], 
                   capture_output=True)
    
    if os.path.exists(test_image):
        print(f"🔍 Analysiere {test_image}...")
        
        # Objekterkennung
        results = model(test_image)
        
        # Ergebnisse anzeigen
        for result in results:
            boxes = result.boxes
            if boxes is not None:
                for box in boxes:
                    # Klasse und Confidence
                    cls = int(box.cls[0])
                    conf = float(box.conf[0])
                    class_name = model.names[cls]
                    
                    print(f"  🎯 {class_name}: {conf:.2f}")
                    
                    # Vögel sind Klasse 14 in COCO
                    if cls == 14 and conf > 0.5:
                        print("  🐦 VOGEL ERKANNT!")
            else:
                print("  ❌ Keine Objekte erkannt")
    else:
        print("❌ Kein Test-Bild verfügbar")

if __name__ == "__main__":
    test_yolo_detection()
EOF

python test_yolo.py
```

## ⚙️ Konfiguration

### 🔧 .env Erweiterung
```bash
# .env Datei erweitern
echo "# KI-Konfiguration" >> .env
echo "AI_ENABLED=true" >> .env
echo "YOLO_MODEL=yolov8n.pt" >> .env
echo "CONFIDENCE_THRESHOLD=0.5" >> .env
echo "BIRD_CLASS_ID=14" >> .env
echo "AI_DETECTION_INTERVAL=5" >> .env
```

### 📊 config.py Erweiterung
```python
# config.py ergänzen
class Config:
    # ... bestehende Konfiguration ...
    
    def get_ai_config(self):
        """KI-spezifische Konfiguration"""
        return {
            'enabled': os.getenv('AI_ENABLED', 'false').lower() == 'true',
            'model': os.getenv('YOLO_MODEL', 'yolov8n.pt'),
            'confidence_threshold': float(os.getenv('CONFIDENCE_THRESHOLD', '0.5')),
            'bird_class_id': int(os.getenv('BIRD_CLASS_ID', '14')),
            'detection_interval': int(os.getenv('AI_DETECTION_INTERVAL', '5'))
        }
    
    def validate_ai_config(self):
        """Validiere KI-Konfiguration"""
        errors = []
        
        if self.get_ai_config()['enabled']:
            try:
                from ultralytics import YOLO
                # Test Modell-Laden
                model_path = self.get_ai_config()['model']
                YOLO(model_path)
            except ImportError:
                errors.append("ultralytics nicht installiert")
            except Exception as e:
                errors.append(f"YOLO-Modell konnte nicht geladen werden: {e}")
        
        return errors
```

## 🐦 Vogel-Erkennung

### 🎯 COCO-Klassen für Vögel
YOLOv8 verwendet das COCO-Dataset mit folgenden vogelrelevanten Klassen:

| Klasse ID | Name | Beschreibung |
|-----------|------|--------------|
| **14** | `bird` | Allgemeine Vogelerkennung |
| **15** | `cat` | Katzen (Räuber) |
| **16** | `dog` | Hunde (Störfaktor) |
| **0** | `person` | Menschen (Störfaktor) |

### 📊 Konfidenz-Schwellwerte
```python
# Empfohlene Threshold-Werte
CONFIDENCE_THRESHOLDS = {
    'bird': 0.5,      # Standard für Vögel
    'person': 0.7,    # Höher für Menschen (weniger False Positives)
    'cat': 0.6,       # Mittel für Katzen
    'dog': 0.6        # Mittel für Hunde
}
```

### 🔍 Erweiterte Objekterkennung
```python
# ai_detection.py - Beispiel-Implementierung
from ultralytics import YOLO
import cv2
import numpy as np
from datetime import datetime

class BirdDetector:
    def __init__(self, model_path='yolov8n.pt', confidence=0.5):
        self.model = YOLO(model_path)
        self.confidence = confidence
        self.bird_class_id = 14
        
    def detect_birds(self, image_path):
        """Erkenne Vögel in einem Bild"""
        results = self.model(image_path)
        
        detections = []
        for result in results:
            boxes = result.boxes
            if boxes is not None:
                for box in boxes:
                    cls = int(box.cls[0])
                    conf = float(box.conf[0])
                    
                    if cls == self.bird_class_id and conf >= self.confidence:
                        # Bounding Box Koordinaten
                        x1, y1, x2, y2 = box.xyxy[0].tolist()
                        
                        detections.append({
                            'class': 'bird',
                            'confidence': conf,
                            'bbox': [x1, y1, x2, y2],
                            'timestamp': datetime.now()
                        })
        
        return detections
    
    def analyze_activity(self, image_path):
        """Analysiere Aktivität im Bild"""
        results = self.model(image_path)
        
        activity_score = 0
        detected_objects = []
        
        for result in results:
            boxes = result.boxes
            if boxes is not None:
                for box in boxes:
                    cls = int(box.cls[0])
                    conf = float(box.conf[0])
                    class_name = self.model.names[cls]
                    
                    if conf >= self.confidence:
                        detected_objects.append({
                            'class': class_name,
                            'confidence': conf
                        })
                        
                        # Aktivitäts-Score basierend auf Objekttyp
                        if cls == 14:  # Vogel
                            activity_score += conf * 2
                        elif cls in [15, 16]:  # Katze, Hund
                            activity_score += conf * 1.5
                        elif cls == 0:  # Person
                            activity_score += conf * 1.2
        
        return {
            'activity_score': activity_score,
            'objects': detected_objects,
            'timestamp': datetime.now()
        }
```

## 🔄 Smart-Aufnahme Integration

### 🎯 Intelligente Trigger
```python
# smart_recording.py
def smart_recording_trigger():
    """Starte Aufnahme nur bei erkannten Vögeln"""
    
    detector = BirdDetector()
    
    while True:
        # Schnelles Preview-Bild
        preview_path = '/tmp/preview.jpg'
        subprocess.run(['libcamera-still', '-o', preview_path, 
                       '--immediate', '--width', '640', '--height', '480'])
        
        # Vogel-Erkennung
        birds = detector.detect_birds(preview_path)
        
        if len(birds) > 0:
            print(f"🐦 {len(birds)} Vögel erkannt - Starte Aufnahme!")
            
            # Kamera-Skript aufrufen
            subprocess.run([
                'python', 'ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py',
                '--duration', '3',
                '--width', '1920',
                '--height', '1080'
            ])
            
            # Kurze Pause nach Aufnahme
            time.sleep(30)
        else:
            print("📷 Keine Vögel - warte...")
            time.sleep(5)
```

### 📊 Aktivitäts-basierte Aufnahme
```python
def activity_based_recording():
    """Aufnahme-Länge basierend auf Aktivität"""
    
    detector = BirdDetector()
    
    # Preview analysieren
    analysis = detector.analyze_activity('/tmp/preview.jpg')
    
    # Aufnahme-Dauer basierend auf Aktivität
    if analysis['activity_score'] > 3.0:
        duration = 10  # Hohe Aktivität - lange Aufnahme
        resolution = '4096x2160'  # Beste Qualität
    elif analysis['activity_score'] > 1.5:
        duration = 5   # Mittlere Aktivität
        resolution = '1920x1080'
    elif analysis['activity_score'] > 0.5:
        duration = 2   # Niedrige Aktivität
        resolution = '1280x720'
    else:
        return  # Keine Aufnahme
    
    print(f"🎬 Starte {duration}min Aufnahme bei Aktivität {analysis['activity_score']:.2f}")
```

## 📈 Performance-Optimierung

### ⚡ Modell-Auswahl
| Raspberry Pi Modell | Empfohlenes YOLO | FPS | Genauigkeit |
|---------------------|------------------|-----|-------------|
| **Pi 4B (4GB)** | yolov8n.pt | 1-2 | Basis |
| **Pi 4B (8GB)** | yolov8s.pt | 0.5-1 | Gut |
| **Pi 5 (8GB)** | yolov8s.pt | 2-3 | Gut |
| **Desktop/Server** | yolov8m.pt+ | 10+ | Hoch |

### 🔧 Performance-Tuning
```python
# Optimierungen für Raspberry Pi
def optimize_for_pi():
    import torch
    
    # CPU-only Modus
    torch.set_num_threads(2)
    
    # Modell in Half-Precision (falls unterstützt)
    model = YOLO('yolov8n.pt')
    model.to('cpu')
    
    # Kleinere Eingabe-Auflösung
    results = model(image_path, imgsz=320)  # Statt 640
    
    return results

# Memory-optimiert
def memory_efficient_detection():
    # Modell nur bei Bedarf laden
    model = None
    
    def detect(image_path):
        nonlocal model
        if model is None:
            model = YOLO('yolov8n.pt')
        
        # Nach Erkennung wieder freigeben
        results = model(image_path)
        
        # Optional: Modell freigeben bei wenig RAM
        # del model
        # model = None
        
        return results
```

### 📊 Batch-Verarbeitung
```bash
#!/bin/bash
# batch_ai_analysis.sh

# Alle unbearbeiteten Bilder analysieren
BASE_PATH="/media/external/vogel-aufnahmen"
AI_LOG="/var/log/vogel-ai.log"

find "$BASE_PATH" -name "aufnahme.h264" | while read video; do
    folder=$(dirname "$video")
    
    # Prüfe ob bereits analysiert
    if [ ! -f "$folder/ai_analysis.json" ]; then
        echo "🤖 Analysiere: $video" | tee -a "$AI_LOG"
        
        # Extrahiere Frame für Analyse
        ffmpeg -i "$video" -vframes 1 -f image2 "$folder/frame.jpg" 2>/dev/null
        
        # AI-Analyse
        python ai_batch_analysis.py "$folder/frame.jpg" "$folder/ai_analysis.json"
        
        # Temporäre Datei löschen
        rm -f "$folder/frame.jpg"
    fi
done
```

## 🔍 Monitoring & Logs

### 📊 AI-Aktivität überwachen
```python
# ai_monitor.py
import json
from datetime import datetime, timedelta

def generate_ai_report():
    """Erstelle KI-Aktivitäts-Bericht"""
    
    base_path = "/media/external/vogel-aufnahmen"
    
    stats = {
        'total_analyses': 0,
        'birds_detected': 0,
        'average_confidence': 0,
        'peak_activity_hours': {},
        'daily_detections': {}
    }
    
    # Alle AI-Analysen durchgehen
    for ai_file in glob.glob(f"{base_path}/**/ai_analysis.json", recursive=True):
        with open(ai_file, 'r') as f:
            analysis = json.load(f)
            
        stats['total_analyses'] += 1
        
        if analysis.get('birds_detected', 0) > 0:
            stats['birds_detected'] += 1
            
        # Tageszeit-Analyse
        timestamp = analysis.get('timestamp')
        if timestamp:
            hour = datetime.fromisoformat(timestamp).hour
            stats['peak_activity_hours'][hour] = stats['peak_activity_hours'].get(hour, 0) + 1
    
    return stats
```

### 📝 Logging-Konfiguration
```python
import logging

# AI-spezifisches Logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('/var/log/vogel-ai.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger('VogelAI')

# Beispiel-Verwendung
logger.info(f"🐦 {len(birds)} Vögel erkannt mit Konfidenz {avg_confidence:.2f}")
logger.warning("⚠️ Niedrige AI-Performance - Modell optimieren")
logger.error("❌ YOLO-Modell konnte nicht geladen werden")
```

## 🐛 Troubleshooting

### ❌ Häufige Probleme

**1. YOLO-Modell lädt nicht:**
```bash
# Modell manuell herunterladen
wget https://github.com/ultralytics/assets/releases/download/v8.0.0/yolov8n.pt

# Pfad prüfen
python -c "from ultralytics import YOLO; print(YOLO('yolov8n.pt').model)"
```

**2. Zu langsame Erkennung:**
```python
# Kleinere Eingabe-Auflösung
results = model(image, imgsz=320)  # Statt 640

# Oder nano-Modell verwenden
model = YOLO('yolov8n.pt')  # Statt yolov8s.pt
```

**3. Falsch-Positive Erkennungen:**
```python
# Höhere Konfidenz-Schwelle
confidence_threshold = 0.7  # Statt 0.5

# Zusätzliche Filterung
if confidence > 0.5 and bbox_area > min_area:
    # Nur größere Objekte akzeptieren
```

## ✅ Checkliste AI-Setup

### 🔧 Installation
- [ ] ultralytics installiert
- [ ] YOLO-Modell heruntergeladen
- [ ] Test-Erkennung erfolgreich
- [ ] config.py erweitert

### ⚙️ Konfiguration
- [ ] .env mit AI-Parametern
- [ ] Konfidenz-Schwelle angepasst
- [ ] Performance für Hardware optimiert
- [ ] Logging konfiguriert

### 🎯 Integration
- [ ] Smart-Trigger implementiert
- [ ] Batch-Analyse läuft
- [ ] Monitoring aktiv
- [ ] Fehlerbehandlung getestet

---

**📖 Siehe auch:**
- [[Performance Tuning]] - System-Optimierung
- [[Advanced Features]] - Erweiterte KI-Features
- [[Troubleshooting]] - Problemlösungen