# 🔋 Powerbank

Seit **v2.4.0** liest der Pi den Akkustand einer **Anker Prime Power Bank (27K, 250W)** per
Bluetooth aus, zeigt ihn in der Web-GUI, warnt bei niedrigem Akku und fährt sich rechtzeitig
selbst herunter.

![Powerbank im Webinterface](https://raw.githubusercontent.com/kamera-linux/vogel-kamera-linux/main/assets/WebGUI-Powerbank.png)

---

## 📊 Anzeige

Kartengruppe **„Powerbank“** (über „System“):

| Karte | Inhalt |
|-------|--------|
| 🔋 Akku | Prozent (grün, orange ≤ 25 %, rot ≤ 10 %) und Uhrzeit der letzten Messung |
| Ausgang | gesamte Ausgangsleistung, darunter die aktiven Anschlüsse (z. B. `C2 5.0 W`) |
| Eingang (Laden) | Ladeleistung, wenn die Powerbank geladen wird |
| Temperatur Powerbank | °C |

Ist die Powerbank gerade nicht erreichbar, bleiben die letzten Werte stehen, mit
„⚠️ nicht erreichbar“. Ohne eingetragene MAC-Adresse ist die Gruppe ausgeblendet.

---

## 🛡️ Akku-Schutz

| Akkustand | Aktion |
|-----------|--------|
| ≤ 10 % | Gotify-Push „Akku niedrig“ – einmal, erneut erst nach Anstieg auf ≥ 12 % |
| ≤ 5 % | Detection und laufende Aufnahme werden beendet, Gotify-Push „Akku leer“, dann wird der Pi heruntergefahren |

Heruntergefahren wird nur, wenn **zwei Messungen hintereinander** ≤ 5 % zeigen und die Powerbank
**nicht gerade geladen** wird. Startest du den Pi wieder, ohne zu laden, fährt er nach etwa zwei
Minuten erneut herunter – das ist gewollt.

Grenzwerte und Intervall: `pi_powerbank_*` in `ansible/group_vars/all/vars.yml` ([[Configuration]]).
Gotify einrichten: [GOTIFY_SETUP.md](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/GOTIFY_SETUP.md).

---

## ⚙️ Einrichtung

1. Powerbank einschalten, auf dem Pi die MAC-Adresse suchen:
   ```bash
   bluetoothctl --timeout 10 scan le
   bluetoothctl devices | grep "Anker Prime"
   # Device 00:7F:1D:xx:xx:xx Anker Prime Power Bank
   ```
2. In `ansible/.env` eintragen:
   ```bash
   PI_POWERBANK_MAC=00:7F:1D:xx:xx:xx
   ```
3. Ausrollen: `./ansible/build_and_deploy.sh --update`
4. Prüfen: `docker logs pi-daemon | grep Powerbank` →
   `Powerbank-Überwachung aktiv: 00:7F:1D:… alle 60s (Warnung ≤10%, Shutdown ≤5%)`

Kein Pairing nötig, kein Anker-Konto nötig. Getestet mit Powerbank-Firmware v1.8.3.

---

## 🔧 Wie es funktioniert

- Alle 60 s: Bluetooth-LE-Verbindung aufbauen → Status lesen → sofort trennen.
  So kann die Anker-App zwischendurch weiter zugreifen.
- Das Protokoll stammt aus dem Reverse Engineering von
  [atc1441/Anker_Prime_BLE_hacking](https://github.com/atc1441/Anker_Prime_BLE_hacking):
  Handshake, AES-128-CBC mit festem Startschlüssel und der Seriennummer, danach ein
  Sitzungsschlüssel. An der Powerbank wird nichts verändert.
- Der Container nutzt dafür Bluetooth und `systemd-logind` des Pi über den eingebundenen
  D-Bus-Socket `/run/dbus/system_bus_socket`.
- Code: [`pi_daemon/powerbank.py`](https://github.com/kamera-linux/vogel-kamera-linux/blob/main/unified-monitor-client/pi_daemon/powerbank.py)

---

## 🆘 Probleme

| Problem | Lösung |
|---------|--------|
| Gruppe „Powerbank“ fehlt | `PI_POWERBANK_MAC` nicht gesetzt oder nicht ausgerollt (`--update`) |
| „⚠️ nicht erreichbar“ | Powerbank aus oder außer Reichweite; Anker-App gerade verbunden; Fehlertext per Maus-Hover |
| Log: `Powerbank nicht lesbar` | `bluetoothctl show` auf dem Pi – Bluetooth an (`Powered: yes`)? |
| Andere Powerbank | Nicht unterstützt – Anzeige bleibt aus, der Pi läuft normal weiter |

> ℹ️ Jeder in Bluetooth-Reichweite kann den Status einer Anker Prime auf diese Weise lesen –
> das liegt am festen Schlüssel in der Anker-Firmware. Steuern lässt sich darüber in diesem
> Projekt nichts.
