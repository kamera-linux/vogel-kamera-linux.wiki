# 🎥 Usage Examples v2.1.1

Praktische Anwendungsbeispiele für vogel-kamera-linux v2.1.1 - Python-basierte Orchestrierung mit Detect-and-Record Mode.

> ℹ️ **v2.1.1 NEU:** Detect-and-Record Zwei-Phasen-Mode (EMPFOHLEN!)  
> Vogelerkennung → automatische Aufnahme. Verhindert Time-Lapse Probleme.  
> **Graceful Shutdown:** Ctrl+C ohne Zombie-Prozesse!

---

## 🆕 DETECT-AND-RECORD Mode (EMPFOHLEN!) ⭐

**Was ist das?** Zwei-Phasen-Modus: 
1. Phase 1 - Schnelle Vogelerkennung (ohne Video speichern)
2. Phase 2 - Nach Trigger automatisch 30s Video + Audio aufnehmen

### Standard Setup (Einfach starten, längste Session)

```bash
cd ~/vogel-kamera-linux/unified-monitor-client

# Endlosschleife: Erkennt Vogel → nimmt 30s auf → zurück zu Erkennung
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.4 \
  --cooldown 15 \
  --trigger 1.0 \
  --duration 30 \
  --repeat
```

**Parameter erklärungen:**
- `--threshold 0.4`: Erkennungs-Sicherheit (0.3=sensibel, 0.7=sicher)
- `--cooldown 15`: 15s Pause nach Aufnahme (Speicher sparen)
- `--trigger 1.0`: Vogel muss 1.0s sichtbar sein zum Triggern
- `--duration 30`: Aufnahmedauer pro Vogel (in Sekunden)
- `--repeat`: Endlosschleife (drücke Ctrl+C zum Beenden)

**Ergebnis:** MP4-Videos im Ordner `~/Videos/Vogelhaus/`

---

### Varianten für verschiedene Szenarien

#### 🌅 Morgen-Session (sensibel, mehr Vögel erfassen)
```bash
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.3 \
  --cooldown 5 \
  --trigger 0.5 \
  --duration 60 \
  --repeat
```
**Für:** Morgendliche Aktivität (6-10 Uhr), mehr Detektionen gewünscht

---

#### 🌙 Nacht-Session (konservativ, weniger False Positives)
```bash
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.7 \
  --cooldown 30 \
  --trigger 2.0 \
  --duration 45 \
  --repeat
```
**Für:** Nacht-Monitoring, weniger Insekten/Wind-Fehler

---

#### 4️⃣ 4K Cinema Qualität mit Detect-and-Record
```bash
python3 unified_monitor_client.py 4k \
  --detect-and-record \
  --threshold 0.4 \
  --cooldown 20 \
  --trigger 1.0 \
  --duration 60 \
  --repeat
```
**Für:** High-Quality Videos (4096x2160), YouTube/Publikation

---

#### ⏱️ Slow-Motion mit Detect-and-Record
```bash
python3 unified_monitor_client.py slowmo \
  --detect-and-record \
  --threshold 0.4 \
  --cooldown 15 \
  --trigger 1.0 \
  --duration 30 \
  --repeat
```
**Für:** Flug-Bewegungen in Zeitlupe (60fps @ 1536x864)

---

#### 🔄 Nur eine Aufnahme (ohne Schleife)
```bash
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.4 \
  --duration 30
```
**Für:** Schneller Test oder begrenzte Sessions

---

## 🔍 AUTO-RECORD Mode (Legacy - veraltet)

⚠️ **Hinweis:** Älter als Detect-and-Record. Kann zu beschleunigter Verarbeitung führen.  
**Empfehlung:** Nutze stattdessen `--detect-and-record`

```bash
# Nicht empfohlen - nur für Vergleiche
python3 unified_monitor_client.py normal --auto-record --threshold 0.5
```

---

## 📹 MANUAL-RECORD Mode (Reine Aufnahmen ohne AI)

Direkte Videoaufnahmen ohne Vogelerkennung.

### Quick Test (5 Sekunden HD)
```bash
python3 unified_monitor_client.py normal --manual-record --duration 5
```

### Standard Session (1 Minute)
```bash
python3 unified_monitor_client.py normal \
  --manual-record \
  --duration 60 \
  --resolution 1080p \
  --fps 30 \
  --bitrate 5000
```

### Lange Session (1 Stunde)
```bash
python3 unified_monitor_client.py normal \
  --manual-record \
  --duration 3600 \
  --resolution 1080p \
  --fps 30
```

