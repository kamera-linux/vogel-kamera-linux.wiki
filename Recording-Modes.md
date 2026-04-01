# 🎬 Recording Modes v2.2.6

v2.2.6 bietet **verschiedene Aufnahme-Profile** und **Detection-Modi** – alle steuerbar über das Web-Dashboard unter `https://<pi-hostname>:8443`.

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
| `slowmo` | 1536×864 | 60 | H.264 | Flugbewegungen analysieren |
| `4k` | 4096×2160 | 25 | H.264 | Cinema-Qualität, Publikation |

### Profil im Dashboard wählen
Recording-Panel → Dropdown „Profil" → Profil auswählen → wird sofort via `POST /api/rec-settings` gespeichert.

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
| Aufnahme (4k) | ~70 % | rpicam-vid | ja |

---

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
