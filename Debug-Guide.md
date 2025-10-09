# 🐛 Debug Guide

Systematische Fehlerdiagnose und Debugging für das Vogel-Kamera-Linux System.

## 🎯 Übersicht

Diese Anleitung hilft bei:
- 🔍 **Systematischer Problemanalyse**
- 📋 **Log-Analyse und Interpretation**
- 🛠️ **Debug-Tools und -Techniken**
- 🔧 **Schritt-für-Schritt Troubleshooting**

## 🚀 Quick-Debug Checklist

### ⚡ 5-Minuten-Check
```bash
#!/bin/bash
# quick_debug.sh - Schnelle Systemprüfung

echo "🔍 Quick Debug Check für Vogel-Kamera-Linux"
echo "============================================"

# 1. SSH-Verbindung
echo -n "SSH-Verbindung: "
if ssh -o ConnectTimeout=5 pi@192.168.1.100 'echo "OK"' 2>/dev/null; then
    echo "✅ OK"
else
    echo "❌ FEHLER - Prüfe IP/Netzwerk"
fi

# 2. Python-Umgebung
echo -n "Python-Installation: "
if python3 --version >/dev/null 2>&1; then
    echo "✅ $(python3 --version)"
else
    echo "❌ FEHLER - Python nicht gefunden"
fi

# 3. Abhängigkeiten
echo -n "Kritische Module: "
MISSING_MODULES=""
for module in paramiko opencv-python ultralytics qrcode; do
    if ! python3 -c "import ${module}" 2>/dev/null; then
        MISSING_MODULES="$MISSING_MODULES $module"
    fi
done

if [ -z "$MISSING_MODULES" ]; then
    echo "✅ Alle vorhanden"
else
    echo "❌ Fehlen: $MISSING_MODULES"
fi

# 4. Libcamera (remote)
echo -n "Libcamera (Remote): "
if ssh -o ConnectTimeout=5 pi@192.168.1.100 'libcamera-hello --list-cameras' >/dev/null 2>&1; then
    echo "✅ OK"
else
    echo "❌ FEHLER - Kamera-Problem"
fi

# 5. Speicherplatz
echo -n "Speicherplatz: "
USAGE=$(df -h . | tail -1 | awk '{print $5}' | sed 's/%//')
if [ "$USAGE" -lt 90 ]; then
    echo "✅ $USAGE% belegt"
else
    echo "⚠️ $USAGE% - Wenig Platz!"
fi

echo ""
echo "🎯 Für detaillierte Analyse: debug_full.sh verwenden"
```

## 🔍 Detaillierte Systemanalyse

