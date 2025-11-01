# 📦 Dependencies

Alle Python-Pakete und Systemvoraussetzungen für das Vogel-Kamera-System.

> ⚠️ **Wichtig: Version-spezifische Dependencies!**  
> - **v1.3.0 (Trixie):** Python 3.13+, MediaMTX, apt-basierte Pakete  
> - **v1.2.x (Bookworm):** Python 3.11+, TCP-Streaming, pip-basierte Pakete  

## 🐍 Python-Anforderungen

### 📋 Mindestanforderungen (v1.3.0 Trixie)
- **Python:** 3.13+ (Trixie Standard)
- **Betriebssystem:** Raspberry Pi OS Trixie (Debian 13)
- **MediaMTX:** v1.9.1+ (RTSP-Server)
- **Speicher:** Minimum 4GB RAM
- **Speicherplatz:** 16GB frei für Videos/Bilder

### 📋 Mindestanforderungen (v1.2.x Bookworm Legacy)
- **Python:** 3.11+ oder höher
- **Betriebssystem:** Raspberry Pi OS Bookworm (Debian 12)
- **Speicher:** Minimum 4GB RAM
- **Speicherplatz:** 8GB frei für Videos/Bilder

## 📚 Python-Pakete

### 🔧 Haupt-Dependencies (Client-PC)
```txt
# config/requirements.txt (für Client-PC mit pip)
paramiko>=3.0.0          # SSH-Verbindungen
scp>=0.14.0             # Sichere Dateiübertragung
tqdm>=4.65.0            # Progress-Anzeigen
python-dotenv>=1.0.0    # .env-Dateien Support
qrcode[pil]>=7.4.0      # QR-Code Generierung
```

### 🍓 Raspberry Pi Dependencies (v1.3.0 Trixie)
> ⚠️ **Wichtig:** Auf Trixie müssen Python-Pakete via **apt** installiert werden (PEP 668)!

```bash
# Raspberry Pi - via apt-get (NICHT pip!)
sudo apt-get install -y \
    python3-scp \           # SCP-Transfers
    python3-paramiko \      # SSH-Verbindungen
    python3-opencv \        # Computer Vision
    python3-numpy           # Numerische Operationen
```

### 🤖 KI/Computer Vision (Optional)
```txt
# Für YOLOv8 Objekterkennung
ultralytics>=8.0.0     # YOLOv8 Framework
opencv-python>=4.8.0   # Bildverarbeitung
torch>=2.0.0           # PyTorch (CPU/GPU)
torchvision>=0.15.0    # Vision-Utilities
numpy>=1.24.0          # Numerische Operationen
pillow>=10.0.0         # Bildbearbeitung
```

### 📊 System-Monitoring (Optional)
```txt
# Für erweiterte Systemüberwachung
psutil>=5.9.0          # System-Performance
GPUtil>=1.4.0          # GPU-Monitoring (falls verfügbar)
```

## ⚙️ System-Dependencies

### 🎥 Multimedia-Bibliotheken (v1.3.0 Trixie)
```bash
# Raspberry Pi Trixie
sudo apt update
sudo apt install -y \
    rpicam-apps \         # rpicam-vid, rpicam-hello (v1.9.1+)
    libcamera-apps \      # Legacy Camera-Tools
    libcamera-dev \       # Entwicklungs-Header
    python3-libcamera \   # Python-Bindings
    ffmpeg \              # FFmpeg 7.1.2+ (Video-Kodierung)
    alsa-utils \          # Audio-Tools
    pulseaudio            # Audio-System
```

### 📡 MediaMTX RTSP-Server (v1.3.0 Trixie - ERFORDERLICH)
```bash
# MediaMTX Installation für Trixie
wget https://github.com/bluenviron/mediamtx/releases/download/v1.9.1/mediamtx_v1.9.1_linux_arm64v8.tar.gz
tar -xzf mediamtx_v1.9.1_linux_arm64v8.tar.gz
sudo mv mediamtx /usr/local/bin/
sudo chmod +x /usr/local/bin/mediamtx

# Konfiguration
sudo mkdir -p /etc/mediamtx
# Siehe docs/INSTALLATION-TRIXIE.md für mediamtx.yml

# Systemd Service
sudo systemctl enable mediamtx
sudo systemctl start mediamtx
```

