# ⚠️ Known Issues

Bekannte Einschränkungen von vogel-kamera-linux (Stand v2.4.x) und kürzlich behobene Fehler.

---

## 🟡 Einschränkungen

| Thema | Verhalten | Grund / Umgehung |
|-------|-----------|------------------|
| **Live-Vorschau während Detection** | kein Bild („Hailo-NPU Detection läuft“) | Hailo belegt die Kamera exklusiv. Detection stoppen → Vorschau ist sofort da |
| **CPU-YOLO** | im Engine-Menü ausgegraut | Benötigte Bibliotheken sind nicht im Container. Hailo-8 verwenden |
| **Vogelarten** | nur „Vogel“, keine Arten | Das YOLOv8-Modell kennt nur COCO-Klassen. Arten-Erkennung: [vogel-model-trainer](https://github.com/kamera-linux/vogel-model-trainer) |
| **Zeitlupe ohne Ton** | Zeitlupen-MP4s haben keine Tonspur | Ton passt bei verlangsamter Wiedergabe nicht |
| **Aufnahmedauer** | max. 10 Minuten (Video), 60 Minuten (Audio per API) | Grenzwerte im Daemon |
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
- **Online-Hilfe** in der Web-GUI nennt bei den Zeitlupen-Profilen noch ältere Auflösungen;
  maßgeblich ist die Profil-Auswahl bzw. [[Recording-Modes]].
- Die API-Namen der Zeitlupen-Profile (`slowmo_720p`, `slowmo_1080p`) passen nicht zu den
  tatsächlichen Auflösungen – historisch, aus Kompatibilitätsgründen beibehalten.

---

## ✅ Kürzlich behoben

| Version | Fehler |
|---------|--------|
| nach v2.4.1 | Erkennungsziel Hund/Katze/alle vier wurde nach Neustart auf „Vogel“ zurückgesetzt (kommt mit der nächsten Version) |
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