### 📊 Vollständige Diagnose
```bash
#!/bin/bash
# debug_full.sh - Umfassende Systemdiagnose

echo "🔍 Vollständige Vogel-Kamera-Linux Diagnose"
echo "==========================================="

# System-Informationen
echo -e "\n📋 SYSTEM-INFORMATIONEN"
echo "OS: $(uname -a)"
echo "Python: $(python3 --version 2>&1)"
echo "Speicher: $(free -h | grep Mem | awk '{print $2 " gesamt, " $7 " verfügbar"}')"
echo "CPU: $(nproc) Cores"

# Netzwerk-Status
echo -e "\n🌐 NETZWERK-STATUS"
echo "Lokale IP: $(hostname -I | cut -d' ' -f1)"

# SSH-Test mit Details
echo "SSH-Test zur Pi:"
ssh -v pi@192.168.1.100 'echo "SSH OK"' 2>&1 | grep -E "(debug1|Connected)"

# Python-Module Status
echo -e "\n🐍 PYTHON-MODULE STATUS"
cat << 'EOF' | python3
import sys
import pkg_resources

required_modules = [
    'paramiko', 'opencv-python', 'ultralytics', 'qrcode',
    'torch', 'PIL', 'numpy', 'matplotlib'
]

print("Modul\t\t\tVersion\t\tStatus")
print("-" * 50)

for module in required_modules:
    try:
        pkg = pkg_resources.get_distribution(module)
        print(f"{module:<20}\t{pkg.version:<10}\t✅ OK")
    except:
        try:
            __import__(module)
            print(f"{module:<20}\t{'unknown':<10}\t⚠️ Installiert, Version unbekannt")
        except ImportError:
            print(f"{module:<20}\t{'---':<10}\t❌ FEHLT")
EOF

# Remote-System Check
echo -e "\n🤖 REMOTE-SYSTEM CHECK (Raspberry Pi)"
if ssh -o ConnectTimeout=10 pi@192.168.1.100 'bash -s' << 'REMOTE_SCRIPT'
echo "Remote OS: $(cat /etc/os-release | grep PRETTY_NAME | cut -d'"' -f2)"
echo "Remote RAM: $(free -h | grep Mem | awk '{print $2}')"
echo "Remote CPU: $(cat /proc/cpuinfo | grep 'model name' | head -1 | cut -d':' -f2 | xargs)"

# Kamera-Test
echo -n "Kameras: "
CAMERAS=$(libcamera-hello --list-cameras 2>/dev/null | grep -c "Available cameras")
if [ "$CAMERAS" -gt 0 ]; then
    echo "✅ $CAMERAS gefunden"
    libcamera-hello --list-cameras 2>/dev/null | grep -A 2 "Available cameras"
else
    echo "❌ Keine Kameras erkannt"
fi

# Audio-Devices
echo -n "Audio-Devices: "
arecord -l 2>/dev/null | grep -c "card" || echo "0"

# Temp/Performance
echo "CPU-Temperatur: $(vcgencmd measure_temp 2>/dev/null || echo 'N/A')"
echo "GPU-Memory: $(vcgencmd get_mem gpu 2>/dev/null || echo 'N/A')"
REMOTE_SCRIPT
then
    echo "✅ Remote-Check erfolgreich"
else
    echo "❌ Remote-Check fehlgeschlagen"
fi

# Konfigurationsdateien
echo -e "\n⚙️ KONFIGURATIONSDATEIEN"
if [ -f ".env" ]; then
    echo "✅ .env vorhanden"
    echo "   Konfigurierte Parameter: $(grep -c '=' .env)"
else
    echo "❌ .env fehlt"
fi

if [ -f "config.py" ]; then
    echo "✅ config.py vorhanden"
else
    echo "❌ config.py fehlt"
fi

# Log-Dateien
echo -e "\n📋 LOG-DATEIEN"
LOG_DIR="logs"
if [ -d "$LOG_DIR" ]; then
    echo "✅ Log-Verzeichnis vorhanden"
    echo "   Anzahl Logs: $(ls -1 $LOG_DIR/*.log 2>/dev/null | wc -l)"
    echo "   Neuester Log: $(ls -1t $LOG_DIR/*.log 2>/dev/null | head -1)"
else
    echo "⚠️ Log-Verzeichnis fehlt"
fi

echo -e "\n🎯 Diagnose abgeschlossen!"
echo "Für spezifische Probleme siehe debug-Unterkapitel."
```

## 🛠️ Problem-spezifisches Debugging

### 🔌 SSH-Verbindungsprobleme
```bash
#!/bin/bash
# debug_ssh.sh - SSH-spezifische Diagnose

echo "🔌 SSH-Verbindung Debugging"
echo "=========================="

PI_IP="192.168.1.100"  # Anpassen!

# 1. Basis-Netzwerk-Test
echo -n "Ping-Test: "
if ping -c 1 -W 1 $PI_IP >/dev/null 2>&1; then
    echo "✅ Pi erreichbar"
else
    echo "❌ Pi nicht erreichbar im Netzwerk"
    echo "   Prüfe: IP-Adresse, WLAN/Ethernet, Router"
    exit 1
fi

# 2. Port-Test
echo -n "SSH-Port (22): "
if nc -z -w 1 $PI_IP 22 2>/dev/null; then
    echo "✅ Port offen"
else
    echo "❌ Port nicht erreichbar"
    echo "   Prüfe: SSH-Service auf Pi, Firewall"
fi

# 3. SSH-Schlüssel
echo -n "SSH-Schlüssel: "
if [ -f ~/.ssh/id_rsa ] || [ -f ~/.ssh/id_ed25519 ]; then
    echo "✅ Privater Schlüssel vorhanden"
    
    # Schlüssel auf Pi testen
    if ssh -o ConnectTimeout=5 -o PasswordAuthentication=no $PI_IP 'echo "Schlüssel OK"' 2>/dev/null; then
        echo "✅ SSH-Schlüssel funktioniert"
    else
        echo "❌ SSH-Schlüssel funktioniert nicht"
        echo "   Lösung: ssh-copy-id pi@$PI_IP"
    fi
else
    echo "❌ Kein SSH-Schlüssel gefunden"
    echo "   Erstelle einen: ssh-keygen -t ed25519"
fi

# 4. SSH-Config testen
echo -n "SSH-Konfiguration: "
if ssh -o ConnectTimeout=5 $PI_IP 'echo "Test"' 2>/dev/null; then
    echo "✅ SSH-Verbindung erfolgreich"
else
    echo "❌ SSH-Verbindung fehlgeschlagen"
    echo ""
    echo "🔧 Detaillierter SSH-Test:"
    ssh -vvv $PI_IP 'echo "Debug-Test"' 2>&1 | grep -E "(debug|error|fail)" | head -10
fi

# 5. Known_hosts prüfen
echo -n "Known_hosts: "
if ssh-keygen -F $PI_IP >/dev/null 2>&1; then
    echo "✅ Host bekannt"
else
    echo "⚠️ Host nicht in known_hosts"
    echo "   Bei erstem Connect normal"
fi
```

