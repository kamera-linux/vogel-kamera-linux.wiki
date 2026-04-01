# 🔧 Hardware Setup v2.2.6

Übersicht der verwendeten Hardware und Einrichtungsanleitung für das Vogel-Kamera-System.

---

## 🔩 Hardware-Stückliste (Referenzsystem)

> *Ausgelesen vom laufenden System `raspberrypi-5-ai-had`, Stand März 2026.*

### 🖥️ Einplatinencomputer

| Komponente | Details |
|---|---|
| **Board** | Raspberry Pi 5 Model B Rev 1.1 |
| **SoC** | Broadcom BCM2712 (Cortex-A76, 4 Kerne, 1,8 GHz) |
| **RAM** | 8 GB LPDDR4X *(empfohlen)* · alternativ: 4 GB |
| **Netzwerk** | WLAN (Broadcom brcmfmac, 2.4/5 GHz) · Gigabit Ethernet (RP1 PCIe) |

### 🤖 KI-Beschleuniger (AI HAT+)

| Komponente | Details |
|---|---|
| **KI-HAT** | Raspberry Pi AI HAT+ |
| **NPU** | Hailo-8 AI Processor (PCIe Rev 01, **26 TOPS**) |
| **HailoRT** | 4.23.0 (Laufzeitbibliothek + PCIe-Treiber) |
| **TAPPAS Core** | 5.1.0 |
| **Metapaket** | `hailo-all` 5.1.1 |
| **Post-Processing** | `rpicam-apps-hailo-postprocess` 1.11.1-1 |

> 💡 Der Hailo-8 übernimmt die YOLOv8-Inferenz bei < 5 % CPU-Last. Ohne KI-HAT ist nur `cpu_yolo` (höhere CPU-Last) verfügbar.

### 📷 Kamera

| Komponente | Details |
|---|---|
| **Sensor** | Sony IMX708 Wide |
| **Modul** | Raspberry Pi Camera Module 3 (Wide) |
| **Schnittstelle** | CSI-2 (integrierter Anschluss am Pi 5) |
| **Autofokus** | DW9807 VCM (Voice Coil Motor) – manuell über Web-GUI steuerbar |
| **Max. Auflösung** | 4608 × 2592 (ca. 12 MP) |
| **Video-Modi** | 4K @ 25 fps · 1080p @ 30 fps · 1080p Zeitlupe 60 fps |

### 💾 Speicher

| Komponente | Details |
|---|---|
| **SSD** | 256 GB MicroSD (oder USB3-SSD empfohlen für Dauerbetrieb) |
| **SWAP** | zram0 2 GB (komprimierter RAM-Swap, kein Swap-File nötig) |

### 🎙️ Audio

| Komponente | Details |
|---|---|
| **USB-Soundkarte** | Texas Instruments PCM2902 Audio Codec (USB) |
| **Einsatz** | Parallele Audio-Aufnahme (WAV) während Video-Aufnahme |

### 🔋 Stromversorgung

| Komponente | Details |
|---|---|
| **Powerbank** | Anker 737 Power Bank (PowerCore 26K) · 25.600 mAh |
| **Ausgang** | 140 W USB-C PD (kompatibel mit Pi 5 Anforderung 27 W) |
| **Laufzeit** | ~8–12 h (ohne Nachladen, je nach Last) |

### 💿 Betriebssystem

| Komponente | Details |
|---|---|
| **OS** | Debian GNU/Linux 13 (Trixie) |
| **Kernel** | 6.12.x+rpt-rpi-2712 (Raspberry Pi optimiert) |
| **Docker** | CE – `pi-daemon` Container (Port 8443) |

