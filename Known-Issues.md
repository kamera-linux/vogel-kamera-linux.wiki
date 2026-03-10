# ⚠️ Known Issues v2.1.1

Bekannte Probleme und Limitierungen von vogel-kamera-linux v2.1.1 (unified_monitor_client.py + Detect-and-Record).

---

## 🟢 Behoben in v2.1.1 ✅

### Graceful Shutdown & Zombie-Prozesse **FIXED** ✅
**Status:** v2.1.1 führt 3-stufigen Cleanup durch (SIGTERM → Warten → SIGKILL)
- Drücke Ctrl+C → sauberer Shutdown
- Keine Zombie-Prozesse mehr
- V4L2-Device-Lock wird korrekt freigegeben

### SSH Timeout bei langen Sessions **IMPROVED** ✅
**Status:** Graceful Shutdown & besseres Process Management reduzieren Timeouts
- Kann immer noch bei sehr langen Sessions (>2h) vorkommen
- Workaround: `--repeat` nutzen für Endlosschleife statt eine lange Session

### Pipeline Handler Blockage **FIXED** ✅
**Status:** Verbesserter Kill-Sequence in v2.1.1
- Diagnostik vor Cleanup zeigt laufende Prozesse
- Targeted Killing statt aggressive Kill-All

---

## 🟡 Bekannt, aber Minor

### Detect-and-Record Mode: Kamera-Overhead nach Trigger
**Problem:** Nach Vogel-Trigger (Phase 1) → Recording-Start (Phase 2) kann <1s Verzögerung auftreten.

**Workaround:** Nur kosmetisch, kann ignoriert werden - Video wird trotzdem komplett aufgenommen.

**Status:** ✏️ Erwartetes Verhalten, kein Bug

---

### SSH Keep-Alive für sehr lange Sessions
**Problem:** Bei >2 Stunden kontinuierliche `--repeat` Sessions kann SSH disconnecten.

**Lösung:** Verwende `--cooldown` Parameter um Traffic-Spitzen zu reduzieren:
```bash
python3 unified_monitor_client.py normal \
  --detect-and-record \
  --cooldown 20 \  # Längere Pausen zwischen Videos
  --repeat
```

**Status:** Known Limitation (SSH-Konfiguration Sache)

---

### Audio nicht enthalten (wenn Audio-Tools fehlen)
**Problem:** `ffmpeg` auf dem Pi nicht installiert → Video-only statt Video+Audio.

**Workaround:**
```bash
# Auf dem Raspberry Pi
ssh <your-username>@your-raspberry-pi
sudo apt-get install ffmpeg
sudo apt-get install alsa-utils
```

**Status:** ✅ Graceful Fallback - funktioniert auch ohne Audio

---

## 🟠 Besonderheiten in v2.1.1

### Client-basierte Orchestrierung
**Hinweis:** `unified_monitor_client.py` läuft auf **deinem PC**, nicht auf dem Pi!
- SSH-Verbindung muss stabil sein
- `.env` Konfiguration auf deinem PC erforderlich
- Remote Videos werden via rsync heruntergeladen

**Workaround:** Nutze Screen/Tmux auf deinem PC für langfristige Sessions

---

### Detect-and-Record Phase 1: "Kein Video gespeichert"
**Ist so gewünscht!** Phase 1 speichert kein Video, nur die Detection.
- Phase 1: Schnelle CPU-effiziente Erkennung (kein Video-Buffer)
- Phase 2: Nach Trigger → aufnehmen

Das ist der **Vorteil** von Detect-and-Record → weniger Speicher/CPU bis Vogel erkannt.

---

## 📊 Performance-Limitierungen (Erwartet, nicht Bugs)

### 4K Mode CPU-Last
- **4K @ 25fps + Detection:** ~70% CPU auf Raspberry Pi 5
- **Längere Sessions:** CPU-Throttling möglich bei Hitzeentwicklung
- **Workaround:** `--cooldown` erhöhen, oder Manual-Record verwenden

