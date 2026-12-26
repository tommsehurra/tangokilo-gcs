# Stream und Twitch

Beides ist optional: beim Einrichten **Streamen** wählen, später Einstellungen → **Module**.

## Overlay in OBS

In OBS eine Quelle **Browser** anlegen, 1920 × 1080:

| Quelle | Adresse |
|---|---|
| Telemetrie | `http://127.0.0.1:8600/` |
| Flugagent und Aufgaben | `http://127.0.0.1:8710/obs` |
| Einblendungen aus Twitch | `http://127.0.0.1:8750/overlay` |
| Start-Einblendung beim Scharfschalten | `http://127.0.0.1:8750/start` |
| Spotify | `http://127.0.0.1:8750/player` |

Die Telemetrie-Leiste sitzt oben links in der Quelle. Anpassen über die Adresse, zum Beispiel
`http://127.0.0.1:8600/?scale=1.5&cells=6`:

| Zusatz | Wirkung |
|---|---|
| `scale=1.5` | Größe |
| `layout=column` | senkrecht statt waagerecht |
| `cells=6` | Zellenzahl fest, statt aus der Spannung geschätzt |
| `units=imperial` | mph, Fuß, Meilen |
| `lang=en` | englische Beschriftung |

Der Pfeil bei „Home“ zeigt vom Flugzeug aus nach Hause, oben heißt geradeaus.

## OBS auf einem anderen Rechner

Einstellungen → OBS → **OBS läuft auf einem anderen Rechner** einschalten und das Programm neu starten. In OBS statt
`127.0.0.1` die Adresse des Laptops nehmen. Das gilt für die Telemetrie, die übrigen Quellen gibt es nur auf dem Laptop
selbst.

## Bild und Daten gleich verzögern

Das FPV-Bild kommt später an als die Telemetrie. Im Reiter Twitch unter Live-Delay stellst du die Verzögerung ein. Mit
aktiviertem OBS-WebSocket (OBS → Werkzeuge → WebSocket-Server-Einstellungen) setzt das Programm sie selbst.

## Twitch verbinden

Einrichtung → Twitch → **Mit Twitch verbinden**. Den angezeigten Code auf `twitch.tv/activate` eingeben.

| Befehl | Antwort |
|---|---|
| `!help` | alle Befehle |
| `!download` | Link zur Downloadseite des Programms, in der Befehlstafel abschaltbar |
| `!stats`, `!speed`, `!hoehe`, `!dist`, `!akku` | Flugdaten |
| `!aufgabe`, `!plan`, `!wahl <n>` | Aufgaben des Flugagenten, Abstimmung |
| `!einsteigen`, `!aussteigen` | Watchtime sammeln, nur wenn der Stream live ist. Rangliste unter `/leaderboard` |
| `!song`, `!request <Link>` | Spotify |
| `!cam links/rechts/hoch/runter` | Kamera, nur wenn du es erlaubst |

Umfragen und Vorhersagen erlaubt Twitch erst ab dem Affiliate-Status.