> ⚠️ **Bookworm (Debian 12):** Für Bookworm-Systeme den [`bookworm-legacy`-Branch (v1.2.x)](https://github.com/kamera-linux/vogel-kamera-linux/tree/bookworm-legacy) verwenden.

---

## 🏗️ System-Architektur

```mermaid
flowchart TD
    Browser["🌐 Browser"] -->|"HTTPS Port 8443"| Docker["🐳 Docker-Container"]
    Docker --> Daemon["pi_daemon_secure.py\nFlask · JWT · TOTP 2FA"]
    Daemon -->|"startet/stoppt"| Detection["unified-camera-monitor-hailo.py"]
    Daemon -->|"startet"| Vid["rpicam-vid\nAufnahmen"]
    Detection -->|"subprocess"| Hailo["rpicam-hello\n+ Hailo-8 NPU\nYOLOv8 HEF"]
```

---

## 🛠️ Raspberry Pi Einrichtung (Trixie)

### 1. Betriebssystem installieren

[Raspberry Pi Imager](https://www.raspberrypi.com/software/) → **Raspberry Pi OS (64-bit, Debian Trixie)** auswählen.

Während der Installation aktivieren:
- SSH mit Public-Key
- WLAN/Netzwerk konfigurieren
- Hostname setzen

### 2. Docker CE installieren

```bash
# Auf dem Pi
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

### 3. Hailo-8 KI-HAT einrichten

```bash
# Hailo-Software-Stack installieren
sudo apt install hailo-all

# Überprüfen
hailortcli fw-control identify
# → Sollte "Hailo-8" und Firmware-Version ausgeben

# Kernel-Modul prüfen
lsmod | grep hailo
# → hailo_pci  ...
```

### 4. Kamera testen

```bash
# Kamera erkannt?
libcamera-hello --list-cameras
# → Sollte "imx708" oder ähnlich anzeigen

# Kurzer Test
libcamera-hello -t 5000
```

### 5. SSH-Key vom Build-Rechner hinterlegen

```bash
# Auf dem Build-Rechner
ssh-copy-id -i ~/.ssh/id_rsa_pi.pub <your-username>@<pi-host>

# Test
ssh -i ~/.ssh/id_rsa_pi <your-username>@<pi-host> echo OK
```

---

## 📷 Kamera-Konfiguration

### Autofokus (IMX708)

Der IMX708 unterstützt motorisierten Autofokus (VCM). Das System steuert ihn manuell über `lens_position`:

```mermaid
xychart-beta
    title "lens_position → Fokus-Entfernung"
    x-axis ["0.5", "1.0", "2.0", "3.0 (Standard)", "5.0", "10.0"]
    y-axis "Entfernung (cm)" 0 --> 210
    bar [200, 100, 50, 33, 20, 10]
```

Einstellung im Web-Dashboard: **Fokus-Slider** (0.5–10.0).

### Kamera-Auflösungen (rpicam-vid)

| Profil | Auflösung | FPS | Codec |
|--------|-----------|-----|-------|
| `normal_hd` | 1920×1080 | 30 | libav/MP4 |
| `slowmo` | 1536×864 | 60 | H.264 |
| `4k` | 4096×2160 | 25 | H.264 |

### `/boot/firmware/config.txt` (relevante Einträge)

```ini
camera_auto_detect=1
dtoverlay=imx708           # Camera Module 3
# Hailo-8 wird automatisch über hailo_pci erkannt
```

---

## 🎙️ Audio-Setup

### USB-Soundkarte prüfen

```bash
arecord -l
# → Sollte "PCM2902" oder ähnlich auflisten

# Test-Aufnahme (5 Sekunden)
arecord -D hw:1,0 -f cd -d 5 /tmp/test.wav && aplay /tmp/test.wav
```

### ALSA-Standardgerät setzen (falls nötig)

```bash
sudo nano /etc/asound.conf
```
```
pcm.!default {
    type hw
    card 1
    device 0
}
ctl.!default {
    type hw
    card 1
}
```

---

## 🌐 Netzwerk

### SSH-Konfiguration (Build-Rechner)

`~/.ssh/config`:
```
Host vogel-pi
    HostName <pi-hostname>
    User <your-username>
    Port 22
    IdentityFile ~/.ssh/id_rsa_pi
    ServerAliveInterval 30
    ServerAliveCountMax 5
```

### Feste IP-Adresse (empfohlen für Dauerbetrieb)

Im Router DHCP-Reservation für die Pi-MAC-Adresse einrichten, oder auf dem Pi:

```bash
# /etc/dhcpcd.conf
interface eth0
static ip_address=192.168.1.100/24
static routers=192.168.1.1
```

---

## 🏠 Gehäuse & Montage

### 3D-gedruckte Lösung ⭐

- **Vogelhaus mit Kamera + Raspi** – All-in-One Komplettlösung
- **CAD-Dateien:** [`3d-konstruktion/`](https://github.com/kamera-linux/vogel-kamera-linux/tree/main/3d-konstruktion)
- **Material:** PETG oder ASA für Außeneinsatz empfohlen
- **Drucker:** Standard FDM (0.4 mm Düse)

### Aufstellungs-Tipps

- Abstand zum Futterhaus: 20–50 cm (Fokus entsprechend einstellen)
- Kamera-Winkel: leicht nach unten geneigt
- Hailo-NPU erzeugt Wärme → ausreichend Belüftung im Gehäuse
- Kabel wasserdicht einführen (IP65-Kabeldurchführungen)

---

## ✅ Hardware-Checkliste

- [ ] Pi 5 bootet korrekt (Trixie)
- [ ] SSH vom Build-Rechner funktioniert (Key-basiert)
- [ ] Docker CE installiert und läuft
- [ ] Hailo-8 erkannt (`hailortcli fw-control identify`)
- [ ] Kamera erkannt (`libcamera-hello --list-cameras`)
- [ ] USB-Mikrofon erkannt (`arecord -l`)
- [ ] Netzwerk-Verbindung stabil (WLAN oder Ethernet)
- [ ] 256 GB Speicher gemountet und beschreibbar

---

## 🔍 Diagnose

```bash
# CPU-Temperatur
vcgencmd measure_temp

# Gesamtsystem
cat /proc/cpuinfo | grep Model
free -h
df -h

# Hailo-8 Status
hailortcli fw-control identify

# Docker-Status
docker ps
docker logs pi-daemon --tail 30
```

---

**📖 Weiter mit:** [[Installation-Guide]] – Docker & Ansible Deployment
