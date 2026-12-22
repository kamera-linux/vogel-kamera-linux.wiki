# 🐦 Vogel-Kamera-Linux

> 🌐 **Projektseite mit Bildern und Videos:** [kamera-linux.de/vogel-kamera-linux](https://kamera-linux.de/vogel-kamera-linux/)

Willkommen im Wiki von **vogel-kamera-linux** – Vogelbeobachtung mit Raspberry Pi 5,
Hailo-8-KI-Beschleuniger und einer Web-Oberfläche im Browser.

## 📊 Projekt-Status

| | |
|---|---|
| **Aktuelle Version** | [v2.6.0](https://github.com/kamera-linux/vogel-kamera-linux/releases/tag/v2.6.0) 🔌 Strom- & WLAN-Monitoring (16. November 2026) |
| **Plattform** | Raspberry Pi 5 · Raspberry Pi OS Trixie (Debian 13) · Docker |
| **KI** | YOLOv8 auf Hailo-8 NPU (25 fps, < 5 % CPU) |
| **Bedienung** | Web-GUI über HTTPS, Login mit Passwort + TOTP (2FA) |
| **Deployment** | Ein Befehl von deinem Rechner aus (Ansible) |
| **Lizenz** | MIT |

## ✨ Neu in v2.6

### v2.6.0 – Strom- & WLAN-Monitoring
- **Stromversorgung im Dashboard:** Spannung am Pi, Unterspannung und Neustarts – zeigt sofort,
  wenn Kabel oder Powerbank nicht reichen
- **WLAN:** Signalstärke, Ausfälle und Eingriffe des Watchdogs als Verlauf
- **Wann kommen die Vögel?** Aktivität nach Uhrzeit und Confidence der Auslösungen (7 Tage)
- **Restlaufzeit der Powerbank realistischer** und in Stunden – Details: **[[Monitoring]]**

## ✨ Neu in v2.5

### v2.5.1 – WLAN-Watchdog & Auto-Updates
- **WLAN kommt nach einem Abbruch selbst wieder:** der Watchdog verbindet neu, lädt notfalls den
  WLAN-Treiber neu und startet nach 30 Minuten ohne Netz den Pi neu
- **Automatische Updates beim Systemstart**, bevor Docker startet – mit Boot-Prüfung
  (Kernel, Hailo, Kamera). Docker und Hailo bleiben gesperrt
- **Grafana:** neue Zeile „System-Updates“ – Details: **[[Monitoring]]**
- Fixes: hängende Bluetooth-Verbindung zur Powerbank, Knöpfe der Aufnahmeliste

### v2.5.0 – Web-GUI, Player & Monitoring
- **Erkennung läuft nach einer Aufnahme sofort weiter** – Konvertierung und Übertragung
  laufen im Hintergrund und blockieren die Kamera nicht mehr
- **Aufnahmen im Browser abspielen**, Steuerung steht oben, Bedienung auch auf dem Handy
- **Dauer 10 s bis 10 min** (vorher mindestens 1 Minute)
- **Verläufe in Grafana:** Akku, Temperaturen, Erkennungen, Speicher – Details: **[[Monitoring]]**
- Fixes: Profil-Bitrate bei normalen Aufnahmen, halbe Zeitlupen-Videos, Log-Rotation

## Frühere Versionen

### v2.4.2 – Erkennungsziele & Online-Hilfe
- Erkennungsziel Hund, Katze oder „alle vier“ bleibt nach einem Neustart erhalten
- Online-Hilfe in der Web-GUI auf aktuellem Stand

### v2.4.1 – Security-Audit
- Alle Funde aus dem [Security-Audit](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/SECURITY-AUDIT-2026-11.md) behoben
- Sync-Ziele werden geprüft, Host-Key-Prüfung bei der Video-Übertragung
- SSH auf den Pi nur noch mit Schlüssel, Dateirechte korrigiert, feste Paketversionen
- Details: **[[Security]]**

### v2.4.0 – Powerbank-Überwachung
- Akkustand, Leistung und Temperatur einer **Anker Prime Power Bank (27K, 250W)** per Bluetooth
- Gotify-Warnung bei 10 %, sauberes Herunterfahren bei 5 %
- Details: **[[Powerbank]]**

![Powerbank im Webinterface](https://raw.githubusercontent.com/kamera-linux/vogel-kamera-linux/main/assets/WebGUI-Powerbank.png)

## 🖥️ Funktionen im Überblick

![Web-GUI: Status, Erkennung und Aufnahme](https://raw.githubusercontent.com/kamera-linux/vogel-kamera-linux/main/assets/WebGUI-Status.png)

| Funktion | Beschreibung |
|----------|--------------|
| **Detection-Modus** | Hailo-8 erkennt Vogel, Mensch, Hund, Katze oder alle vier – und startet automatisch eine Aufnahme |
| **Manuelle Aufnahme** | 10 Sekunden bis 10 Minuten, fünf Profile von 1080p bis 4K und zwei Zeitlupen |
| **Audio-Aufnahme** | Vogelgesang ohne Video, 48 kHz WAV |
| **Kamera-Einstellungen** | Fokus, Belichtung, Weißabgleich, Helligkeit, Kontrast, Sättigung, Schärfe, Verstärkung – dauerhaft gespeichert |
| **Aufnahmen** | Liste, im Browser abspielen, Download, Löschen, H.264 → MP4 |
| **Sync-Ziele** | Videos per rsync/SSH an bis zu 20 Rechner übertragen |
| **Status** | CPU, RAM, Speicher, Temperaturen, NPU, Netzwerk, Powerbank |
| **Alerts** | Gotify-Push bei Ausfall oder niedrigem Akku |
| **Monitoring** | Verläufe in Grafana, optional direkt auf dem Pi ([[Monitoring]]) |

## 🚀 Schnellstart

```bash
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux
cp ansible/.env.example ansible/.env && nano ansible/.env   # Pi-Adresse, Benutzer, SSH-Key
./ansible/build_and_deploy.sh --install                     # Erstinstallation
# Browser: https://<pi-host>:8443/
```

Ausführlich: **[[Installation-Guide]]**

## 📖 Dokumentation

| Thema | Seite |
|-------|-------|
| Einrichtung | [[Installation-Guide]] · [[Hardware-Setup]] · [[Configuration]] |
| Bedienung | [[Usage-Examples]] · [[Recording-Modes]] · [[Powerbank]] · [[Monitoring]] |
| Technik | [[Command-Reference]] · [[Security]] |
| Hilfe | [[Troubleshooting]] · [[Known-Issues]] · [[Changelog]] |

## 📞 Support

- **Fragen:** [Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions)
- **Fehler melden:** [Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- **Sicherheitslücken:** bitte vertraulich, siehe [[Security]]