### 🔧 Build-Tools
```bash
# Für Python-Pakete mit C-Extensions
sudo apt install -y \
    build-essential \
    python3-dev \
    python3-pip \
    python3-venv \
    git \
    cmake \
    pkg-config
```

### 🌐 Netzwerk-Tools
```bash
# SSH und Netzwerk-Utilities
sudo apt install -y \
    openssh-server \
    rsync \
    curl \
    wget \
    net-tools
```

## 🚀 Installation

### 1️⃣ System-Pakete installieren
```bash
# Update System
sudo apt update && sudo apt upgrade -y

# Installiere alle System-Dependencies
sudo apt install -y \
    libcamera-apps libcamera-dev python3-libcamera \
    ffmpeg alsa-utils pulseaudio \
    build-essential python3-dev python3-pip python3-venv \
    git cmake pkg-config \
    openssh-server rsync curl wget net-tools

# Reboot nach Kamera-Installation
sudo reboot
```

### 2️⃣ Python Virtual Environment
```bash
# Virtual Environment erstellen
python3 -m venv venv

# Aktivieren
source venv/bin/activate

# Pip aktualisieren
pip install --upgrade pip setuptools wheel
```

### 3️⃣ Python-Pakete installieren
```bash
# Basis-Pakete (erforderlich)
pip install paramiko scp tqdm python-dotenv "qrcode[pil]"

# KI-Pakete (optional, für Objekterkennung)
pip install ultralytics opencv-python torch torchvision numpy pillow

# System-Monitoring (optional)
pip install psutil GPUtil
```

### 4️⃣ Installation verifizieren
```bash
# Test-Script erstellen
cat > test_dependencies.py << 'EOF'
#!/usr/bin/env python3
"""Test aller Dependencies"""

def test_imports():
    """Teste alle wichtigen Imports"""
    tests = []
    
    # Basis-Pakete
    try:
        import paramiko
        tests.append(("✅ paramiko", paramiko.__version__))
    except ImportError as e:
        tests.append(("❌ paramiko", str(e)))
    
    try:
        import scp
        tests.append(("✅ scp", scp.__version__))
    except ImportError as e:
        tests.append(("❌ scp", str(e)))
    
    try:
        import tqdm
        tests.append(("✅ tqdm", tqdm.__version__))
    except ImportError as e:
        tests.append(("❌ tqdm", str(e)))
    
    try:
        import dotenv
        tests.append(("✅ python-dotenv", dotenv.__version__))
    except ImportError as e:
        tests.append(("❌ python-dotenv", str(e)))
    
    try:
        import qrcode
        tests.append(("✅ qrcode", qrcode.__version__))
    except ImportError as e:
        tests.append(("❌ qrcode", str(e)))
    
    # KI-Pakete (optional)
    try:
        import cv2
        tests.append(("✅ opencv-python", cv2.__version__))
    except ImportError:
        tests.append(("⚠️ opencv-python", "Nicht installiert (optional)"))
    
    try:
        import torch
        tests.append(("✅ torch", torch.__version__))
    except ImportError:
        tests.append(("⚠️ torch", "Nicht installiert (optional)"))
    
    try:
        from ultralytics import YOLO
        tests.append(("✅ ultralytics", "Importiert"))
    except ImportError:
        tests.append(("⚠️ ultralytics", "Nicht installiert (optional)"))
    
    # System-Info
    import sys
    import platform
    
    print("🐍 Python-Version:", sys.version)
    print("💻 System:", platform.system(), platform.release())
    print("🏗️ Architektur:", platform.machine())
    print()
    
    # Test-Ergebnisse
    print("📦 Dependency-Tests:")
    for name, version in tests:
        print(f"  {name}: {version}")
    
    # Kamera-Test
    print("\n📷 Kamera-Test:")
    try:
        import subprocess
        result = subprocess.run(['libcamera-hello', '--list-cameras'], 
                              capture_output=True, text=True, timeout=10)
        if result.returncode == 0:
            print("  ✅ libcamera: Kameras gefunden")
        else:
            print("  ❌ libcamera: Keine Kameras")
    except Exception as e:
        print(f"  ⚠️ libcamera: {e}")

if __name__ == "__main__":
    test_imports()
EOF

# Test ausführen
python test_dependencies.py
```

