# 🤝 Contributing

Willkommen! Beiträge zum Vogel-Kamera-Linux Projekt sind herzlich willkommen.

## 🎯 Arten von Beiträgen

### 🐛 Bug Reports
- Fehler melden und reproduzierbare Schritte angeben
- System-Informationen und Logs beifügen
- Screenshots oder Videos bei visuellen Problemen

### 💡 Feature Requests
- Neue Funktionen vorschlagen
- Use Cases und Nutzen beschreiben
- Technische Machbarkeit diskutieren

### 📝 Dokumentation
- Wiki-Seiten verbessern
- README aktualisieren
- Code-Kommentare ergänzen
- Tutorials erstellen

### 🔧 Code-Beiträge
- Bug-Fixes implementieren
- Neue Features entwickeln
- Performance-Optimierungen
- Tests schreiben

## 🚀 Getting Started

### 1️⃣ Repository forken
```bash
# 1. Fork auf GitHub erstellen
# 2. Lokale Kopie clonen
git clone https://github.com/IHR_USERNAME/vogel-kamera-linux.git
cd vogel-kamera-linux

# 3. Original-Repository als upstream hinzufügen
git remote add upstream https://github.com/kamera-linux/vogel-kamera-linux.git
```

### 2️⃣ Development Environment
```bash
# Virtual Environment erstellen
python3 -m venv venv
source venv/bin/activate

# Dependencies installieren
pip install -r requirements.txt

# Development-Dependencies (optional)
pip install black flake8 pytest mypy

# Pre-commit hooks (optional)
pip install pre-commit
pre-commit install
```

### 3️⃣ Branch erstellen
```bash
# Feature-Branch erstellen
git checkout -b feature/neue-funktion

# Oder Bug-Fix-Branch
git checkout -b bugfix/problem-beschreibung

# Änderungen committen
git add .
git commit -m "feat: Neue Funktion hinzugefügt"
```

## 📋 Contribution Guidelines

### 💻 Code Standards

#### 🐍 Python Code Style
```python
# PEP 8 befolgen
# Black für Formatierung verwenden
black python-skripte/

# Docstrings für alle Funktionen
def aufnahme_starten(duration: int, width: int, height: int) -> bool:
    """
    Startet eine Video-Aufnahme mit den angegebenen Parametern.
    
    Args:
        duration: Aufnahmedauer in Minuten
        width: Video-Breite in Pixeln
        height: Video-Höhe in Pixeln
    
    Returns:
        True wenn Aufnahme erfolgreich, False bei Fehler
    
    Raises:
        ConnectionError: Bei SSH-Verbindungsproblemen
        ValueError: Bei ungültigen Parametern
    """
    pass

# Type Hints verwenden
from typing import Dict, List, Optional, Union

def get_config() -> Dict[str, Union[str, int, bool]]:
    return {}
```

#### 🔧 Code-Qualität
```bash
# Code-Qualität prüfen
flake8 python-skripte/
mypy python-skripte/

# Tests ausführen
pytest tests/

# Coverage prüfen
pytest --cov=python-skripte tests/
```

