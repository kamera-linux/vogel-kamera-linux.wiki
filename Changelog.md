# 📝 Changelog

Versionshistorie von vogel-kamera-linux.

## 🚀 v2.1.1 - Graceful Shutdown & Zwei-Phasen-Detection

**Release Date:** März 2026

### ✨ Neue Features

#### 🔄 Detect-and-Record Mode (EMPFOHLEN!)
- **Phase 1:** Schnelle YOLO26n Detektion OHNE Video-Speicherung
- **Phase 2:** Nach Trigger → Volle Aufnahme mit Audio
- **Vorteil:** Verhindert Time-Lapse, beschleunigte Preview
- **Performance:** 80% CPU (nur Detection), 4% RAM

#### 🛑 Graceful Ctrl+C Shutdown
- **4-Phase Shutdown:** StatusReporter → Detection → Remote → SSH
- **Keine Zombie-Prozesse** nach Shutdown
- **Visuelle Ausgabe** mit Farbcodes

#### 🔍 Process Diagnostics
- **diagnose_remote_processes()** Funktion
- **Zeigt:** Running processes, file handles, V4L2 status

#### 🔧 Improved 3-Stage Process Cleanup
- **Stage 1:** SIGTERM (2s warten)
- **Stage 2:** SIGKILL (targeted, nicht kill-all)
- **Stage 3:** Device freigeben + Verify

---

## 🚀 v2.1.0 - Dual-Architecture Release

**Release Date:** 2025

### ✨ Neue Features

#### 🎯 Dual-Architecture System
- **AUTO-RECORD**: Picamera2 4096x2160 Dual-Stream mit YOLO26n Vogeldetection
- **MANUAL-RECORD**: rpicam-vid Single-Stream pure Video ohne KI-Overhead
- Einfacher Wechsel zwischen Modi über CLI

#### 🧵 Threading-Optimierung
- **ThreadPoolExecutor** mit 3 Worker (Video + Audio + Konversion)
- Parallele Video + Audio Aufnahme
- Performance-Verbesserung: **-44% Pipeline-Zeit** (180s → 100s)

#### 🎤 Audio Recording System
- Parallel ffmpeg/arecord während Video-Aufnahme
- Smart Audio-Merge: H264 + WAV → MP4 mit AAC
- Intelligente Fallback-Kette: Audio-Merge → Video-only
- Funktioniert auch ohne arecord/ffmpeg (graceful degradation)

#### 🔧 Prozess-Cleanup Verbesserung
- Aggressive Kill-Sequenz bei Pipeline blockage
- Zuverlässigueres Restart nach Prozess-Fehlern
- Kein mehr "Pipeline handler in use" auf wiederholten Starts

#### 🔇 Verbose Output Suppression
- VideoWatcher Directory-Listing Spam entfernt
- Sauberere Logs ohne Spam bei 30s-Checks
- Monitoring-Funktionalität bleibt gleich

#### 🧪 Neu in Release
- **Recording-Modes.md**: AUTO vs MANUAL detaillierter Vergleich
- **Known-Issues.md**: Bekannte Limitierungen dokumentiert
- **4K Cinema Mode Testing**: Validiert bis 15min bei 178% CPU

### 🐛 Bug Fixes

- ✅ Kamera-Pipeline Blockage bei wiederholtem Start
- ✅ Verbose VideoWatcher Spam
- ✅ Fallback-Konvertierung bei FFmpeg-Timeout
- ✅ Datei-Encoding Issues in Documentation

### ⚠️ Bekannte Limitierungen (Neu identifiziert)

- **SSH Timeout**: >15min bei 4K + YOLO (erfordert SSH Hardening)
- **Remote Script Sync**: `--enable-audio` nicht auto-synced (git pull workaround)
- **CPU Load**: 178% bei AUTO-RECORD 4K (Pi 5 erforderlich)

### 🔄 Migration von v2.0.1

```bash
# Einfach: Master-Branch pullen
git pull origin main

# Oder Skripte neu laden
cd ~/vogel-kamera-linux
git fetch origin
git checkout main
```

### 📊 Performance-Metriken

**AUTO-RECORD 4K:**
- Frames: 2272+ / 15 Minuten
- CPU: 178% 
- RAM: 6.3%
- Temp: 58.2°C
- Stabilität: 15+ min (dann SSH timeout)

**MANUAL-RECORD Video:**
- CPU: 60-85%
- RAM: 4-5%
- Stabilität: Unbegrenzt
- Keine KI-Overhead

---

## 🔧 v2.0.1 - Stability & CLI Enhancements

**Release Date:** 2024-11

### ✨ Features
- 🎬 Cinema 4K Mode (4096x2160 @ 25fps)
- 🎤 AI-HAD Mode (Audio-Erkennung Integration)
- ⚙️ Full CLI Support (`--help`, `--threshold`, `--cooldown`, `--trigger`, `--audio-threshold`)
- 📹 Auto Video Sync (Event-driven nach Konvertierung)

### 🐛 Fixes
- SSH Stability - Kein Abbruch durch `pipefail`
- Calendar Week - ISO-Format (`%V` statt `%W`)
- Path Extraction - Korrektes Jahr/Woche-Parsing
- Auto-Reconnect - SSH bei Fehlern neu verbinden

### 🔄 Migration von v2.0.0
```bash
git pull origin main
# Alle bestehenden Scripts sind kompatibel
```

---

## 🔧 v2.0.0 - Unified Monitor

**Release Date:** 2024-10

### ✨ Major Changes
- ✅ Single-Process Architecture (keine Kamera-Konflikte)
- ✅ Zero SSH Latency (direkt auf Pi)
- ✅ Traffic Light System (🟢🟡🔴 Health Monitoring)
- ✅ Auto-Shutdown (>75°C Hardware Protection)
- ✅ picamera2 Integration (Native Libcamera Control)
- ✅ Local AI Detection (YOLOv8 ohne Netzwerk)

### 🔄 Breaking Changes
- Alte v1.x Remote-Control Scripts nicht mehr kompatibel
- Neue Python 3.13+ Anforderung (Debian 13 Trixie)
- Neue Projekt-Struktur, neue Dateien

### 📖 Migration Guide
[Siehe /legacy/README.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/legacy/README.md)

---

## 📜 v1.3.2 & Ältere (Legacy)

Siehe [`/legacy/README.md`](https://github.com/kamera-linux/vogel-kamera-linux/tree/main/legacy) für Historie.

### Legacy Features (v1.x)
- ✅ Fernsteuerung über SSH
- ✅ KI-Objekterkennung (YOLOv8)
- ✅ 4K Video bis 60fps
- ✅ Zeitlupe bis 120fps
- ✅ Automatische Dateiorganisation
- ✅ YouTube-Integration
- ✅ Event-Management

---

## 🎯 Road Map

### v2.2.0 (Geplant)
- [ ] SSH Timeout Fix + Recovery Logic
- [ ] Git-basierter Remote Script Sync
- [ ] Extended 4K Stability (>15 Minuten)
- [ ] Pi 4 Kompatibilität (reduced resolution)
- [ ] Audio-only Mode (Storage optimized)

### v2.3.0+ (Zukünftig)
- Machine Learning Model Updates
- Web UI Dashboard
- Cloud Integration
- Multi-Pi Clustering

---

## 📞 Feedback & Contributions

- **Bug Reports:** [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- **Feature Requests:** [Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions)
- **Beiträge:** Pull Requests willkommen!

---

**Zuletzt aktualisialisiert:** 2025 für v2.1.0 Release