## 📝 Erweiterte Konfiguration

### 🎯 Optimierung für Raspberry Pi
```bash
# GPU Memory für Kamera-Performance
echo 'gpu_mem=128' | sudo tee -a /boot/config.txt

# Swap reduzieren (für SD-Karte)
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf

# Kamera aktivieren
sudo raspi-config nonint do_camera 0
```

### 🚀 Performance-Tuning
```bash
# Python-Optimierungen
export PYTHONOPTIMIZE=1
export PYTHONDONTWRITEBYTECODE=1

# NumPy Optimierungen (falls verwendet)
export OPENBLAS_NUM_THREADS=1
export MKL_NUM_THREADS=1
```

## 🔄 Update-Strategie

### 📅 Regelmäßige Updates
```bash
# System-Updates (monatlich)
sudo apt update && sudo apt upgrade -y

# Python-Package Updates (bei Bedarf)
pip list --outdated
pip install --upgrade paramiko scp tqdm python-dotenv qrcode

# Virtual Environment neu erstellen (bei Major-Updates)
deactivate
rm -rf venv
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 🔒 Pinned Versions (Produktion)
```txt
# requirements-pinned.txt für stabile Umgebung
paramiko==3.3.1
scp==0.14.5
tqdm==4.66.1
python-dotenv==1.0.0
qrcode[pil]==7.4.2
```

## 🐛 Dependency-Probleme

### ❌ Häufige Fehler

**1. ModuleNotFoundError:**
```bash
# Virtual Environment aktiviert?
source venv/bin/activate
pip install -r requirements.txt
```

**2. Build-Fehler bei Installation:**
```bash
# Build-Tools installieren
sudo apt install build-essential python3-dev
pip install --upgrade pip setuptools wheel
```

**3. Kamera nicht gefunden:**
```bash
# Kamera-Module aktivieren
sudo raspi-config
# Interface Options > Camera > Enable
sudo reboot
```

**4. Audio-Probleme:**
```bash
# ALSA-Tools installieren
sudo apt install alsa-utils
arecord -l  # Liste Audio-Geräte
```

### 🔧 Troubleshooting-Script
```bash
cat > dependency_doctor.sh << 'EOF'
#!/bin/bash
echo "🔍 Dependency-Diagnose..."

# Python-Version prüfen
python3 --version

# Virtual Environment prüfen
if [[ "$VIRTUAL_ENV" != "" ]]; then
    echo "✅ Virtual Environment aktiv: $VIRTUAL_ENV"
else
    echo "⚠️ Kein Virtual Environment aktiv"
fi

# pip freeze
echo "📦 Installierte Pakete:"
pip freeze | grep -E "(paramiko|scp|tqdm|dotenv|qrcode)"

# System-Pakete prüfen
echo "🔧 System-Dependencies:"
dpkg -l | grep -E "(libcamera|ffmpeg|python3-dev)" || echo "❌ Pakete fehlen"

# Kamera-Test
echo "📷 Kamera-Status:"
libcamera-hello --list-cameras || echo "❌ Kamera-Problem"

echo "✅ Diagnose abgeschlossen"
EOF

chmod +x dependency_doctor.sh
./dependency_doctor.sh
```

## ✅ Checkliste Dependencies

### 🖥️ System-Level
- [ ] Python 3.8+ installiert
- [ ] Virtual Environment erstellt
- [ ] libcamera-apps installiert
- [ ] Build-Tools installiert
- [ ] SSH-Server läuft

### 🐍 Python-Pakete
- [ ] paramiko (SSH)
- [ ] scp (Dateitransfer)
- [ ] tqdm (Progress)
- [ ] python-dotenv (Config)
- [ ] qrcode (QR-Codes)

### 🎯 Optional (KI)
- [ ] ultralytics (YOLOv8)
- [ ] opencv-python
- [ ] torch/torchvision

### 🧪 Tests
- [ ] Import-Tests bestanden
- [ ] Kamera erkannt
- [ ] SSH-Verbindung möglich
- [ ] Audio-Geräte verfügbar

---

**📖 Weiter mit:** [[Configuration]] - Konfiguration einrichten
**🔙 Zurück zu:** [[Installation Guide]] - Haupt-Installation