### 📷 Kamera-Debugging
```bash
#!/bin/bash
# debug_camera.sh - Kamera-spezifische Diagnose

echo "📷 Kamera-System Debugging"
echo "========================="

PI_IP="192.168.1.100"

# Remote Kamera-Diagnose
ssh $PI_IP 'bash -s' << 'CAMERA_DEBUG'
echo "🔍 Remote-Kamera-Diagnose auf $(hostname)"

# 1. Hardware-Erkennung
echo -n "Hardware-Erkennung: "
if lsmod | grep -q bcm2835_v4l2; then
    echo "✅ V4L2-Treiber geladen"
else
    echo "❌ V4L2-Treiber fehlt"
fi

# 2. Device-Files
echo -n "Device-Files: "
if ls /dev/video* >/dev/null 2>&1; then
    echo "✅ $(ls /dev/video* | wc -l) Video-Devices"
    ls -la /dev/video*
else
    echo "❌ Keine Video-Devices"
fi

# 3. Libcamera-Installation
echo -n "Libcamera: "
if command -v libcamera-hello >/dev/null; then
    echo "✅ Installiert"
    libcamera-hello --version 2>/dev/null || echo "Version unbekannt"
else
    echo "❌ Nicht installiert"
fi

# 4. Kamera-Erkennung
echo "Kamera-Liste:"
libcamera-hello --list-cameras 2>/dev/null || echo "❌ Keine Kameras oder libcamera-Fehler"

# 5. Kamera-Test
echo -n "Kamera-Funktionstest: "
if timeout 5 libcamera-hello --timeout 1000 >/dev/null 2>&1; then
    echo "✅ Grundfunktion OK"
else
    echo "❌ Kamera-Test fehlgeschlagen"
fi

# 6. Berechtigungen
echo -n "Berechtigungen: "
if groups | grep -q video; then
    echo "✅ User in video-Gruppe"
else
    echo "❌ User nicht in video-Gruppe"
    echo "   Lösung: sudo usermod -a -G video $USER"
fi

# 7. GPU-Memory
echo -n "GPU-Memory: "
GPU_MEM=$(vcgencmd get_mem gpu 2>/dev/null | cut -d= -f2)
if [ "${GPU_MEM%M}" -ge 128 ]; then
    echo "✅ $GPU_MEM"
else
    echo "⚠️ $GPU_MEM (empfohlen: ≥128M)"
    echo "   Lösung: echo 'gpu_mem=256' | sudo tee -a /boot/config.txt"
fi

# 8. Config.txt prüfen
echo "Kamera-Config (/boot/config.txt):"
grep -E "(camera|gpu_mem)" /boot/config.txt 2>/dev/null || echo "   Keine relevanten Einträge"
CAMERA_DEBUG

# Lokale Kamera-Tests
echo -e "\n🖥️ Lokale Kamera-Verbindung"
echo "Test der Remote-Kamera-Aufnahme..."

# Test-Aufnahme (sehr kurz)
if python3 -c "
import sys
sys.path.append('.')
try:
    from config import Config
    print('✅ Config-Import erfolgreich')
    
    # SSH-Test
    import paramiko
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    ssh.connect('$PI_IP', username='pi', key_filename=Config.SSH_KEY_PATH)
    
    # Kurzer libcamera-Test
    stdin, stdout, stderr = ssh.exec_command('libcamera-hello --timeout 100')
    exit_code = stdout.channel.recv_exit_status()
    
    if exit_code == 0:
        print('✅ Remote-Kamera-Test erfolgreich')
    else:
        print(f'❌ Remote-Kamera-Test fehlgeschlagen (Exit: {exit_code})')
        print(f'Error: {stderr.read().decode()}')
    
    ssh.close()
    
except Exception as e:
    print(f'❌ Fehler: {e}')
" then
    echo "✅ Lokale Kamera-Verbindung funktioniert"
else
    echo "❌ Lokale Kamera-Verbindung fehlgeschlagen"
fi
```

