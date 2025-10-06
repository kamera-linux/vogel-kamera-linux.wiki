# 🚀 Advanced Features

Erweiterte Funktionen und Konfigurationen für das Vogel-Kamera-Linux System.

## 🎯 Übersicht

Diese Seite behandelt fortgeschrittene Features für erfahrene Nutzer:
- 🎯 **Auto-Trigger System** mit 1-Sekunden-Reaktionszeit ⭐ **Neu in v1.2.0**
- 📺 **Preview-Stream** mit 640x480@5fps für Echtzeit-Monitoring ⭐ **Neu in v1.2.0**
- 📊 **System-Monitoring** mit Performance-Optimierung ⭐ **Neu in v1.1.9**
- 🤖 **Smart-Recording** mit KI-Triggern
- 🔄 **Multi-Kamera-Setups**
- ⏰ **Zeitgesteuerte Automatisierung**
- 🌐 **Remote-Monitoring** und APIs
- 📊 **Datenanalyse** und Statistiken
- 🔧 **Custom-Modifikationen**
- 🏗️ **3D-Hardware-Integration**

## 🎯 Auto-Trigger System (v1.2.0)

### ⚡ 1-Sekunden-Reaktionszeit
Das neue Auto-Trigger System startet automatisch Videoaufnahmen, sobald ein Vogel erkannt wird:

```bash
# Auto-Trigger starten (mit optimierten v1.2.0 Parametern)
cd kamera-auto-trigger
./start-vogel-beobachtung.sh
```

**Optimierte Standard-Einstellungen:**
- ⚡ **Trigger-Dauer:** 1.0s (Vogel muss nur 1 Sekunde sichtbar sein)
- 🎯 **Threshold:** 0.50 (höhere Genauigkeit, weniger Fehlalarme)
- ⏱️ **Cooldown:** 15s (schnellere Reaktion auf neue Vögel)
- 📺 **Preview:** 640x480 @ 5fps (verbesserte Bildqualität)
- 🖥️ **Max CPU Load:** 5.0 (tolerantere Grenze)

### 📺 Preview-Stream Management

```bash
# Preview-Stream mit optimierten Parametern starten
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 5 \
    --preview-width 640 \
    --preview-height 480
```

**Performance-Verbesserungen:**
- **Auflösung:** 640x480 statt 400x300 (2,56x mehr Pixel)
- **Frame-Rate:** 5 fps statt 4 fps (25% flüssiger)
- **Gesamt-Daten:** 307.200 Pixel/Frame (vorher 120.000)
- **CPU-Auslastung:** Optimiert von 82,6% auf 50-60%

### 🎛️ Erweiterte Trigger-Parameter

```bash
# Manuelle Anpassung für spezielle Szenarien
python scripts/ai-had-kamera-auto-trigger.py \
    --trigger-duration 1.0 \
    --trigger-threshold 0.50 \
    --detection-rate 0.55 \
    --cooldown 15 \
    --preview-fps 5 \
    --preview-width 640 \
    --preview-height 480 \
    --max-cpu-load 5.0
```

**Parameter-Erklärungen:**
| Parameter | Default | Beschreibung |
|-----------|---------|--------------|
| `--trigger-duration` | 1.0 | Sekunden bis Aufnahme startet |
| `--trigger-threshold` | 0.50 | Confidence-Schwellwert (0.0-1.0) |
| `--detection-rate` | 0.55 | Konsistenz-Check (0.0-1.0) |
| `--cooldown` | 15 | Wartezeit zwischen Aufnahmen (Sekunden) |
| `--preview-fps` | 5 | Preview-Bildrate |
| `--preview-width` | 640 | Preview-Breite in Pixel |
| `--preview-height` | 480 | Preview-Höhe in Pixel |
| `--max-cpu-load` | 5.0 | Maximale CPU-Last-Grenze |

### 🔍 Vergleich: v1.1.9 vs v1.2.0

