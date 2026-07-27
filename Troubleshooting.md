# 🔧 Troubleshooting v2.3.7

Lösungen für häufige Probleme mit vogel-kamera-linux v2.3.7 (Docker-Container + Web-GUI + Monitoring).

---

## �️ Diagnose-Schnelleinstieg

```mermaid
flowchart TD
    Start([Problem aufgetreten]) --> Q1{Dashboard\nerreichbar?}

    Q1 -->|Nein| D1["docker ps | grep pi-daemon"]
    D1 --> Q2{Container\nläuft?}
    Q2 -->|Nein| F1["docker start pi-daemon"]
    Q2 -->|Ja| F2["Port 8443 blockiert?\ncurl -k https://pi:8443"]

    Q1 -->|Ja| Q3{Login\nerfolgreich?}
    Q3 -->|Nein| F3["docker logs pi-daemon --tail 50"]

    Q3 -->|Ja| Q4{Aufnahme oder\nDetection Problem?}
    Q4 -->|Aufnahme| F4["Detection deaktivieren\ndann nochmal probieren"]
    Q4 -->|Detection| F5["hailortcli fw-control identify\nHailo-8 erkannt?"]
    F5 -->|Nein| F6["sudo apt reinstall hailo-all\nPi neu starten"]
    F5 -->|Ja| F7["docker restart pi-daemon"]

    F1 & F2 & F3 & F4 & F6 & F7 --> End([Logs prüfen:\ndocker logs pi-daemon -f])
```

---
## 📊 Health-Monitoring (v2.3.7+)

Das automatische Health-Monitoring prüft den Container-Status alle 30 Sekunden und loggt Veränderungen.

### ✅ Monitoring Status prüfen

```bash
ssh roimme@<pi-host>

# Timer Status
sudo systemctl status pi-daemon-health-check.timer

# Letzte Health-Checks anzeigen
sudo journalctl -u pi-daemon-health-check.service -n 20
```

### ❌ Container ist unhealthy markiert

**Diagnose:**
```bash
# Docker Health-Status
docker ps | grep pi-daemon

# Health-Logs in journalctl
sudo journalctl -u pi-daemon-health-check.service -f
```

**Häufige Ursachen in v2.3.6 und älter:**
- Health-Check timeout zu kurz (4s statt 12s)
- Flask-Server nicht erreichbar bei hoher Last

**Lösung:** Update auf v2.3.7+ oder neu deployen:
```bash
./ansible/build_and_deploy.sh --update --no-cache
```

### 📈 Monitoring-Logs auslesen

```bash
# Alle Health-Events der letzten Stunde
sudo journalctl -u pi-daemon-health-check.service --since "1 hour ago"

# Follow-Modus (Live)
sudo journalctl -u pi-daemon-health-check.service -f
```

---
## �🚨 Web-Dashboard / Verbindung

### ❌ Browser zeigt „Verbindung nicht sicher" / HTTPS-Warnung

**Ursache:** Selbst-signiertes SSL-Zertifikat noch nicht im Browser importiert.

**Lösung:**
1. `https://<pi-host>:8443/cert.pem` aufrufen → Datei herunterladen
2. Chrome: `Einstellungen → Sicherheit → Zertifikate → Vertrauenswürdige Stammzertifizierungsstellen → Importieren`
3. `cert.pem` auswählen und bestätigen
4. Browser-Tab neu laden

---

### ❌ Dashboard nicht erreichbar (ERR_CONNECTION_REFUSED)

**Ursache:** Container läuft nicht.

**Diagnose:**
```bash
ssh <your-username>@<pi-host>
docker ps | grep pi-daemon
```

**Lösung:**
```bash
# Container starten
docker start pi-daemon

# Falls Container fehlt: neu deployen
bash ansible/build_and_deploy.sh --update
```

---

### ❌ Dashboard lädt, aber Login schlägt fehl

**Diagnose:** Container-Logs auf Fehler prüfen:
```bash
docker logs pi-daemon --tail 50
```

**Häufige Ursachen:**
- Falsches Passwort (aus `vars.yml`)
- Konfigurationsfehler → Container mit `--build` neu deployen

---

## 🎬 Aufnahme-Probleme

### ❌ Aufnahme startet nicht / Button reagiert nicht

**Mögliche Ursachen:**
1. Detection ist noch aktiv → Detection-Toggle deaktivieren
2. Kamera von anderem Prozess belegt

**Diagnose:**
```bash
ssh <your-username>@<pi-host>
# Kamera-Prozesse prüfen
ps aux | grep rpicam
```

**Lösung:**
```bash
# Laufende rpicam-Prozesse beenden
docker restart pi-daemon
```

