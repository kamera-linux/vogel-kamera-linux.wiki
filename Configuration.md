# ⚙️ Configuration

Wo was eingestellt wird – von der Pi-Adresse bis zum Kamera-Fokus.

| Was | Wo | Wird übernommen mit |
|-----|----|--------------------|
| Pi-Adresse, SSH, Powerbank-MAC, Monitoring | `ansible/.env` (nicht im Git) | `--update` |
| Grenzwerte, Pfade, Ports, Härtung | `ansible/group_vars/all/vars.yml` | `--update` |
| Login-Secrets | `ansible/group_vars/all/vault.yml` (verschlüsselt) | `--update` |
| Gotify-Alerts | `pi_daemon_gotify_url/_token` in `vars.yml`, siehe [GOTIFY_SETUP.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/GOTIFY_SETUP.md) | `--update` |
| Kamera, Detection, Aufnahme, Sync-Ziele | Web-GUI (gespeichert in `/etc/pi-daemon/`) | sofort |

---

## 📄 `ansible/.env`

| Variable | Pflicht | Beispiel | Bedeutung |
|----------|:------:|----------|-----------|
| `PI_HOST` | ✅ | `raspberrypi.local` | Hostname oder IP des Pi |
| `PI_USER` | ✅ | `pi` | SSH-Benutzer |
| `PI_SSH_KEY` | ✅ | `~/.ssh/id_ed25519_pi` | privater SSH-Schlüssel |
| `VAULT_PASS_FILE` | ✅ | `~/.pi-daemon-vault-pass` | Datei mit dem Vault-Passwort |
| `PI_POWERBANK_MAC` | – | `00:7F:1D:6D:F5:00` | Bluetooth-MAC der Anker-Powerbank; leer = aus ([[Powerbank]]) |
| `PI_MONITORING` | – | `true` | Prometheus + Grafana auf dem Pi starten ([[Monitoring]]) |
| `PI_GRAFANA_ADMIN_PASSWORD` | bei Monitoring | | Passwort für den Grafana-Login `admin`, mindestens 8 Zeichen |
| `PI_METRICS_TOKEN` | – | | nur für Monitoring auf einem anderen Rechner: Token für `/metrics` |
| `PI_GRAFANA_URL` | – | `http://server:3002/d/vogel-kamera` | nur für Grafana auf einem anderen Rechner: Ziel des Knopfs „Monitoring“ |
| `E2E_PASSWORD` | – | | Klartext-Passwort für `--e2e` |
| `E2E_TOTP_SECRET` | – | | TOTP-Secret (wie im Vault) für `--e2e` |

---

## 📄 `ansible/group_vars/all/vars.yml` (Auszug)

| Variable | Standard | Bedeutung |
|----------|----------|-----------|
| `pi_daemon_port` | `8443` | HTTPS-Port der Web-GUI |
| `pi_token_expiry_h` | `8` | Gültigkeit eines Logins in Stunden |
| `pi_video_dir` | `~/Videos` des Pi-Benutzers | Ablage der Aufnahmen auf dem Pi |
| `pi_certs_dir` | `/etc/pi-daemon/certs` | TLS-Zertifikat und Schlüssel |
| `pi_daemon_dir` | `/opt/pi-daemon` | `docker-compose.yml` |
| `pi_powerbank_interval` | `60` | Sekunden zwischen Powerbank-Abfragen |
| `pi_powerbank_warn_percent` | `10` | Gotify-Warnung ab diesem Akkustand |
| `pi_powerbank_shutdown_percent` | `5` | Pi herunterfahren ab diesem Akkustand |
| `pi_min_free_gb` | `0` | Sinkt der freie Speicher unter so viele GB, werden die ältesten Aufnahmen gelöscht. `0` = aus |
| `pi_grafana_port` | `3000` | Port von Grafana auf dem Pi (nur mit `PI_MONITORING=true`) |
| `pi_ssh_hardening` | `true` *(nicht gesetzt)* | `false` = SSH-Passwort-Login nicht abschalten |

---

## 🖥️ Einstellungen in der Web-GUI

Alle Werte werden sofort gespeichert und überstehen Container-Neustarts und Updates.

### 📷 Kamera

| Einstellung | Bereich | Standard | Hinweis |
|-------------|---------|----------|---------|
| Fokus (`lens_position`) | 0.5 – 10.0 | 3.0 | Dioptrien: 1 / Entfernung in m |
| Belichtung (`ev`) | −2.0 – +2.0 | 0.0 | |
| Weißabgleich (`awb`) | auto, daylight, cloudy, tungsten, fluorescent, indoor | auto | |
| Helligkeit (`brightness`) | −1.0 – +1.0 | 0.0 | |
| Kontrast (`contrast`) | 0.5 – 2.0 | 1.0 | |
| Sättigung (`saturation`) | 0.0 – 2.0 | 1.0 | |
| Schärfe (`sharpness`) | 0.0 – 2.0 | 1.0 | |
| Verstärkung (`gain`) | 1.0 – 8.0 | 1.0 | höher = heller, mehr Rauschen |