| Feature | v1.1.9 | v1.2.0 | Verbesserung |
|---------|--------|--------|--------------|
| **Trigger-Zeit** | 2.0s | 1.0s ⚡ | 50% schneller |
| **Preview-Auflösung** | 400x300 | 640x480 📺 | 2,56x mehr Pixel |
| **Preview-FPS** | 4 fps | 5 fps | 25% flüssiger |
| **Threshold** | 0.40 | 0.50 🎯 | Weniger Fehlalarme |
| **Cooldown** | 30s | 15s ⏱️ | 50% kürzere Wartezeit |
| **Detection-Rate** | 65% | 55% | Optimierte Konsistenz |
| **Max CPU Load** | 4.0 | 5.0 | Tolerantere Grenze |
| **CPU-Auslastung** | 82,6% | 50-60% 📉 | 35-40% Reduktion |

### 📊 Workflow-Beispiele

#### Szenario 1: Maximale Genauigkeit
```bash
# Für seltene Vögel mit hoher Genauigkeit
python scripts/ai-had-kamera-auto-trigger.py \
    --trigger-threshold 0.70 \
    --detection-rate 0.70 \
    --cooldown 30
```

#### Szenario 2: Maximale Reaktionsgeschwindigkeit
```bash
# Für schnelle Vögel (Kolibris, Mauersegler)
python scripts/ai-had-kamera-auto-trigger.py \
    --trigger-duration 0.5 \
    --cooldown 5 \
    --trigger-threshold 0.40
```

#### Szenario 3: Energie-Sparmodus
```bash
# Reduzierte CPU-Last für 24/7 Betrieb
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 3 \
    --preview-width 400 \
    --preview-height 300 \
    --max-cpu-load 3.0
```

## 📊 System-Monitoring (v1.1.9)

### 🆕 Automatische Performance-Überwachung
Alle Kamera-Skripte verfügen jetzt über integrierte System-Überwachung:

```bash
# Beispiel System-Status vor Aufnahme:
📊 System-Status für pi@vogelkamera:
==================================================
🌡️ CPU-Temperatur: 58.4°C 🟢 OK
💾 Festplatte: 45G verwendet von 59G (79%) 🟢 OK
🧠 Arbeitsspeicher: 2.1G verwendet von 7.8G (5.6G verfügbar)
⚡ CPU-Load (1min): 0.8 🟢 NIEDRIG
==================================================
```

### 🛠️ Monitoring-Tools

#### 1. **remote_system_monitor.py** - Umfassendes Monitoring
```bash
python python-skripte/remote_system_monitor.py
# Vollständige System-Analyse mit JSON-Export
```

#### 2. **quick_system_check.py** - Schnelle Checks
```bash
python python-skripte/quick_system_check.py --watch
# Kontinuierliche System-Überwachung
```

### ⚡ Load-Balancing
- **Standard-Modus**: Optimal für Load < 1.0
- **Zeitlupe-Modus**: Kritisch bei Load > 1.0 (120fps-Anforderungen)
- **Audio-Modus**: Performance-Monitoring für Audio-Qualität

## 🤖 Smart-Recording mit KI

### 🎯 Intelligente Aufnahme-Trigger
```python
# smart_trigger.py - Beispiel-Implementierung
from ultralytics import YOLO
import time
import subprocess
from datetime import datetime

class SmartRecorder:
    def __init__(self):
        self.model = YOLO('yolov8n.pt')
        self.confidence_threshold = 0.6
        self.recording_active = False
        
    def monitor_and_record(self):
        """Kontinuierliches Monitoring mit intelligenten Triggern"""
        while True:
            # Schnelles Preview-Bild
            self.capture_preview()
            
            # KI-Analyse
            activity_score = self.analyze_activity()
            
            if activity_score > 0.8 and not self.recording_active:
                self.start_smart_recording(activity_score)
            
            time.sleep(5)  # Check alle 5 Sekunden
    
    def start_smart_recording(self, activity_score):
        """Starte Aufnahme basierend auf Aktivität"""
        if activity_score > 2.0:
            # Hohe Aktivität = 4K Video
            duration = 10
            resolution = "4096x2160"
        elif activity_score > 1.0:
            # Mittlere Aktivität = 1080p
            duration = 5
            resolution = "1920x1080"
        else:
            # Niedrige Aktivität = kurzes Video
            duration = 2
            resolution = "1280x720"
            
        subprocess.run([
            'python', 'ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py',
            '--duration', str(duration),
            '--width', resolution.split('x')[0],
            '--height', resolution.split('x')[1]
        ])
```