---

### ❌ Aufnahme bricht ab mit "rc=1" / Kamera-Fehler

**Ursache (v2.2.6 behoben):** Zwei `rpicam-hello`-Prozesse konkurrierten. Sollte nach Update nicht mehr auftreten.

**Falls nach Update immer noch:**
```bash
docker logs pi-daemon | grep -i "rpicam\|rc=1\|camera"
```

**Lösung:**
```bash
# Container neu starten
docker restart pi-daemon
# oder vollständig neu deployen
bash ansible/build_and_deploy.sh --hotpatch
```

---

### ❌ Aufnahme-Dauer stimmt nicht (immer 15 s)

**Ursache (v2.2.3 behoben):** Aufnahmedauer-Slider speicherte nicht.

**Sicherstellen dass v2.2.3 oder neuer läuft:**
```bash
curl -k https://<pi-host>:8443/api/status | python3 -m json.tool | grep version
```

**Falls veraltet:** Update einspielen:
```bash
bash ansible/build_and_deploy.sh --hotpatch
```

---

## 🔬 Detection-Probleme

### ❌ Detection startet nicht / Hailo NPU bleibt „Inaktiv"

**Diagnose:**
```bash
docker logs pi-daemon | tail -30
```

**Häufige Ursachen:**
1. Hailo-8 KI-HAT nicht erkannt:
   ```bash
   # Auf dem Pi (außerhalb Container):
   hailortcli fw-control identify
   ```
2. Detection-Script-Pfad falsch (→ `ansible/group_vars/all/vars.yml` prüfen: `pi_detection_script`)

---

### ❌ Detection läuft, aber keine Aufnahmen

**Mögliche Ursachen:**
1. Threshold zu hoch (0.8+) → auf 0.4–0.5 senken
2. Erkennungsziel falsch gewählt
3. Kabelverbindung / Kamera-Ausrichtung

**Diagnose:** Dashboard → „Objekt erkannt"-Kachel beobachten.

---

### ❌ Zwei Detection-Prozesse / Kamera-Konflikt

**Ursache:** Race-Condition – sollte in v2.2.6 behoben sein.

**Schnell-Fix:**
```bash
ssh <your-username>@<pi-host>
docker restart pi-daemon
```

---

## 📷 Live-Vorschau

### ❌ „Kein Live-Frame verfügbar" / kein Bild

**Normales Verhalten bei Hailo-Detection:**  
Die Hailo-NPU belegt die Kamera exklusiv. Das ist kein Fehler.

**Lösung:** Detection deaktivieren → Live-Vorschau erscheint.

---

### ❌ Live-Vorschau friert ein

**Diagnose:**
```bash
docker logs pi-daemon | grep snapshot
```

**Lösung:** Container neu starten:
```bash
docker restart pi-daemon
```

---

## 🔧 Ansible / Deployment

### ❌ `--build` schlägt fehl (QEMU / buildx)

```bash
# QEMU binfmt prüfen
cat /proc/sys/fs/binfmt_misc/qemu-aarch64

# Bei Gentoo: QEMU-Registrierung neu starten
sudo /etc/local.d/qemu-binfmt.start
```

---

### ❌ SSH-Verbindung zu Pi schlägt fehl

```bash
# Verbindung testen
ssh -i ~/.ssh/id_rsa_pi -v <your-username>@<pi-host> echo OK

# Key auf Pi hinterlegen
ssh-copy-id -i ~/.ssh/id_rsa_pi.pub <your-username>@<pi-host>
```

---

### ❌ `--hotpatch` schlägt fehl

```bash
# Ansible-Verbindung testen
cd ansible
ansible -i inventory/hosts pi -m ping
```

Wenn Verbindung OK aber Hotpatch fehlschlägt:
```bash
# Vollständiges Update statt Hotpatch
bash build_and_deploy.sh --update
```

---

## 📊 Allgemeine Systemdiagnose

### Container-Logs (wichtigste Anlaufstelle)
```bash
ssh <your-username>@<pi-host>
docker logs pi-daemon -f --tail 100
```

### API-Status prüfen
```bash
curl -k https://<pi-host>:8443/api/status
```

### Pi-Systemressourcen
```bash
ssh <your-username>@<pi-host>
htop
df -h  # Speicherplatz
vcgencmd measure_temp  # Temperatur
```

---

## 📖 Weitere Dokumentation

- **[[Known-Issues]]** - Bekannte Limitierungen
- **[[Installation-Guide]]** - Deployment-Anleitung
- **[[Command-Reference]]** - API-Endpunkte

---

**Made with ❤️ for Bird Lovers** 🐦  
Version: 2.2.6
