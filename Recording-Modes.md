# 🎬 Recording Modes v2.3.4

v2.3.4 bietet **verschiedene Aufnahme-Profile**, **Detection-Modi** und **professionelle Audio-Aufnahme** – alle steuerbar über das Web-Dashboard unter `https://<pi-hostname>:8443`.

---

## 🤖 Detection-Modi

### Hailo-8 NPU Detection (empfohlen)
- **Engine:** `hailo`
- **Script:** `unified-camera-monitor-hailo.py`
- **Performance:** 25 fps, < 5 % CPU
- **Technik:** YOLOv8 HEF-Inferenz auf der Hailo-8 NPU via `rpicam-hello`
- **Live-Vorschau:** Nicht verfügbar während Hailo-Detection (NPU monopolisiert Kamera)

Im Dashboard erscheint bei aktiver Hailo-Detection: _„🔬 Hailo-NPU Detection läuft – kein Live-Frame verfügbar"_

### CPU YOLO Detection
- **Engine:** `cpu_yolo`
- **Script:** `unified-camera-detect-only.py`
- **Performance:** höhere CPU-Last
- **Hinweis:** Im aktuellen Docker-Container deaktiviert (`picamera2` nicht im Image)

### Engine umschalten
Im Web-Dashboard: Detection-Panel → Dropdown „Detection Engine" → `hailo` oder `cpu_yolo` wählen.

---

## 🎯 Erkennungsziele

Im Dashboard als Radio-Buttons wählbar:

| Symbol | Klasse | Beschreibung |
|--------|--------|--------------|
| 🐦 | `bird` | Vogelarten (Standard) |
| 🧍 | `person` | Personen |
| 🐕 | `dog` | Hunde |
| 🐈 | `cat` | Katzen |
| 🐦🧍🐕🐈 | `all4` | Alle vier gleichzeitig |

---

## 🎬 Aufnahme-Profile

Das Profil wird vor einer manuellen Aufnahme oder im Watchdog-Modus (nach Detection-Trigger) verwendet.

| Profil | Auflösung | FPS | Codec | Ideal für |
|--------|-----------|-----|-------|-----------|
| `normal_hd` | 1920×1080 | 30 | libav/MP4 | Standard, YouTube, Social Media |
| `slowmo` | 2304×1296 | 56 | H.264 | **Zeitlupe HQ (bessere Qualität, 1.9× langsamer)** |
| `slowmo_fast` | 1536×864 | 120 | H.264 | **Zeitlupe Ultra-Highspeed (4× langsamer)** |
| `4k` | 4096×2160 | 25 | H.264 | Cinema-Qualität, Publikation |

### Profil im Dashboard wählen
Recording-Panel → Dropdown „Profil" → Profil auswählen → wird sofort via `POST /api/rec-settings` gespeichert.

**Zeitlupe-Hinweis:**
- **`slowmo` (HQ):** 2304×1296 @ 56fps = **1.9× langsamer** (bessere Qualität, empfohlen für Vogelflügel-Analyse)
- **`slowmo_fast` (120fps):** 1536×864 @ 120fps = **4× langsamer** (ultra-smooth für schnelle Bewegungen)

---

## 📽️ Aufnahme-Ablauf

### Manuelle Aufnahme
1. Detection deaktivieren (falls aktiv)
2. Im Dashboard: „Aufnehmen"-Button drücken
3. Aufnahmedauer: konfigurierbar über den „Aufnahmedauer"-Slider (1–600 Sekunden)
4. MP4-Datei landet in `VIDEO_BASE_DIR` auf dem Pi

### Automatische Aufnahme (Detection-Watchdog)
1. Detection-Modus aktivieren
2. Hailo-NPU erkennt konfiguriertes Ziel mit Confidence > Threshold
3. Detection-Prozess stoppt, Aufnahme startet mit aktivem Profil
4. Nach Ende der Aufnahme: Detection-Prozess startet automatisch neu (Watchdog)

```mermaid
flowchart TD
    A([Detection aktivieren]) --> B["Hailo-NPU läuft\nrpicam-hello"]
    B --> C{"Objekt erkannt?\nConfidence > Threshold"}
    C -->|Nein| B
    C -->|Ja| D["Detection stoppen\n+ 1 s warten ✅ v2.2.6"]
    D --> E["rpicam-vid starten\nmit aktivem Profil"]
    E --> F["Aufnahmedauer\nabgelaufen"]
    F --> G["Watchdog: Detection\nautomatisch neu starten"]
    G --> B
```

#### Race-Condition-Fix (v2.2.6)
Beim manuellen Starten von Detection kurz nach einer Aufnahme wird der Detection-Prozess jetzt explizit gestoppt + 1 s Wartezeit eingehalten, bevor ein neuer gestartet wird. Verhindert doppelte `rpicam-hello`-Prozesse.

---

## 🏎️ Performance-Vergleich