### 🤖 AI/YOLO-Debugging
```bash
#!/bin/bash
# debug_ai.sh - KI-System Debugging

echo "🤖 AI/YOLO-System Debugging"
echo "=========================="

# Python AI-Diagnose
python3 << 'AI_DEBUG'
import sys
import torch
import psutil
from pathlib import Path

print("🧠 AI-System Diagnose")
print("=" * 30)

# 1. PyTorch-Installation
print(f"PyTorch Version: {torch.__version__}")
print(f"CUDA verfügbar: {torch.cuda.is_available()}")
if torch.cuda.is_available():
    print(f"CUDA Version: {torch.version.cuda}")
    print(f"GPU Name: {torch.cuda.get_device_name(0)}")
else:
    print("CPU-Modus (normal für Raspberry Pi)")

# 2. Ultralytics/YOLO
try:
    from ultralytics import YOLO
    print("✅ Ultralytics importiert")
    
    # Test-Modell laden
    try:
        model = YOLO('yolov8n.pt')  # Kleinstes Modell
        print("✅ YOLOv8n Modell geladen")
        
        # Modell-Info
        print(f"   Parameter: {sum(p.numel() for p in model.model.parameters()):,}")
        
    except Exception as e:
        print(f"❌ YOLO-Modell-Fehler: {e}")
        
except ImportError as e:
    print(f"❌ Ultralytics-Import-Fehler: {e}")

# 3. Memory-Check
memory = psutil.virtual_memory()
print(f"\n💾 Speicher-Status:")
print(f"   Gesamt: {memory.total / (1024**3):.1f} GB")
print(f"   Verfügbar: {memory.available / (1024**3):.1f} GB")
print(f"   Prozent belegt: {memory.percent}%")

if memory.available < 1 * (1024**3):  # < 1GB
    print("⚠️ WARNUNG: Wenig verfügbarer Speicher für YOLO")

# 4. CPU-Info
print(f"\n⚙️ CPU-Info:")
print(f"   Cores: {psutil.cpu_count(logical=False)} physisch, {psutil.cpu_count()} logisch")
print(f"   Auslastung: {psutil.cpu_percent(interval=1):.1f}%")

# 5. YOLO-Modelle prüfen
models_dir = Path.home() / '.ultralytics'
if models_dir.exists():
    print(f"\n📁 YOLO-Modelle in {models_dir}:")
    for model_file in models_dir.glob('*.pt'):
        size_mb = model_file.stat().st_size / (1024**2)
        print(f"   ✅ {model_file.name} ({size_mb:.1f} MB)")
else:
    print(f"\n📁 Keine YOLO-Modelle gefunden")
    print("   Werden beim ersten Lauf automatisch heruntergeladen")

# 6. Performance-Test
print(f"\n🏃 Performance-Test...")
try:
    import time
    import numpy as np
    
    # Dummy-Bild erstellen
    dummy_image = np.random.randint(0, 255, (640, 640, 3), dtype=np.uint8)
    
    # Zeit messen
    start_time = time.time()
    
    # Simulation einer YOLO-Inferenz (ohne echtes Modell)
    time.sleep(0.1)  # Simuliere Processing-Zeit
    
    end_time = time.time()
    
    print(f"   Simulierte Inferenz-Zeit: {end_time - start_time:.3f}s")
    
    # FPS-Schätzung basierend auf Hardware
    memory_gb = psutil.virtual_memory().total / (1024**3)
    if memory_gb < 2:
        estimated_fps = "0.1-0.5"
    elif memory_gb < 4:
        estimated_fps = "0.5-2"
    elif memory_gb < 8:
        estimated_fps = "2-5"
    else:
        estimated_fps = "5-15"
    
    print(f"   Geschätzte YOLO-FPS: {estimated_fps}")
    
except Exception as e:
    print(f"❌ Performance-Test-Fehler: {e}")

print("\n🎯 AI-Diagnose abgeschlossen")
AI_DEBUG
```

