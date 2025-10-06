# 🚀 Performance Tuning

Optimierung des Vogel-Kamera-Systems für maximale Performance auf verschiedenen Hardware-Konfigurationen.

## 🎯 Auto-Trigger Performance (v1.2.0)

### 📉 CPU-Optimierung: 82.6% → 50-60%

Das v1.2.0 Auto-Trigger System bringt dramatische Performance-Verbesserungen:

| Metrik | v1.1.9 | v1.2.0 | Verbesserung |
|--------|--------|--------|--------------|
| **CPU-Auslastung** | 82.6% | 50-60% | 📉 **~35% Reduktion** |
| **Frames/Trigger** | 4 FPS × 2s = 8 | 5 FPS × 1s = 5 | 37,5% effizienter |
| **Pixel/Frame** | 120.000 | 307.200 | 2,56x mehr Details |
| **Preview-Auflösung** | 400x300 | 640x480 | 2,56x bessere Qualität |
| **Reaktionszeit** | 2.0s | 1.0s | ⚡ 50% schneller |

**Wie erreicht?**
1. **Intelligenteres Triggering:** Reduzierte Frames von 8 → 5 für Konsistenz-Check
2. **Optimierte Detection-Rate:** 65% → 55% (weniger Frames müssen Vogel enthalten)
3. **Höhere Threshold:** 0.40 → 0.50 (weniger False Positives = weniger CPU-Zeit)
4. **Tolerantere CPU-Grenze:** 4.0 → 5.0 (verhindert unnötige Stream-Restarts)

### 🎛️ Performance-Optimierungs-Parameter

#### 1️⃣ **Preview-Stream Optimierung**

```bash
# Standard v1.2.0 (empfohlen - 50-60% CPU)
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 5 \
    --preview-width 640 \
    --preview-height 480

# Energie-Sparmodus (30-40% CPU)
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 3 \
    --preview-width 400 \
    --preview-height 300

# High-Performance (80-90% CPU)
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 10 \
    --preview-width 1280 \
    --preview-height 720
```

**Berechnungen:**
- **Standard:** 640 × 480 × 5 fps = **1.536.000 Pixel/Sekunde**
- **Energie-Spar:** 400 × 300 × 3 fps = **360.000 Pixel/Sekunde**
- **High-Perf:** 1280 × 720 × 10 fps = **9.216.000 Pixel/Sekunde**

#### 2️⃣ **Trigger-Timing Optimierung**

```bash
# Schneller = mehr CPU (kürzere Trigger-Dauer)
--trigger-duration 0.5  # 5 fps × 0.5s = 2,5 Frames zu analysieren

# Standard v1.2.0 (optimale Balance)
--trigger-duration 1.0  # 5 fps × 1s = 5 Frames zu analysieren

# Langsamer = weniger CPU (längere Trigger-Dauer)
--trigger-duration 2.0  # 5 fps × 2s = 10 Frames zu analysieren
```

#### 3️⃣ **CPU-Load Management**

```bash
# Konservativ (häufigere Stream-Restarts)
--max-cpu-load 3.0

# Standard v1.2.0 (optimale Stabilität)
--max-cpu-load 5.0

# Aggressiv (keine Restarts, höheres Risiko)
--max-cpu-load 8.0
```

**Stream-Restart-Mechanismus:**
- Überwacht 1-Minuten CPU-Load Average
- Bei Überschreitung von `max-cpu-load`: Preview-Stream wird neugestartet
- Verhindert Überlastung und System-Freeze
- v1.2.0: Tolerantere Grenze (5.0 statt 4.0) = weniger Restarts

#### 4️⃣ **Detection-Optimierung**

```bash
# Mehr Konsistenz = mehr CPU (mehr Frames müssen Vogel enthalten)
--detection-rate 0.80  # 80% der Frames

# Standard v1.2.0 (optimierte Balance)
--detection-rate 0.55  # 55% der Frames (reduziert von 65%)

# Weniger Konsistenz = weniger CPU
--detection-rate 0.40  # 40% der Frames
```