| Modus | CPU | Kamera-last | Aufnahme möglich |
|-------|-----|-------------|-----------------|
| Idle | ~5 % | nein | ja |
| Hailo-Detection | < 5 % | rpicam-hello | nein (NPU belegt) |
| CPU-Detection | ~60 % | picamera2 | nein |
| Aufnahme (normal_hd) | ~40 % | rpicam-vid | ja |
| Aufnahme (slowmo HQ) | ~60 % | rpicam-vid | ja |
| Aufnahme (slowmo 120fps) | ~75 % | rpicam-vid | ja |
| Aufnahme (4k) | ~70 % | rpicam-vid | ja |

---

## 🎤 Audio-Aufnahme v2.3.4+

### Manueller Audio-Button (Web-Dashboard)

Im Dashboard unter **Recording-Panel** → Knopf **🎤 Audio**:

| Parameter | Standard | Bereich |
|-----------|----------|--------|
| **Aufnahmedauer** | 60 Sekunden | 1–600 Sekunden |
| **Sample-Rate** | 48 kHz | 48 kHz (Standard) |
| **Kanal** | Mono | Mono |
| **Format** | WAV (PCM S16) | PCM S16 |
| **Audio-Filterung** | Ja | Highpass @ 80Hz + Volume 1.5x |

### Audio-Engine

#### Primär: ffmpeg (48 kHz, gefiltert)
```bash
ffmpeg -f alsa -i default \
  -t <duration> \
  -af "highpass=f=80,volume=1.5" \
  -acodec pcm_s16le -ar 48000 -ac 1 -y \
  <output.wav>
```

**Vorteile:**
- ✅ 48 kHz professionelle Sample-Rate
- ✅ Hochpass-Filter @ 80 Hz entfernt Brummtöne (50/60 Hz)
- ✅ Volume 1.5x optimiert Aussteuerung
- ✅ Konsistent mit Video-Audio Pipeline

#### Fallback: arecord (falls ffmpeg fehlt)
```bash
arecord -f S16_LE -r 48000 -c 1 -t wav \
  -d <duration> <output.wav>
```

**Fallback-Logik:**
- Daemon prüft `shutil.which('ffmpeg')` beim Start
- Wenn verfügbar → ffmpeg (Standard)
- Wenn nicht → arecord 48 kHz ohne Filter

### Audio-Qualität-Vergleich

| Merkmal | Alte Version (v2.3.3) | v2.3.4+ |
|---------|--------|--------|
| **Sample-Rate** | 44.1 kHz (arecord) | 48 kHz (ffmpeg) |
| **Video-Sync** | Mismatch möglich | ✅ Perfekt |
| **Brummtöne (50/60 Hz)** | Vorhanden | ✅ Herausgefiltert |
| **Vogelgesang-Frequenz** | Bis ~22 kHz | **Bis ~24 kHz** |
| **Dateigröße (1 Min)** | ~5.3 MB | ~5.8 MB (mit Filterung) |
| **Fehlerbehandlung** | Einfach | ✅ Robust (Non-blocking I/O) |

### Verwendungsbeispiele

#### Audio-Aufnahme manuell (Dashboard)
1. **🎤 Audio-Button** drücken
2. Aufnahmedauer auf Slider einstellen (Standard: 60s)
3. **Start** klicken
4. Grüner Fortschrittsbalken zeigt Aufnahme-Status
5. `.wav`-Datei landet in `VIDEO_BASE_DIR` (z. B. `/videos/`)

#### Automatische Audio bei Detection-Watchdog
- Momentan: nur Video bei Detection-Trigger
- **Geplant:** Parallel-Audio-Aufnahme während Detection-Recording (geplant für v2.4.0)

### Troubleshooting

**Problem:** Audio-Datei ist sehr klein oder leer
- **Lösung:** Microphone angeschlossen? Sound-Eingang testen: `arecord -vvv -d 5 /tmp/test.wav`

**Problem:** "ffmpeg not found" Warnung in Logs
- **Lösung:** ffmpeg im Container installieren: `pip install av` oder `apt install ffmpeg`

**Problem:** Audio-Aufnahme startet nicht
- **Logs prüfen:** `docker logs --tail 50 vogel-kamera`
- **Daemon Status:** `curl -k https://<pi>:8443/api/status`

## 📊 Ressourcen-Vergleich (Aufnahmen)

```mermaid
xychart-beta
    title "CPU-Last pro Aufnahme-Profil (%)"
    x-axis ["normal_hd (1080p/30fps)", "slowmo (864p/60fps)", "4k (4096×2160/25fps)"]
    y-axis "CPU-Last (%)" 0 --> 80
    bar [40, 45, 70]
```

```mermaid
xychart-beta
    title "Speicherbedarf pro Aufnahme-Profil (MB/min)"
    x-axis ["normal_hd (1080p/30fps)", "slowmo (864p/60fps)", "4k (4096×2160/25fps)"]
    y-axis "Speicher (MB/min)" 0 --> 300
    bar [65, 105, 250]
```

---

💡 **Tipp:** Hailo-8 NPU für Detection + `normal_hd` für Aufnahme ist die empfohlene Kombination für Dauerbetrieb.
