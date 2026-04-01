# ⚙️ Configuration v2.2.6

Konfiguration für vogel-kamera-linux v2.2.6 – Docker-Container + Web-GUI auf dem Raspberry Pi.

> ℹ️ **v2.2.x Architektur:** `pi_daemon_secure.py` läuft als Docker-Container auf dem Pi.  
> Das Web-Interface ist erreichbar unter `https://<pi-hostname>:8443`.  
> Alle Einstellungen werden über die GUI oder die REST-API gesetzt.

---

## 🔐 Erstkonfiguration (Ansible)

Die Zugangsdaten und Ziel-Parameter werden **vor dem Deployment** auf dem Build-Rechner konfiguriert.

### Ansible-Variablen

Datei: `ansible/group_vars/all/vars.yml`

```yaml
# Pi-Ziel
pi_host: raspberrypi-5-ai-had        # Hostname oder IP
pi_user: <your-username>             # SSH-Benutzer auf dem Pi
pi_ssh_key: ~/.ssh/id_rsa_pi         # Lokaler SSH-Private-Key

# Docker-Container
pi_container_name: pi-daemon
pi_daemon_port: 8443

# Detection-Script (Standard: Hailo)
pi_detection_script: unified-camera-monitor-hailo.py

# Build-Rechner
build_host_user: "{{ lookup('env', 'USER') }}"
```

### .env für lokale Config

Datei: `ansible/.env` (aus `ansible/.env.example` erstellen):

```bash
PI_HOST=raspberrypi-5-ai-had
PI_USER=<your-username>
PI_SSH_KEY=~/.ssh/id_rsa_pi
```

---

## 🖥️ Web-GUI Einstellungen

Alle Einstellungen sind über das Dashboard erreichbar (nach Login):

### 📷 Kamera-Einstellungen (`/api/camera-settings`)

| Einstellung | Bereich | Standard | Beschreibung |
|-------------|---------|----------|--------------|
| **Fokus** (`lens_position`) | 0.5–10.0 | 3.0 (≈ 33 cm) | Manueller Fokus-Slider |
| **Belichtung** (`ev`) | −2.0 bis +2.0 | 0.0 | EV-Offset |
| **Weißabgleich** (`awb`) | auto/daylight/cloudy/tungsten/fluorescent/indoor | auto | AWB-Modus |
| **Brightness** | −1.0 bis +1.0 | 0.0 | Helligkeit |
| **Contrast** | 0.5–2.0 | 1.0 | Kontrastverhältnis |
| **Saturation** | 0.0–2.0 | 1.0 | Farbintensität |
| **Sharpness** | 0.0–2.0 | 1.0 | Schärfe |
| **Gain** | 1.0–8.0 | 1.0 | Digitale Verstärkung (ISO-äquivalent) |

Alle Einstellungen werden in `/config/camera-settings.json` im Container persistiert und überleben einen Neustart.

### Fokus-Hilfe: lens_position → Entfernung

| lens_position | ca. Entfernung |
|---------------|----------------|
| 0.5 | ~2 m |
| 1.0 | ~1 m |
| 2.0 | ~50 cm |
| 3.0 | ~33 cm |
| 5.0 | ~20 cm |
| 10.0 | ~10 cm |

### 📷 Empfohlene Kamera-Profile

**Außen, helles Tageslicht:**
```
EV: 0.0, AWB: Daylight, Contrast: 1.2, Saturation: 0.9
```

**Gegenlicht (Sonne hinter Vogel):**
```
EV: +0.5, AWB: Auto, Contrast: 1.0, Brightness: 0.2
```

**Schattige Futterstelle:**
```
EV: +0.5, Gain: 2.0, Saturation: 1.1, Sharpness: 1.2
```

**Lowlight / Dämmerlicht:**
```
EV: +1.0, Gain: 4.0, Brightness: 0.1, Contrast: 1.3
```

---

## 🤖 Detection-Einstellungen (`/api/detection-settings`)

| Parameter | Standard | Beschreibung |
|-----------|----------|--------------|
| `threshold` | 0.5 | KI-Confidence-Schwellenwert (0.1–1.0) |
| `target_class` | bird | Erkennungsziel: `bird`, `person`, `dog`, `cat`, `all4` |

