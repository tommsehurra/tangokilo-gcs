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

Neue Versionen holt sich die App danach selbst vom Laptop. Ist auf einem Samsung „Automatische Sperre“ an, blockiert sie das: Sie
lässt nur Updates aus dem Play Store und dem Galaxy Store zu.

### Freigeben klappt nicht

| Meldung | Abhilfe |
|---|---|
| „Tailscale braucht einmal deine Zustimmung“ | Seite öffnen, zustimmen, noch einmal **Freigeben** |
| „installiert, aber nicht verbunden“ | über das Tailscale-Symbol neben der Uhr anmelden |

### Eigene Domain statt Tailscale

Cloudflare-Tunnel anlegen und einen Hostnamen auf `http://localhost:8721` leiten. Adresse und Name des Tunnels im selben
Schritt eintragen.

## Karte

Der Knopf mit den Ebenen rechts auf der Karte schaltet Grundkarte, Regenradar, Warnungen, Wind, Flugzonen und Lufträume, wie im
[Cockpit](Cockpit.md#karte-und-ebenen). Ein Tipp auf die Karte zeigt dann, was an der Stelle gilt.

## Reiter

Das Fenster unten ziehst du hoch und runter, es rastet zu, halb oder ganz oben ein.

| Reiter | Inhalt |
|---|---|
| Fliegen | Nach Hause, Kreisen, Geradeaus, **ABBRUCH**, darunter Ziel, Figuren, Manöver, Follow, Thermik, Kamera |
| Flugagent | reden und Antworten hören, Stimme, Warntöne |
| Finden | letzter bekannter Ort, Entfernung, Richtungspfeil |
| Mehr | Route, [Flugtest](Flugtest.md), Twitch, Laptop und Meldungen, NOTAUS |

Oben steht immer, wer gerade fliegt, dazu Höhe, Tempo, Entfernung und Akku. Darunter erscheint nur, was Aufmerksamkeit
braucht, zum Beispiel schwacher Empfang.

**Finden** funktioniert auch ohne Verbindung zum Laptop.

## FPV-Bild

Läuft das [FPV-Bild](Stream-und-Twitch.md) am Laptop, erscheint über der Karte ein Knopf mit Kamera. Das Bild kommt ohne
Live-Delay.

| Ansicht | |
|---|---|
| klein | ziehen verschiebt, zwei Finger ändern die Größe |
| obere Hälfte | Bild oben, Karte darunter |
| Vollbild | quer, Zurück führt zur kleinen Ansicht |

Antippen zeigt die Knöpfe dafür. Verlässt du die App, bleibt das Bild als Bild-in-Bild über den anderen Apps.

Laptop und Handy müssen im selben Netz sein, zum Beispiel am Hotspot des Handys oder im selben WLAN. Das Bild geht direkt vom
Laptop zum Handy, verschlüsselt und ohne Umweg übers Internet. Am Hotspot verbraucht es deshalb kein Datenvolumen.

| Anzeige | Bedeutung |
|---|---|
| Kein direkter Weg zum Laptop | beide sind nicht im selben Netz. Manche Gast-WLANs trennen die Geräte voneinander, dann den Hotspot nehmen |
| Das FPV-Bild läuft am Laptop nicht | dort unter **Einstellungen → FPV-Bild** einrichten |