### 📝 Commit Messages
Verwenden Sie [Conventional Commits](https://www.conventionalcommits.org/):

```bash
# Feature
git commit -m "feat: Neue Zeitlupe-Funktionalität hinzugefügt"

# Bug Fix
git commit -m "fix: SSH-Verbindungsproblem bei Timeout behoben"

# Dokumentation
git commit -m "docs: FAQ-Sektion zu Audio-Problemen erweitert"

# Performance
git commit -m "perf: Video-Encoding um 20% beschleunigt"

# Refactoring
git commit -m "refactor: Konfiguration in separate Klasse ausgelagert"

# Tests
git commit -m "test: Unit-Tests für Audio-Modul hinzugefügt"
```

### 🌿 Branch-Strategie
```
main (stable)
├── devel (development)
│   ├── feature/ai-erkennung
│   ├── feature/multi-kamera
│   └── bugfix/audio-latenz
└── hotfix/kritischer-bugfix
```

## 🧪 Testing

### 🔬 Test-Struktur
```
tests/
├── unit/
│   ├── test_config.py
│   ├── test_audio.py
│   └── test_video.py
├── integration/
│   ├── test_ssh_connection.py
│   └── test_end_to_end.py
├── fixtures/
│   ├── test_config.env
│   └── sample_video.h264
└── conftest.py
```

### 🧪 Test-Beispiele
```python
# tests/unit/test_config.py
import pytest
from config import Config

def test_config_loading():
    """Test ob Konfiguration korrekt geladen wird"""
    config = Config()
    assert config.get_remote_host_config() is not None

def test_config_validation():
    """Test Konfiguration-Validierung"""
    config = Config()
    errors = config.validate_config()
    assert isinstance(errors, list)

# tests/integration/test_ssh_connection.py
def test_ssh_connection():
    """Test SSH-Verbindung zum Remote-Host"""
    # Nur ausführen wenn TEST_SSH=true
    if not os.getenv('TEST_SSH', '').lower() == 'true':
        pytest.skip("SSH-Tests deaktiviert")
    
    config = Config()
    # SSH-Test implementieren
```

### ▶️ Tests ausführen
```bash
# Alle Tests
pytest

# Nur Unit-Tests
pytest tests/unit/

# Mit Coverage
pytest --cov=python-skripte --cov-report=html

# Spezifische Tests
pytest tests/unit/test_config.py::test_config_loading
```

## 📖 Dokumentation

### 📚 Wiki-Beiträge
```markdown
# Wiki-Seiten erstellen/bearbeiten in wiki-content/

# Neue Seite
wiki-content/New-Feature.md

# Bestehende Seite erweitern
wiki-content/Installation-Guide.md

# Bilder hinzufügen
wiki-content/assets/screenshot.png
```

### 📝 Code-Dokumentation
```python
# Umfassende Docstrings
class KameraController:
    """
    Controller für Remote-Kamera-Steuerung.
    
    Diese Klasse verwaltet SSH-Verbindungen und Kamera-Befehle
    für das Vogel-Monitoring-System.
    
    Attributes:
        ssh_client: Aktive SSH-Verbindung
        config: System-Konfiguration
        
    Example:
        >>> controller = KameraController()
        >>> controller.connect()
        >>> controller.start_recording(duration=5)
    """
    
    def connect(self) -> bool:
        """
        Stellt SSH-Verbindung zum Remote-Host her.
        
        Returns:
            True wenn Verbindung erfolgreich
            
        Raises:
            ConnectionError: Bei Verbindungsproblemen
            AuthenticationError: Bei Authentifizierungsfehlern
        """
        pass
```

## 🔄 Pull Request Process

### 1️⃣ Vorbereitung
```bash
# Upstream-Änderungen holen
git fetch upstream
git checkout main
git merge upstream/main

# Feature-Branch aktuell halten
git checkout feature/neue-funktion
git rebase main
```

### 2️⃣ Pull Request erstellen
**PR-Template verwenden:**
```markdown
## 📋 Änderungen
- [ ] Neue Funktion X implementiert
- [ ] Bug Y behoben
- [ ] Dokumentation aktualisiert

## 🧪 Tests
- [ ] Unit-Tests geschrieben
- [ ] Integration-Tests erfolgreich
- [ ] Manuelle Tests durchgeführt

## 📚 Dokumentation
- [ ] Code dokumentiert
- [ ] Wiki aktualisiert
- [ ] Changelog erweitert

## ✅ Checkliste
- [ ] Code folgt Style-Guide
- [ ] Commit-Messages konventionell
- [ ] Keine Breaking Changes
- [ ] Tests bestanden
```

### 3️⃣ Review-Prozess
1. **Automatische Checks:** CI/CD-Pipeline
2. **Code Review:** Maintainer-Review
3. **Testing:** Funktionale Tests
4. **Documentation:** Dokumentations-Review
5. **Merge:** Nach erfolgreicher Review

## 🏆 Recognition

### 🌟 Contributors
Alle Beiträge werden gewürdigt:
- **README:** Contributors-Sektion
- **CHANGELOG:** Erwähnung bei Features
- **GitHub:** Contributor-Badge

### 🎖️ Types of Contributors
- 🐛 **Bug Hunters:** Bug-Reports und Fixes
- 💡 **Feature Architects:** Neue Funktionen
- 📝 **Documentation Heroes:** Doku-Verbesserungen
- 🧪 **Test Engineers:** Test-Entwicklung
- 🎨 **UX Improvers:** Benutzerfreundlichkeit
- 🌍 **Community Builders:** Support und Hilfe

## 📞 Support für Contributors

### 💬 Kommunikation
- **GitHub Discussions:** Fragen und Ideen
- **Issues:** Bug-Reports und Feature-Requests
- **Pull Requests:** Code-Reviews
- **Wiki:** Dokumentations-Diskussionen

### 🆘 Hilfe bekommen
```markdown
# Fragen stellen
1. GitHub Discussions durchsuchen
2. Neue Discussion erstellen
3. Issue mit "question" Label
4. Discord/Chat (falls verfügbar)

# Probleme melden
1. Detaillierte Problembeschreibung
2. Reproduktionsschritte
3. System-Informationen
4. Logs und Fehlermeldungen
```

## 🔧 Development Tools

### 🛠️ Empfohlene Tools
```bash
# Code-Editor
# VS Code mit Python-Extensions

# Git-GUI (optional)
# GitKraken, SourceTree, oder GitHub Desktop

# API-Testing
# Postman oder curl für REST-APIs

# Debugging
# Python-Debugger in VS Code
# Remote-Debugging für Raspberry Pi
```

### 📦 Nützliche VS Code Extensions
```json
{
  "recommendations": [
    "ms-python.python",
    "ms-python.black-formatter",
    "ms-python.flake8",
    "ms-python.mypy-type-checker",
    "yzhang.markdown-all-in-one",
    "mhutchie.git-graph"
  ]
}
```

## 🚀 Feature Development

### 💡 Feature-Vorschlag Prozess
1. **Issue erstellen:** Feature-Request mit Template
2. **Diskussion:** Community-Feedback einholen
3. **Design:** Technische Spezifikation
4. **Implementation:** Code entwickeln
5. **Testing:** Umfassende Tests
6. **Documentation:** Dokumentation erstellen
7. **Review:** Pull Request Review
8. **Release:** Merge und Deployment

### 🎯 Priority Guidelines
**High Priority:**
- Bug-Fixes für kritische Probleme
- Sicherheits-Updates
- Performance-Verbesserungen

**Medium Priority:**
- Neue Features mit breitem Nutzen
- Benutzerfreundlichkeits-Verbesserungen
- Dokumentations-Updates

**Low Priority:**
- Nice-to-have Features
- Experimentelle Funktionen
- Code-Refactoring ohne Funktions-Änderung

## ✅ Contribution Checklist

### 📋 Vor dem Commit
- [ ] Code funktioniert lokal
- [ ] Tests bestehen
- [ ] Dokumentation aktualisiert
- [ ] Style-Guide befolgt
- [ ] Commit-Message konventionell

### 📋 Vor dem Pull Request
- [ ] Branch aktuell mit main
- [ ] Alle Tests bestehen
- [ ] PR-Template ausgefüllt
- [ ] Breaking Changes dokumentiert
- [ ] Reviewer zugewiesen

### 📋 Nach dem Merge
- [ ] Feature-Branch löschen
- [ ] Lokales Repository aktualisieren
- [ ] Nächste Beiträge planen

---

**🙏 Vielen Dank für Ihren Beitrag zum Vogel-Kamera-Linux Projekt!**

Jeder Beitrag, ob groß oder klein, hilft der Community und verbessert das Projekt für alle Nutzer.