### 📊 Aktivitäts-basierte Modi
| Aktivitäts-Score | Aufnahme-Modus | Dauer | Qualität |
|------------------|----------------|-------|----------|
| **3.0+** | Zeitlupe + 4K | 15 Min | Maximum |
| **2.0-2.9** | 4K Standard | 10 Min | Hoch |
| **1.0-1.9** | 1080p | 5 Min | Standard |
| **0.5-0.9** | 720p | 2 Min | Basis |
| **<0.5** | Keine Aufnahme | - | - |

## 🔄 Multi-Kamera-Setup

### 📷 Mehrere Kameras koordinieren
```bash
#!/bin/bash
# multi_camera_recording.sh

echo "🎬 Multi-Kamera Aufnahme gestartet"

# Kamera 1: Hauptansicht (4K)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 --cam 0 --width 4096 --height 2160 \
    --rotation 0 &
PID1=$!

# Kamera 2: Nahaufnahme (1080p)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 --cam 1 --width 1920 --height 1080 \
    --roi 400,200,1120,680 &
PID2=$!

# Audio-Aufnahme parallel
python ai-had-audio-remote-param-vogel-libcamera-single.py \
    --duration 10 &
PID3=$!

# Warten bis alle fertig
wait $PID1 $PID2 $PID3

echo "✅ Multi-Kamera Aufnahme abgeschlossen"
```

### 🎥 Kamera-Rollen definieren
```python
# camera_roles.py
CAMERA_ROLES = {
    'main': {
        'cam_id': 0,
        'resolution': '4096x2160',
        'purpose': 'Hauptansicht Vogelhaus',
        'rotation': 0,
        'autofocus_range': 'full'
    },
    'detail': {
        'cam_id': 1,
        'resolution': '1920x1080',
        'purpose': 'Nahaufnahmen Futterplatz',
        'rotation': 180,
        'autofocus_range': 'macro',
        'roi': '400,200,1120,680'
    },
    'overview': {
        'cam_id': 2,
        'resolution': '1280x720',
        'purpose': 'Weitwinkel Gartenübersicht',
        'fps': 60
    }
}
```

## ⏰ Zeitgesteuerte Automatisierung

### 📅 Cron-basierte Scheduling
```bash
# Erweiterte Cron-Jobs für intelligente Aufnahmen
crontab -e

# Morgenaktivität (6-9 Uhr): Hohe Qualität
0 6-9 * * * cd /pfad/projekt && python smart_morning_recording.py

# Mittags-Check (12-14 Uhr): Schnelle Scans
*/15 12-14 * * * cd /pfad/projekt && python quick_scan.py

# Abendaktivität (17-19 Uhr): Zeitlupe-Modus
0 17,18,19 * * * cd /pfad/projekt && python evening_slowmo.py

# Nacht-Audio (20-6 Uhr): Nur Audio
0 20-23,0-5 * * * cd /pfad/projekt && python night_audio.py

# Wochenend-Marathon (Samstag/Sonntag): Erweiterte Aufnahmen
0 8 * * 6,0 cd /pfad/projekt && python weekend_marathon.py
```

### 🌅 Sonnenaufgang/Sonnenuntergang-basiert
```python
# astro_scheduler.py
from astral import LocationInfo
from astral.sun import sun
from datetime import datetime, timedelta
import schedule

def get_sun_times():
    """Berechne Sonnenauf- und untergang für Location"""
    city = LocationInfo("Berlin", "Germany", "Europe/Berlin", 52.5, 13.4)
    s = sun(city.observer, date=datetime.now())
    
    return {
        'sunrise': s['sunrise'],
        'sunset': s['sunset'],
        'dawn': s['dawn'],
        'dusk': s['dusk']
    }

def schedule_astronomical_recordings():
    """Plane Aufnahmen basierend auf Sonnenzeiten"""
    times = get_sun_times()
    
    # 30 Min vor Sonnenaufgang: Morgendliche Aktivität
    pre_sunrise = times['sunrise'] - timedelta(minutes=30)
    schedule.every().day.at(pre_sunrise.strftime('%H:%M')).do(dawn_recording)
    
    # Sonnenuntergang: Abendaktivität
    sunset_time = times['sunset']
    schedule.every().day.at(sunset_time.strftime('%H:%M')).do(dusk_recording)
```