### 🔊 Audio-Debugging
```bash
#!/bin/bash
# debug_audio.sh - Audio-System Debugging

echo "🔊 Audio-System Debugging"
echo "========================"

# Lokale Audio-Diagnose
echo "🖥️ Lokales Audio-System:"

# 1. ALSA-Devices
echo "ALSA-Aufnahme-Devices:"
arecord -l 2>/dev/null || echo "❌ Keine Aufnahme-Devices"

echo -e "\nALSA-Wiedergabe-Devices:"
aplay -l 2>/dev/null || echo "❌ Keine Wiedergabe-Devices"

# 2. PulseAudio (falls vorhanden)
if command -v pulseaudio >/dev/null; then
    echo -e "\nPulseAudio-Status:"
    pulseaudio --check && echo "✅ PulseAudio läuft" || echo "❌ PulseAudio läuft nicht"
    
    if command -v pactl >/dev/null; then
        echo "PulseAudio-Quellen:"
        pactl list sources short 2>/dev/null
    fi
fi

# 3. Audio-Test (lokal)
echo -e "\nAudio-Aufnahme-Test (3 Sekunden):"
if arecord -d 3 -f cd /tmp/test_audio.wav >/dev/null 2>&1; then
    echo "✅ Lokale Aufnahme erfolgreich"
    
    # Datei-Info
    if command -v file >/dev/null; then
        file /tmp/test_audio.wav
    fi
    
    # Größe prüfen
    SIZE=$(stat -c%s /tmp/test_audio.wav 2>/dev/null || echo "0")
    if [ "$SIZE" -gt 1000 ]; then
        echo "✅ Audio-Daten vorhanden ($SIZE Bytes)"
    else
        echo "⚠️ Audio-Datei sehr klein oder leer"
    fi
    
    rm -f /tmp/test_audio.wav
else
    echo "❌ Lokale Aufnahme fehlgeschlagen"
fi

# Remote Audio-Diagnose
echo -e "\n🤖 Remote Audio-System (Raspberry Pi):"

PI_IP="192.168.1.100"

ssh $PI_IP 'bash -s' << 'AUDIO_DEBUG'
echo "Remote-Audio-Diagnose auf $(hostname)"

# 1. ALSA-Devices (remote)
echo "Remote ALSA-Aufnahme-Devices:"
arecord -l 2>/dev/null || echo "❌ Keine Aufnahme-Devices"

# 2. USB-Audio
echo -e "\nUSB-Audio-Devices:"
lsusb | grep -i audio || echo "Keine USB-Audio-Devices"

# 3. Audio-Module
echo -e "\nGeladene Audio-Module:"
lsmod | grep snd

# 4. ALSA-Config
echo -e "\nALSA-Konfiguration:"
if [ -f /proc/asound/cards ]; then
    cat /proc/asound/cards
else
    echo "❌ Keine Audio-Karten erkannt"
fi

# 5. Audio-Test (remote)
echo -e "\nRemote Audio-Test (2 Sekunden):"
if timeout 5 arecord -d 2 -f cd /tmp/remote_test.wav >/dev/null 2>&1; then
    echo "✅ Remote-Aufnahme erfolgreich"
    
    SIZE=$(stat -c%s /tmp/remote_test.wav 2>/dev/null || echo "0")
    echo "Größe: $SIZE Bytes"
    
    rm -f /tmp/remote_test.wav
else
    echo "❌ Remote-Aufnahme fehlgeschlagen"
fi

# 6. Berechtigungen
echo -e "\nAudio-Berechtigungen:"
if groups | grep -q audio; then
    echo "✅ User in audio-Gruppe"
else
    echo "❌ User nicht in audio-Gruppe"
    echo "   Lösung: sudo usermod -a -G audio $USER"
fi
AUDIO_DEBUG

# Test des kompletten Audio-Workflows
echo -e "\n🔄 Kompletter Audio-Workflow-Test:"

python3 << 'AUDIO_WORKFLOW'
try:
    import paramiko
    from config import Config
    
    print("🔗 SSH-Verbindung für Audio-Test...")
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    ssh.connect(Config.SSH_HOST, username=Config.SSH_USER, key_filename=Config.SSH_KEY_PATH)
    
    print("🎤 Remote-Audio-Test (3 Sekunden)...")
    cmd = f"arecord -d 3 -f cd -t wav - | base64"
    
    stdin, stdout, stderr = ssh.exec_command(cmd)
    audio_data = stdout.read()
    error_data = stderr.read()
    
    if len(audio_data) > 1000:  # Base64-kodierte Audio-Daten
        print("✅ Audio-Workflow erfolgreich")
        print(f"   Daten-Größe: {len(audio_data)} Bytes (base64)")
    else:
        print("❌ Audio-Workflow fehlgeschlagen")
        if error_data:
            print(f"   Fehler: {error_data.decode()}")
    
    ssh.close()
    
except Exception as e:
    print(f"❌ Workflow-Fehler: {e}")
AUDIO_WORKFLOW
```