### 📊 Performance-Profile

#### Profil 1: **Maximale Effizienz** (24/7 Betrieb)
```bash
# CPU: 30-40%, Energiesparmodus
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 3 \
    --preview-width 400 \
    --preview-height 300 \
    --trigger-duration 2.0 \
    --detection-rate 0.40 \
    --max-cpu-load 3.0 \
    --cooldown 60
```

#### Profil 2: **Standard v1.2.0** (empfohlen)
```bash
# CPU: 50-60%, optimale Balance
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 5 \
    --preview-width 640 \
    --preview-height 480 \
    --trigger-duration 1.0 \
    --detection-rate 0.55 \
    --max-cpu-load 5.0 \
    --cooldown 15
```

#### Profil 3: **Maximale Genauigkeit** (Kurzzeitbetrieb)
```bash
# CPU: 80-90%, höchste Qualität
python scripts/ai-had-kamera-auto-trigger.py \
    --preview-fps 10 \
    --preview-width 1280 \
    --preview-height 720 \
    --trigger-duration 0.5 \
    --detection-rate 0.70 \
    --trigger-threshold 0.70 \
    --max-cpu-load 8.0 \
    --cooldown 5
```

### 🔍 Performance-Analyse

**CPU-Profiling:**
```bash
# CPU-Auslastung während Auto-Trigger überwachen
watch -n 1 'uptime | awk -F"load average:" '"'"'{print $2}'"'"''

# Prozess-spezifische CPU-Auslastung
top -bn1 | grep python
```

**Speicher-Analyse:**
```bash
# Speicher-Verbrauch des Auto-Trigger Prozesses
ps aux | grep ai-had-kamera-auto-trigger | awk '{print $6/1024 " MB"}'

# System-Gesamt-Speicher
free -h
```

**Temperatur-Monitoring:**
```bash
# Kontinuierliche Temperatur-Überwachung
watch -n 2 'vcgencmd measure_temp'

# Mit CPU-Load kombiniert
watch -n 2 'vcgencmd measure_temp && uptime'
```

## 📊 System-Monitoring (v1.1.9)

**Automatische Performance-Überwachung** - Alle Kamera-Skripte überwachen jetzt automatisch:
- 🌡️ **CPU-Temperatur** mit Warnstufen (>60°C Warnung, >70°C Kritisch)
- 💾 **Festplattenspeicher** mit Auslastungswarnung (>80% Warnung, >90% Kritisch)
- 🧠 **Arbeitsspeicher** (verwendet/gesamt/verfügbar)
- ⚡ **CPU-Load Average** mit Performance-Impact-Bewertung

### Load-Balancing für Aufnahmemodi:
- **Standard AI-Modus**: Load > 2.0 = HOCH, > 1.0 = MITTEL
- **Zeitlupe-Modus**: Load > 1.0 = KRITISCH (120fps-Anforderungen)
- **Audio-Modus**: Load-Monitoring für Audio-Qualität

## ❓🎯 Performance-Ziele

| Hardware | Ziel-Performance | Optimaler Einsatz |
|----------|------------------|-------------------|
| **Raspberry Pi 4B (4GB)** | 1080p@30fps, Audio stabil | Standard-Monitoring |
| **Raspberry Pi 5 (8GB)** | 4K@15fps, Zeitlupe@60fps | Hohe Qualität |
| **Desktop/Server** | 4K@60fps, AI-Echtzeit | Professionelle Nutzung |

## 🖥️ System-Optimierung

### 🔧 Raspberry Pi Konfiguration

#### 1️⃣ GPU-Speicher optimieren
```bash
# /boot/config.txt bearbeiten
sudo nano /boot/config.txt

# GPU-Memory für Kamera-Performance
gpu_mem=128

# Für 4K-Video oder AI
gpu_mem=256

# Kamera-spezifische Einstellungen
camera_auto_detect=1
dtoverlay=imx708  # Für Camera Module 3
```