## 🌐 Remote-Monitoring & APIs

### 📊 Status-API entwickeln
```python
# api_server.py
from flask import Flask, jsonify
import psutil
import subprocess
from datetime import datetime
import os

app = Flask(__name__)

@app.route('/api/status')
def system_status():
    """System-Status API"""
    return jsonify({
        'timestamp': datetime.now().isoformat(),
        'cpu_temp': get_cpu_temp(),
        'cpu_usage': psutil.cpu_percent(),
        'memory_usage': psutil.virtual_memory().percent,
        'disk_usage': psutil.disk_usage('/').percent,
        'camera_status': check_camera_status(),
        'last_recording': get_last_recording_info(),
        'network_status': check_network_connection()
    })

@app.route('/api/recordings')
def list_recordings():
    """Liste alle Aufnahmen"""
    base_path = "/media/external/vogel-aufnahmen"
    recordings = []
    
    for root, dirs, files in os.walk(base_path):
        if 'aufnahme.h264' in files or 'aufnahme.wav' in files:
            recordings.append({
                'path': root,
                'timestamp': os.path.getctime(root),
                'type': 'video' if 'aufnahme.h264' in files else 'audio',
                'size': sum(os.path.getsize(os.path.join(root, f)) for f in files)
            })
    
    return jsonify(recordings)

@app.route('/api/trigger/<recording_type>')
def trigger_recording(recording_type):
    """Ferngesteuerte Aufnahme auslösen"""
    scripts = {
        'video': 'ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py',
        'audio': 'ai-had-audio-remote-param-vogel-libcamera-single.py',
        'slowmo': 'ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py'
    }
    
    if recording_type in scripts:
        # Starte Aufnahme im Hintergrund
        subprocess.Popen(['python', scripts[recording_type], '--duration', '5'])
        return jsonify({'status': 'started', 'type': recording_type})
    
    return jsonify({'error': 'Unknown recording type'}), 400

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### 🔗 Webhook-Integration
```python
# webhook_notifications.py
import requests
import json
from datetime import datetime

class WebhookNotifier:
    def __init__(self, webhook_url):
        self.webhook_url = webhook_url
    
    def notify_recording_start(self, recording_info):
        """Benachrichtigung bei Aufnahme-Start"""
        payload = {
            "text": f"🎬 Aufnahme gestartet",
            "attachments": [{
                "color": "good",
                "fields": [
                    {"title": "Typ", "value": recording_info['type'], "short": True},
                    {"title": "Dauer", "value": f"{recording_info['duration']} Min", "short": True},
                    {"title": "Auflösung", "value": recording_info['resolution'], "short": True},
                    {"title": "Zeit", "value": datetime.now().strftime('%H:%M:%S'), "short": True}
                ]
            }]
        }
        
        requests.post(self.webhook_url, json=payload)
    
    def notify_bird_detected(self, detection_info):
        """Benachrichtigung bei Vogel-Erkennung"""
        payload = {
            "text": f"🐦 Vogel erkannt!",
            "attachments": [{
                "color": "warning",
                "fields": [
                    {"title": "Konfidenz", "value": f"{detection_info['confidence']:.2f}", "short": True},
                    {"title": "Anzahl", "value": str(detection_info['count']), "short": True},
                    {"title": "Zeit", "value": datetime.now().strftime('%H:%M:%S'), "short": True}
                ]
            }]
        }
        
        requests.post(self.webhook_url, json=payload)
```

## 📊 Datenanalyse & Statistiken

### 📈 Aktivitäts-Analyse
```python
# activity_analyzer.py
import pandas as pd
import matplotlib.pyplot as plt
from datetime import datetime, timedelta
import json
import glob