### Detection-Engine (`/api/detection-engine`)

| Engine | Beschreibung |
|--------|-------------|
| `hailo` | Hailo-8 NPU, 25 fps, < 5 % CPU (Standard) |
| `cpu_yolo` | YOLOv8 auf CPU via picamera2 (deaktiviert im Container) |

---

## 🎬 Aufnahme-Einstellungen (`/api/rec-settings`)

| Parameter | Standard | Beschreibung |
|-----------|----------|--------------|
| `profile` | `normal_hd` | Aufnahmeprofil: `normal_hd`, `slowmo`, `4k` |
| `duration` | 30 | Aufnahmedauer in Sekunden (1–600) |
| `cooldown` | 15 | Wartezeit nach Aufnahme in Sekunden |

### Aufnahme-Profile

| Profil | Auflösung | FPS | Codec | Beschreibung |
|--------|-----------|-----|-------|--------------|
| `normal_hd` | 1920×1080 | 30 | libav/MP4 | Standard FHD-Aufnahme |
| `slowmo` | 1536×864 | 60 | H.264 | Zeitlupe |
| `4k` | 4096×2160 | 25 | H.264 | Cinema 4K |

---

## 🔧 Ansible Build & Deploy

### Befehle

```bash
# Build-Rechner einrichten (einmalig, Gentoo)
bash ansible/build_and_deploy.sh --setup-host

# Vollständiger Build + Deploy (Image neu bauen, auf Pi kopieren, Container starten)
bash ansible/build_and_deploy.sh --build

# Update: nur geänderte Konfigurationsdateien deployen (kein Docker-Build)
bash ansible/build_and_deploy.sh --update

# Hotpatch: Dateien direkt in laufenden Container kopieren (schnellste Option)
python3 ansible/build_and_deploy.py --hotpatch
```

### Hotpatch-Details

`--hotpatch` kopiert geänderte Dateien direkt in den laufenden Container ohne Rebuild:

```bash
python3 ansible/build_and_deploy.py --hotpatch
# → Ansible hotpatch.yml Playbook wird ausgeführt
# → pi_daemon_secure.py und web/index.html werden in Container übertragen
# → Container-Neustart (schnell, kein Image-Rebuild nötig)
```

---

## 🔒 HTTPS & SSL-Zertifikat

Der Container generiert beim ersten Start ein selbst-signiertes Zertifikat.

### Zertifikat im Browser importieren

1. `https://<pi-hostname>:8443/cert.pem` aufrufen → Zertifikat herunterladen
2. Chrome: `Einstellungen → Datenschutz → Sicherheit → Zertifikate → Importieren`
3. Reiter „Vertrauenswürdige Stammzertifizierungsstellen" wählen
4. Heruntergeladene `cert.pem` importieren

### SSL SAN (Subject Alternative Names)

Das Zertifikat enthält automatisch:
- `DNS:localhost`
- `DNS:<pi-hostname>`
- `IP:<pi-ip>`
- `IP:127.0.0.1`

---

## 📁 Wichtige Pfade im Container

| Pfad | Beschreibung |
|------|-------------|
| `/config/camera-settings.json` | Kamera-Einstellungen (Fokus, EV, AWB, Bildqualität) |
| `/config/detection-settings.json` | Detection-Parameter (threshold, target_class) |
| `/config/detection-engine.json` | Aktive Detection-Engine |
| `/config/rec-settings.json` | Aufnahme-Einstellungen |
| `/data/videos/` | Aufgenommene MP4-Dateien |
| `/tmp/det_latest_frame.jpg` | Aktuelles Detection-Frame (Live-Vorschau) |
| `/tmp/last-detection.json` | Letzte Erkennungsergebnis (Klasse, Konfidenz, Timestamp) |

---

## 📖 Weitere Dokumentation

- **[[Installation-Guide]]** - Deployment-Anleitung
- **[[Command-Reference]]** - Vollständige API-Referenz
- **[[Usage-Examples]]** - Praktische Beispiele

---

**Made with ❤️ for Bird Lovers** 🐦  
Version: 2.2.6 | Konfiguration für pi_daemon_secure.py im Docker-Container
