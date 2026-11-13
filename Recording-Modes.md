# 🎬 Recording Modes

Aufnahme-Profile, Detection-Modus und Audio-Aufnahme – alles in der Web-GUI unter
`https://<pi-host>:8443/`.

---

## 🎞️ Aufnahme-Profile

| Profil (API-Name) | Auflösung | Aufnahme-fps | Bitrate | ≈ Speicher/min | Ergebnis |
|-------------------|-----------|-------------:|--------:|---------------:|----------|
| Normal HD (`normal_hd`) | 1920×1080 | 30 | 8 Mbit/s | 60 MB | MP4 mit Ton |
| Normal 2K (`normal_2k`) | 2560×1440 | 30 | 12 Mbit/s | 90 MB | MP4 mit Ton |
| Normal 4K (`normal_4k`) | 4096×2160 | 25 | 25 Mbit/s | 190 MB | MP4 mit Ton |
| Zeitlupe HQ (`slowmo_720p`) | 2304×1296 | 56 | 18 Mbit/s | 135 MB | 4 MP4s ohne Ton |
| Zeitlupe 120 fps (`slowmo_1080p`) | 1536×864 | 120 | 14 Mbit/s | 105 MB | 4 MP4s ohne Ton |

> Die API-Namen der Zeitlupen-Profile sind historisch (`slowmo_720p` = 2304×1296,
> `slowmo_1080p` = 1536×864) – maßgeblich ist die Beschriftung in der Web-GUI.

### Normal-Profile
`rpicam-vid` schreibt Video und Ton (AAC, 48 kHz, USB-Mikrofon) direkt in **eine MP4-Datei** –
ohne nachträgliches Zusammenfügen, Bild und Ton laufen synchron.

### Zeitlupen-Profile
Die Kamera nimmt mit hoher Bildrate auf (roh als `.h264`, ohne Ton). Danach erzeugt der Pi
automatisch **vier MP4-Versionen** mit unterschiedlicher Wiedergabe-Geschwindigkeit:

| Datei | Wiedergabe | Zeitlupe bei 120-fps-Aufnahme | bei 56-fps-Aufnahme |
|-------|-----------:|------------------------------:|--------------------:|
| `…_pb10fps.mp4` | 10 fps | 12× | 5,6× |
| `…_pb20fps.mp4` | 20 fps | 6× | 2,8× |
| `…_pb30fps.mp4` | 30 fps | 4× | 1,9× |
| `….mp4` (ohne Zusatz) | Originaltempo | 1× | 1× |

Steht die Konvertierung noch aus, zeigt die Web-GUI das an; „🔄 Konvertieren“ startet sie von Hand.

![Aufnahme-Bereich mit Profil, Dauer und Bildeinstellungen](https://raw.githubusercontent.com/kamera-linux/vogel-kamera-linux/main/assets/WebGUI-Manuelles-Video.png)

### Dauer
10 Sekunden bis 10 Minuten in elf Stufen (Schieberegler): 10, 15, 20, 30, 45 s, 1, 1½, 2, 3, 5,
10 min. Gilt für manuelle **und** automatische Aufnahmen. Für den Dauerbetrieb reichen meist
15–30 Sekunden pro Erkennung.

---

## 🤖 Detection-Modus (automatische Aufnahme)

```mermaid
flowchart TD
    A([▶ Detection-Modus starten]) --> B["Hailo-8 NPU: YOLOv8\nrpicam-hello · 25 fps · < 5 % CPU"]
    B --> C{"Ziel erkannt?\nConfidence ≥ Schwelle"}
    C -->|nein| B
    C -->|ja| D["Detection anhalten"]
    D --> E["Aufnahme mit aktivem\nProfil und Dauer"]
    E --> F["Detection startet\nsofort neu"]
    F --> B
    E -.->|"im Hintergrund"| G["Zeitlupe konvertieren\nan Sync-Ziele übertragen"]
```

Seit v2.5.0 wartet die Erkennung nicht mehr auf Konvertierung und Übertragung – beides läuft
getrennt im Hintergrund.

- **Erkennungsziele:** 🐦 Vogel · 🧍 Mensch · 🐕 Hund · 🐈 Katze · alle vier
  (COCO-Klassen des YOLOv8-Modells – Vogelarten werden nicht unterschieden).
- **Confidence:** 0.10 – 0.95, Standard 0.45. Höher = weniger Fehlalarme, aber auch weniger Treffer.
- Änderungen an Ziel oder Confidence starten eine laufende Detection kurz neu.
- Solange der Modus aktiv ist, sind **manuelle Aufnahmen gesperrt** (lila Hinweis).
- „Aufnahmen heute“ zählt alle Dateien des Tages direkt aus dem Dateisystem.

### Engines

| Engine | Status |
|--------|--------|
| 🔬 **Hailo NPU** (`hailo`) | Standard. Braucht den Raspberry Pi AI HAT+ (Hailo-8). |
| 🖥 CPU-YOLO (`cpu_yolo`) | Im Container deaktiviert (benötigte Bibliotheken nicht im Image). |

### Live-Vorschau
Die Live-Vorschau ist in der Web-GUI derzeit ausgeblendet: Hailo belegt die Kamera während der
Detection exklusiv. Zum Ausrichten und Scharfstellen eine kurze manuelle Aufnahme machen und mit
▶ direkt im Browser ansehen.

---

## 🎤 Audio-Aufnahme

Nur Ton, kein Video – für Vogelgesang ohne Kameralast. Schaltfläche **🎤 Audio** neben der
Video-Aufnahme, Dauer über denselben Schieberegler.

| | |
|---|---|
| Format | WAV, 16 Bit, Mono, 48 kHz |
| Filter | Hochpass 80 Hz (entfernt Brummen), Lautstärke × 1,5 |
| Werkzeug | `ffmpeg`, Ersatz `arecord` (ohne Filter) |
| Dateiname | `Jahr_KW_Tag_Uhrzeit_audio_<n>min.wav` |

Audio- und Video-Aufnahme schließen sich gegenseitig aus.

---

## ⛔ Aufnahme abbrechen

„Kill“ beendet einen hängenden Aufnahme-Prozess sofort. Die bis dahin geschriebene Datei kann
unvollständig sein – „Kill“ ist für hängende Aufnahmen gedacht, nicht zum normalen Beenden.

---

## 💡 Empfehlungen

| Zweck | Profil |
|-------|--------|
| Dauerbetrieb, YouTube | Normal HD |
| Detailaufnahmen | Normal 2K |
| Bestmögliche Qualität, kurz | Normal 4K |
| Flügelschlag, Landung | Zeitlupe HQ |
| Sehr schnelle Bewegungen | Zeitlupe 120 fps |

Weiter: [[Usage-Examples]] · [[Configuration]]
