# Handy-App

Die Android-App ergänzt den Laptop: Karte, Meldungen, Steuern, mit dem Flugagenten reden, Flugzeug wiederfinden.

## Verbindung herstellen

Die App braucht eine `https://`-Adresse, unter der sie den Laptop erreicht. Zwei Wege:

**Tailscale** (ohne eigene Domain): auf Laptop und Handy installieren und anmelden, am Laptop einmal
`tailscale serve --bg 8721` ausführen. Die Adresse lautet `https://<laptop>.<tailnet>.ts.net`.

**Cloudflare-Tunnel** (mit eigener Domain): Tunnel anlegen und einen Hostnamen auf `http://localhost:8721` leiten.

Die Adresse trägst du in der Einrichtung unter **Handy-App** ein.

## App installieren und koppeln

1. Die Datei `tangokilo-app.apk` liegt im Programmordner unter `android`. Aufs Handy kopieren und installieren.
2. Flugtag-Seite → Watchdog → **Handy koppeln**. Den QR-Code mit dem Handy scannen.
3. Benachrichtigungen und Standort erlauben, Akku-Optimierung für die App ausschalten.

Neue Versionen holt sich die App danach selbst vom Laptop.

## Reiter

| Reiter | Inhalt |
|---|---|
| Fliegen | Flugdaten, Modi, Manöver, Follow, **ABBRUCH** |
| Flugagent | fragen und Antworten hören, Warntöne |
| Route | Wegpunkte setzen und durchrechnen lassen |
| Finden | letzter bekannter Ort, Entfernung, Richtungspfeil |
| Twitch | Stream-Einstellungen, Drop-Game, Umfragen, Musik |
| Status | Watchdog, NOTAUS, Programme neu starten |

**Finden** funktioniert auch ohne Verbindung zum Laptop.