## 📋 Log-Analyse

### 📝 Log-Parsing Tools
```python
#!/usr/bin/env python3
# log_analyzer.py - Automatische Log-Analyse

import re
import sys
from pathlib import Path
from datetime import datetime
from collections import defaultdict

def analyze_log_file(log_path):
    """Analysiere eine Log-Datei auf häufige Probleme"""
    
    if not Path(log_path).exists():
        print(f"❌ Log-Datei nicht gefunden: {log_path}")
        return
    
    print(f"📋 Analysiere: {log_path}")
    print("=" * 50)
    
    # Zähler für verschiedene Log-Level
    levels = defaultdict(int)
    errors = []
    warnings = []
    ssh_issues = []
    camera_issues = []
    
    with open(log_path, 'r', encoding='utf-8') as f:
        for line_num, line in enumerate(f, 1):
            line = line.strip()
            
            # Log-Level erkennen
            if 'ERROR' in line:
                levels['ERROR'] += 1
                errors.append((line_num, line))
            elif 'WARNING' in line:
                levels['WARNING'] += 1
                warnings.append((line_num, line))
            elif 'INFO' in line:
                levels['INFO'] += 1
            elif 'DEBUG' in line:
                levels['DEBUG'] += 1
            
            # Spezifische Probleme erkennen
            if re.search(r'ssh|connection|timeout', line, re.I):
                ssh_issues.append((line_num, line))
            
            if re.search(r'camera|libcamera|video', line, re.I):
                camera_issues.append((line_num, line))
    
    # Statistiken ausgeben
    print("📊 Log-Statistiken:")
    for level, count in levels.items():
        print(f"   {level}: {count}")
    
    # Häufigste Fehler
    if errors:
        print(f"\n🔴 Letzte {min(5, len(errors))} Fehler:")
        for line_num, error in errors[-5:]:
            print(f"   Zeile {line_num}: {error[:100]}...")
    
    # SSH-Probleme
    if ssh_issues:
        print(f"\n🔌 SSH-relevante Einträge ({len(ssh_issues)}):")
        for line_num, issue in ssh_issues[-3:]:
            print(f"   Zeile {line_num}: {issue[:100]}...")
    
    # Kamera-Probleme
    if camera_issues:
        print(f"\n📷 Kamera-relevante Einträge ({len(camera_issues)}):")
        for line_num, issue in camera_issues[-3:]:
            print(f"   Zeile {line_num}: {issue[:100]}...")
    
    # Empfehlungen
    print(f"\n💡 Empfehlungen:")
    if levels['ERROR'] > 10:
        print("   - Viele Fehler erkannt, prüfe System-Konfiguration")
    if len(ssh_issues) > 5:
        print("   - SSH-Probleme erkannt, prüfe Netzwerk-Verbindung")
    if len(camera_issues) > 0 and levels['ERROR'] > 0:
        print("   - Kamera-Fehler erkannt, führe debug_camera.sh aus")

if __name__ == "__main__":
    log_dir = Path("logs")
    
    if len(sys.argv) > 1:
        # Spezifische Log-Datei
        analyze_log_file(sys.argv[1])
    else:
        # Alle Log-Dateien im logs-Verzeichnis
        if log_dir.exists():
            log_files = list(log_dir.glob("*.log"))
            if log_files:
                # Neueste Log-Datei
                latest_log = max(log_files, key=lambda f: f.stat().st_mtime)
                analyze_log_file(latest_log)
            else:
                print("❌ Keine Log-Dateien gefunden")
        else:
            print("❌ logs-Verzeichnis nicht gefunden")
```

