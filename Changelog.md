# 📝 Changelog

Versionshistorie von vogel-kamera-linux.

> Vollständige Liste mit technischen Details:
> [CHANGELOG.md im Repository](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/CHANGELOG.md) ·
> [Releases](https://github.com/kamera-linux/vogel-kamera-linux/releases)

## 🔌 v2.6.0 - Strom- & WLAN-Monitoring

**Release Date:** 16. November 2026

- **Anlass:** Die WLAN-Abbrüche der Tage davor kamen von Unterspannung durch ein zu schwaches
  Kabel zur Powerbank. Das Dashboard zeigt so etwas jetzt sofort
- **Stromversorgung:** Versorgungsspannung des Pi, Unterspannung (jetzt, seit Boot, 24 h),
  Neustarts (7 Tage), Leistung je Anschluss der Powerbank
- **Restlaufzeit** in Stunden; Phasen mit 100 % fließen nicht mehr in die Hochrechnung ein
- **WLAN:** Signal in dBm, Watchdog-Eingriffe pro Stunde, Ausfälle in 24 h
- **Erkennungen:** Aktivität nach Uhrzeit, Confidence und Anzahl der Auslösungen; Protokoll der
  letzten 30 Tage in `/etc/pi-daemon/detection-log.jsonl`
- Außerdem: Lüfter, NPU-Takt und letzter Fehler im Dashboard
- Neues Host-Skript `host-status.py` liefert Spannung, WLAN und Watchdog-Werte jede Minute

## 📡 v2.5.1 - WLAN-Watchdog & Auto-Updates

**Release Date:** 14. November 2026

- **WLAN kam nach einem Abbruch nicht wieder:** Hängt der WLAN-Chip, gibt NetworkManager nach
  wenigen Versuchen auf und sperrt das automatische Verbinden dauerhaft. Der neue Watchdog
  verbindet neu, lädt notfalls den WLAN-Treiber neu und startet nach 30 Minuten ohne Netz neu
- **Updates beim Systemstart:** unattended-upgrades für Debian, Raspberry Pi und Docker, vor dem
  Docker-Start, höchstens alle 6 Stunden; Neustart, wenn ein Update es verlangt
- **Boot-Prüfung vor Docker:** Paketsystem, Kernel, Hailo, Kamera
- **Grafana:** Zeile „System-Updates“ (verfügbare Updates, Neustart nötig, Boot-Prüfung, Kernel)
- Neue Ansible-Rolle `host-maintenance` richtet alles ein
- Fixes: hängende Bluetooth-Verbindung zur Powerbank, Knöpfe der Aufnahmeliste

## 📈 v2.5.0 - Web-GUI, Player & Monitoring

**Release Date:** 12. November 2026

- **Erkennung läuft nach einer Aufnahme sofort weiter:** Zeitlupen-Konvertierung und Übertragung
  an die Sync-Ziele laufen im Hintergrund. Vorher blieb die Kamera blind, bis der Upload fertig war
- **Web-GUI:** Aufnahmen im Browser abspielen, Steuerung oben, „System & Hardware“ einklappbar,
  Aufnahmeliste auf dem Handy als Karten, ein Knopf für Detection-Modus starten/stoppen,
  Hinweis bei Verbindungsverlust
- **Dauer** 10 s bis 10 min (vorher mindestens 1 Minute, Anzeige teils falsch)
- **Monitoring:** Prometheus + Grafana direkt auf dem Pi mit Dashboard „Vogel-Kamera“ –
  siehe [[Monitoring]]
- **Fixes:** Profil-Bitrate galt nur für Zeitlupe (Dateigrößen normaler Aufnahmen ändern sich);
  Auto-Convert konnte laufende Zeitlupen-Aufnahmen erwischen; Logdateien wuchsen unbegrenzt;
  Einstellungen werden jetzt ausfallsicher gespeichert
- **Sicherheit:** strikte Content-Security-Policy ohne Inline-Skripte; Abspielen über kurzlebige
  Download-Tickets – siehe [[Security]]
- Optional: älteste Aufnahmen automatisch löschen, wenn der Speicher knapp wird (`pi_min_free_gb`)

---

## 🐕 v2.4.2 - Erkennungsziele & Online-Hilfe

**Release Date:** 7. November 2026

- **Fix:** Erkennungsziel Hund, Katze oder „alle vier“ wurde nach einem Neustart auf „Vogel“
  zurückgesetzt
- **Online-Hilfe** (❓ in der Web-GUI) aktualisiert: richtige Zeitlupen-Profile und ihre vier
  Wiedergabe-Versionen, alle fünf Erkennungsziele, Gruppe „Powerbank“, Sync-Ziele, Sicherheit
- Wiki komplett überarbeitet, neue Seiten [[Powerbank]] und [[Security]]

---

## 🔒 v2.4.1 - Security-Audit

**Release Date:** 7. November 2026

Alle Funde aus dem [Security-Audit](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/SECURITY-AUDIT-2026-11.md)
behoben – **Update empfohlen**. Siehe [[Security]].

- **Sync-Ziele:** Host, Benutzer und Pfad werden geprüft; vorher war mit Login Befehlsausführung
  als root über einen präparierten Benutzernamen möglich
- **Host-Key-Prüfung** bei der Video-Übertragung (`/etc/pi-daemon/known_hosts`)
- **Neue Ansible-Rolle `hardening`** (bei jedem `--update`): SSH nur mit Schlüssel und ohne
  root-Login, `/etc/pi-daemon` und TLS-Schlüssel nicht mehr für alle les-/schreibbar,
  alte Firewall-Regeln (8554, 5201) entfernt
- **Feste Paketversionen** im Image (Supply-Chain-Schutz)
- **Web-GUI:** Security-Header (CSP u. a.), vollständiges HTML-Escaping
- `docs/SECURITY.md` neu geschrieben, 22 neue Sicherheitstests

⚠️ Nach dem Update ist SSH auf den Pi nur noch mit Schlüssel möglich.

---

## 🔋 v2.4.0 - Powerbank-Überwachung

**Release Date:** 7. November 2026

- **Anker Prime Power Bank (27K, 250W)** per Bluetooth: Akkustand, Leistung je Anschluss,
  Ladeleistung und Temperatur in der neuen Gruppe „Powerbank“
- **Akku-Schutz:** Gotify-Warnung bei 10 %, bei 5 % werden Aufnahmen beendet und der Pi
  heruntergefahren
- Kein Anker-Konto nötig; Aktivierung über `PI_POWERBANK_MAC` in `ansible/.env`
- **Fix:** `--update` übernahm neue Umgebungsvariablen nicht

Details: [[Powerbank]]

---

## 🔒 v2.3.9 - Sicherheit, Code-Struktur & CI

**Release Date:** 6. November 2026

- Login-Token steht nicht mehr in URLs (Download, Live-Vorschau)
- Daemon aufgeteilt in das Paket `unified-monitor-client/pi_daemon/`
- CI: ruff, shellcheck und pytest bei jedem Push
- Release-Skript: Release-Notes und Versionen korrekt

---

## 🔧 v2.3.8 - Ansible Toolchain & E2E-Tests

**Release Date:** 22. August 2026

- Ansible-Python-Interpreter fest eingestellt (keine Warnungen mehr)
- `--e2e`: bessere TOTP-Erzeugung und Fehlermeldungen

---
## 🏥 v2.3.7 - Health-Check Resilience & Proactive Monitoring

**Release Date:** 27. Juli 2026

### 🔧 Bug Fixes

#### Health-Check Timeout erhöht
- Health-Check timeout: 4s → 12s (urllib timeout)
- Startup grace period: 20s → 30s
- **Problem behoben:** Container war am 27.07 ~1.5h unhealthy bei Performance-Spitzen
- **Resultat:** Container ist jetzt resilient gegen kurzzeitige Slowdowns

### ✨ Features

#### Proaktives Health-Monitoring (systemd-Timer)
- Automatische Überwachung alle 30 Sekunden
- Status-Änderungen werden in journalctl geloggt
- Integriert in `build_and_deploy.sh --deploy` und `--update`
- Kann mit E-Mail-Alerts erweitert werden

#### Monitoring-Scripts
- `scripts/container_health_monitor.py` – Health-Check Skript
- `ansible/playbooks/setup_pi_daemon_health_monitoring.yml` – Installation
- systemd Service + Timer Templates

### 📊 Vergleich: Vorher vs. Nachher

| Metrik | Vorher | Nachher |
|--------|--------|---------|
| Health-Check Timeout | 4s | 12s |
| Startup Grace Period | 20s | 30s |
| Monitoring | Passiv (nur Restart) | Aktiv (alle 30s) |
| Resilienz | Niedrig | Hoch |

---

## 🐧 v2.3.6 - Ansible Toolchain Verbesserung

**Release Date:** 27. Juli 2026

### 🔧 Bug Fixes

#### Ansible Tool-Lookup priorisiert lokale Venvs
- **Problem:** Alte Installationen in `~/.local/bin/` überlagerten lokale Venvs
- **Lösung:** Neue Lookup-Priorität:
  1. Lokale Venvs (`ansible-venv-local/bin/`)
  2. Home Venvs (`~/ansible-venv/bin/`)
  3. System PATH
  4. Fallback: alte Installationen
- **Result:** Zuverlässigere Ansible-Ausführung auf verschiedenen Build-Hosts

### 📊 Auswirkung
- ✅ Verhindert Versionskonflikte
- ✅ Funktioniert auf Gentoo und anderen Distros
- ✅ Lokale Venvs haben Priorität

---
## 🎬 v2.3.5 - Slow-Motion Upgrade · High-Performance Recording

**Release Date:** 5. Mai 2026

### ✨ Features

#### Zwei optimierte Zeitlupen-Modi
- **Slowmo HQ (2304×1296 @ 56fps)** – 1.9× Verlangsamung, bessere Qualität (empfohlen)
  - 40% höhere Auflösung als alt (1920→2304)
  - Ideal für Vogelflügel-Analyse und wissenschaftliche Auswertung
  - CPU-Last: ~60%
  
- **Slowmo 120fps (1536×864 @ 120fps)** – 4× Verlangsamung, ultra-highspeed
  - Maximale Framerate für extreme Zeitlupen
  - Ideal für schnelle Flügelbewegungen, Flugeinsätze, Balztänze
  - CPU-Last: ~75%

#### Verbesserter Modus-Umgang
- Automatische Auflösungswahl basierend auf FPS-Anforderung
- Beide Modi im Web-Dashboard im Recording-Profil-Dropdown wählbar
- Modi persistent gespeichert (via `/config/rec-settings.json`)
- Gutes CPU-Auslastungs-Balance

### 📊 Geänderte Dateien
- `pi_daemon_secure.py` – RECORDING_PROFILES erweitert + Resolution Map
- `legacy/config.py` + `config.example.py` – Descriptions
- `legacy/raspberry-pi-scripts`: 3 Scripts mit `--slowmo` & `--slowmo-fast` Flags
- `wiki-repo/Recording-Modes.md` – Performance-Vergleich

### 📈 Performance-Analyse

| Modus | Auflösung | FPS | Verlangsamung | CPU | Dateigröße |
|-------|-----------|-----|--------------|-----|-----------|
| **slowmo (HQ)** ⭐ | 2304×1296 | 56 | 1.9× | 60% | 18-20 MB/min |
| slowmo_fast | 1536×864 | 120 | 4× | 75% | 12-14 MB/min |
| normal_hd (alt) | 1920×1080 | 30 | 1× | 40% | 6 MB/min |
| 4k | 4096×2160 | 25 | 1× | 70% | 25 MB/min |

---

## 🎤 v2.3.4 - Audio Quality Upgrade · Professional Recording

**Release Date:** 5. Mai 2026

### ✨ Features

#### Professionelle Audio-Aufnahme mit ffmpeg
- **Neu:** ffmpeg als primäre Audio-Engine statt arecord
- **Sample-Rate:** 48kHz überall (Video+Audio, Audio-only, Fallback)
- **Audio-Filter:** `highpass=f=80` (Brummtöne weg) + `volume=1.5` (bessere Aussteuerung)
- **Automatisches Fallback:** Nutzt arecord mit 48kHz wenn ffmpeg nicht verfügbar
- **Einheitliche Pipeline:** Gleiche Audio-Qualität bei allen Aufnahme-Modi

#### Robustere Fehlerbehandlung
- Non-blocking stderr-Lesen → verhindert Deadlocks
- Besseres Error-Logging in Web-UI und Daemon-Logs
- Explizites Process-Timeout + Kill-Group-Management
- Tool-Verfügbarkeit-Check via `shutil.which('ffmpeg')`

### 🐛 Bugfixes

#### Audio-Datei nicht erstellt Fehler
- **Fehler:** `Error opening output file /videos/2026_19_05_093547_audio_1min.wav`
- **Ursache:** Zu komplexe ffmpeg-Filter (`anoisremove`, `acompressor`) waren fehleranfällig
- **Fix:** Vereinfachte, robuste Filter (highpass + volume)

#### Deadlock bei Audio-Prozessen
- **Problem:** Blockierendes stderr-Lesen führte zu Daemon-Freezes
- **Fix:** Non-blocking I/O mit Timeout-Handling

### 📊 Qualitäts-Verbesserung

| Aspekt | v2.3.3 | v2.3.4 |
|--------|--------|--------|
| **Sample-Rate** | 44.1 kHz | **48 kHz** |
| **Audio-Pipeline** | Unterschiedlich | **Einheitlich** |
| **Filterung** | Keine | **Ja (Highpass)** |
| **Video-Sync** | Mismatch möglich | **Perfekt** |
| **Fehler-Diagnostik** | Vage | **Detailliert** |

### 📚 Dokumentation
- **AUDIO_QUALITY_IMPROVEMENTS.md** – Technische Übersicht & Hintergründe
- **AUDIO_UPGRADE_CHECKLIST.md** – Test-Checkliste & Troubleshooting
- **Recording-Modes.md** erweitert – Audio-Aufnahme dokumentiert

### 🔧 Geänderte Dateien
- `unified-monitor-client/pi_daemon_secure.py` – `record_audio()` komplett überarbeitet
- `legacy/raspberry-pi-scripts/unified-camera-monitor-manual.py` – `_start_audio_recording()` + Threads
- `legacy/raspberry-pi-scripts/unified-camera-monitor.py` – `run_audio()` Thread
- `VERSION`, `raspberry-pi-scripts/VERSION`, `pi_daemon_secure.py APP_VERSION` → 2.3.4

---

## 🔧 v2.3.2 - Gentoo Docker-Buildx-Fix · QEMU binfmt-Handler

**Release Date:** 3. Mai 2026

### 🐛 Bugfixes

#### Docker Buildx gRPC-Fehler auf Gentoo behoben (3 Wochen alt)
- **Fehler:** `error reading server preface: http2: frame too large` bei `docker buildx create --name pi-builder`
- **Ursache:** QEMU aarch64 Segfault unter Gentoo's hardened Kernel (ASLR-Patches mit `randomize_va_space=2`)
- **Symptome:** Nur auf Gentoo, Ubuntu/Debian funktioniert; betroffen buildx v0.19.0–v0.21.2
- **Fix:** 
  - Aktualisiere QEMU binfmt-Handler via `tonistiigi/binfmt --install all`
  - Nutze `default` docker-driver Builder statt `docker-container` (keine gRPC-Koordination nötig)
  - Kernel-Konfiguration: `vm.mmap_rnd_bits=28`, `kernel.randomize_va_space=0`

### ✨ Features

#### Automatische QEMU binfmt-Handler-Aktualisierung
- Neue Python-Funktion `ensure_qemu_binfmt_handlers()` in `build_and_deploy.py`
- Läuft automatisch vor jedem `--build` / `--update`
- Stellt sicher, dass QEMU aarch64 mit neuesten Patches verfügbar ist
- `docker run --privileged tonistiiji/binfmt --uninstall qemu-*` + `--install all`

#### Robuster Builder-Fallback
- **Alt:** `docker buildx create --name pi-builder --use` → gRPC-Fehler auf Gentoo
- **Neu:** `docker buildx use default` → stabil auf allen Systemen
- Der `default` docker-driver Builder existiert bereits, keine unnötige Koordination

#### Erweiterte Ansible-Dokumentation
- Neue Sektion in `ansible/README.md`: "QEMU binfmt-Handler · Laufzeit-Updates"
- Dokumentiert Kernel-Parameter (mmap_rnd_bits, randomize_va_space)
- Troubleshooting für ASLR-Probleme auf Gentoo

### 📊 Test-Ergebnisse
- **Platform:** Gentoo x86_64 (Hardened Kernel v6.8+), Python 3.13, Docker 28.2.2
- **Build-Zeit:** ~760s (12,7 Min) für ARM64-Image
- **Kein gRPC-Fehler** bei mehrfachen Build-Durchläufen
- **E2E-Test bestanden:** Container stabil, HTTPS, API, Recording funktioniert

---

## 🐛 v2.3.1 - Hailo-Deadlock-Fix · Container-Status-Kachel

**Release Date:** 6. April 2026

### 🐛 Bugfixes

#### Hailo-Temp Deadlock behoben (kritisch)
- Wenn `rpicam-hello` `/dev/hailo0` hielt, ging `Device()` in D-State (Uninterruptible Sleep)
- SIGKILL nach Timeout wirkungslos → `communicate()` blockierte im HTTP-Thread → Web-Server fror ein
- 20+ hängende `python3`-Prozesse, Container `unhealthy`
- **Fix:** Background-Daemon-Thread `_hailo_temp_updater()` — HTTP-Handler liest nur aus Dict, nie blockierend
- `subprocess.Popen` + `start_new_session=True` + `os.killpg` ohne zweites `communicate()`

### ✨ Features

#### Container-Status-Kachel im Dashboard
- Neue Kachel „Container Status" im System-Bereich
- `✓ Healthy` (grün) wenn API antwortet, `✗ Unhealthy` (rot) bei Verbindungsabbruch
- `apiFetch()` um `try/catch` erweitert (kein unbehandelter Promise-Rejection-Fehler)

---

## 🚀 v2.3.0 - NPU Throttle-Level · Dashboard Stats · Favicon

**Release Date:** 5. April 2026

### ✨ Features

#### NPU Throttle-Level Anzeige
- Bisher: abstrakte Throttle-Zone (0–2); ab v2.3.0: **Throttle-Level** mit Taktfrequenz
- `– Normal` (grün, 400 MHz), `L0` (350 MHz, ≥ 104 °C) bis `L3` (200 MHz, ≥ 116 °C)
- Liest `_get_health_information().current_temperature_throttling_level` aus der Hailo-Python-API

#### Neue Dashboard-Kacheln (4 Gruppen)
- **Uptime** — Betriebszeit seit Boot (z. B. `2 Tage 14:32`)
- **Container RAM** — RSS-Speicher des `pi-daemon`-Prozesses in MB
- **Netzwerk** — neue Gruppe mit „Empfangen" & „Gesendet" (kumulativ seit Boot)
- Dashboard jetzt in 4 semantische Gruppen gegliedert: Kamera & Erkennung / NPU / System / Netzwerk

#### Browser-Favicon
- `logo.png` als Browser-Tab-Icon (`<link rel="icon">`) und iOS-Homescreen-Icon (`<link rel="apple-touch-icon">`)

#### Hilfe-Modal überarbeitet
- Vollständig neu strukturiert: spiegelt die 4 Dashboard-Gruppen wider
- Throttle-Level-Tabelle (L0–L3 mit Temperaturschwellen und MHz) ergänzt
- Veralteter Eintrag „Leistungsaufnahme" entfernt

---

## 🐛 v2.2.6 - Bugfix: Detection-Prozess & Aufnahmen-Tageszähler

**Release Date:** 31. März 2026

### 🐛 Bugfixes

#### Detection-Prozess Race-Condition behoben
- Sequenz: Stop Detection → manuelle Aufnahme → Detection-Mode aktivieren startete zwei `rpicam-hello`-Prozesse gleichzeitig
- Beide konkurrierten um die Kamera und crashten mit `rc=1`
- Fix: Explizites Killen des vorhandenen Detection-Prozesses + 1s Wartezeit für libcamera-Freigabe in `start_detection_mode()`

### ✨ Features

#### Aufnahmen-Tageszähler im Web-Dashboard
- Neue Funktion `_count_today_recordings()` zählt `.mp4`-Dateien mit heutigem mtime
- Neues API-Feld `today_recordings` in `/api/status`
- Dashboard-Karte „Aufnahmen heute" mit Datum daneben (persistent nach Container-Neustart)

#### Ansible Hotpatch-Infrastruktur
- Neues Playbook `hotpatch.yml`: Kopiert geänderte Dateien direkt in laufenden Container
- `python3 build_and_deploy.py --hotpatch` ohne Docker-Build/Transfer

---

## ☀️ v2.2.5 - EV, AWB & Bildqualität-Sliders

**Release Date:** 21. März 2026

### ✨ Features

#### EV-Slider (Belichtung)
- Neuer Schieberegler „☀️ Belichtung (EV)" (−2.0 bis +2.0, Standard: 0.0)
- Live-Anzeige, persistente Speicherung, Polling-Sync

#### AWB-Selector (Weißabgleich)
- Neue Selectbox mit 6 Modi: Auto, Daylight, Cloudy, Tungsten, Fluorescent, Indoor
- OnChange-Handler speichert sofort, wird beim Login vorbelegt

#### Bildqualität-Regler
Fünf neue Schieberegler für erweiterte Bildkontrolle:

| Parameter | Bereich | Standard | Beschreibung |
|-----------|---------|----------|--------------|
| Brightness | −1.0 bis +1.0 | 0.0 | Helligkeit |
| Contrast | 0.5 bis 2.0 | 1.0 | Kontrastverhältnis |
| Saturation | 0.0 bis 2.0 | 1.0 | Farbintensität |
| Sharpness | 0.0 bis 2.0 | 1.0 | Schärfe |
| Gain | 1.0 bis 8.0 | 1.0 | Digitale Verstärkung (ISO-äquivalent) |

- API: `GET/POST /api/camera-settings` mit allen 8 Parametern (lens, ev, awb + 5 Bildqualität)
- Persistenz in `/config/camera-settings.json`

---

## 🔭 v2.2.4 - Manueller Fokus-Slider

**Release Date:** 20. März 2026

### ✨ Features

#### Fokus-Slider im Web-GUI
- Neuer Schieberegler „🔭 Fokus" (0.5 – 10.0, Standard: 3.0 ≈ 33 cm)
- Echtzeit-Abstandsanzeige (lens_position → Zentimeter)
- `POST /api/camera-settings` mit `lens_position`-Persistenz in `/config/camera-settings.json`
- Alle `rpicam-vid`-Aufrufe erhalten `--autofocus-mode manual --lens-position <wert>`

---

## 🎯 v2.2.3 - Aufnahmedauer-Fix & Dashboard-Korrekturen

**Release Date:** 17. März 2026

### 🐛 Bugfixes
- Aufnahmedauer-Slider speicherte bei `change`-Event nicht → jetzt korrekt persistiert
- Backend-Cap für Aufnahmedauer von 300 s (5 min) auf 600 s (10 min) erhöht
- HTML-Struktur der Dashboard-Kacheln repariert

### ✨ Features

#### Neue Erkennungsziele: Hund, Katze, Alle 4
- GUI: 5 Radio-Buttons `🐦 Vogel | 🧍 Mensch | 🐕 Hund | 🐈 Katze | 🐦🧍🐕🐈 Alle 4`

#### Neue Status-Kacheln im Dashboard
- „Hailo NPU" — Aktiv/Inaktiv-Pill
- „Objekt erkannt" — letzte Klasse + Konfidenz + Uhrzeit
- „Erkennungsziel" — aktuell konfiguriertes Ziel mit Icon

---

## 🔬 v2.2.2 - Hailo-NPU Detection & Engine-Switcher

**Release Date:** 16. März 2026

### ✨ Features

#### Hailo-8 NPU Detection
- Neues Script `unified-camera-monitor-hailo.py` für YOLOv8-Inferenz auf Hailo-8 NPU
- 25 fps, < 5 % CPU via `rpicam-hello --post-process-file hailo_yolov8_inference.json`

#### Detection-Engine-Switcher
- `DETECTION_ENGINES`-Registry: `hailo` und `cpu_yolo`
- Laufzeit-Umschaltung via `POST /api/detection-engine`
- `/api/status` liefert `active_engine`
- Web-GUI: Dropdown „Detection Engine" im Detection-Panel

#### Live-Vorschau UX
- Bei laufender Hailo-Detection: Meldung „🔬 Hailo-NPU Detection läuft – kein Live-Frame verfügbar"

---

## 🖥️ v2.2.1 - Web-GUI Verbesserungen & HTTPS-Komfort

**Release Date:** 15. März 2026

### ✨ Features
- **Versions-Badge** in der Topbar (aus `/api/status`)
- **Projekt-Logo** auf Login-Bildschirm und in der Topbar
- **HTTPS-Zertifikat-Download** via `GET /cert.pem` + Chrome-Importanleitung auf Login-Seite
- **Hilfe-Modal:** Audio-Only & Live-Vorschau-Sektionen ergänzt

### 🐛 Bugfixes
- `FROM`-Zeile im Dockerfile: `--platform` entfernt (Warnung `RedundantTargetPlatform`)
- E2E-Test-Profilname korrigiert: `"FHD"` → `"normal_hd"`

---

## 🐳 v2.2.0 - Docker & Ansible Build-Infrastruktur

**Release Date:** 13. März 2026

### ✨ Features

#### Ansible Build-Host Rolle (Gentoo)
- Neue Rolle `ansible/roles/build-host/` richtet Build-Rechner ein
- Installiert Docker CE, QEMU (aarch64 User-Space), docker-buildx
- Persistente `binfmt_misc`-Registrierung

#### `--setup-host` Befehl
- `./ansible/build_and_deploy.sh --setup-host` richtet Gentoo Build-Rechner ein
- Vollständig lokal, kein Pi-Zugriff nötig

---

## 🔒 v2.1.2 - Sichere Konfiguration & Datenschutz

**Release Date:** 11. März 2026

### 🔐 Features
- `config.py` und `.env` in `.gitignore` → keine persönlichen Daten im Repo
- Template-Dateien `config.example.py` und `.env.example` als Vorlage
- Flexible SSH-Konfiguration: Prio `.env` → Fallback-Defaults
- Dynamische Pfadkonstruktion: `/home/{SSH_USER}/..` statt hardcoded

---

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

### v2.3.0+ (Zukünftig)
- Erweiterte Web-UI-Features
- Multi-Pi Clustering
- Cloud Integration
- Machine Learning Model Updates

---

## 📞 Feedback & Contributions

- **Bug Reports:** [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- **Feature Requests:** [Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions)
- **Beiträge:** Pull Requests willkommen!

---

**Zuletzt aktualisiert:** April 2026 für v2.2.6 Release