#### 2️⃣ CPU-Governor anpassen
```bash
# Performance-Modus aktivieren
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Permanent in /etc/rc.local
echo 'echo performance | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor' >> /etc/rc.local

# Status prüfen
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```

#### 3️⃣ Swap optimieren
```bash
# Swap reduzieren (für SD-Karte)
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf

# Swap-Datei verkleinern
sudo dphys-swapfile swapoff
sudo nano /etc/dphys-swapfile
# CONF_SWAPSIZE=512  # Statt 1024

sudo dphys-swapfile setup
sudo dphys-swapfile swapon
```

#### 4️⃣ Kühlung optimieren
```bash
# GPIO-Lüfter konfigurieren (Pin 18)
echo 'dtoverlay=gpio-fan,gpiopin=18,temp=65000' | sudo tee -a /boot/config.txt

# Temperaturen überwachen
watch -n 2 'vcgencmd measure_temp'

# Throttling prüfen
vcgencmd get_throttled
# 0x0 = kein Throttling
# 0x50000 = Throttling aktiv
```

### 📊 Performance-Monitoring
```bash
#!/bin/bash
# performance_monitor.sh

echo "🖥️ System Performance Monitor"
echo "============================="

# CPU-Temperatur
temp=$(vcgencmd measure_temp | cut -d'=' -f2)
echo "🌡️ CPU Temperatur: $temp"

# CPU-Auslastung
cpu_usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
echo "⚡ CPU-Auslastung: ${cpu_usage}%"

# Speicher-Verbrauch
mem_info=$(free -h | grep Mem)
mem_used=$(echo $mem_info | awk '{print $3}')
mem_total=$(echo $mem_info | awk '{print $2}')
echo "💾 RAM: $mem_used / $mem_total"

# GPU-Speicher
gpu_mem=$(vcgencmd get_mem gpu | cut -d'=' -f2)
echo "🎮 GPU Memory: $gpu_mem"

# SD-Karten Performance
sd_speed=$(sudo hdparm -t /dev/mmcblk0 2>/dev/null | grep "Timing" | awk '{print $11 " " $12}')
echo "💿 SD-Karte: $sd_speed"

# Throttling-Status
throttle=$(vcgencmd get_throttled)
if [ "$throttle" = "throttled=0x0" ]; then
    echo "✅ Kein Throttling"
else
    echo "⚠️ Throttling erkannt: $throttle"
fi
```

## 🎥 Video-Performance

### 📊 Auflösungs-Optimierung

#### 🎯 Empfohlene Einstellungen
```bash
# Raspberry Pi 4B (4GB) - Ausgewogen
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 1920 --height 1080 --fps 30

# Raspberry Pi 5 (8GB) - Hohe Qualität
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 5 --width 4096 --height 2160 --fps 15

# Performance-optimiert (alle Modelle)
python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
    --duration 10 --width 1280 --height 720 --fps 60
```

#### 📈 Performance-Matrix
| Auflösung | FPS | Pi 4B | Pi 5 | CPU % | GPU Mem | SD-Speed |
|-----------|-----|-------|------|-------|---------|----------|
| 640×480 | 120 | ✅ | ✅ | 30% | 64MB | Normal |
| 1280×720 | 60 | ✅ | ✅ | 50% | 128MB | Hoch |
| 1920×1080 | 30 | ✅ | ✅ | 70% | 128MB | Hoch |
| 1920×1080 | 60 | ⚠️ | ✅ | 85% | 256MB | Sehr hoch |
| 4096×2160 | 15 | ⚠️ | ✅ | 60% | 256MB | Sehr hoch |
| 4096×2160 | 30 | ❌ | ⚠️ | 95% | 256MB | Maximum |

### 🔧 Codec-Optimierung
```bash
# H.264 (Standard, beste Kompatibilität)
--codec h264

# H.265 (bessere Kompression, höhere CPU-Last)
--codec h265

# Qualitäts-Einstellungen über libcamera
--quality 30  # Niedrig für Performance
--quality 50  # Standard
--quality 80  # Hoch für Qualität
```

