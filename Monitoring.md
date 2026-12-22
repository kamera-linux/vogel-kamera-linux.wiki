# 📈 Monitoring

Verläufe über Tage und Wochen: Akkustand, Stromversorgung, WLAN, Temperaturen, Erkennungen, freier Speicher.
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
| **Strom** | Akkuverlauf · Lade- und Abgabeleistung · geschätzte Restlaufzeit · Verbrauch im Tagesmittel · *ab v2.6.0:* Versorgungsspannung des Pi · Unterspannung · Leistung je Anschluss · Neustarts |
| **Erkennungen** | ausgelöste Aufnahmen der letzten Stunde · Tagesverlauf · Zustandsleiste · Rückstau bei Konvertierung/Übertragung · *ab v2.6.0:* Aktivität nach Uhrzeit · Confidence und Anzahl der Auslösungen |
| **Temperatur & Last** | CPU, NPU, Powerbank · CPU-Auslastung · Arbeitsspeicher · NPU-Drosselung · *ab v2.6.0:* Lüfter · NPU-Takt · letzter Fehler |
| **Speicher, Netz & WLAN** | freier Speicher mit Prognose · Datenrate · *ab v2.6.0:* WLAN-Signal · Watchdog-Eingriffe · WLAN-Ausfälle |
| **System-Updates** *(ab v2.5.1)* | verfügbare, Sicherheits- und gesperrte Updates · Neustart nötig · Boot-Prüfung · Kernel · letzter Update-Lauf |

Oben rechts lässt sich der Zeitraum wählen – für Akku und Aufnahmen pro Tag lohnen sich 7 oder
30 Tage.

### Stromversorgung *(ab v2.6.0)*

Zeigt, ob Kabel, Netzteil oder Powerbank den Pi ausreichend versorgen. Unterspannung kann sich
als WLAN-Abbruch bemerkbar machen, obwohl das WLAN in Ordnung ist.

| Anzeige | 🟢 Grün | 🟠 Orange | 🔴 Rot |
|---|---|---|---|
| Versorgungsspannung Pi | ab 4,8 V | 4,63–4,8 V | unter 4,63 V |
| Unterspannungs-Meldungen 24 h | keine | ab 1 | ab 10 |
| Neustarts (7 Tage) | bis 2 | ab 3 | ab 7 |
| Restlaufzeit (geschätzt) | ab 12 h | 6–12 h | unter 6 h |

- **Bei Unterspannung** zuerst ein kürzeres oder kräftigeres USB-C-Kabel probieren
- **Restlaufzeit:** Die Powerbank meldet nach dem Anstecken eine Weile 100 %, obwohl sie schon
  entlädt. Diese Phase zählt nicht mit

### WLAN *(ab v2.6.0)*

| Anzeige | 🟢 Grün | 🟠 Orange | 🔴 Rot |
|---|---|---|---|
| WLAN-Signal | ab −70 dBm | −80 bis −70 dBm | unter −80 dBm |
| WLAN-Ausfälle 24 h | keine | ab 1 | ab 5 |

**WLAN-Watchdog-Eingriffe** zeigt pro Stunde, wie oft der Router weg war, neu verbunden oder der
WLAN-Treiber neu geladen wurde. Einzelheiten auf dem Pi: `journalctl -t wlan-watchdog`

### Erkennungen *(ab v2.6.0)*

| Anzeige | Wozu |
|---|---|
| Aktivität nach Uhrzeit (7 Tage) | wann die Vögel kommen |
| Confidence der Auslösungen (7 Tage) | Liegen viele Werte knapp über der Schwelle, sind vermutlich Fehlauslösungen dabei – dann die Schwelle erhöhen |
| Auslösungen 24 h / 7 Tage, Schwelle, Letzte Confidence | Kennzahlen |

Vogelarten unterscheidet die Erkennung nicht. Die Anzeigen zu Erkennungen und Watchdog füllen
sich erst ab dem Update auf v2.6.0.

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