### 4K Cinema (30 Sekunden, beste Qualität)
```bash
python3 unified_monitor_client.py 4k \
  --manual-record \
  --duration 30 \
  --bitrate 8000
```

### Slow-Motion (2 Minuten @ 60fps)
```bash
python3 unified_monitor_client.py slowmo \
  --manual-record \
  --duration 120 \
  --fps 60
```

### Nur Audio (15 Minuten Vogelgesang)
```bash
python3 unified_monitor_client.py normal \
  --manual-record \
  --duration 900 \
  --audio-only
```

---

## 🛑 Graceful Shutdown (Neu in v2.1.1)

Drücke **Ctrl+C** um sauber zu beenden - keine Zombie-Prozesse mehr!

```bash
# Starten
$ python3 unified_monitor_client.py normal --detect-and-record --repeat

# Nach einiger Zeit: Ctrl+C drücken
🛑 Abgebrochen vom Benutzer (Ctrl+C)
🧹 Räume auf und killen alle Remote-Prozesse...
   ✅ Status-Reporter beendet
   ✅ Detection-Prozess beendet
   ✅ Remote-Prozesse gekilled
   ✅ SSH-Verbindung geschlossen
✅ Cleanup complete - Auf Wiedersehen!
```

**Vorteile:**
- ✅ Keine Zombie-Prozesse
- ✅ V4L2 Kamera-Lock wird freigegeben
- ✅ Sofort bereit für Neustart

---

## 🎯 Use-Case Szenarien

### Szenario 1: 24/7 Vogelbeobachtung

**Anforderung:** Kontinuierliche Überwachung, automatische Aufnahmen bei Vogel

```bash
# Starte in Screen/Tmux für Hintergrund-Ausführung
screen -S vogel-camera -d -m bash -c \
  "cd ~/vogel-kamera-linux/unified-monitor-client && \
   python3 unified_monitor_client.py normal \
   --detect-and-record --threshold 0.5 --duration 30 --repeat"

# Später: Screen-Session anschauen
screen -r vogel-camera

# Oder einfach im Terminal
python3 unified_monitor_client.py normal \
  --detect-and-record --threshold 0.5 --duration 30 --repeat
```

**Videos:** Automatisch in `~/Videos/Vogelhaus/`

---

### Szenario 2: Geplante tägliche Session

**Anforderung:** Jeden Tag 1 Stunde aufnehmen (z.B. 7-8 Uhr)

Via Cron-Job:
```bash
# Crontab bearbeiten
crontab -e

# Hinzufügen:
0 7 * * * cd ~/vogel-kamera-linux/unified-monitor-client && \
  python3 unified_monitor_client.py normal \
  --manual-record --duration 3600 >> ~/Logs/daily-record.log 2>&1
```

Manuell starten:
```bash
# Um 7:00 Uhr starten
python3 unified_monitor_client.py normal --manual-record --duration 3600
```

---

### Szenario 3: 4K Publikations-Material

**Anforderung:** Hochwertige Videos für YouTube/Dokumentation

```bash
# Mehrere Sessions hintereinander
for i in {1..6}; do
  echo "4K Session $i..."
  python3 unified_monitor_client.py 4k \
    --detect-and-record \
    --threshold 0.4 \
    --duration 60 \
    --repeat  # oder --manual-record --duration 600
  
  echo "Session $i complete. Warte 5 Minuten..."
  sleep 300
done
```

**Ergebnis:** 
- 6 Sessions à ~10min = 1 Stunde 4K-Material
- Mit automatischen Vogel-Erkennungen (Detect-and-Record)
- ~1-2GB pro Session

---

### Szenario 4: Flight-Analysen (Slow-Motion)

**Anforderung:** Flugbewegungen in Slow-Motion (60fps)

```bash
# Warte auf Vogel and nehme Slow-Motion auf
python3 unified_monitor_client.py slowmo \
  --detect-and-record \
  --threshold 0.4 \
  --cooldown 10 \
  --duration 20 \
  --repeat
```

**Videos:** 60fps @ 1536x864 - perfekt für Flug-Analysen

---

### Szenario 5: Wissenschaftliche Analyse (maximale Sensibilität)

**Anforderung:** Alle Vögel erfassen, auch kleine / entfernte

```bash
# Sehr niedriger Threshold - auch False Positives
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.25 \
  --cooldown 3 \
  --trigger 0.3 \
  --duration 45 \
  --repeat
```

Mit Logging:
```bash
# Speichere Status für später
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.25 \
  --repeat \
  2>&1 | tee ~/Logs/research-$(date +%Y%m%d).log
```