class ActivityAnalyzer:
    def __init__(self, data_path):
        self.data_path = data_path
        
    def generate_daily_report(self):
        """Erstelle täglichen Aktivitätsbericht"""
        recordings = self.load_recordings_data()
        
        # Gruppiere nach Stunden
        hourly_activity = recordings.groupby(recordings['timestamp'].dt.hour).size()
        
        # Visualisierung
        plt.figure(figsize=(12, 6))
        hourly_activity.plot(kind='bar')
        plt.title('Vogel-Aktivität nach Tageszeit')
        plt.xlabel('Stunde')
        plt.ylabel('Anzahl Aufnahmen')
        plt.savefig(f'/tmp/activity_report_{datetime.now().strftime("%Y%m%d")}.png')
        
        return {
            'total_recordings': len(recordings),
            'peak_hour': hourly_activity.idxmax(),
            'peak_activity': hourly_activity.max(),
            'average_per_hour': hourly_activity.mean(),
            'chart_path': f'/tmp/activity_report_{datetime.now().strftime("%Y%m%d")}.png'
        }
    
    def species_detection_stats(self):
        """Statistiken der erkannten Vogelarten"""
        ai_analyses = []
        
        for analysis_file in glob.glob(f"{self.data_path}/**/ai_analysis.json", recursive=True):
            with open(analysis_file, 'r') as f:
                ai_analyses.append(json.load(f))
        
        # Arten-Häufigkeit
        species_counts = {}
        for analysis in ai_analyses:
            for detection in analysis.get('detections', []):
                species = detection.get('species', 'unknown')
                species_counts[species] = species_counts.get(species, 0) + 1
        
        return species_counts
```

### 📊 Performance-Metriken
```python
# performance_metrics.py
import time
import psutil
from datetime import datetime

class PerformanceTracker:
    def __init__(self):
        self.metrics = []
    
    def start_recording_metrics(self):
        """Starte Performance-Aufzeichnung"""
        return {
            'start_time': time.time(),
            'start_cpu': psutil.cpu_percent(),
            'start_memory': psutil.virtual_memory().percent,
            'start_temp': self.get_cpu_temp()
        }
    
    def end_recording_metrics(self, start_metrics):
        """Beende Performance-Aufzeichnung"""
        duration = time.time() - start_metrics['start_time']
        
        metrics = {
            'duration': duration,
            'avg_cpu': (start_metrics['start_cpu'] + psutil.cpu_percent()) / 2,
            'avg_memory': (start_metrics['start_memory'] + psutil.virtual_memory().percent) / 2,
            'temp_rise': self.get_cpu_temp() - start_metrics['start_temp'],
            'timestamp': datetime.now()
        }
        
        self.metrics.append(metrics)
        return metrics
    
    def generate_performance_report(self):
        """Erstelle Performance-Bericht"""
        if not self.metrics:
            return None
            
        avg_duration = sum(m['duration'] for m in self.metrics) / len(self.metrics)
        avg_cpu = sum(m['avg_cpu'] for m in self.metrics) / len(self.metrics)
        max_temp_rise = max(m['temp_rise'] for m in self.metrics)
        
        return {
            'total_recordings': len(self.metrics),
            'average_duration': avg_duration,
            'average_cpu_usage': avg_cpu,
            'max_temperature_rise': max_temp_rise,
            'recommendations': self.get_optimization_recommendations(avg_cpu, max_temp_rise)
        }
```

## 🔧 Custom-Modifikationen

### 🎨 UI-Dashboard (optional)
```html
<!-- dashboard.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Vogel-Kamera Dashboard</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>
    <div class="dashboard">
        <h1>🐦 Vogel-Kamera Control Center</h1>
        
        <div class="status-cards">
            <div class="card">
                <h3>System Status</h3>
                <div id="system-status"></div>
            </div>
            
            <div class="card">
                <h3>Quick Actions</h3>
                <button onclick="triggerRecording('video')">📹 Video</button>
                <button onclick="triggerRecording('audio')">🎵 Audio</button>
                <button onclick="triggerRecording('slowmo')">⚡ Zeitlupe</button>
            </div>
        </div>
        
        <div class="charts">
            <canvas id="activity-chart"></canvas>
        </div>
    </div>
    
    <script>
        // Dashboard JavaScript
        function triggerRecording(type) {
            fetch(`/api/trigger/${type}`)
                .then(response => response.json())
                .then(data => alert(`${type} Aufnahme gestartet!`));
        }
        
        function updateStatus() {
            fetch('/api/status')
                .then(response => response.json())
                .then(data => {
                    document.getElementById('system-status').innerHTML = `
                        <p>CPU: ${data.cpu_usage}%</p>
                        <p>Temp: ${data.cpu_temp}</p>
                        <p>Memory: ${data.memory_usage}%</p>
                    `;
                });
        }
        
        setInterval(updateStatus, 5000);
        updateStatus();
    </script>
