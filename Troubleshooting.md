# 🔧 Troubleshooting

Erste Anlaufstelle sind fast immer die **Container-Logs** auf dem Pi:

```bash
ssh <user>@<pi-host>
docker logs pi-daemon --tail 100
```

```mermaid
flowchart TD
    S([Problem]) --> Q1{Web-GUI erreichbar?}
    Q1 -->|nein| A1["docker ps --filter name=pi-daemon"]
    A1 --> Q2{Container läuft?}
    Q2 -->|nein| F1["sudo systemctl restart pi-daemon\ndocker logs pi-daemon"]
    Q2 -->|ja| F2["curl -k https://localhost:8443/api/health\nauf dem Pi"]
    Q1 -->|ja| Q3{Login klappt?}
    Q3 -->|nein| F3["Uhrzeit Pi/Handy prüfen\n5 Versuche/Minute"]
    Q3 -->|ja| Q4{Was geht nicht?}
    Q4 -->|Aufnahme| F4["Detection-Modus aus?\nLogs: rpicam"]
    Q4 -->|Detection| F5["hailortcli fw-control identify"]
    Q4 -->|Powerbank| F6["[[Powerbank]] → Probleme"]
```

---

## 🌐 Web-GUI & Login

| Problem | Ursache / Lösung |
|---------|------------------|
| Browser warnt „Verbindung nicht sicher“ | Selbst signiertes Zertifikat – bestätigen oder `/cert.pem` importieren ([[Installation-Guide]]) |
| `ERR_CONNECTION_REFUSED` | Container läuft nicht: `sudo systemctl restart pi-daemon`, dann `docker logs pi-daemon` |
| „Ungültige Anmeldedaten“ trotz richtigem Passwort | TOTP-Code abgelaufen oder Uhrzeit falsch: `timedatectl` auf dem Pi, Uhrzeit am Handy prüfen |
| „Zu viele Anfragen“ | Mehr als 5 Login-Versuche pro Minute – eine Minute warten |
| Nach einiger Zeit wieder Login-Seite | Login ist 8 h gültig und gilt nur für den Tab (`pi_token_expiry_h`) |
| Gelber Hinweis „Keine Verbindung zur Kamera“ | Pi aus, WLAN weg oder Container gestoppt. Die Seite verbindet sich von selbst wieder. Ab v2.5.1 holt der WLAN-Watchdog das WLAN selbst zurück (`journalctl -t wlan-watchdog`) |
| Seite sieht nach Update kaputt aus | Tab mit Strg+F5 neu laden (alte `app.js`/`app.css` im Browser) |
| ▶ Abspielen zeigt „Wiedergabe nicht möglich“ | Datei mit ⬇ herunterladen und lokal abspielen; bitte als [Issue](https://github.com/kamera-linux/vogel-kamera-linux/issues) melden (Browser, Profil) |
| Version oben passt nicht zum Update | Tab neu laden; sonst `curl -k https://<pi-host>:8443/api/health` – zeigt die laufende Version |

---

## 🎬 Aufnahmen

| Problem | Ursache / Lösung |
|---------|------------------|
| „Aufnehmen“ ausgegraut, lila Hinweis | Detection-Modus läuft – manuelle Aufnahmen sind dann gesperrt |
| `409 Recording läuft bereits` | Vorherige Aufnahme hängt: **Kill**-Schaltfläche, sonst `sudo systemctl restart pi-daemon` |
| Kamera-Fehler / roter Hinweis „Hardware“ | Sensor hängt (IMX708). Der Daemon versucht einen Reset; hilft das nicht: Pi neu starten |
| Video ohne Ton | Normal-Profile nehmen über `plughw:0,0` auf – USB-Mikrofon muss Karte 0 sein (`arecord -l`). Zeitlupe hat nie Ton |
| Zeitlupe-Datei fehlt in der Liste | Konvertierung läuft noch; Anzeige „ausstehend“ beachten oder **🔄 Konvertieren** |
| Speicher voll | „Freier Speicher“ im Dashboard; alte Aufnahmen löschen oder übertragen. Automatisch: `pi_min_free_gb` in `vars.yml` ([[Configuration]]) |
| Normale Aufnahmen sind seit v2.5.0 größer oder kleiner | Die Profil-Bitrate wird jetzt angewendet (8 / 12 / 25 Mbit/s) |

Logs filtern: `docker logs pi-daemon 2>&1 | grep -i -E "rpicam|aufnahme|fehler"`

---

## 🔬 Detection

| Problem | Ursache / Lösung |
|---------|------------------|
| Hailo bleibt „Inaktiv“ | `hailortcli fw-control identify` auf dem Pi. Fehler → `sudo apt install --reinstall hailo-all`, Neustart |
| Keine Aufnahmen trotz Vögeln | Kachel „Objekt erkannt“ ansehen: steht dort „sieht gerade: … – unter der Schwelle“, die Confidence senken. Steht nichts dort, erkennt die Kamera das Ziel nicht – falsches Ziel gewählt, Fokus unscharf, zu dunkel |
| „Objekt erkannt“ zeigt „–“ nach einem Update | bis v2.4.2 ging die Anzeige bei jedem Neustart verloren; ab v2.5.0 bleibt sie stehen |
| Ständig Aufnahmen ohne Vogel | Confidence erhöhen (0.55–0.65) |
| Kein Live-Bild | Die Vorschau ist ausgeblendet, weil Hailo die Kamera belegt. Kurze Aufnahme machen und abspielen |
| Erkennungsziel nach Neustart wieder „Vogel“ | Fehler bis v2.4.1 – aktualisieren und das Ziel einmal neu wählen |

NPU-Temperatur und Throttle-Level stehen im Dashboard (Gruppe „NPU“). Bei Throttling:
Belüftung verbessern.

---

## 📤 Übertragung (Sync-Ziele)

| Problem | Ursache / Lösung |
|---------|------------------|
| „Ungültiger Host/Benutzer/Pfad“ beim Speichern | Seit v2.4.1 werden Eingaben geprüft: keine Leerzeichen, keine Sonderzeichen außer `/ . _ ~ + @ , = -`, nicht mit `-` beginnen |
| Test: `Permission denied` | Öffentlicher Schlüssel fehlt auf dem Ziel in `~/.ssh/authorized_keys` |
| Test: `Host key verification failed` / `REMOTE HOST IDENTIFICATION HAS CHANGED` | Ziel wurde neu installiert → Zeile in `/etc/pi-daemon/known_hosts` auf dem Pi löschen: `sudo ssh-keygen -R <host> -f /etc/pi-daemon/known_hosts` |
| Altes Ziel wird übersprungen | Log: `Sync-Ziel … übersprungen` – Eingaben im Ziel korrigieren und speichern |

---

## 🔋 Powerbank

Siehe [[Powerbank]] → Probleme.

---

## 🔧 Deployment

| Problem | Ursache / Lösung |
|---------|------------------|
| Build: `exec format error` | QEMU für arm64 fehlt: `cat /proc/sys/fs/binfmt_misc/qemu-aarch64`; Gentoo: `--setup-host` |
| `Permission denied (publickey)` | Seit v2.4.1 nur noch SSH mit Schlüssel. `PI_SSH_KEY` in `ansible/.env` prüfen |
| SSH-Passwort-Login wird gebraucht | `pi_ssh_hardening: false` in `vars.yml`, `/etc/ssh/sshd_config.d/10-vogel-kamera.conf` auf dem Pi löschen, `sudo systemctl reload ssh` |
| `Decryption failed` (Vault) | Vault-Passwort in `~/.pi-daemon-vault-pass` falsch |
| Neue Einstellung kommt nicht an | Immer mit `--update` ausrollen; `--hotpatch` überträgt nur Code |
| `ansible-playbook: Defekter Interpreter` | venv zeigt auf altes Python – venv löschen und neu anlegen ([[Installation-Guide]]) |

---

## 🏥 Health-Monitoring

Ein systemd-Timer prüft den Container alle 30 s.

```bash
systemctl status pi-daemon-health-check.timer
journalctl -u pi-daemon-health-check.service -n 20
tail -f /var/log/pi-daemon/health_*.log
```

Container „unhealthy“: `docker logs pi-daemon --tail 100`, dann `sudo systemctl restart pi-daemon`.
Mit Gotify ([GOTIFY_SETUP.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/GOTIFY_SETUP.md))
kommt eine Push-Nachricht aufs Handy.

---

## 📞 Weiter kommst du nicht?

[Issue anlegen](https://github.com/kamera-linux/vogel-kamera-linux/issues) mit Version
(`/api/health`), betroffener Funktion, Log-Ausschnitt und Schritten zum Nachstellen.