### 🔍 Live-Log-Monitor
```bash
#!/bin/bash
# log_monitor.sh - Live-Überwachung der Logs

echo "👀 Live-Log-Monitor"
echo "=================="

LOG_DIR="logs"

if [ ! -d "$LOG_DIR" ]; then
    echo "❌ Log-Verzeichnis '$LOG_DIR' nicht gefunden"
    exit 1
fi

# Neueste Log-Datei finden
LATEST_LOG=$(ls -1t $LOG_DIR/*.log 2>/dev/null | head -1)

if [ -z "$LATEST_LOG" ]; then
    echo "❌ Keine Log-Dateien gefunden"
    exit 1
fi

echo "📋 Überwache: $LATEST_LOG"
echo "   (Ctrl+C zum Beenden)"
echo ""

# Live-Monitoring mit Farben
tail -f "$LATEST_LOG" | while read line; do
    timestamp=$(date '+%H:%M:%S')
    
    if echo "$line" | grep -q "ERROR"; then
        echo -e "\033[91m[$timestamp] $line\033[0m"  # Rot
    elif echo "$line" | grep -q "WARNING"; then
        echo -e "\033[93m[$timestamp] $line\033[0m"  # Gelb
    elif echo "$line" | grep -q "INFO"; then
        echo -e "\033[92m[$timestamp] $line\033[0m"  # Grün
    else
        echo -e "\033[37m[$timestamp] $line\033[0m"  # Weiß
    fi
done
```

## 🎯 Problem-spezifische Guides

### 🚫 "Kein Video/Audio aufgenommen"
```bash
# Schritt-für-Schritt Diagnose
echo "🎬 Problem: Keine Aufnahme erstellt"
echo "=================================="

echo "1️⃣ Prüfe Basis-Verbindung:"
./debug_ssh.sh

echo -e "\n2️⃣ Prüfe Remote-Kamera:"
./debug_camera.sh

echo -e "\n3️⃣ Prüfe Skript-Parameter:"
echo "   - Ist die Aufnahme-Dauer > 0?"
echo "   - Sind die Pfade korrekt?"
echo "   - Ist genug Speicherplatz vorhanden?"

echo -e "\n4️⃣ Test mit minimalem Beispiel:"
echo "python3 ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py --duration 1"
```

### 📶 "Schlechte Performance/Lange Wartezeiten"
```bash
echo "⚡ Problem: Schlechte Performance"
echo "================================"

echo "1️⃣ Prüfe Hardware-Ressourcen:"
./debug_ai.sh

echo -e "\n2️⃣ Netzwerk-Latenz testen:"
ping -c 5 192.168.1.100

echo -e "\n3️⃣ SSH-Compression aktivieren:"
echo "   Füge zu ~/.ssh/config hinzu:"
echo "   Compression yes"
echo "   CompressionLevel 6"

echo -e "\n4️⃣ Verwende kleinere YOLO-Modelle:"
echo "   export YOLO_MODEL=yolov8n.pt"
```

### 🔄 "Hängende Prozesse/Skript stoppt"
```bash
echo "🔄 Problem: Hängende Prozesse"
echo "============================="

echo "1️⃣ Aktive Python-Prozesse finden:"
ps aux | grep python

echo -e "\n2️⃣ Hängende SSH-Verbindungen:"
ps aux | grep ssh

echo -e "\n3️⃣ Prozesse beenden:"
echo "   pkill -f 'ai-had-.*\.py'"
echo "   pkill -f 'ssh.*192.168.1.100'"

echo -e "\n4️⃣ Resource-Locks prüfen:"
ssh pi@192.168.1.100 'ps aux | grep libcamera'
```

## 🚀 Performance-Optimierung

