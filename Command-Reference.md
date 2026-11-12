# 📋 Command Reference

REST-API des pi-daemon, Deploy-Befehle und nützliche Befehle auf dem Pi.

---

## 🔐 Anmeldung

Die API nutzt **Bearer-Tokens (JWT)**. Ein Token gibt es nach Login mit Passwort **und**
TOTP-Code; es ist 8 Stunden gültig und gehört **nur in den `Authorization`-Header**
(nicht in URLs).

```bash
H=https://<pi-host>:8443
TOKEN=$(curl -sk -X POST $H/api/login -H 'Content-Type: application/json' \
  -d '{"password":"<passwort>","totp":"123456"}' | python3 -c 'import sys,json; print(json.load(sys.stdin)["token"])')

curl -sk $H/api/status -H "Authorization: Bearer $TOKEN"
```

- Max. **5 Login-Versuche pro Minute**, Fehlversuche werden 1 s verzögert.
- Ohne Login erreichbar: `/`, `/web/…`, `/api/login`, `/api/health`, `/cert.pem`. `/api/file` braucht ein
  Download-Ticket, `/metrics` ein eigenes Token.
- Fehler: `401` nicht angemeldet · `400` ungültige Eingabe · `409` Konflikt (z. B. Aufnahme läuft) · `429` zu viele Versuche.

---

## 🌐 Endpunkte

### Status

| Methode | Pfad | Beschreibung |
|---------|------|--------------|
| GET | `/api/health` | Ohne Login. `{"status":"ok","version":"2.5.0","system":{…}}` – für Docker-Health-Check |
| GET | `/api/status` | Gesamtstatus: Detection, Aufnahme (Fortschritt), System, Hailo, **Powerbank**, Kamera-Werte, Version, `pending`, `recordings_rev` (ändert sich mit der Aufnahmeliste) |
| GET | `/metrics` | Messwerte im Prometheus-Format. `Authorization: Bearer <Metrics-Token>`; ohne eingerichtetes Token `404` ([[Monitoring]]) |
| GET | `/api/snapshot` | aktuelles Kamerabild (JPEG); `503`, solange kein Bild vorliegt (z. B. während Hailo-Detection) |

`/api/status` → `powerbank` (leer `{}`, wenn nicht eingerichtet):

```json
{"battery_percent": 63, "ok": true, "updated_at": "2026-11-07T20:26:00+00:00",
 "total_output_w": 5.0, "total_input_w": 0.0, "temperature_c": 25,
 "usb_c1": {"mode": "off", …}, "usb_c2": {"mode": "output", "voltage_v": 5.0, "current_a": 1.0, "power_w": 5.0}, "usb_a": {…}}
```

### Detection

| Methode | Pfad | Body | Beschreibung |
|---------|------|------|--------------|
| POST | `/api/detection/mode/start` | – | Detection-Modus an (automatische Aufnahmen) |
| POST | `/api/detection/mode/stop` | – | Detection-Modus aus |
| POST | `/api/detection/start` | – | nur Erkennung, ohne automatische Aufnahme |
| POST | `/api/detection/stop` | – | Erkennung stoppen |
| GET/POST | `/api/detection-settings` | `{"target_class":"bird","threshold":0.45}` | Ziel: `bird`, `person`, `dog`, `cat`, `all4`; Schwelle 0.1–0.95 |
| GET/POST | `/api/detection-engine` | `{"engine":"hailo"}` | `hailo` oder `cpu_yolo` |

### Aufnahme

| Methode | Pfad | Body | Beschreibung |
|---------|------|------|--------------|
| GET | `/api/profiles` | – | verfügbare Profile ([[Recording-Modes]]) |
| GET/POST | `/api/rec-settings` | `{"profile":"normal_hd","duration":60}` | gespeichertes Profil, Dauer 3–600 s |
| POST | `/api/record` | `{"profile":"normal_hd","duration":60}` | Video aufnehmen (im Detection-Modus gesperrt → `409`) |
| POST | `/api/record/audio` | `{"duration":300}` | nur Ton, 3–3600 s |
| POST | `/api/record/kill` | – | hängende Aufnahme sofort beenden |
| POST | `/api/convert` | – | ausstehende `.h264` → MP4 |
| GET | `/api/pending` | – | Anzahl noch nicht konvertierter Dateien |