### 🎯 ROI für Performance
```bash
# ROI reduziert Dateigröße und Processing
# Zentrum 50% bei 1920x1080
--roi 480,270,960,540

# Obere Hälfte (Vogelflug)
--roi 0,0,1920,540

# Performance-Gewinn: 50-70% weniger Daten
```

## ⚡ Zeitlupe-Optimierung

### 🎬 High-FPS Einstellungen
```bash
# Optimiert für Pi 4B
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 2 --width 1280 --height 720 --fps 120 --slowmotion

# Optimiert für Pi 5
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 3 --width 1536 --height 864 --fps 120 --slowmotion

# Maximum Performance (niedrige Auflösung)
python ai-had-kamera-remote-param-vogel-libcamera-zeitlupe.py \
    --duration 5 --width 800 --height 600 --fps 200 --slowmotion
```

### 📊 FPS vs. Auflösung
| Auflösung | Max FPS Pi4 | Max FPS Pi5 | Dateigröße/Min |
|-----------|-------------|-------------|----------------|
| 640×480 | 200+ | 300+ | 50MB |
| 1280×720 | 120 | 180 | 150MB |
| 1536×864 | 100 | 150 | 200MB |
| 1920×1080 | 60 | 120 | 300MB |

## 🎙️ Audio-Performance

### 🔊 Audio-Optimierung
```bash
# USB-Audio optimieren
# /etc/modprobe.d/alsa-base.conf
options snd-usb-audio nrpacks=1
options snd-usb-audio async_unlink=1
options snd-usb-audio sync_urb=0

# Audio-Latenz reduzieren
echo 'kernel.sched_rt_runtime_us = 950000' | sudo tee -a /etc/sysctl.conf

# ALSA-Puffer-Größe
# ~/.asoundrc
pcm.!default {
    type hw
    card 1
    device 0
    period_size 1024
    buffer_size 4096
}
```

### 📊 Audio-Qualität vs. Performance
| Samplerate | Bit-Tiefe | CPU % | Dateigröße/Min | Verwendung |
|------------|-----------|-------|----------------|------------|
| 22050 Hz | 16-bit | 5% | 2.5MB | Umgebung |
| 44100 Hz | 16-bit | 8% | 5MB | Standard |
| 48000 Hz | 16-bit | 10% | 5.5MB | Hoch |
| 96000 Hz | 24-bit | 20% | 17MB | Profi |

## 🌐 Netzwerk-Optimierung

### 📡 SSH-Performance
```bash
# SSH-Konfiguration optimieren
# ~/.ssh/config
Host raspberry-pi
    HostName 192.168.1.100
    User pi
    Compression yes
    CompressionLevel 6
    Cipher aes128-ctr
    ServerAliveInterval 60
    TCPKeepAlive yes
```

### 🚀 SCP-Transfer optimieren
```python
# In den Skripten bereits implementiert
scp_client = SCPClient(ssh_client.get_transport())

# Parallel-Transfer für große Dateien
def optimized_transfer(local_path, remote_path):
    # Kompression aktivieren
    ssh_client.get_transport().set_compression(True)
    
    # Progress-Bar für große Dateien
    with tqdm(unit='B', unit_scale=True) as pbar:
        def progress(filename, size, sent):
            pbar.total = size
            pbar.update(sent - pbar.n)
        
        scp_client.put(local_path, remote_path, progress=progress)
```

