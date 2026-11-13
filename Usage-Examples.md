# 🎥 Usage Examples

Typische Abläufe in der Web-GUI unter `https://<pi-host>:8443/`.
Das Dashboard aktualisiert sich alle 5 Sekunden von selbst, solange der Tab sichtbar ist. Ist der
Pi nicht erreichbar, erscheint oben ein gelber Hinweis und die Werte werden abgedunkelt.

---

## 🚀 Erster Start

1. `https://<pi-host>:8443/` öffnen (Zertifikatswarnung: siehe [[Installation-Guide]]).
2. **Passwort** und **6-stelligen Code** aus der Authenticator-App eingeben.
3. Oben neben „Vogel-Kamera“ steht die laufende Version (z. B. `v2.5.0`).

Der Login gilt 8 Stunden und nur für diesen Browser-Tab.

![Web-GUI nach dem Login: Status oben, darunter Erkennung und Aufnahme](https://raw.githubusercontent.com/kamera-linux/vogel-kamera-linux/main/assets/WebGUI-Status.png)

---

## 🐦 Vögel automatisch aufnehmen (Dauerbetrieb)

1. **Kamera ausrichten:** kurze manuelle Aufnahme machen und mit ▶ ansehen.
2. **Fokus** (unter „Bildeinstellungen“) auf die Futterstelle stellen – Richtwerte: 33 cm → 3.0 · 50 cm → 2.0 · 1 m → 1.0.
3. **Erkennungsziel** 🐦 Vogel, **Confidence** 0.45 lassen.
4. **Profil** „Normal HD“, **Dauer** 15–30 Sekunden (oder länger, bis 10 Minuten).
5. **▶ Detection-Modus starten.** Die Kachel „Hailo-8 NPU“ zeigt „Aktiv“.

Ab jetzt nimmt der Pi bei jedem erkannten Vogel auf und startet die Erkennung direkt nach der
Aufnahme von selbst neu – Konvertierung und Übertragung laufen im Hintergrund weiter. „Objekt erkannt“ zeigt Klasse, Sicherheit und Uhrzeit der letzten Erkennung,
„Aufnahmen heute“ die Anzahl des Tages.

> Steht unter „Objekt erkannt“ in Gelb **„sieht gerade: … – unter der Schwelle“**, erkennt die
> Kamera das Ziel, aber nicht sicher genug: Confidence etwas unter den angezeigten Wert senken.
>
> Zu viele Fehlalarme (z. B. durch Blätter)? Confidence auf 0.55–0.65 erhöhen.
> Zu wenige Aufnahmen? Auf 0.35–0.40 senken.

---

## ⏺ Manuell aufnehmen

1. Detection-Modus **stoppen** (sonst ist die Aufnahme gesperrt).
2. Profil und Dauer wählen.
3. **⏺ Aufnahme** – ein Fortschrittsbalken zeigt die Restzeit.
4. Die Datei erscheint unter „Letzte Aufnahmen“ (▶ Abspielen, ⬇ Download, 🗑 Löschen).

![Aufnahme im Browser abspielen – hier ein Rotkehlchen am Futterhaus](https://raw.githubusercontent.com/kamera-linux/vogel-kamera-linux/main/assets/WebGUI-Player.png)

Zeitlupe: Nach der Aufnahme entstehen automatisch vier Versionen mit unterschiedlichem Tempo –
siehe [[Recording-Modes]].

---

## 🎤 Vogelgesang aufnehmen

1. Dauer wählen.
2. **🎤 Audio** – die WAV-Datei (48 kHz) erscheint danach in der Liste.

---

## ☀️ Bild verbessern

| Situation | Einstellungen |
|-----------|---------------|
| Gegenlicht | EV +0.5 bis +1.0 · Helligkeit +0.1 bis +0.2 |
| Bewölkt / Schatten | AWB „Cloudy“ · EV +0.3 · Sättigung 1.1 · Schärfe 1.2 |
| Dämmerung | EV +1.0 · Verstärkung 3–5 · Kontrast 1.2 (mehr Rauschen) |
| Zeitlupe | Schärfe 1.3 · Kontrast 1.1 |

Alle Werte gelten ab der nächsten Aufnahme und bleiben gespeichert.

---

## 🐕 Garten / Haustiere

Erkennungsziel 🐕 Hund, 🐈 Katze, 🧍 Mensch oder „alle vier“ wählen, Confidence etwa 0.40.

---

## 📤 Videos automatisch auf den PC/NAS übertragen

1. **⚙ Einstellungen** → „＋ Ziel hinzufügen“.
2. Host/IP, SSH-Benutzer und Zielpfad eintragen (z. B. `/srv/vogel-videos/`).
3. Privaten SSH-Schlüssel einfügen, dessen öffentlicher Teil auf dem Ziel in
   `~/.ssh/authorized_keys` steht. Tipp: eigenen Schlüssel nur für diesen Zweck anlegen.
4. **Alle speichern** → **🔌 Testen**.
5. Ab jetzt wird jede neue Aufnahme automatisch übertragen. **📤 Übertragen** schickt zusätzlich
   die neuesten MP4s an alle aktiven Ziele.

Beim ersten Kontakt merkt sich der Pi den Host-Key des Ziels. Wird das Ziel neu installiert,
die Zeile in `/etc/pi-daemon/known_hosts` auf dem Pi löschen.

---

## 🔋 Akku im Blick behalten

Mit einer Anker Prime 27K/250W zeigt die Gruppe „Powerbank“ Akkustand, Leistung und Temperatur.
Bei 10 % kommt eine Gotify-Warnung, bei 5 % fährt der Pi sauber herunter. Einrichtung: [[Powerbank]].

---

## 📈 Verläufe ansehen

Mit eingerichtetem Monitoring öffnet der Knopf **📈 Monitoring** oben das Grafana-Dashboard:
Akkuverlauf mit Restlaufzeit, Aufnahmen über den Tag, Temperaturen, freier Speicher.
Einrichtung: [[Monitoring]].

---

## 🔄 Neue Version einspielen

```bash
git pull
./ansible/build_and_deploy.sh --update
```

Danach den Browser-Tab neu laden.

---

## 📊 Status-Kacheln

Oben steht „Kamera & Erkennung“, darunter die Steuerung und die Aufnahmeliste. NPU, System und
Netzwerk liegen im einklappbaren Bereich „System & Hardware“ am Ende der Seite.

| Gruppe | Kacheln |
|--------|---------|
| Kamera & Erkennung | Detection · Modus · Hailo-8 NPU (mit Treiber/FW) · Erkennungsziel · Objekt erkannt · Aufnahmen heute · Recording |
| NPU | Temperatur · Takt · Throttle-Level |
| Powerbank | Akku · Ausgang · Eingang · Temperatur |
| System | CPU · CPU-Temperatur · Load · Uptime · RAM · Container-RAM · freier Speicher · Container-Status |
| Netzwerk | Empfangen · Gesendet |

Weiter: [[Recording-Modes]] · [[Troubleshooting]]
