# Stream und Twitch

Beides ist optional und wird in der Einrichtung unter Module eingeschaltet.

## Overlay in OBS

In OBS eine Quelle **Browser** anlegen, 1920 × 1080:

| Quelle | Adresse |
|---|---|
| Telemetrie | `http://127.0.0.1:8600/` |
| Flugagent und Aufgaben | `http://127.0.0.1:8710/obs` |
| Einblendungen aus Twitch | `http://127.0.0.1:8750/overlay` |
| Start-Einblendung beim Scharfschalten | `http://127.0.0.1:8750/start` |
| Spotify | `http://127.0.0.1:8750/player` |

## Bild und Daten gleich verzögern

Das FPV-Bild kommt später an als die Telemetrie. Im Reiter Twitch unter Live-Delay stellst du die Verzögerung ein. Mit
aktiviertem OBS-WebSocket (OBS → Werkzeuge → WebSocket-Server-Einstellungen) setzt das Programm sie selbst.

## Twitch verbinden

Einrichtung → Twitch → **Mit Twitch verbinden**. Den angezeigten Code auf `twitch.tv/activate` eingeben.

| Befehl | Antwort |
|---|---|
| `!help` | alle Befehle |
| `!stats`, `!speed`, `!hoehe`, `!dist`, `!akku` | Flugdaten |
| `!aufgabe`, `!plan`, `!wahl <n>` | Aufgaben des Flugagenten, Abstimmung |
| `!drop` | Fallschirm-Spiel |
| `!song`, `!request <Link>` | Spotify |
| `!cam links/rechts/hoch/runter` | Kamera, nur wenn du es erlaubst |

Umfragen und Vorhersagen erlaubt Twitch erst ab dem Affiliate-Status.

## Stimme im Stream

Einrichtung → Stimme: Piper läuft offline, ElevenLabs braucht einen eigenen Schlüssel.
