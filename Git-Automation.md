# 🔐 Git-Automatisierung

Die Git-Automatisierung ermöglicht sicheres, automatisiertes Management von Git-Operationen mit verschlüsselten SSH-Credentials.

## 🌟 Überblick

### ✨ Features
- **🔑 AES-256-CBC Verschlüsselung** für SSH-Passphrases
- **🚀 Automatischer SSH-Agent** ohne manuelle Eingaben
- **🛡️ Master-Password Schutz** mit PBKDF2 Key-Derivation
- **🧪 Umfassende Test-Suite** für alle Komponenten
- **📚 Vollständige Dokumentation** mit Beispielen

### 🏗️ Architektur
```
git-automation/
├── git_automation.py           # Haupt-Automatisierungsklasse
├── setup_ssh_credentials.py    # Einmalige Einrichtung
├── test_*.py                   # Automatisierte Tests
├── .git_secrets_encrypted.json # AES-verschlüsselte Credentials
└── README.md                   # Detailierte Dokumentation
```

## 🚀 Schnellstart

### 1. Setup
```bash
cd git-automation/

# Virtual Environment erstellen (empfohlen)
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# oder: venv\Scripts\activate  # Windows

pip install -r git_automation_requirements.txt
```

### 2. SSH-Credentials einrichten
```bash
python3 setup_ssh_credentials.py
```

Das Setup führt Sie durch:
- **SSH-Key Auswahl** (automatische Erkennung)
- **SSH-Passphrase** (wird verschlüsselt gespeichert)
- **Git-Konfiguration** (Name, Email)
- **Master-Password** (für AES-Verschlüsselung)

### 3. System testen
```bash
python3 test_full_automation.py
```

## 💻 Verwendung

### Python-Integration
```python
import sys
sys.path.append('git-automation/')
from git_automation import SecureGitAutomation

# Automatisierung initialisieren
automation = SecureGitAutomation()
# Master-Password wird einmalig abgefragt

# Git-Operationen ausführen
automation.run_command("git add .")
automation.run_command('git commit -m "Automatischer Commit"')
automation.run_command("git push")
```

### Workflow-Beispiel
```python
# Version-Update Workflow
automation = SecureGitAutomation()

# Dateien hinzufügen
automation.run_command("git add version.py README.md CHANGELOG.md")

# Commit mit Versionsnummer
automation.run_command('git commit -m "🔖 Version v1.1.4"')

# Push zu Remote
automation.run_command("git push")

# Tag erstellen und pushen
automation.run_command("git tag v1.1.4")
automation.run_command("git push origin v1.1.4")
```

## 🔒 Sicherheitskonzept

### Verschlüsselung
- **AES-256-CBC**: Symmetrische Verschlüsselung für SSH-Passphrases
- **PBKDF2-SHA256**: Key-Derivation mit 100.000 Iterationen
- **Secure Random**: Kryptographisch sichere Salt/IV-Generierung

### SSH-Agent Integration
Drei Fallback-Methoden für maximale Kompatibilität:
1. **pexpect**: Python-expect Automatisierung (bevorzugt)
2. **SSH_ASKPASS**: Umgebungsvariablen-basiert
3. **stdin**: Direct pipe Fallback

### Credential-Management
```json
{
  "version": "1.0",
  "encryption": "AES-256-CBC-PBKDF2", 
  "created": "2025-09-25T...",
  "encrypted_secrets": {
    "ssh_passphrase": {
      "encrypted_data": "...",
      "salt": "...", 
      "iv": "..."
    },
    "ssh_key_path": "/home/user/.ssh/id_ed25519",
    "git_name": "username",
    "git_email": "user@example.com"
  }
}
```

## 🧪 Testing

### SSH-Agent Tests
```bash
python3 test_ssh_automation.py
```
Testet:
- SSH-Agent Start/Stop
- Umgebungsvariablen-Propagation
- SSH-Key-Erkennung
- Mehrere SSH-Methoden

### Vollständige Integration
```bash
python3 test_full_automation.py
```
Testet:
- SSH-Agent Setup
- Git-Status und Remotes
- SSH-Verbindung zu GitHub
- Demo Commit/Push Workflow

## 🔧 Konfiguration

### SSH-Key Requirements
- **Typ**: RSA, ED25519, oder ECDSA
- **Passphrase**: Erforderlich für Sicherheit
- **GitHub**: Public Key muss zu GitHub-Account hinzugefügt sein

### Unterstützte Git-Operationen
- `git add`, `git commit`, `git push`
- `git tag`, `git pull`, `git fetch`
- `git status`, `git log`, `git diff`
- Alle Git-Kommandos mit SSH-Remote-Zugriff

## 🚨 Troubleshooting

### SSH-Agent Probleme
```bash
# SSH-Agent Status prüfen
ssh-add -l

# SSH-Verbindung testen
ssh -T git@github.com

# Environment prüfen
echo $SSH_AUTH_SOCK
echo $SSH_AGENT_PID
```

### Verschlüsselung Debugging
```python
# Secrets manuell entschlüsseln
automation = SecureGitAutomation()
# Zeigt entschlüsselte Secrets (nach Master-Password Eingabe)
print(automation.secrets.keys())
```

### Häufige Probleme
| Problem | Lösung |
|---------|--------|
| "Master-Password falsch" | Passwort erneut eingeben oder Setup wiederholen |
| "SSH-Key nicht gefunden" | Pfad in `.git_secrets_encrypted.json` prüfen |
| "SSH-Agent not available" | `test_ssh_automation.py` für Diagnose |
| "Permission denied (publickey)" | SSH-Key zu GitHub hinzufügen |

## 📚 Weiterführende Links

- **[[Installation Guide]]** - Grundinstallation
- **[[Configuration]]** - Basis-Konfiguration
- **[[Contributing]]** - Entwicklungsrichtlinien
- **[[Security]]** - Sicherheitsrichtlinien
- **[[Troubleshooting]]** - Allgemeine Problembehebung

## 🔄 Version History

- **v1.1.4** (2025-09-25): Git-Automatisierung Erstveröffentlichung
- Sichere SSH-Credential-Verschlüsselung
- Automatischer SSH-Agent mit Fallback-Methoden
- Umfassende Test-Suite und Dokumentation

---

> 🔐 **Wichtig**: Master-Password sicher aufbewahren - ohne Passwort sind verschlüsselte Secrets nicht zugänglich!