# 🛠️ Installation Guide

Einrichtung von vogel-kamera-linux v2.4 auf einem Raspberry Pi 5. Alles wird von deinem Rechner
(„Build-Rechner“) aus erledigt: Er baut das Docker-Image für den Pi, überträgt es per SSH und
richtet den Pi per Ansible ein.

```mermaid
flowchart LR
    PC["💻 Build-Rechner\nDocker buildx + Ansible"] -->|"SSH: Image + Konfiguration"| Pi
    subgraph Pi["🍓 Raspberry Pi 5"]
        C["🐳 Container pi-daemon\nWeb-GUI · Kamera · Hailo-8"]
    end
    B["🌐 Browser"] -->|"HTTPS :8443"| C
```

---

## 📋 Voraussetzungen

### Raspberry Pi
- Raspberry Pi 5 (4 GB+, empfohlen 8 GB) mit **Raspberry Pi OS Trixie 64-bit**
- Kamera (getestet: Camera Module 3 Wide, IMX708), optional Hailo-8 AI HAT+ und USB-Mikrofon
- SSH aktiviert, dein öffentlicher SSH-Schlüssel ist hinterlegt
- Hailo- und Kamera-Software auf dem Pi installiert – siehe [[Hardware-Setup]]

Docker, Firewall, Zertifikat und Härtung richtet Ansible selbst ein.

### Build-Rechner (Linux)
- Docker CE mit **buildx** und QEMU für arm64 (Gentoo: `--setup-host` erledigt das)
- Python 3 mit Ansible in einem venv:
  ```bash
  python3 -m venv ansible-venv-local --copies
  ansible-venv-local/bin/pip install ansible python-dotenv pyotp bcrypt
  ```
  Das Deploy-Skript findet `ansible-venv-local/`, `.venv/` oder `~/ansible-venv/` automatisch.

---

## 🚀 Einrichtung in 6 Schritten

### 1. Repository klonen

```bash
git clone https://github.com/kamera-linux/vogel-kamera-linux.git
cd vogel-kamera-linux
```

### 2. Persönliche Einstellungen: `ansible/.env`

```bash
cp ansible/.env.example ansible/.env
nano ansible/.env
```

```bash
PI_HOST=raspberrypi.local          # Hostname oder IP des Pi
PI_USER=pi                         # SSH-Benutzer auf dem Pi
PI_SSH_KEY=~/.ssh/id_ed25519_pi    # privater SSH-Schlüssel für den Pi
VAULT_PASS_FILE=~/.pi-daemon-vault-pass
# PI_POWERBANK_MAC=00:7F:1D:xx:xx:xx   # optional, siehe [[Powerbank]]
# PI_MONITORING=true                    # optional: Grafana auf dem Pi, siehe [[Monitoring]]
# PI_GRAFANA_ADMIN_PASSWORD=...         # nötig, wenn PI_MONITORING=true
```

`ansible/.env` wird nicht ins Git eingecheckt. Alle Variablen: [[Configuration]].

SSH-Schlüssel noch nicht auf dem Pi?

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_pi
ssh-copy-id -i ~/.ssh/id_ed25519_pi.pub pi@raspberrypi.local
ssh -i ~/.ssh/id_ed25519_pi pi@raspberrypi.local echo OK
```

> ⚠️ Ab v2.4.1 schaltet die Installation den **SSH-Login mit Passwort ab**. Prüfe vorher, dass
> der Login mit Schlüssel funktioniert.

### 3. Secrets im Ansible-Vault

Der Login der Web-GUI braucht drei Secrets. Sie liegen verschlüsselt in
`ansible/group_vars/all/vault.yml`. Die Datei im Repository gehört dem Projekt-Autor – lege
deine eigene an:

```bash
# Vault-Passwort festlegen (merken!)
echo 'MeinVaultPasswort' > ~/.pi-daemon-vault-pass && chmod 600 ~/.pi-daemon-vault-pass

# Werte erzeugen
P=ansible-venv-local/bin/python
$P -c "import secrets; print('JWT:', secrets.token_urlsafe(48))"
$P -c "import pyotp; print('TOTP:', pyotp.random_base32())"
$P -c "import bcrypt, getpass; print('HASH:', bcrypt.hashpw(getpass.getpass('Passwort: ').encode(), bcrypt.gensalt()).decode())"
```

```bash
rm ansible/group_vars/all/vault.yml
ansible-venv-local/bin/ansible-vault create ansible/group_vars/all/vault.yml \
  --vault-password-file ~/.pi-daemon-vault-pass
