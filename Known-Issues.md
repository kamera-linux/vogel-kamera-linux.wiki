# ⚠️ Known Issues v2.1.0

Bekannte Probleme und Limitierungen von vogel-kamera-linux v2.1.0.

## 🔴 Kritisch (Blockierend)

### SSH Timeout bei >15 Minuten 4K-Aufnahme

**Problem:** Bei langen 4K + YOLO-Aufnahmen (>15 Minuten) disconnectet die SSH-Verbindung.

**Auswirkung:** 
- AUTO-RECORD mit 4K und YOLO läuft maximal ~15 Minuten stabil
- SSH-Daemon wird unter Last nicht rechtzeitig serviert
- Monitoring-Prozess wird unsauber beendet

**Workaround:**
1. MANUAL-RECORD verwenden (keine KI-Last, keine Timeouts)
2. AUTO-RECORD auf <15min begrenzen
3. SSH Keep-Alive Parameter erhöhen im Client:
   ```bash
   ssh -o ServerAliveInterval=5 -o ServerAliveCountMax=3 ...
   ```

**Status:** ✏️ Unter Untersuchung - erfordert SSH/Pi-Konfiguration Hardening

**Tracking:** [GitHub Issue #XXX](https://github.com/kamera-linux/vogel-kamera-linux/issues)

---

## 🟡 Wichtig (Workarounds existieren)

### Remote Script Sync (Audio-Feature)

**Problem:** `--enable-audio` Argument wurde lokal hinzugefügt, aber nicht auf Remote Pi synced.

**Error Message:**
```
unified-camera-monitor-auto.py: error: unrecognized arguments: --enable-audio
```

**Root Cause:** `version_manager.py` synchronisiert Script-Updates nicht korrekt auf Remote.

**Workaround:**
1. Auf Pi manuell `git pull` ausführen:
   ```bash
   cd ~/vogel-kamera-linux
   git pull origin main
   ```
2. Oder: `--enable-audio` deaktivieren im Client (`unified_monitor_client.py`)

**Current Status:** ✏️ Temp-Fix angewendet (Feature deaktiviert), aber Sync-Problem nicht gelöst

**Fix Plan:** 
- [ ] `version_manager.sync_remote_scripts()` debuggen
- [ ] Oder: Git-basierter Sync statt version_manager
- [ ] Oder: Manuelle Remote-Sync vor START

---

### Audio Recording Fallback

**Problem:** Wenn `ffmpeg` oder `arecord` nicht installiert, funktioniert Audio nicht.

**Behavior:**  
- AUTO-RECORD versucht: ffmpeg (ALSA) → fallback arecord → schließlich video-only
- MANUAL-RECORD: Optional, funktioniert video-only

**Status:** ✅ Funktioniert, aber Audio ist dann nicht vorhanden

**Workaround:** Audio-Tools installieren:
```bash
sudo apt-get install ffmpeg
sudo apt-get install alsa-utils  # für arecord
```

---

## 🟢 Minor (Kosmetik/Verbesserungen)

### Verbose VideoWatcher Output

**Problem:** Directory-Listing "🔍 Prüfe Video-Verzeichnis" wurde jeden 30s geloggt.

**Status:** ✅ **FIXED in v2.1.0** - Output suppressed in `monitors.py`

---

### Pipeline Handler Blockage (Repeated Starts)

**Problem:** Mehrmaliges Neustarten von AUTO-RECORD konnte zu "Pipeline handler in use" Error führen.

**Status:** ✅ **FIXED in v2.1.0** - `cleanup_remote_processes()` improved mit aggressive kill-Sequenz

---

### Conversion Reliability (H264→MP4)

**Problem:** Gelegentliche FFmpeg-Fehler bei Konvertierung unter Load.

**Status:** ✅ **FIXED in v2.1.0** - Fallback-Kette implementiert:
1. Versuche: H264→MP4 mit Audio (ffmpeg)
2. Fallback: H264→MP4 video-only (guaranteed)
3. Bei Timeout (600s): Clean shutdown

---

## 📋 Performance-Limitierungen (Keine Bugs, aber erwartete Grenzen)

- **4K @ 25fps** max bei 2272 frames / 15 min → dann SSH timeout
- **CPU 178%** bei AUTO-RECORD 4K+YOLO → CPU throttling möglich
- **SSD I/O** kann bei sehr hohem bitrate limitieren
- **Pi 5 erforderlich** - Pi 4 kann AUTO-RECORD nicht halten

---

## 🔧 Troubleshooting

### "Camera is already in use"
Meist falscher Cleanup. Lösung:
```bash
pkill -9 libcamera
pkill -9 rpicam
sleep 2
# Restart Script
```

### "Too many open files"
Pi SSH-Datei-Limits zu niedrig:
```bash
sudo sysctl -a | grep fs.file-max
sudo sysctl -w fs.file-max=2097152  # Erhöhe limit
```

### "No audio in output file"
Audio-Tools fehlen oder nicht accessible:
```bash
which ffmpeg
which arecord
# Falls nicht gefunden: install (siehe oben)
```

### SSH Disconnected Mid-Recording
Siehe **SSH Timeout bei >15 Minuten** oben.

---

## 📝 Feature Requests & Road Map

- [ ] SSH timeout Fix / Recovery Logic
- [ ] Git-basierter Remote Script Sync (statt version_manager)
- [ ] Extended 4K >15min stability testing
- [ ] Real-world bird detection tests
- [ ] Pi 4 Compatibility (fallback auf niedrigere Resolution)
- [ ] Audio-only Mode (Storage optimized)

---

## 📞 Meldung neuer Issues

Falls du ein Issue findest, das hier nicht aufgelistet ist:

🔗 [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues/new)

Bitte include:
- Exakte Error Message
- `uname -a` (System info)
- `python3 --version`
- Welcher Mode (AUTO/MANUAL)
- Aufnahme-Parameter
