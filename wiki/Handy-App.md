# Handy-App

Die Android-App ergänzt den Laptop: Karte, Meldungen, Steuern, mit dem Flugagenten reden, Flugzeug wiederfinden.

## Einrichten

Einstellungen → **Handy-App** führt durch drei Schritte.

**1. App aufs Handy.** Den QR-Code mit der Handy-Kamera scannen, die Datei laden und öffnen. Android fragt einmal, ob es
Apps aus dieser Quelle installieren darf. Ohne Internet am Laptop: die Datei `android\tangokilo-app.apk` aus dem
Programmordner aufs Handy kopieren.

**2. Verbinden.** Die App erreicht den Laptop über [Tailscale](https://tailscale.com/download), ein privates Netz nur für
deine Geräte. Tailscale auf Laptop und Handy installieren, auf beiden mit demselben Konto anmelden, dann in der
Einrichtung **Freigeben** drücken. Die Adresse trägt das Programm selbst ein. Danach **Speichern**.

**3. Koppeln.** Flugtag-Seite → Watchdog → **Handy koppeln**. Den QR-Code mit dem Handy scannen. Benachrichtigungen und
Standort erlauben, Akku-Optimierung für die App ausschalten.

Neue Versionen holt sich die App danach selbst vom Laptop.

### Freigeben klappt nicht

| Meldung | Abhilfe |
|---|---|
| „Tailscale braucht einmal deine Zustimmung“ | Seite öffnen, zustimmen, noch einmal **Freigeben** |
| „installiert, aber nicht verbunden“ | über das Tailscale-Symbol neben der Uhr anmelden |

### Eigene Domain statt Tailscale

Cloudflare-Tunnel anlegen und einen Hostnamen auf `http://localhost:8721` leiten. Adresse und Name des Tunnels im selben
Schritt eintragen.

## Reiter

| Reiter | Inhalt |
|---|---|
| Fliegen | Flugdaten, Modi, Manöver, Follow, **ABBRUCH** |
| Flugagent | fragen und Antworten hören, Warntöne |
| Route | Wegpunkte setzen und durchrechnen lassen |
| Finden | letzter bekannter Ort, Entfernung, Richtungspfeil |
| Twitch | Stream-Einstellungen, Umfragen, Musik |
| Status | Watchdog, NOTAUS, Programme neu starten |

**Finden** funktioniert auch ohne Verbindung zum Laptop.