### Kamera

| Methode | Pfad | Body |
|---------|------|------|
| GET/POST | `/api/camera-settings` | beliebige Teilmenge von `lens_position`, `ev`, `awb`, `brightness`, `contrast`, `saturation`, `sharpness`, `gain` |

Werte außerhalb des Bereichs werden auf die Grenzen gesetzt, falsche Typen → `400`.
Bereiche: [[Configuration]].

### Dateien

| Methode | Pfad | Beschreibung |
|---------|------|--------------|
| GET | `/api/recordings` | Liste: Name, relativer Pfad, Größe, Datum, Typ (video/audio) |
| GET | `/api/download?p=<relativer Pfad>` | Datei herunterladen (nur innerhalb des Video-Verzeichnisses) |
| POST | `/api/download-ticket` | `{"p":"<relativer Pfad>"}` → `{"url":"/api/file?t=…"}` – Link für genau diese Datei, 10 Minuten gültig |
| GET | `/api/file?t=<ticket>` | Datei zum Ticket, ohne Login-Header, mit Range-Unterstützung (Player); `&dl=1` = als Download |
| POST | `/api/delete` | `{"p":"<relativer Pfad>"}` – löscht die Datei samt zugehöriger `.h264`/`.wav` |

### Sync-Ziele

| Methode | Pfad | Beschreibung |
|---------|------|--------------|
| GET | `/api/settings` | Sync-Ziele (ohne Schlüssel, nur `key_set`) |
| POST | `/api/settings/targets` | komplette Liste speichern: `{"targets":[{"name","host","user","path","enabled","ssh_key"}]}` – max. 20, Eingaben werden geprüft |
| POST | `/api/settings/test` | `{"target_id":0}` – SSH-Verbindung testen |
| POST | `/api/transfer` | die 50 neuesten MP4s an alle aktiven Ziele übertragen |

### Sonstiges

| Pfad | Beschreibung |
|------|--------------|
| `/` | Web-GUI |
| `/cert.pem` | TLS-Zertifikat zum Import in den Browser |

---

## 🔧 Deploy-Befehle (Build-Rechner)

```bash
./ansible/build_and_deploy.sh --install       # Erstinstallation
./ansible/build_and_deploy.sh --update        # Update (Standard)
./ansible/build_and_deploy.sh --update --no-cache
./ansible/build_and_deploy.sh --update --e2e  # Update + Volltest
./ansible/build_and_deploy.sh --hotpatch      # nur Code in laufenden Container
./ansible/build_and_deploy.sh --build         # nur Image bauen
./ansible/build_and_deploy.sh --setup-host    # Build-Rechner einrichten (Gentoo)
```

| Änderung | Befehl |
|----------|--------|
| `git pull` mit neuer Version | `--update` |
| `requirements_daemon.txt`, `Dockerfile` | `--update` |
| `ansible/.env`, `vars.yml`, Vault | `--update` |
| nur Python-Code in `pi_daemon/` oder Dateien in `web/` | `--hotpatch` |
| Detection-Skripte, Monitoring | `--update` |

---

## 🐳 Auf dem Pi

```bash
docker ps --filter name=pi-daemon             # Status (healthy?)
docker logs pi-daemon -f --tail 100           # Logs live
sudo systemctl restart pi-daemon              # Neustart (Container läuft als systemd-Dienst)
docker exec -it pi-daemon bash                # Shell im Container

systemctl status pi-daemon-health-check.timer # Health-Monitoring
journalctl -u pi-daemon-health-check.service -n 20

hailortcli fw-control identify                # Hailo-8 erkannt?
rpicam-hello --list-cameras                   # Kamera erkannt?
vcgencmd measure_temp                         # CPU-Temperatur
bluetoothctl devices | grep "Anker Prime"     # Powerbank sichtbar?
```

Weiter: [[Troubleshooting]]
