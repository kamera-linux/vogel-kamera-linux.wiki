# ⚠️ Known Issues

Bekannte Einschränkungen von vogel-kamera-linux (Stand v2.5.0) und kürzlich behobene Fehler.

---

## 🟡 Einschränkungen

| Thema | Verhalten | Grund / Umgehung |
|-------|-----------|------------------|
| **Erkennung pausiert während der Aufnahme** | solange `rpicam-vid` aufnimmt, wird nichts erkannt | Kamera und Erkennung teilen sich den Sensor. Kürzere Dauer wählen, wenn viele Vögel kurz hintereinander kommen |
| **Live-Vorschau** | in der Web-GUI ausgeblendet | Hailo belegt die Kamera exklusiv. Zum Ausrichten eine kurze Aufnahme machen und abspielen |
| **CPU-YOLO** | im Engine-Menü ausgegraut | Benötigte Bibliotheken sind nicht im Container. Hailo-8 verwenden |
| **Vogelarten** | nur „Vogel“, keine Arten | Das YOLOv8-Modell kennt nur COCO-Klassen. Arten-Erkennung: [vogel-model-trainer](https://github.com/kamera-linux/vogel-model-trainer) |
| **Zeitlupe ohne Ton** | Zeitlupen-MP4s haben keine Tonspur | Ton passt bei verlangsamter Wiedergabe nicht |
| **Aufnahmedauer** | 10 s bis 10 Minuten in der Web-GUI; per API 3–600 s (Video), bis 60 Minuten (Audio) | Grenzwerte im Daemon |
| **Abspielen im Browser** | sehr große 4K-Dateien ruckeln auf schwachen Geräten | Der Browser spielt das Original ohne Umrechnung. Herunterladen und lokal abspielen |
| **Monitoring bei Akkubetrieb** | Lücke im Verlauf, solange der Pi aus ist | Prometheus läuft auf dem Pi. Für lückenlose Verläufe auf einem anderen Rechner betreiben ([[Monitoring]]) |
| **Mikrofon** | fest `plughw:0,0` | USB-Mikrofon muss Karte 0 sein |
| **Powerbank** | nur Anker Prime 27K/250W | Andere Modelle haben ein anderes oder kein Bluetooth-Protokoll |
| **Powerbank & Anker-App** | App kann sich kurz nicht verbinden | Der Pi verbindet sich alle 60 s für wenige Sekunden |
| **Zertifikat** | Browser-Warnung | Selbst signiert – einmal importieren ([[Installation-Guide]]) |
| **Sync-Ziel neu installiert** | Übertragung schlägt fehl | Host-Key hat sich geändert – Zeile in `/etc/pi-daemon/known_hosts` löschen ([[Troubleshooting]]) |
| **Firewall** | UFW-Regel für 8443 ist nicht die eigentliche Schranke | Docker trägt veröffentlichte Ports selbst ein. Port nicht ins Internet freigeben, Fernzugriff per VPN ([[Security]]) |

---

## 🔵 Eigenheiten

- **„Aufnahmen heute“** zählt nach Änderungszeit der Datei – eine Aufnahme kurz vor Mitternacht
  kann dem nächsten Tag zugerechnet werden.
- Die API-Namen der Zeitlupen-Profile (`slowmo_720p`, `slowmo_1080p`) passen nicht zu den
  tatsächlichen Auflösungen – historisch, aus Kompatibilitätsgründen beibehalten.

---

## ✅ Kürzlich behoben

| Version | Fehler |
|---------|--------|
| v2.5.0 | Erkennung blieb nach jeder Aufnahme blind, bis die Übertragung fertig war |
| v2.5.0 | Profil-Bitrate galt nur für Zeitlupe, nicht für normale Aufnahmen |
| v2.5.0 | Auto-Convert konnte eine laufende Zeitlupen-Aufnahme konvertieren und das halbe Video übertragen |
| v2.5.0 | Dauer-Regler zeigte „1 min“, obwohl 15 s gespeichert waren |
| v2.5.0 | Logdateien im Arbeitsspeicher wuchsen unbegrenzt |
| v2.4.2 | Erkennungsziel Hund/Katze/alle vier wurde nach Neustart auf „Vogel“ zurückgesetzt |
| v2.4.2 | Online-Hilfe nannte veraltete Zeitlupen-Profile |
| v2.4.1 | Sync-Ziele: Befehlsausführung über präparierte Eingaben möglich (mit Login) |
| v2.4.1 | Keine Host-Key-Prüfung bei Video-Übertragung |
| v2.4.1 | Konfigurationsverzeichnis für alle beschreibbar, TLS-Schlüssel für alle lesbar |
| v2.4.0 | `--update` übernahm neue Umgebungsvariablen nicht (nur bei Erstinstallation) |
| v2.3.9 | Login-Token stand in URLs (Download, Vorschau) |
| v2.3.7 | Container wurde bei Lastspitzen „unhealthy“ (Health-Check-Timeout zu kurz) |

Alle Änderungen: [[Changelog]]

---

## 🆘 Fehler gefunden?

[Issue anlegen](https://github.com/kamera-linux/vogel-kamera-linux/issues) – bei
Sicherheitslücken bitte vertraulich melden, siehe [[Security]].
