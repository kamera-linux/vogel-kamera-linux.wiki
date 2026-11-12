# 🔒 Security

Kurzüberblick. Verbindlich sind
[SECURITY.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/SECURITY.md) und der
[Audit-Bericht November 2026](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/SECURITY-AUDIT-2026-11.md).

---

## 🐛 Sicherheitslücke melden

**Nicht** als öffentliches Issue, sondern vertraulich:

- [GitHub Private Vulnerability Report](https://github.com/kamera-linux/vogel-kamera-linux/security/advisories/new)
- E-Mail laut [SECURITY.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/SECURITY.md)

Sicherheits-Updates gibt es für die aktuelle Version (2.5.x).

---

## 🛡️ Schutzmaßnahmen

| Bereich | Schutz |
|---------|--------|
| Login | Passwort (bcrypt) **und** TOTP-Code; max. 5 Versuche/Minute |
| Sitzung | Token (JWT) 8 h gültig, nur im `Authorization`-Header, nie in URLs |
| Transport | HTTPS (selbst signiertes Zertifikat) |
| Abspielen | Download-Ticket statt Login-Token in der URL: nur für eine Datei, 10 Minuten gültig, als Login abgelehnt |
| Browser | Content-Security-Policy ohne Inline-Skripte (`script-src 'self'`), kein Einbetten in fremde Seiten, `nosniff` |
| Monitoring | `/metrics` nur mit eigenem Token, das ausschließlich Messwerte lesen kann |
| Dateien | Download/Löschen nur innerhalb des Video-Verzeichnisses |
| Sync-Ziele | Eingaben geprüft, Host-Key-Prüfung (`/etc/pi-daemon/known_hosts`) |
| Secrets | verschlüsselt im Ansible-Vault; auf dem Pi nur für root/Pi-Benutzer lesbar |
| Pakete | feste Versionen; jede Änderung läuft durch CI (Lint + 120 Tests) |
| Pi | Rolle `hardening`: SSH nur mit Schlüssel, kein root-Login, restriktive Dateirechte, UFW |

---

## 📋 Empfehlungen

- Port 8443 **nicht** im Router freigeben – für Fernzugriff ein VPN (z. B. WireGuard).
- Starkes Passwort, TOTP-Secret nur in der Authenticator-App.
- Regelmäßig aktualisieren:
  ```bash
  git pull && ./ansible/build_and_deploy.sh --update   # Daemon
  sudo apt update && sudo apt full-upgrade             # Pi
  ```
- Für Sync-Ziele eigene SSH-Schlüssel mit möglichst wenig Rechten verwenden.
- Gotify einrichten, um Ausfälle mitzubekommen.

---

## ⚠️ Bewusst akzeptierte Risiken

| Risiko | Warum |
|--------|-------|
| Container läuft privilegiert als root | Kamera, Hailo-8 und Kamera-Reset brauchen vollen Gerätezugriff |
| Wer eingeloggt ist, kann alles | Es gibt genau einen Admin-Zugang |
| Flask-Entwicklungsserver | Einzelner Nutzer im Heimnetz – nicht ins Internet stellen |
| Docker umgeht UFW | Docker trägt Ports selbst in iptables ein – Schutz über Router/VPN |
| Powerbank per Bluetooth lesbar | Fester Schlüssel in der Anker-Firmware, nur Statusdaten |
| Grafana über HTTP (Port 3000, nur mit Monitoring) | Heimnetz; eigener Login, zeigt nur Messwerte – starkes Passwort wählen |

---

## 📊 Audit November 2026 (v2.4.1)

2 hohe, 5 mittlere und 7 niedrige Funde – keiner ohne Login ausnutzbar. Alle bis auf einen
niedrigen (TOTP-Code innerhalb von 30 s mehrfach nutzbar) wurden behoben und auf dem laufenden
System nachgeprüft. Details im
[Audit-Bericht](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/docs/SECURITY-AUDIT-2026-11.md).
