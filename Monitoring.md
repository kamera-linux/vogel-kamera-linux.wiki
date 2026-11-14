# 📈 Monitoring

Verläufe über Tage und Wochen: Akkustand, Temperaturen, Erkennungen, freier Speicher.
Prometheus sammelt die Messwerte des Daemons, Grafana zeigt das Dashboard „Vogel-Kamera“.
Neu in v2.5.0, optional.

```mermaid
flowchart LR
    D["pi-daemon\n/metrics"] -->|"alle 30 s\nHTTPS + Token"| P["Prometheus"]
    P --> G["Grafana\nDashboard „Vogel-Kamera“"]
    B["💻 Browser"] -->|"Knopf 📈 Monitoring"| G
```

---

## 🚀 Einrichten – direkt auf dem Pi

Zwei Zeilen in `ansible/.env`:

```bash
PI_MONITORING=true
PI_GRAFANA_ADMIN_PASSWORD=MindestensAchtZeichen
```

Dann ausrollen:

```bash
./ansible/build_and_deploy.sh --update
```

Mehr ist nicht nötig. Token, Container, Firewall und Dashboard richtet Ansible ein.

**Öffnen:** Knopf **📈 Monitoring** in der Kopfzeile der Web-GUI, oder direkt
`http://<pi-host>:3000` – Benutzer `admin`, Passwort aus `ansible/.env`.

| | |
|---|---|
| Internet | beim ersten Mal nötig: der Pi lädt zwei Images von Docker Hub |
| Arbeitsspeicher | etwa 350 MB |
| Aufbewahrung | 90 Tage oder 1 GB |
| Akkubetrieb | Ist der Pi aus, gibt es für diese Zeit eine Lücke im Verlauf |

---

## 📊 Das Dashboard

![Grafana-Dashboard „Vogel-Kamera“](https://raw.githubusercontent.com/kamera-linux/vogel-kamera-linux/main/assets/Grafana-Dashboard.png)

| Bereich | Inhalt |
|---------|--------|
| **Übersicht** | Kamera online · Erkennung aktiv · Akku · Aufnahmen heute · freier Speicher · Kamera-Hardware |
| **Strom** | Akkuverlauf · Lade- und Abgabeleistung · geschätzte Restlaufzeit · Verbrauch im Tagesmittel |
| **Erkennungen** | ausgelöste Aufnahmen der letzten Stunde · Tagesverlauf · Zustandsleiste · Rückstau bei Konvertierung/Übertragung |
| **Temperatur & Last** | CPU, NPU, Powerbank · CPU-Auslastung · Arbeitsspeicher · NPU-Drosselung |
| **Speicher & Netz** | freier Speicher mit Prognose · Datenrate |
| **System-Updates** *(ab v2.5.1)* | verfügbare, Sicherheits- und gesperrte Updates · Neustart nötig · Boot-Prüfung · Kernel · letzter Update-Lauf |

Oben rechts lässt sich der Zeitraum wählen – für Akku und Aufnahmen pro Tag lohnen sich 7 oder
30 Tage.

### System-Updates *(ab v2.5.1)*

![Grafana: Zeile System-Updates](https://raw.githubusercontent.com/kamera-linux/vogel-kamera-linux/main/assets/Grafana-System-Updates.png)

Der Pi installiert Updates **beim Systemstart**, bevor Docker startet (höchstens alle 6 Stunden,
ohne Netz wird übersprungen). Danach prüft er Paketsystem, Kernel, Hailo und Kamera – erst dann
startet Docker. Docker und Hailo sind gesperrt (`apt-mark hold`) und werden nur von Hand
aktualisiert, sie erscheinen unter „Gesperrt (hold)“.

| Kachel | Bedeutung |
|---|---|
| Neustart nötig = Ja | Ein Update wird erst nach einem Neustart aktiv – normalerweise startet der Pi direkt neu |
| Boot-Prüfung = Fehler | Docker ist nicht gestartet; Grund: `journalctl -t boot-health-check` |
| Paketlisten aktualisiert, Status-Alter orange | Die Update-Automatik hängt: `journalctl -t boot-update` |

Notausgänge auf dem Pi: `sudo touch /etc/vogelkamera/skip-boot-update` (kein Update beim
nächsten Start) bzw. `/etc/vogelkamera/skip-boot-check` (Docker ohne Prüfung starten).

---

## 🖥️ Alternative: auf einem anderen Rechner

Sinnvoll, wenn ohnehin ein Server läuft: Die Verläufe bleiben sichtbar, auch wenn der Pi aus ist.
Dafür gibt es im Repository das Verzeichnis `monitoring/` mit einer fertigen
`docker-compose.yml`. Anleitung:
[monitoring/README.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/monitoring/README.md)

---

## 🆘 Probleme

| Problem | Ursache / Lösung |
|---------|------------------|
| „Website nicht erreichbar“ direkt nach dem Deployment | Grafana startet noch – nach etwa einer halben Minute erneut versuchen |
| Knopf „Monitoring“ fehlt | `PI_MONITORING=true` nicht gesetzt oder noch nicht mit `--update` ausgerollt |
| Deployment bricht ab: Grafana-Passwort fehlt | `PI_GRAFANA_ADMIN_PASSWORD` in `ansible/.env` setzen (mindestens 8 Zeichen) |
| Grafana-Seite lädt nicht | Auf dem Pi: `sudo docker ps` – laufen `vogelkamera-grafana` und `vogelkamera-prometheus`? |
| Dashboard zeigt „No data“ | Auf dem Pi: `curl -s http://127.0.0.1:9090/api/v1/targets` – dort steht der Fehler der Abfrage |
| Kachel „Kamera“ zeigt Offline | pi-daemon läuft nicht oder antwortet nicht: [[Troubleshooting]] |
| Abschalten | `PI_MONITORING` entfernen, `--update`, dann auf dem Pi `cd /opt/pi-monitoring && sudo docker compose down` |

Weiter: [[Powerbank]] · [[Configuration]] · [[Security]]