**Fokus → Entfernung:** 0.5 ≈ 2 m · 1.0 ≈ 1 m · 2.0 ≈ 50 cm · 3.0 ≈ 33 cm · 5.0 ≈ 20 cm · 10.0 ≈ 10 cm

**Bewährte Kombinationen**

| Situation | Einstellungen |
|-----------|---------------|
| Helles Tageslicht | EV 0.0 · AWB daylight · Kontrast 1.2 · Sättigung 0.9 |
| Gegenlicht | EV +0.5 · AWB auto · Helligkeit +0.2 |
| Schattige Futterstelle | EV +0.5 · Verstärkung 2.0 · Sättigung 1.1 · Schärfe 1.2 |
| Dämmerung | EV +1.0 · Verstärkung 4.0 · Kontrast 1.3 |

### 🤖 Detection

| Einstellung | Werte | Standard |
|-------------|-------|----------|
| Erkennungsziel | 🐦 Vogel · 🧍 Mensch · 🐕 Hund · 🐈 Katze · alle vier | Vogel |
| Confidence | 0.10 – 0.95 | 0.45 |
| Engine | Hailo NPU (CPU-YOLO ist im Container deaktiviert) | Hailo |

### 🎬 Aufnahme

| Einstellung | Werte | Standard |
|-------------|-------|----------|
| Profil | siehe [[Recording-Modes]] | Normal HD |
| Dauer | 10 Sekunden – 10 Minuten (elf Stufen) | 15 Sekunden |

Profil und Dauer gelten auch für Aufnahmen, die der Detection-Modus auslöst.

### 📤 Sync-Ziele

Fertige Aufnahmen gehen nach jeder Aufnahme automatisch per rsync über SSH an alle aktiven Ziele –
im Hintergrund, die Erkennung läuft währenddessen weiter. „📤 Übertragen“ schickt die neuesten
MP4s zusätzlich von Hand.
Pro Ziel: Name, Host/IP, SSH-Benutzer, Zielpfad, privater SSH-Schlüssel, aktiv ja/nein.

- Erlaubt sind Hostnamen/IPs, normale Benutzernamen und Pfade ohne Leer- und Sonderzeichen.
- Beim ersten Kontakt merkt sich der Pi den Host-Key des Ziels und prüft ihn danach.
- Mit „🔌 Testen“ lässt sich die Verbindung prüfen.

---

## 📁 Dateien auf dem Pi

| Pfad auf dem Pi | im Container | Inhalt |
|-----------------|--------------|--------|
| `/etc/pi-daemon/app.env` | (Umgebung) | Secrets und Variablen aus Ansible |
| `/etc/pi-daemon/camera-settings.json` | `/config/…` | Kamera-Einstellungen |
| `/etc/pi-daemon/detection-settings.json` | `/config/…` | Erkennungsziel, Confidence |
| `/etc/pi-daemon/detection-engine.json` | `/config/…` | aktive Engine |
| `/etc/pi-daemon/rec-settings.json` | `/config/…` | Profil und Dauer |
| `/etc/pi-daemon/sync-config.json` | `/config/…` | Sync-Ziele |
| `/etc/pi-daemon/sync_key_<n>` | `/config/…` | SSH-Schlüssel der Sync-Ziele (0600) |
| `/etc/pi-daemon/known_hosts` | `/config/…` | gemerkte Host-Keys der Sync-Ziele |
| `/etc/pi-daemon/certs/` | `/certs/` | TLS-Zertifikat |
| `~/Videos/` | `/videos/` | Aufnahmen (`.h264`, `.mp4`, `.wav`) |
| `/opt/pi-daemon/docker-compose.yml` | – | Container-Definition |
| `/opt/pi-monitoring/` | – | Prometheus + Grafana (nur mit `PI_MONITORING=true`) |
| `/var/log/pi-daemon/` | – | Health-Monitoring-Logs |

**Dateinamen der Aufnahmen:** `Jahr_KW_Tag_Uhrzeit_Auflösung_fps`, z. B.
`2026_45_07_190045_1920x1080_30fps.mp4`; Audio: `…_audio_<n>min.wav`.

Weiter: [[Command-Reference]] · [[Usage-Examples]]