</body>
</html>
```

### 🔌 Plugin-System
```python
# plugin_manager.py
import importlib
import os

class PluginManager:
    def __init__(self, plugin_dir='plugins'):
        self.plugin_dir = plugin_dir
        self.plugins = {}
        
    def load_plugins(self):
        """Lade alle Plugins aus dem Plugin-Verzeichnis"""
        if not os.path.exists(self.plugin_dir):
            return
            
        for filename in os.listdir(self.plugin_dir):
            if filename.endswith('.py') and not filename.startswith('_'):
                module_name = filename[:-3]
                try:
                    module = importlib.import_module(f'{self.plugin_dir}.{module_name}')
                    if hasattr(module, 'VogelKameraPlugin'):
                        plugin = module.VogelKameraPlugin()
                        self.plugins[module_name] = plugin
                        print(f"✅ Plugin geladen: {module_name}")
                except Exception as e:
                    print(f"❌ Plugin-Fehler {module_name}: {e}")
    
    def execute_hook(self, hook_name, *args, **kwargs):
        """Führe Hook in allen Plugins aus"""
        results = {}
        for name, plugin in self.plugins.items():
            if hasattr(plugin, hook_name):
                try:
                    result = getattr(plugin, hook_name)(*args, **kwargs)
                    results[name] = result
                except Exception as e:
                    print(f"❌ Plugin-Hook-Fehler {name}.{hook_name}: {e}")
        return results

# Beispiel-Plugin
# plugins/notification_plugin.py
class VogelKameraPlugin:
    def __init__(self):
        self.name = "Notification Plugin"
    
    def on_recording_start(self, recording_info):
        """Hook: Aufnahme gestartet"""
        print(f"📧 Benachrichtigung: Aufnahme gestartet - {recording_info}")
    
    def on_bird_detected(self, detection_info):
        """Hook: Vogel erkannt"""
        print(f"🐦 Benachrichtigung: Vogel erkannt - {detection_info}")
    
    def on_recording_complete(self, recording_path):
        """Hook: Aufnahme abgeschlossen"""
        print(f"✅ Benachrichtigung: Aufnahme fertig - {recording_path}")
```

## 🌍 Integration-Beispiele

### 🏠 Home Assistant Integration
```yaml
# configuration.yaml
sensor:
  - platform: rest
    name: "Vogel Kamera Status"
    resource: "http://192.168.1.100:5000/api/status"
    json_attributes:
      - cpu_temp
      - cpu_usage
      - camera_status
      - last_recording

automation:
  - alias: "Vogel erkannt - Benachrichtigung"
    trigger:
      platform: webhook
      webhook_id: "vogel_detected"
    action:
      service: notify.mobile_app
      data:
        message: "🐦 Vogel am Futterplatz erkannt!"
        
  - alias: "Automatische Morgen-Aufnahme"
    trigger:
      platform: sun
      event: sunrise
      offset: "-00:30:00"
    action:
      service: rest_command.trigger_recording
      data:
        type: "video"
```

### 📱 MQTT Integration
```python
# mqtt_bridge.py
import paho.mqtt.client as mqtt
import json
from datetime import datetime

class MQTTBridge:
    def __init__(self, broker_host, topic_prefix="vogel_kamera"):
        self.client = mqtt.Client()
        self.topic_prefix = topic_prefix
        self.client.connect(broker_host, 1883, 60)
    
    def publish_status(self, status_data):
        """Publiziere System-Status"""
        topic = f"{self.topic_prefix}/status"
        self.client.publish(topic, json.dumps(status_data))
    
    def publish_detection(self, detection_data):
        """Publiziere Vogel-Erkennung"""
        topic = f"{self.topic_prefix}/detection"
        payload = {
            "timestamp": datetime.now().isoformat(),
            "birds_detected": detection_data['count'],
            "confidence": detection_data['confidence']
        }
        self.client.publish(topic, json.dumps(payload))