**Statistiken:**
```bash
# Später analysieren
find ~/Videos/Vogelhaus -type f -name "*.mp4" | wc -l  # Anzahl Videos
du -sh ~/Videos/Vogelhaus                               # Speichergröße
```

---

## 🔧 Automation & Scripting

### Einfacher Start-Script

Datei: `~/start-vogel-camera.sh`
```bash
#!/bin/bash
cd ~/vogel-kamera-linux/unified-monitor-client

# Parameter von Kommandozeile oder Defaults
MODE=${1:-detect}      # detect, manual, auto
THRESHOLD=${2:-0.4}
DURATION=${3:-30}
REPEAT=${4:---repeat}  # standardmäßig Schleife

case $MODE in
  detect)
    python3 unified_monitor_client.py normal \
      --detect-and-record \
      --threshold "$THRESHOLD" \
      --duration "$DURATION" \
      $REPEAT
    ;;
  manual)
    python3 unified_monitor_client.py normal \
      --manual-record \
      --duration "$DURATION"
    ;;
  auto)
    python3 unified_monitor_client.py normal \
      --auto-record \
      --threshold "$THRESHOLD" \
      $REPEAT
    ;;
  *)
    echo "Usage: $0 {detect|manual|auto} [threshold] [duration] [--repeat]"
    exit 1
    ;;
esac
```

Verwendung:
```bash
chmod +x ~/start-vogel-camera.sh

# Standard (Detect-and-Record mit Schleife)
~/start-vogel-camera.sh

# Manual für 5 Minuten
~/start-vogel-camera.sh manual 0.5 300

# Auto mit höherem Threshold
~/start-vogel-camera.sh auto 0.7 60 --repeat
```

---

### Systemd Service (Autostart)

Datei: `/etc/systemd/system/vogel-camera.service`
```ini
[Unit]
Description=Vogel-Kamera Linux Detect-and-Record Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=roimme
WorkingDirectory=/home/roimme/vogel-kamera-linux/unified-monitor-client
ExecStart=/usr/bin/python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.4 \
  --cooldown 15 \
  --duration 30 \
  --repeat
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
```

Verwendung:
```bash
# Installieren
sudo systemctl enable vogel-camera.service

# Starten
sudo systemctl start vogel-camera.service

# Status anschauen
sudo systemctl status vogel-camera.service

# Logs
sudo journalctl -u vogel-camera.service -f
```

---

## 📊 Monitoring & Analyse

### Live-Status
```bash
# Während Session läuft - zeigt Status alle 5 Minuten
# (wird automatisch vom unified_monitor_client.py angezeigt)
```

### Videos analysieren
```bash
# Anzahl Aufnahmen aus letzter Session
ls -1 ~/Videos/Vogelhaus/*.mp4 | tail -10

# Größe und Dauer
for f in ~/Videos/Vogelhaus/*.mp4; do
  echo -n "$f: "
  du -h "$f"
done

# Mit ffprobe Dauer prüfen
ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1:divider=" " ~/Videos/Vogelhaus/*.mp4
```

---

## 🐛 Troubleshooting

### Connection Fehler
```bash
# SSH-Verbindung testen
ssh -i ~/.ssh/id_rsa_ai-had roimme@raspberrypi-5-ai-had -c "echo OK"

# Oder: Python-CLI check
python3 unified_monitor_client.py --help
```

### "Device or resource busy"
```bash
# Alte Prozesse noch laufen?
ssh roimme@raspberrypi-5-ai-had "ps aux | grep python3"

# Manuell Killen (mit Vorsicht!)
ssh roimme@raspberrypi-5-ai-had "pkill -f unified-camera-monitor"

# Dann neu starten
python3 unified_monitor_client.py normal --detect-and-record --repeat
```

### Keine Aufnahmen trotz Vögeln sichtbar
```bash
# Threshold zu hoch? Teste mit niedrigerem Wert
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --threshold 0.3 \
  --repeat

# Oder: Temporär zu Auto-Record wechseln zum Testen
```

---

## 📖 Weitere Dokumentation

- **[../../unified-monitor-client/README.md](../../unified-monitor-client/README.md)** - Ausführliche technische Dokumentation
- **[[Recording-Modes]]** - Detailvergleich aller Modi
- **[[Configuration]]** - Detaillierte Parameter-Erklärung
- **[../../QUICK_REFERENCE_v2.1.1.md](../../QUICK_REFERENCE_v2.1.1.md)** - Quick Reference

---

**Made with ❤️ for Bird Lovers** 🐦  
Version: 2.1.1 | Stable | Mit Graceful Shutdown & Detect-and-Record