```

Inhalt:

```yaml
vault_pi_daemon_jwt_secret:    "<JWT-Wert>"
vault_pi_daemon_totp_secret:   "<TOTP-Wert>"
vault_pi_daemon_password_hash: "<HASH-Wert, beginnt mit $2b$12$>"
```

Den **TOTP-Wert** in deiner Authenticator-App (z. B. Aegis, 2FAS, Google Authenticator) als
neuen Eintrag „manuell eingeben“ – Typ zeitbasiert, 6 Ziffern, 30 Sekunden.

### 4. Build-Rechner einrichten (einmalig)

```bash
./ansible/build_and_deploy.sh --setup-host     # Gentoo: Docker, QEMU, buildx
bash ansible/setup-sudo-nopasswd.sh            # optional: Docker-Neustart ohne sudo-Passwort
```

Auf anderen Distributionen Docker, buildx und QEMU (`qemu-user-static`/`binfmt`) über den
Paketmanager installieren.

### 5. Erstinstallation

```bash
./ansible/build_and_deploy.sh --install
```

Das Skript
1. baut das Image `vogel-pi:latest` für arm64,
2. überträgt es per SSH auf den Pi,
3. installiert Docker, erzeugt das TLS-Zertifikat, richtet die Firewall (UFW) ein,
4. härtet den Pi (Dateirechte, SSH nur mit Schlüssel – Rolle `hardening`),
5. startet den Container `pi-daemon` als systemd-Dienst,
6. richtet das Health-Monitoring ein (Prüfung alle 30 s).

### 6. Web-GUI öffnen

```
https://<pi-host>:8443/
```

Anmelden mit deinem Passwort und dem 6-stelligen Code aus der Authenticator-App.

---

## 🔒 Zertifikat im Browser

Das Zertifikat ist selbst signiert (10 Jahre gültig). Beim ersten Aufruf warnt der Browser.

- **Schnell:** Warnung bestätigen („Erweitert“ → „Weiter zu …“).
- **Dauerhaft (Chrome/Chromium):** `https://<pi-host>:8443/cert.pem` herunterladen →
  `chrome://settings/certificates` → **Zertifizierungsstellen** → Importieren.
- **Firefox:** Einstellungen → Datenschutz & Sicherheit → Zertifikate anzeigen →
  **Zertifizierungsstellen** → Importieren.

---

## 🔄 Updates

| Befehl | Was passiert | Wann |
|--------|--------------|------|
| `./ansible/build_and_deploy.sh --update` | Image neu bauen, übertragen, Konfiguration und Härtung aktualisieren, Container neu starten | **Standard** nach jedem `git pull` |
| `./ansible/build_and_deploy.sh --update --no-cache` | wie oben, Image komplett ohne Cache bauen | bei seltsamen Build-Problemen |
| `./ansible/build_and_deploy.sh --hotpatch` | nur `pi_daemon_secure.py`, `pi_daemon/` und `web/` in den laufenden Container kopieren | kleine Code-Änderungen, ohne neue Pakete |
| `./ansible/build_and_deploy.sh --build` | nur Image bauen, **nicht** ausrollen | Build testen |
| `./ansible/build_and_deploy.sh --update --e2e` | Update + Volltest (Login, 10-s-Aufnahme) | nach größeren Änderungen |

Für `--e2e` in `ansible/.env` zusätzlich `E2E_PASSWORD` und `E2E_TOTP_SECRET` setzen.

---

## 🔍 Installation prüfen

```bash
# Auf dem Pi
docker ps --filter name=pi-daemon          # Status "healthy"?
docker logs pi-daemon --tail 30

# Von überall (ohne Login)
curl -k https://<pi-host>:8443/api/health
# {"status":"ok","version":"2.5.0",...}
```

`/api/status` braucht ein Login-Token – siehe [[Command-Reference]].

---

## 🆘 Probleme bei der Installation

| Problem | Lösung |
|---------|--------|
| Build bricht mit `exec format error` ab | QEMU fehlt: `cat /proc/sys/fs/binfmt_misc/qemu-aarch64` muss `enabled` zeigen; Gentoo: `--setup-host` |
| `Permission denied (publickey)` | `PI_SSH_KEY` in `ansible/.env` prüfen, `ssh-copy-id` wiederholen |
| Vault-Fehler `Decryption failed` | falsches Vault-Passwort in `~/.pi-daemon-vault-pass` |
| Container startet nicht | `docker logs pi-daemon` – meist fehlen Secrets (`Fehlende Pflicht-Umgebungsvariablen`) |
| Login schlägt fehl | Uhrzeit auf Pi und Handy prüfen (TOTP braucht ±30 s), max. 5 Versuche pro Minute |

Mehr: [[Troubleshooting]]