```

## ✅ Advanced Features Checklist

### 🤖 Smart-Recording
- [ ] KI-basierte Trigger implementiert
- [ ] Aktivitäts-Score-System konfiguriert
- [ ] Automatische Qualitäts-Anpassung aktiv
- [ ] Performance-optimiert für Hardware

### 🔄 Multi-Kamera
- [ ] Mehrere Kameras erkannt
- [ ] Rollen-basierte Konfiguration
- [ ] Synchronisierte Aufnahmen
- [ ] Koordinierte Steuerung

### ⏰ Automatisierung
- [ ] Cron-Jobs konfiguriert
- [ ] Sonnenzeit-basierte Scheduling
- [ ] Saisonale Anpassungen
- [ ] Fehlerbehandlung implementiert

### 🌐 Remote-Features
- [ ] Status-API verfügbar
- [ ] Webhook-Integration aktiv
- [ ] Dashboard zugänglich
- [ ] Monitoring funktional

### 📊 Analytics
- [ ] Datensammlung aktiv
- [ ] Berichte generiert
- [ ] Performance-Tracking
- [ ] Optimierungsempfehlungen

## 🏗️ 3D-Hardware-Integration ⭐ **Neu in v1.1.7**

### 📐 Professionelle Gehäuse-Konstruktionen
Das Vogel-Kamera-Linux Projekt bietet jetzt vollständige CAD-Dateien für 3D-gedruckte Hardware-Komponenten:

#### 🏠 Verfügbare Konstruktionen
- **Vogelhaus mit Kamera + Raspi** (All-in-One, 30,7 MB)
  - Integrierte Raspberry Pi Halterung
  - Wetterschutz für alle elektronischen Komponenten
  - Optimiert für Dauerbetrieb im Außenbereich
  
- **Vogelhaus mit Kamera** (Modulare Lösung, 4,3 MB)  
  - Separate Kamera-Integration
  - Externe Raspberry Pi Platzierung möglich
  - Kompakte und flexible Bauweise

#### 🔧 3D-Druck Integration
```python
# hardware_check.py - Hardware-Validation für 3D-Komponenten
def validate_3d_hardware():
    """Überprüft die korrekte Installation der 3D-gedruckten Komponenten"""
    checks = {
        'camera_mount': check_camera_positioning(),
        'weather_seal': check_weather_protection(), 
        'cable_management': check_cable_routing(),
        'ventilation': check_airflow()
    }
    return all(checks.values())

def optimize_for_hardware(config):
    """Optimiert Software-Einstellungen für 3D-Hardware"""
    if config['hardware_type'] == '3d_printed':
        config['camera']['rotation'] = adjust_for_mount_angle()
        config['recording']['outdoor_mode'] = True
        config['monitoring']['weather_compensation'] = True
    return config
```

#### 📋 Hardware-Features
- **Material:** PETG/ABS für UV-Beständigkeit
- **Präzision:** CAD-genau für perfekte Passung
- **Modularität:** Erweiterbar für zukünftige Komponenten
- **Wartung:** Einfach zugängliche Elektronik

### 🛠️ Installation & Setup
```bash
# 3D-Hardware spezifische Konfiguration
cd vogel-kamera-linux
cp config/3d-hardware.env.example .env

# Hardware-spezifische Kalibrierung
python3 python-skripte/calibrate_3d_hardware.py --mount-type all-in-one
```

#### 🎯 Erweiterte Integration
- **Sensoren:** Integration zusätzlicher Umweltsensoren möglich
- **Beleuchtung:** IR-LED Integration für Nachtaufnahmen  
- **Heizung:** Kondensations-Schutz für Winter-Betrieb
- **Wartung:** Tool-freie Öffnung für Batteriewechsel

---

**📖 Siehe auch:**
- [[3D Konstruktion]] - Vollständige CAD-Dokumentation und Downloads
- [[Hardware Setup]] - 3D-Komponenten in der Hardware-Einrichtung
- [[AI Configuration]] - KI-Setup für Smart-Features
- [[Performance Tuning]] - Optimierung für Advanced Features
- [[API Reference]] - Technische API-Details