### Speicher pro Video
| Mode | Dauer | Größe |
|------|-------|-------|
| normal (1080p) | 30s | ~8-10 MB |
| slowmo (1536x864) | 30s | ~15-20 MB |
| 4k | 30s | ~40-50 MB |

### Pi 4 vs Pi 5 Kompatibilität
- **Pi 5:** Alle Modi funktionieren (recommend 4GB RAM+)
- **Pi 4:** AUTO-RECORD kann grenzwertig sein, Manual-Record ist sicherer

---

## 🐛 Troubleshooting häufiger Fehler

### "Device or resource busy"
**Ursache:** Alte Prozesse noch aktiv

**Lösung:**
```bash
# Auf dem Raspberry Pi prüfen
ssh <your-username>@your-raspberry-pi
ps aux | grep python3
ps aux | grep rpicam

# Falls nötig: Killen
pkill -f "unified-camera-monitor"
pkill -f "rpicam"
sleep 2

# Dann neu starten Client
```

---

### SSH Connection Timeout
**Ursache:** Long-running Session, Pi braucht Pause

**Lösung:**
1. Nutze `--repeat` mit `--cooldown` statt eine lange Session
2. Oder: SSH Keep-Alive Parameter erhöhen:
   ```bash
   # Im Client-Verzeichnis - prüfe unified_monitor_client.py
   SSH_CONNECT_TIMEOUT=30
   SSH_COMMAND_TIMEOUT=600
   ```

---

### "No module named 'paramiko'"
**Ursache:** Python-Abhängigkeiten nicht installiert

**Lösung:**
```bash
cd ~/vogel-kamera-linux/unified-monitor-client
pip install -r requirements.txt
```

---

### Video wird nicht aufgenommen (trotz Vogel sichtbar)
**Mögliche Ursachen:**
1. **Threshold zu hoch:** `--threshold 0.7` ist zu streng
   - Lösung: Teste mit `--threshold 0.3`

2. **Trigger-Zeit zu lang:** `--trigger 2.0` bedeutet Vogel muss 2s sichtbar sein
   - Lösung: Reduziere auf `--trigger 0.5`

3. **Cooldown verhindert neue Aufnahmen:** Warte nach jeder Aufnahme ab
   - Lösung: Überprüfe mit Option `--verbose`

---

### ".env Berechtigungsfehler"
**Ursache:** .env Datei hat falsche Berechtigungen

**Lösung:**
```bash
chmod 600 unified-monitor-client/.env  # Nur du lesen/schreiben
chmod 600 ~/.ssh/your-ssh-key
```

---

## 📝 Noch nicht behoben (Backlog)

- [ ] SSH timeout bei >2h Sessions (strukturelles Problem)
- [ ] Graceful Audio Merge bei Netzwerk-Drops
- [ ] Automatisches Netzwerk-Retry bei SSH-Disconnect
- [ ] Web-UI für Remote-Monitoring (nur CLI aktuell)

---

## 🆘 Wenn alles nicht hilft

1. **Überprüfe System-Logs:**
   ```bash
   ssh <your-username>@your-raspberry-pi
   journalctl -u vogel-camera.service -n 50  # Falls Service
   tail -100 ~/Logs/vogel-kamera/*.log
   ```

2. **Erstelle ein GitHub Issue:**
   - [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)
   - Inkludiere:
     - Exact Befehl den du ausgeführt hast
     - Komplette Error-Message
     - Output von `python3 unified_monitor_client.py --help`

3. **Debug-Mode aktivieren:**
   ```bash
   python3 unified_monitor_client.py normal \
     --detect-and-record \
     --verbose  # Zeigt detaillierte Logs
   ```

---

**Made with ❤️ for Bird Lovers** 🐦  
Version: 2.1.1 | Stabil mit Graceful Shutdown & Detect-and-Record
