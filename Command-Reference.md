# 📋 Command Reference v2.2.6

Vollständige Referenz der REST-API-Endpunkte und Ansible-Befehle für vogel-kamera-linux v2.2.6.

> 🔒 Alle API-Endpunkte (außer `/cert.pem`) erfordern HTTP Basic Auth.  
> Base-URL: `https://<pi-host>:8443`

---

## 🌐 REST-API Endpunkte

### `GET /api/status`

Aktueller System-Status.

**Response (Beispiel):**
```json
{
  "status": "idle",
  "version": "2.2.6",
  "detection_running": false,
  "detection_mode": false,
  "active_engine": "hailo",
  "recording": false,
  "birds_recorded": 3,
  "today_recordings": 5,
  "lens_position": 3.0,
  "ev": 0.0,
  "awb": "auto",
  "brightness": 0.0,
  "contrast": 1.0,
  "saturation": 1.0,
  "sharpness": 1.0,
  "gain": 1.0
}
```

---

### `POST /api/record`

Manuelle Aufnahme starten.

**Request:**
```json
{
  "profile": "normal_hd",
  "duration": 30
}
```

**Profile:** `normal_hd` | `slowmo` | `4k`  
**duration:** 1–600 Sekunden

**Response:**
```json
{"status": "recording_started", "profile": "normal_hd", "duration": 30}
```

---

### `POST /api/detection`

Detection-Modus aktivieren/deaktivieren.

**Request:**
```json
{"enabled": true}
```

---

### `POST /api/detection-settings`

Detection-Parameter konfigurieren.

**Request:**
```json
{
  "threshold": 0.5,
  "target_class": "bird"
}
```

**target_class:** `bird` | `person` | `dog` | `cat` | `all4`

---

### `POST /api/detection-engine`

Detection-Engine umschalten (Laufzeit, kein Neustart nötig).

**Request:**
```json
{"engine": "hailo"}
```

**Engines:** `hailo` | `cpu_yolo`  
**Response enthält:** `active_engine`

---

### `GET /api/camera-settings`

Aktuelle Kamera-Einstellungen abrufen.

**Response:**
```json
{
  "lens_position": 3.0,
  "ev": 0.0,
  "awb": "auto",
  "brightness": 0.0,
  "contrast": 1.0,
  "saturation": 1.0,
  "sharpness": 1.0,
  "gain": 1.0
}
```

---

### `POST /api/camera-settings`

Kamera-Einstellungen setzen (einzeln oder kombiniert).

**Request (beliebige Kombination):**
```json
{
  "lens_position": 3.0,
  "ev": 0.5,
  "awb": "daylight",
  "brightness": 0.0,
  "contrast": 1.2,
  "saturation": 1.0,
  "sharpness": 1.2,
  "gain": 1.0
}
```

**Wertebereiche:**

| Parameter | Min | Max | Standard |
|-----------|-----|-----|----------|
| `lens_position` | 0.0 | 10.0 | 3.0 |
| `ev` | -2.0 | +2.0 | 0.0 |
| `awb` | — | — | `auto` |
| `brightness` | -1.0 | +1.0 | 0.0 |
| `contrast` | 0.5 | 2.0 | 1.0 |
| `saturation` | 0.0 | 2.0 | 1.0 |
| `sharpness` | 0.0 | 2.0 | 1.0 |
| `gain` | 1.0 | 8.0 | 1.0 |

**AWB-Modi:** `auto` | `daylight` | `cloudy` | `tungsten` | `fluorescent` | `indoor`

**Fehler-Response:** HTTP 400 bei ungültigem Wert/Typ.

---

### `GET /api/rec-settings`

Aktuelle Aufnahme-Einstellungen abrufen.

**Response:**
```json
{
  "profile": "normal_hd",
  "duration": 30,
  "cooldown": 15
}
```

---

### `POST /api/rec-settings`

Aufnahme-Einstellungen setzen.

**Request:**
```json
{
  "profile": "normal_hd",
  "duration": 60,
  "cooldown": 15
}
```

---

### `GET /api/snapshot`

Aktuelles Kamera-Frame als JPEG (für Live-Vorschau).

- Gibt HTTP **503** zurück wenn Detection aktiv (Hailo belegt Kamera)
- Gibt HTTP **200** + JPEG-Bild zurück wenn Kamera frei

---

### `GET /cert.pem`

SSL-Zertifikat des Containers herunterladen (keine Auth erforderlich).

```bash
curl -k https://<pi-host>:8443/cert.pem -o cert.pem
```

---

## 🔧 Ansible / Build-Befehle

### Übersicht

```bash
# Build-Rechner einrichten (einmalig)
bash ansible/build_and_deploy.sh --setup-host

# Vollständiger Build + Deploy
bash ansible/build_and_deploy.sh --build

# Nur Config-Dateien deployen (kein Image-Rebuild)
bash ansible/build_and_deploy.sh --update

# Dateien direkt in laufenden Container kopieren
python3 ansible/build_and_deploy.py --hotpatch

# Hilfe
bash ansible/build_and_deploy.sh --help
```

### Wann welchen Befehl verwenden?

| Änderung | Befehl |
|----------|--------|
| Dockerfile geändert | `--build` |
| Python-Pakete geändert (requirements.txt) | `--build` |
| `pi_daemon_secure.py` oder `index.html` geändert | `--hotpatch` |
| Ansible-Variablen geändert (`vars.yml`) | `--update` |
| Erstinstallation | `--build` |

---

## 🐳 Docker-Befehle (auf dem Pi)

```bash
# Container-Status
docker ps | grep pi-daemon

# Logs ansehen
docker logs pi-daemon -f --tail 100

# Container neu starten
docker restart pi-daemon

# Container stoppen / starten
docker stop pi-daemon
docker start pi-daemon

# In Container einloggen (Debugging)
docker exec -it pi-daemon bash

# Container entfernen
docker rm -f pi-daemon
```

---

## 🔍 Diagnose-Befehle

```bash
# API-Status abfragen
curl -k -u admin:password https://<pi-host>:8443/api/status

# Kamera-Einstellungen abfragen
curl -k -u admin:password https://<pi-host>:8443/api/camera-settings

# Detection-Parameter setzen (curl)
curl -k -u admin:password \
  -X POST https://<pi-host>:8443/api/detection-settings \
  -H "Content-Type: application/json" \
  -d '{"threshold": 0.4, "target_class": "bird"}'

# Manuelle Aufnahme starten (curl)
curl -k -u admin:password \
  -X POST https://<pi-host>:8443/api/record \
  -H "Content-Type: application/json" \
  -d '{"profile": "normal_hd", "duration": 30}'
```

---

## 📖 Weitere Dokumentation

- **[[Configuration]]** - Alle Konfigurationsoptionen
- **[[Usage-Examples]]** - Praxis-Workflows
- **[[Troubleshooting]]** - Fehlerbehebung

---

**Made with ❤️ for Bird Lovers** 🐦  
Version: 2.2.6 | pi_daemon_secure.py REST-API
