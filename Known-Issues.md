# ⚠️ Known Issues v2.3.7

Bekannte Probleme und Limitierungen von vogel-kamera-linux v2.3.7 (Docker-Container + Web-GUI).

---

## ✅ In v2.3.7 behoben

### Container wurde unhealthy bei Performance-Spitzen **FIXED in v2.3.7** ✅
**War:** Health-Check timeout (4s) zu kurz → Container wurde unhealthy bei hoher Last (27.07.2026, ~1.5h).  
**Behoben in v2.3.7:**
- Health-Check timeout: 4s → 12s
- Startup grace period: 20s → 30s
- Proaktives Monitoring eingerichtet (alle 30s)

---

## ✅ In v2.3.6 behoben

### Ansible Tool-Lookup auf verschiedenen Systemen fehlgeschlagen **FIXED in v2.3.6** ✅
**War:** Alte Python-Installationen in `~/.local/bin/` überlagerten lokale Venvs.  
**Behoben:** Lokale Venvs haben jetzt Priorität bei Tool-Lookup.

---

## ✅ In v2.2.6 behoben

### Detection-Prozess Race-Condition **FIXED in v2.2.6** ✅
**War:** Stop Detection → manuelle Aufnahme → Detection-Modus aktivieren startete zwei `rpicam-hello`-Prozesse gleichzeitig → Kamera-Konflikt (rc=1).  
**Behoben:** Expliziter Kill des vorhandenen Prozesses + 1 s Wartezeit in `start_detection_mode()`.

### Aufnahmedauer wurde nicht gespeichert **FIXED in v2.2.3** ✅
**War:** `rec-dur`-Slider feuerte kein `change`-Event → Watchdog nutzte immer alte/Default-Dauer.  
**Behoben:** `change`-Event-Listener ergänzt.

### Watchdog startete Detection nach Aufnahme nicht neu **FIXED in v2.2.3** ✅
**Behoben:** `start_detection_mode()` early-return-Guard korrigiert.

---

## 🟡 Bekannte Limitierungen

### Keine Live-Vorschau während Hailo-NPU-Detection
**Verhalten:** Während Hailo-Detection ist `rpicam-hello` aktiv und belegt die Kamera. Der `/api/snapshot`-Endpunkt gibt HTTP 503 zurück.  
**Dashboard-Meldung:** „🔬 Hailo-NPU Detection läuft – kein Live-Frame verfügbar"  
**Workaround:** Detection deaktivieren → Live-Vorschau ist sofort verfügbar.  
**Status:** ✏️ Erwartetes Verhalten (Hardware-Einschränkung der Hailo-NPU)

---

### cpu_yolo Engine im Container deaktiviert
**Verhalten:** `cpu_yolo` ist im Dropdown sichtbar, aber als `disabled` markiert.  
**Ursache:** `picamera2` ist nicht im Docker-Image enthalten (zu groß, NPU ist bevorzugt).  
**Workaround:** Hailo-8 NPU verwenden oder direkt auf dem Pi außerhalb des Containers ausführen.  
**Status:** By design

---

### HTTPS-Zertifikat Browser-Warnung (frisches Setup)
**Verhalten:** Beim ersten Aufruf von `https://<pi>:8443` zeigt der Browser eine Sicherheitswarnung.  
**Lösung:** Zertifikat über `https://<pi>:8443/cert.pem` herunterladen und in Chrome importieren (Anleitung auf der Login-Seite).  
**Status:** ✏️ Erwartetes Verhalten (selbst-signiertes Zertifikat)

---

### Fokus-Slider synchronisiert sich bei aktivem Anfassen nicht
**Verhalten:** Der Status-Poll (alle 2 s) überschreibt den Slider-Wert – es sei denn der Slider wird gerade bewegt (Touch/Mouse-Hold).  
**Status:** ✏️ Korrekt implementiert (verhindert Konflikte beim manuellen Einstellen)

---

## 🔵 Bekannte Eigenheiten

### Aufnahmen-Tageszähler nach Mitternacht
Der Zähler „Aufnahmen heute" basiert auf dem mtime der MP4-Dateien. Dateien die kurz nach Mitternacht noch geschrieben werden, könnten dem Vortag zugerechnet werden.  
**Status:** Minor, kein Plan zur Behebung

---

### Sehr lange Aufnahmen (>10 min) nicht konfigurierbar
Das Backend-Limit für Aufnahmedauer ist 600 s (10 Minuten). Längere Aufnahmen erfordern manuelle Anpassung in `pi_daemon_secure.py`.

---

## 📊 Performance-Hinweise (keine Bugs)

### CPU-Last bei 4K-Aufnahme
4K (4096×2160) Aufnahmen benötigen ~70 % CPU. Bei sehr langer Laufzeit kann CPU-Throttling auftreten.  
**Empfehlung:** `normal_hd` für Dauerbetrieb verwenden.

### Speicherbedarf
| Profil | Speicher/min |
|--------|-------------|
| normal_hd | ~50–80 MB |
| slowmo | ~90–120 MB |
| 4k | ~200–300 MB |

Eine 256-GB-SSD fasst bei `normal_hd` und 60 s Aufnahmen ca. 3.000+ Aufnahmen.

---

## 🆘 Wenn alles nicht hilft

### Container-Logs prüfen
```bash
ssh <your-username>@<pi-host>
docker logs pi-daemon -f --tail 100
```

### Container neu bauen und deployen
```bash
bash ansible/build_and_deploy.sh --build
```

### GitHub Issue erstellen
- [GitHub Issues](https://github.com/kamera-linux/vogel-kamera-linux/issues)
- Bitte angeben:
  - Version (`cat VERSION` im Repo)
  - Betroffene Funktion
  - Container-Logs (relevanter Ausschnitt)
  - Schritte zum Reproduzieren

---

**Made with ❤️ for Bird Lovers** 🐦  
Version: 2.2.6
