# 🔧 Hardware Setup

Verwendete Hardware und Vorbereitung des Raspberry Pi.

---

## 🔩 Referenzsystem

> Ausgelesen vom laufenden System `raspberrypi-5-ai-had`, Stand 7. November 2026.

| Bereich | Komponente |
|---------|-----------|
| **Board** | Raspberry Pi 5 Model B Rev 1.1, 8 GB RAM (4 GB reichen) |
| **KI** | Raspberry Pi AI HAT+ mit **Hailo-8** (26 TOPS) · HailoRT 4.23.0 · TAPPAS Core 5.1.0 · `hailo-all` 5.1.1 |
| **Kamera** | Raspberry Pi Camera Module 3 **Wide** (Sony IMX708, 4608×2592, Autofokus per VCM) |
| **Audio** | USB-Soundkarte/Mikrofon (TI PCM2902) |
| **Speicher** | microSD 512 GB · 2 GB zram-Swap |
| **Strom** | **Anker Prime Power Bank (27K, 250W)** · 27.650 mAh · Bluetooth → [[Powerbank]] |
| **System** | Raspberry Pi OS Trixie (Debian 13) · Kernel 6.18 · rpicam-apps 1.14 · Docker 29 |

> ⚠️ Für Bookworm (Debian 12) gibt es nur noch den
> [`bookworm-legacy`-Branch (v1.2.x)](https://github.com/kamera-linux/vogel-kamera-linux/tree/bookworm-legacy).

**Ohne Hailo-8** läuft das System, aber ohne automatische Erkennung (CPU-YOLO ist im Container
deaktiviert). **Ohne Mikrofon** entstehen Videos ohne Ton. **Andere Powerbanks** funktionieren,
nur ohne Akku-Anzeige.

---

## 🏗️ Architektur

```mermaid
flowchart TD
    Browser["🌐 Browser"] -->|"HTTPS :8443"| D
    subgraph Pi["🍓 Raspberry Pi 5"]
        subgraph C["🐳 Container pi-daemon"]
            D["pi-daemon\nFlask · JWT · TOTP"]
            M["Detection-Skript\nunified-camera-monitor-hailo.py"]
        end
        D -->|startet| M
        M -->|rpicam-hello| H["Hailo-8 NPU\nYOLOv8"]
        D -->|rpicam-vid| K["📷 IMX708 + 🎙️ Mikrofon"]
        D -->|"D-Bus"| BT["Bluetooth → 🔋 Powerbank"]
    end
    D -->|"rsync/SSH"| NAS["💾 Sync-Ziele"]
    D -->|"HTTPS"| G["📱 Gotify"]
```

Der Container nutzt die Kamera-Programme und Hailo-Bibliotheken des Pi selbst (Bind-Mounts) –
deshalb muss diese Software **auf dem Pi** installiert sein.

---

## 🛠️ Pi vorbereiten

### 1. Betriebssystem
[Raspberry Pi Imager](https://www.raspberrypi.com/software/) → **Raspberry Pi OS (64-bit)** (Trixie).
Im Imager einstellen: Hostname, Benutzer, WLAN, **SSH mit öffentlichem Schlüssel**.

### 2. Kamera
```bash
rpicam-hello --list-cameras
# 0 : imx708_wide [4608x2592 10-bit] …
rpicam-hello -t 5000          # 5 s Testbild (mit Monitor)
```
Wird keine Kamera gefunden: Flachbandkabel prüfen (Kontakte richtig herum), in
`/boot/firmware/config.txt` sollte `camera_auto_detect=1` stehen.

### 3. Hailo-8
```bash
sudo apt update && sudo apt install hailo-all
sudo reboot
hailortcli fw-control identify     # zeigt Board, Firmware-Version
```

### 4. Mikrofon
```bash
arecord -l                                   # USB-Gerät gelistet?
arecord -D plughw:0,0 -f S16_LE -r 48000 -d 5 /tmp/test.wav && aplay /tmp/test.wav
```
Video-Aufnahmen nutzen das Gerät `plughw:0,0` – das USB-Mikrofon muss Karte 0 sein.

### 5. Bluetooth (für die Powerbank)
```bash
bluetoothctl show | grep Powered    # Powered: yes
```

### 6. Weiter mit der Installation
Docker, Firewall, Zertifikat und Härtung richtet Ansible ein: **[[Installation-Guide]]**.

---

## 📷 Kamera-Hinweise

- **Fokus** wird manuell gesetzt (`lens_position` in Dioptrien, 1 / Entfernung in m):
  3.0 ≈ 33 cm, 2.0 ≈ 50 cm, 1.0 ≈ 1 m.
- Das Vorschaubild in der Web-GUI ist um 180° gedreht – passend zur Einbaulage im Vogelhaus.
- Unterstützte Aufnahmeformate: [[Recording-Modes]].

---

## 🔋 Stromversorgung

Der Pi 5 braucht bis zu 27 W (5 V / 5 A über USB-C PD). Im Betrieb mit Kamera und Hailo-8 liegt
die Last meist bei 5–10 W. Eine Anker Prime 27K (≈ 100 Wh) hält damit rund 10–20 Stunden.

Mit der Anker Prime zeigt die Web-GUI den Akkustand, und der Pi fährt bei 5 % selbst herunter:
[[Powerbank]].

---

## 🏠 Gehäuse & Montage

- 3D-Modelle (STEP): [`3d-konstruktion/`](https://github.com/kamera-linux/vogel-kamera-linux/tree/main/3d-konstruktion) – Vogelhaus mit Kamera und Pi
- Material für draußen: PETG oder ASA
- Abstand Kamera – Futterstelle 20–50 cm, Fokus passend einstellen
- Hailo-8 wird warm → Belüftung vorsehen (NPU-Temperatur steht in der Web-GUI)
- Kabel mit Kabelverschraubungen (IP65) einführen

---

## ✅ Checkliste

- [ ] Pi bootet Trixie 64-bit, SSH mit Schlüssel funktioniert
- [ ] `rpicam-hello --list-cameras` zeigt die Kamera
- [ ] `hailortcli fw-control identify` zeigt den Hailo-8
- [ ] `arecord -l` zeigt das USB-Mikrofon
- [ ] Bluetooth an (optional, für die Powerbank)
- [ ] genug freier Speicher für Videos (`df -h`)