### ⚡ Performance-Tuning Script
```bash
#!/bin/bash
# performance_tuning.sh - System-Optimierung

echo "⚡ Performance-Optimierung"
echo "========================="

# 1. SSH-Optimierung
echo "🔧 SSH-Optimierung..."
mkdir -p ~/.ssh
cat >> ~/.ssh/config << EOF
Host pi-kamera
    HostName 192.168.1.100
    User pi
    Compression yes
    CompressionLevel 6
    ServerAliveInterval 60
    ServerAliveCountMax 3
    TCPKeepAlive yes
EOF

# 2. Python-Optimierung
echo "🐍 Python-Optimierung..."
export PYTHONUNBUFFERED=1
export OMP_NUM_THREADS=$(nproc)

# 3. YOLO-Optimierung basierend auf Hardware
echo "🤖 YOLO-Optimierung..."
RAM_GB=$(free -g | grep Mem | awk '{print $2}')

if [ "$RAM_GB" -lt 4 ]; then
    export YOLO_MODEL=yolov8n.pt
    export YOLO_IMGSZ=320
    echo "   Konfiguriert für limitierte Hardware"
elif [ "$RAM_GB" -lt 8 ]; then
    export YOLO_MODEL=yolov8s.pt
    export YOLO_IMGSZ=416
    echo "   Konfiguriert für Standard-Hardware"
else
    export YOLO_MODEL=yolov8m.pt
    export YOLO_IMGSZ=640
    echo "   Konfiguriert für leistungsstarke Hardware"
fi

# 4. Temp-Verzeichnis optimieren
echo "📁 Temp-Optimierung..."
if [ -d "/tmp" ] && [ "$(df /tmp | tail -1 | awk '{print $4}')" -gt 1000000 ]; then
    export TMPDIR=/tmp
    echo "   Verwende /tmp für temporäre Dateien"
fi

echo "✅ Performance-Optimierung abgeschlossen"
echo "   Starte Skripte neu, um Änderungen zu übernehmen"
```

## 📞 Support & Hilfe

### 🆘 Support-Informationen sammeln
```bash
#!/bin/bash
# collect_support_info.sh - Sammle Debug-Informationen

echo "📞 Support-Informationen sammeln"
echo "================================"

SUPPORT_FILE="support_info_$(date +%Y%m%d_%H%M%S).txt"

{
    echo "=== VOGEL-KAMERA-LINUX SUPPORT INFO ==="
    echo "Erstellt: $(date)"
    echo "========================================="
    
    echo -e "\n=== SYSTEM ==="
    uname -a
    python3 --version
    free -h
    df -h .
    
    echo -e "\n=== NETZWERK ==="
    ping -c 3 192.168.1.100 2>&1
    
    echo -e "\n=== KONFIGURATION ==="
    if [ -f ".env" ]; then
        echo "✅ .env vorhanden"
        grep -v "PASSWORD\|SECRET\|KEY" .env | head -10
    else
        echo "❌ .env fehlt"
    fi
    
    echo -e "\n=== PYTHON-MODULE ==="
    pip list | grep -E "(paramiko|opencv|ultralytics|torch|PIL)"
    
    echo -e "\n=== LETZTE LOGS ==="
    if [ -d "logs" ]; then
        echo "Neueste 20 Log-Zeilen:"
        tail -20 logs/*.log 2>/dev/null | tail -20
    else
        echo "Keine Logs verfügbar"
    fi
    
    echo -e "\n=== FEHLERSTATUS ==="
    ./quick_debug.sh 2>&1
    
} > "$SUPPORT_FILE"

echo "📋 Support-Informationen gesammelt: $SUPPORT_FILE"
echo "   Sende diese Datei bei Support-Anfragen mit"

# Optional: Automatisch öffnen
if command -v cat >/dev/null; then
    echo -e "\n📄 Vorschau:"
    head -30 "$SUPPORT_FILE"
fi
```

---

**💡 Debugging-Tipps:**
- Verwende `./quick_debug.sh` für schnelle Checks
- Bei spezifischen Problemen die entsprechenden debug_*.sh Skripte nutzen
- Logs regelmäßig mit `log_analyzer.py` analysieren
- Bei Unsicherheiten Support-Informationen mit `collect_support_info.sh` sammeln

**🔗 Weitere Hilfe:**
- [[Known Issues]] - Bekannte Probleme und Lösungen
- [[FAQ]] - Häufige Fragen
- [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues) - Community-Support