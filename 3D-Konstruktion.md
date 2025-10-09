# 🔧 3D-Konstruktion

Vollständige CAD-Dateien und Konstruktionsunterlagen für die Hardware-Komponenten der Vogel-Kamera-Linux.

## 📋 Übersicht

Die 3D-Konstruktions-Dateien ermöglichen es der Community, professionelle Hardware-Komponenten selbst zu drucken und anzupassen. Alle Dateien sind im universellen STEP-Format verfügbar und mit gängigen CAD-Programmen kompatibel.

## 🏗️ Verfügbare Konstruktionen

### Version 2025-09-28 (Aktuell)

#### 🏠 Vogelhaus mit Kamera + Raspberry Pi
- **Datei:** `Vogelhaus mit Kamera + Raspi.stp` (30,7 MB)
- **Typ:** All-in-One Komplettlösung
- **Features:**
  - Integriertes Vogelhaus mit Kamera-System
  - Eingebautes Raspberry Pi Gehäuse
  - Vollständiger Wetterschutz für Elektronik
  - Optimiert für Dauerbetrieb im Außenbereich

#### 📷 Vogelhaus mit Kamera
- **Datei:** `Vogelhaus mit Kamera.stp` (4,3 MB) 
- **Typ:** Modulare Kamera-Lösung
- **Features:**
  - Vogelhaus mit Kamera-Integration
  - Externe Raspberry Pi Platzierung möglich
  - Kompakte Bauweise
  - Flexiblere Installation

## 📐 3D-Druck Spezifikationen

### Empfohlene Materialien

#### PETG (Outdoor-Einsatz) ⭐ Empfohlen
- **Vorteile:** UV-beständig, chemikalienresistent, stark
- **Düsentemperatur:** 235-245°C
- **Betttemperatur:** 80-90°C
- **Druckgeschwindigkeit:** 40-60 mm/s
- **Infill:** 25-30%

#### ABS (Professionell)
- **Vorteile:** Sehr witterungsbeständig, robust
- **Düsentemperatur:** 240-260°C
- **Betttemperatur:** 90-110°C
- **Druckgeschwindigkeit:** 40-60 mm/s
- **Infill:** 30-40%

#### PLA+ (Prototyping/Indoor)
- **Vorteile:** Einfach zu drucken, kostengünstig
- **Düsentemperatur:** 210-220°C
- **Betttemperatur:** 60°C
- **Druckgeschwindigkeit:** 50-80 mm/s
- **Infill:** 20-25%

### Druck-Parameter

| Parameter | PETG (Empfohlen) | ABS (Profi) | PLA+ (Test) |
|-----------|------------------|-------------|-------------|
| **Schichthöhe** | 0,2-0,3 mm | 0,2-0,25 mm | 0,15-0,3 mm |
| **Wandstärke** | 1,2-1,6 mm | 1,2-2,0 mm | 0,8-1,2 mm |
| **Support** | Ja (Überhänge >45°) | Ja (Überhänge >35°) | Ja (Überhänge >50°) |
| **Bett-Haftung** | Wichtig | Kritisch | Standard |
| **Lüfter** | 30-50% | 0-20% | 50-100% |

## 🛠️ CAD-Software Kompatibilität

### Getestete Programme
- **FreeCAD** ✅ (Open Source, kostenlos)
- **Fusion 360** ✅ (Hobby-Lizenz verfügbar)
- **SolidWorks** ✅ (Professionell)
- **Inventor** ✅ (Autodesk)
- **OnShape** ✅ (Browser-basiert)
- **Blender** ✅ (mit STEP-Import-Addon)

### Import-Hinweise
- **Dateigröße:** Große Dateien benötigen ausreichend RAM (8GB+ empfohlen)
- **Ladezeit:** 2-5 Minuten bei großen Konstruktionen normal
- **Vereinfachung:** Bei Performance-Problemen niedrigere Detailstufe verwenden

## 📦 Download & Installation

### 1. Repository klonen
```bash
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux/3d-konstruktion/2025-09-28/stp-dateien/
```

### 2. CAD-Programm öffnen
- Wählen Sie Ihr bevorzugtes CAD-Programm
- Importieren Sie die gewünschte `.stp` Datei
- Warten Sie auf vollständigen Import

### 3. Anpassungen vornehmen
- Prüfen Sie Abmessungen für Ihren 3D-Drucker
- Passen Sie bei Bedarf Befestigungspunkte an
- Exportieren Sie als STL für Ihren Slicer

## 🔧 Montage-Anweisungen

### Benötigte Hardware
- **Schrauben:** M3 x 12mm (Edelstahl empfohlen)
- **Muttern:** M3 (selbstsichernd)
- **Dichtungen:** O-Ringe für Kamera-Durchführung
- **Kabel:** Flexible Verbindung Kamera ↔ Raspberry Pi

### Montage-Schritte
1. **3D-Teile drucken** (siehe Druck-Parameter oben)
2. **Nachbearbeitung:** Support-Material entfernen, ggf. nachschleifen
3. **Hardware einsetzen:** Raspberry Pi und Kamera in vorgesehene Aussparungen
4. **Verkabelung:** Kamera-Ribbon-Kabel durch Durchführung
5. **Dichtung:** O-Ringe für Wetterschutz einsetzen
6. **Montage:** Gehäuse mit Edelstahl-Schrauben verschließen

## 🌧️ Wetterschutz & Wartung

### Konstruktions-Features
- **Überdachung:** Integrierter Regenschutz für Kamera-Linse
- **Drainage:** Ablauföffnungen für Kondenswasser
- **Belüftung:** Luftzirkulation verhindert Beschlag
- **Material:** UV-beständige Kunststoffe (PETG/ABS)

### Wartung
- **Reinigung:** Monatlich mit feuchtem Tuch
- **Inspektion:** Vierteljährlich Schrauben und Dichtungen prüfen
- **Software:** Regelmäßige Updates der Vogel-Kamera-Software

## 🔄 Versionierung & Updates

### Aktuelle Version: 2025-09-28
- Initiale Veröffentlichung
- Zwei Konstruktionsvarianten verfügbar
- Vollständige Dokumentation

### Zukünftige Versionen
Neue Konstruktions-Updates werden in separaten Ordnern mit Datums-Schema organisiert:
- `YYYY-MM-DD/` für neue Hardware-Versionen
- Rückwärtskompatibilität zu bestehenden Komponenten
- Detaillierte Changelog für jede Version

## 💡 Community & Support

### Beitrag leisten
- **Fork** des Repositories für eigene Anpassungen
- **Pull Requests** mit Konstruktions-Verbesserungen willkommen
- **Issues** für Hardware-spezifische Probleme

### Support-Kanäle
- 🐛 **[GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)** für Konstruktions-Probleme
- 💬 **[GitHub Discussions](https://github.com/kamera-linux/vogel-kamera-linux/discussions)** für Hardware-Diskussionen
- 📺 **[YouTube-Kanal](https://www.youtube.com/@vogel-kamera-linux)** für Video-Anleitungen

### Lizenz
Die 3D-Konstruktions-Dateien stehen unter der MIT-Lizenz und können frei verwendet, modifiziert und weiterverbreitet werden.

---

**📁 Direkter Download:** [3D-Konstruktions-Dateien auf GitHub](https://github.com/kamera-linux/vogel-kamera-linux/tree/main/3d-konstruktion)