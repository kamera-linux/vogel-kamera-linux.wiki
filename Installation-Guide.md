# 🛠️ Installation Guide v2.2.6

Komplette Anleitung zur Installation von vogel-kamera-linux v2.2.6 (Docker-Container + Web-GUI) auf dem Raspberry Pi via Ansible.

> ℹ️ **v2.2.x Architektur:**  
> `pi_daemon_secure.py` läuft als **Docker-Container auf dem Pi**.  
> Der Build erfolgt auf einem lokalen Rechner (Gentoo/Linux) mit Docker buildx und wird via SSH + Ansible auf den Pi übertragen.

---

## 📋 Anforderungen

### Raspberry Pi
- **Raspberry Pi 5** (empfohlen, 4GB+ RAM)
- **Raspberry Pi OS Bookworm** 64-bit oder Trixie
- **Docker CE** installiert (`curl -fsSL https://get.docker.com | sh`)
- **SSH aktiviert** – SSH-Key vom Build-Rechner hinterlegt
- **256GB SSD** via USB3 (für Videos)
- **Kamera** (IMX708 oder andere Libcamera-kompatible Kamera)
- **Hailo-8 KI-HAT** (optional, für NPU-Detection)

### Build-Rechner (Gentoo Linux)
- **Ansible** installiert (`emerge ansible` oder `pip install ansible`)
- **Docker CE** installiert
- **Docker buildx** mit QEMU aarch64 (für Cross-Compilation)
- **SSH-Zugang** zum Pi (Key-basiert)

### Build-Rechner (anderes Linux)
```bash
# Ansible
pip install ansible

# Docker CE – Distribution-spezifisch
# Ubuntu/Debian: apt install docker.io
# Gentoo: emerge docker
```

---

## 🚀 Schnell-Setup (5 Schritte)

```mermaid
flowchart LR
    S1["1️⃣ Repo klonen\ngit clone ..."] --> S2["2️⃣ Ansible vars.yml\nkonfigurieren"]
    S2 --> S3["3️⃣ Build-Rechner\neinrichten\n--setup-host"]
    S3 --> S4["4️⃣ Image bauen\n& deployen\n--build"]
    S4 --> S5["5️⃣ Web-GUI öffnen\nhttps://pi:8443 🎉"]
```

### Schritt 1: Repository klonen

```bash
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux
```

### Schritt 2: Ansible-Konfiguration anlegen

```bash
# Inventory aus Beispiel erstellen
cp ansible/inventory/hosts.example ansible/inventory/hosts

# Variablen konfigurieren
nano ansible/group_vars/all/vars.yml
```

Wichtige Variablen in `vars.yml`:
```yaml
pi_host: 192.168.1.100          # Pi-IP oder Hostname
pi_user: <your-username>         # SSH-Benutzer auf dem Pi
pi_ssh_key: ~/.ssh/id_rsa_pi     # Lokaler SSH-Private-Key
```

### Schritt 3: Build-Rechner einrichten (einmalig, Gentoo)

```bash
bash ansible/build_and_deploy.sh --setup-host
```

Richtet Docker CE, QEMU (aarch64 User-Space) und docker-buildx ein.

### Schritt 4: Image bauen und deployen

```bash
bash ansible/build_and_deploy.sh --build
```

Dieser Befehl:
1. Baut das Docker-Image für aarch64 via buildx
2. Überträgt das Image per SSH auf den Pi
3. Startet den Container als `pi-daemon` (Port 8443)

### Schritt 5: Web-GUI öffnen

```
https://<pi-ip>:8443
```

---

## 🔒 SSL-Zertifikat importieren

Der Container generiert beim ersten Start ein selbst-signiertes Zertifikat. Um die Browser-Warnung permanent zu entfernen:

### Chrome / Chromium

1. `https://<pi-hostname>:8443/cert.pem` aufrufen
2. Datei `cert.pem` herunterladen
3. Chrome öffnen: `chrome://settings/certificates` (oder `Einstellungen → Erweitert → Zertifikate verwalten`)
4. Reiter **„Vertrauenswürdige Stammzertifizierungsstellen"** → **„Importieren"**
5. `cert.pem` auswählen → bestätigen

### Firefox

1. `https://<pi-hostname>:8443` aufrufen
2. „Fortfahren" → „Ausnahme hinzufügen" → dauerhaft

---

## 🔄 Updates deployen

### Vollständiger Rebuild (nach Dockerfile-Änderungen)

```bash
bash ansible/build_and_deploy.sh --build
```

### Update (nur Konfigurationsdateien, kein Image-Rebuild)

```bash
bash ansible/build_and_deploy.sh --update
```

### Hotpatch (schnellste Option – Dateien direkt in Container)

```bash
python3 ansible/build_and_deploy.py --hotpatch
```

Kopiert geänderte `pi_daemon_secure.py` und `web/index.html` direkt in den laufenden Container und startet ihn neu – ohne Docker-Build.

---

## 🐳 Docker-Container manuell verwalten

SSH zum Pi, dann:

```bash
# Container-Status prüfen
docker ps | grep pi-daemon

# Logs ansehen
docker logs pi-daemon -f

# Container neu starten
docker restart pi-daemon

# Container stoppen
docker stop pi-daemon

# Container starten
docker start pi-daemon
```

---

## 🔍 Installation überprüfen

```bash
# Auf dem Pi: Container läuft?
docker ps | grep pi-daemon

# Web-Interface erreichbar?
curl -k https://localhost:8443/api/status
```

Erwartete Antwort:
```json
{"status": "idle", "version": "2.2.6", "detection_running": false, ...}
```

---

## 🔐 Sicherheitshinweise

- `.env` und `config.py` sind in `.gitignore` – **nicht im Repository** gespeichert
- Erstelle `.env` aus `.env.example`: `cp .env.example .env` und befülle mit deinen Werten
- Setze korrekte Datei-Berechtigungen: `chmod 600 .env`
- Der Container lauscht nur auf dem lokalen Interface (nicht öffentlich zugänglich)

---

## 🆘 Häufige Probleme bei der Installation

### `docker buildx build` schlägt fehl (QEMU)
```bash
# QEMU binfmt_misc prüfen
cat /proc/sys/fs/binfmt_misc/qemu-aarch64
# → sollte "enabled" enthalten

# Nochmal registrieren
sudo systemctl restart binfmt-support  # Debian/Ubuntu
# oder bei Gentoo:
sudo /etc/local.d/qemu-binfmt.start
```

### SSH-Verbindung zum Pi schlägt fehl
```bash
# Testen
ssh -i ~/.ssh/id_rsa_pi <your-username>@<pi-host> echo OK

# SSH-Key auf Pi hinterlegen (falls noch nicht)
ssh-copy-id -i ~/.ssh/id_rsa_pi.pub <your-username>@<pi-host>
```

### Container startet nicht (Port 8443 belegt)
```bash
# Auf dem Pi
sudo lsof -i :8443
# Alten Prozess beenden
docker rm -f pi-daemon
```

---

## 📖 Weitere Dokumentation

- **[[Configuration]]** - Alle Konfigurationsoptionen
- **[[Usage-Examples]]** - Erste Schritte mit dem Web-Dashboard
- **[[Troubleshooting]]** - Erweiterte Fehlersuche

---

**Made with ❤️ for Bird Lovers** 🐦  
Version: 2.2.6 | Docker + Ansible Deployment