### 📊 Netzwerk-Überwachung
```bash
#!/bin/bash
# network_monitor.sh

echo "🌐 Netzwerk Performance"
echo "======================"

# Ping-Test
ping_time=$(ping -c 3 192.168.1.100 | tail -1 | awk '{print $4}' | cut -d'/' -f2)
echo "🏓 Ping: ${ping_time}ms"

# Bandwidth-Test mit iperf3 (falls installiert)
if command -v iperf3 &> /dev/null; then
    bandwidth=$(iperf3 -c 192.168.1.100 -t 5 -f M | grep "sender" | awk '{print $7 " " $8}')
    echo "🚀 Bandwidth: $bandwidth"
fi

# SSH-Verbindungstest
ssh_time=$(time ssh pi@192.168.1.100 'echo test' 2>&1 | grep real | awk '{print $2}')
echo "🔐 SSH Connect: $ssh_time"

# Transfer-Test (100MB)
dd if=/dev/zero of=/tmp/test_100mb bs=1M count=100 2>/dev/null
transfer_start=$(date +%s.%N)
scp /tmp/test_100mb pi@192.168.1.100:/tmp/ 2>/dev/null
transfer_end=$(date +%s.%N)
transfer_time=$(echo "$transfer_end - $transfer_start" | bc)
transfer_speed=$(echo "scale=2; 100 / $transfer_time" | bc)
echo "📤 Transfer: ${transfer_speed} MB/s"
rm /tmp/test_100mb
```

## 💾 Speicher-Optimierung

### 🗂️ SD-Karten Performance
```bash
# SD-Karte testen
sudo hdparm -t /dev/mmcblk0

# Empfohlene SD-Karten:
# - SanDisk Extreme: 90MB/s+ read
# - Samsung EVO Select: 100MB/s+ read
# - Kingston Canvas React: 100MB/s+ read

# SD-Karte optimieren
sudo tune2fs -o journal_data_writeback /dev/mmcblk0p2
sudo tune2fs -O ^has_journal /dev/mmcblk0p2
```

### 📊 Speicher-Monitoring
```bash
#!/bin/bash
# storage_monitor.sh

BASE_PATH="/media/external/vogel-aufnahmen"

echo "💾 Speicher-Überwachung"
echo "======================"

# Freier Speicherplatz
df -h "$BASE_PATH"

# Größte Dateien
echo -e "\n📁 Größte Ordner:"
du -sh "$BASE_PATH"/* 2>/dev/null | sort -hr | head -5

# I/O-Performance
echo -e "\n⚡ I/O-Performance:"
iostat -x 1 1 | grep -E "(Device|mmcblk0)"

# Schreibgeschwindigkeit testen
echo -e "\n✍️ Schreibtest (1GB):"
dd if=/dev/zero of="$BASE_PATH/test_write" bs=1M count=1000 oflag=direct 2>&1 | grep "copied"
rm -f "$BASE_PATH/test_write"
```

### 🧹 Automatische Cleanup
```bash
#!/bin/bash
# auto_cleanup.sh

BASE_PATH="/media/external/vogel-aufnahmen"
MAX_USAGE=80  # Maximum 80% Auslastung

current_usage=$(df "$BASE_PATH" | tail -1 | awk '{print $5}' | sed 's/%//')

if [ "$current_usage" -gt "$MAX_USAGE" ]; then
    echo "🧹 Automatische Bereinigung bei ${current_usage}% Auslastung"
    
    # Älteste Aufnahmen löschen (älter als 30 Tage)
    find "$BASE_PATH" -type d -name "*_Video" -o -name "*_Audio" -o -name "*_Zeitlupe" | \
    while read folder; do
        date_part=$(basename "$folder" | cut -d'_' -f2)
        if [[ $(date -d "$date_part" +%s 2>/dev/null) -lt $(date -d "30 days ago" +%s) ]]; then
            echo "🗑️ Lösche: $folder"
            rm -rf "$folder"
        fi
    done
    
    echo "✅ Bereinigung abgeschlossen"
fi
```

## 🤖 AI-Performance

### ⚡ YOLO-Optimierung
```python
# Optimiert für Raspberry Pi
import torch

# CPU-Threads begrenzen
torch.set_num_threads(2)

# Modell-Auswahl nach Hardware
def select_optimal_model():
    import psutil
    
    total_ram = psutil.virtual_memory().total / (1024**3)  # GB
    
    if total_ram < 2:
        return 'yolov8n.pt'  # Nano für <2GB RAM
    elif total_ram < 4:
        return 'yolov8n.pt'  # Nano für <4GB RAM  
    elif total_ram < 8:
        return 'yolov8s.pt'  # Small für 4-8GB RAM
    else:
        return 'yolov8m.pt'  # Medium für >8GB RAM

# Eingabe-Auflösung reduzieren
def optimized_detection(image_path):
    model = YOLO(select_optimal_model())
    
    # Kleine Eingabe für Speed
    results = model(image_path, imgsz=320)  # Statt 640
    
    return results
```

