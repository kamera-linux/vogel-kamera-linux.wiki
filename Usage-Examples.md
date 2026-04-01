# 🎥 Usage Examples v2.2.6

Praktische Anwendungsbeispiele für vogel-kamera-linux v2.2.6 – Web-Dashboard unter `https://<pi-hostname>:8443`.

---

## 🚀 Erster Start

### 1. Web-Dashboard öffnen

```
https://<pi-hostname>:8443
```

Beim ersten Besuch: HTTPS-Zertifikat herunterladen und importieren (Direktlink auf der Login-Seite).

### 2. Einloggen

Standard-Zugangsdaten aus `ansible/group_vars/all/vars.yml`. Nach dem Login ist das Dashboard sichtbar.

---

## 🤖 Scenario: Kontinuierliche Vogelüberwachung (empfohlen)

**Ziel:** Automatische Aufnahme wenn Vogel erkannt wird – ganztägiger Betrieb.

### Schritt 1: Erkennungsziel wählen

Dashboard → Detection-Panel → Radio-Button **🐦 Vogel** auswählen.

### Schritt 2: Kamera einstellen

1. **Fokus-Slider** auf Entfernung zur Futterstelle einstellen (z. B. `3.0` ≈ 33 cm)
2. **EV** auf 0.0 lassen (oder leicht erhöhen bei Gegenlicht)
3. **AWB** auf `Daylight` bei Außenaufnahmen

### Schritt 3: Aufnahme-Profil wählen

Recording-Panel → **`normal_hd`** (1080p/30fps – gutes Qualitäts-/Speicher-Verhältnis)

### Schritt 4: Aufnahmedauer einstellen

Aufnahmedauer-Slider → **30–60 Sekunden** für typische Vogelbesuche

### Schritt 5: Detection starten

Toggle **„Detection"** aktivieren → Status-Kachel „Hailo NPU": **Aktiv**

Das System erkennt jetzt automatisch Vögel und nimmt auf.

---

## 📷 Scenario: Manuelle Aufnahme

**Ziel:** Einmalige Testaufnahme oder gezielte Aufnahme.

1. Sicherstellen dass Detection **deaktiviert** ist
2. Gewünschtes **Profil** wählen (`normal_hd`, `slowmo`, `4k`)
3. **Aufnahmedauer** einstellen
4. Button **„Aufnehmen"** drücken
5. Aufnahme läuft für die eingestellte Dauer

---

## 🔭 Scenario: Fokus optimal einstellen

**Ziel:** Schärfeoptimierung auf die Futterstelle.

1. Detection **deaktivieren**
2. Live-Vorschau beobachten (Snapshot-Polling 250 ms)
3. Fokus-Slider verschieben und Schärfe in der Vorschau beobachten
4. Richtwerte:
   - Futterstelle 30 cm entfernt → `lens_position ≈ 3.0`
   - Futterstelle 50 cm entfernt → `lens_position ≈ 2.0`
   - Futterstelle 1 m entfernt → `lens_position ≈ 1.0`
   - Futterstelle 2 m entfernt → `lens_position ≈ 0.5`
5. Einstellung wird sofort gespeichert (persistent nach Neustart)

---

## ☀️ Scenario: Bildqualität optimieren

### Bei Gegenlicht (Sonne hinter dem Vogel)

```
EV: +0.5 bis +1.0
AWB: Auto
Brightness: +0.1 bis +0.2
```

### Bei bewölktem Himmel / Schatten

```
AWB: Cloudy
EV: +0.3
Saturation: 1.1  (Farben auffrischen)
Sharpness: 1.2
```

### Bei Lowlight / Dämmerung

```
EV: +1.0 bis +2.0
Gain: 3.0–5.0  (digitale Verstärkung / ISO)
Brightness: +0.1
Contrast: 1.2
```

### Für Zeitlupe (slowmo-Profil)

```
Sharpness: 1.3  (Bewegungsunschärfe kompensieren)
Contrast: 1.1
```

---

## 🔬 Scenario: Hailo-NPU vs. CPU-Detection wechseln

1. Dashboard → Detection-Panel → Dropdown **„Detection Engine"**
2. `hailo` wählen (Standard, < 5 % CPU)
3. oder `cpu_yolo` wählen (höhere CPU-Last, Live-Vorschau weiterhin verfügbar)

> **Hinweis:** `cpu_yolo` ist im aktuellen Docker-Image deaktiviert (`picamera2` nicht enthalten).

---

## 🐕 Scenario: Haustier-Überwachung

**Ziel:** Hund oder Katze im Garten erkennen.

1. Detection-Panel → Radio-Button **🐕 Hund** oder **🐈 Katze** wählen
2. Threshold anpassen: **0.4** (etwas lockerer als bei Vögeln)
3. Detection starten

Für mehrere Tiere gleichzeitig: **🐦🧍🐕🐈 Alle 4** wählen.

---

## 📊 Dashboard: Status-Kacheln verstehen

| Kachel | Beschreibung |
|--------|-------------|
| **Hailo NPU** | Aktiv/Inaktiv – zeigt ob Detection-Prozess läuft |
| **Objekt erkannt** | Letzte Erkennung: Klasse + Konfidenz + Uhrzeit |
| **Erkennungsziel** | Aktuell konfiguriertes Ziel mit Icon und Threshold |
| **Aufnahmen heute** | Anzahl MP4-Dateien mit heutigem Datum + Datum daneben |

---

## 🔄 Updates einspielen

### Hotpatch (schnellste Methode – kein Rebuild)
```bash
python3 ansible/build_and_deploy.py --hotpatch
```

### Vollständiges Update
```bash
bash ansible/build_and_deploy.sh --build
```

---

## 🛠️ Troubleshooting aus dem Alltag

### „Kein Bild" in der Live-Vorschau bei aktiver Detection

Das ist normal bei Hailo-NPU Detection! Die NPU monopolisiert die Kamera.

**Lösung:** Detection deaktivieren → Live-Vorschau erscheint wieder.

### Detection startet immer wieder neu / zwei Prozesse

Wurde in **v2.2.6** behoben (Race-Condition-Fix). Update einspielen:
```bash
python3 ansible/build_and_deploy.py --hotpatch
```

### Fokus-Slider springt zurück

Der Slider wird bei jedem Status-Poll überschrieben wenn er nicht aktiv angefasst wird. Das ist korrekt – nur beim Anfassen wird der Wert gesperrt.

---

## 📖 Weitere Dokumentation

- **[[Configuration]]** - Alle Einstellungen im Detail
- **[[Recording-Modes]]** - Aufnahme-Profile & Detection-Modi
- **[[Troubleshooting]]** - Erweiterte Fehlersuche

---

**Made with ❤️ for Bird Lovers** 🐦  
Version: 2.2.6