### 📊 AI-Performance Benchmarks
| Hardware | Modell | Input Size | FPS | RAM | Genauigkeit |
|----------|--------|------------|-----|-----|-------------|
| Pi 4B 4GB | yolov8n | 320×320 | 1.5 | 1GB | 85% |
| Pi 4B 8GB | yolov8n | 640×640 | 1.0 | 1.5GB | 90% |
| Pi 5 8GB | yolov8s | 320×320 | 2.0 | 2GB | 90% |
| Pi 5 8GB | yolov8s | 640×640 | 1.2 | 2.5GB | 95% |

## 📊 Performance-Tests

### 🧪 Benchmark-Suite
```bash
#!/bin/bash
# performance_benchmark.sh

echo "🚀 Vogel-Kamera Performance Benchmark"
echo "====================================="

# System-Info
echo "🖥️ System:"
cat /proc/cpuinfo | grep "Model"
free -h | grep Mem
vcgencmd measure_temp

# Video-Performance Test
echo -e "\n🎥 Video Performance Test:"
for res in "640x480" "1280x720" "1920x1080"; do
    echo "  Testing $res..."
    width=$(echo $res | cut -d'x' -f1)
    height=$(echo $res | cut -d'x' -f2)
    
    start_time=$(date +%s.%N)
    timeout 30 python ai-had-kamera-remote-param-vogel-libcamera-single-AI-Modul.py \
        --duration 1 --width $width --height $height --fps 30 >/dev/null 2>&1
    end_time=$(date +%s.%N)
    
    duration=$(echo "$end_time - $start_time" | bc)
    echo "    ✅ $res: ${duration}s"
done

# Audio-Performance Test
echo -e "\n🎵 Audio Performance Test:"
start_time=$(date +%s.%N)
timeout 15 python ai-had-audio-remote-param-vogel-libcamera-single.py \
    --duration 1 >/dev/null 2>&1
end_time=$(date +%s.%N)
duration=$(echo "$end_time - $start_time" | bc)
echo "  ✅ Audio: ${duration}s"

# Netzwerk-Performance
echo -e "\n🌐 Netzwerk Performance:"
ping -c 5 192.168.1.100 | tail -1

echo -e "\n📊 Benchmark abgeschlossen!"
```

## ✅ Performance-Checkliste

### 🔧 System-Level
- [ ] GPU-Memory auf 128MB+ gesetzt
- [ ] CPU-Governor auf performance
- [ ] Swap reduziert (SD-Karte)
- [ ] Kühlung optimiert
- [ ] Throttling überwacht

### 🎥 Video-Optimierung
- [ ] Auflösung an Hardware angepasst
- [ ] FPS realistisch gewählt
- [ ] ROI verwendet für Focus
- [ ] Codec optimiert

### 🌐 Netzwerk-Tuning
- [ ] SSH-Kompression aktiviert
- [ ] SCP-Transfer optimiert
- [ ] Ping-Zeiten <50ms
- [ ] Bandwidth ausreichend

### 💾 Speicher-Management
- [ ] Schnelle SD-Karte (U3)
- [ ] Automatisches Cleanup
- [ ] I/O-Performance überwacht
- [ ] Freier Speicher >20%

### 🤖 AI-Performance
- [ ] Modell-Größe passend
- [ ] Input-Size reduziert
- [ ] CPU-Threads begrenzt
- [ ] Memory-Management

---

**📖 Siehe auch:**
- [[Hardware Setup]] - Hardware-Optimierung
- [[AI Configuration]] - KI-Performance
- [[Troubleshooting]] - Performance-Probleme