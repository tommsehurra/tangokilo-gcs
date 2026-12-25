# Einrichtung

Beim ersten Start wählst du zwischen **Einrichten** und [Ausprobieren](Installation.md#ohne-hardware-ausprobieren). Die
Einrichtung fragt zuerst **Was hast du vor?** und zeigt danach nur die Schritte, die du dafür brauchst. Jeder Schritt
lässt sich überspringen.

Später findest du alle Schritte auf der Flugtag-Seite unter **Einstellungen**. Das Quadrat davor zeigt, was fertig ist,
die **Übersicht** fasst den Stand zusammen.

Lieber zusehen? Das [Tutorial](https://github.com/tommsehurra/tangokilo-gcs#tutorial) zeigt Installation und Einrichtung in den ersten zwei Minuten.

Benutzt du schon ein tangokilo aus einem Ordner, übernimm zuerst die Daten:
[Aus tangokilo übernehmen](Aus-tangokilo-uebernehmen.md).

## Die wichtigsten Schritte

| Schritt | Was du brauchst |
|---|---|
| Willkommen | deinen Namen für Meldungen, Haftungshinweis bestätigen |
| Was hast du vor? | Streamen, fliegen lassen, Handy: nur anschalten, was du nutzt. Später heißt der Schritt **Module** |
| Funke | Funke per USB anschließen |
| Flugzeug | Akku (Zellen, Kapazität), Reisefahrt, geschätzter Verbrauch |

Mit diesen Schritten sind Cockpit, Planung und Watchdog benutzbar. Notaus und Absturzalarm sind ab Werk an.

## Funke verbinden

1. Funke mit dem USB-Kabel an den Laptop anschließen.
2. Auf dem Bildschirm der Funke **USB Serial (VCP)** wählen, je nach Version heißt der Eintrag **Telemetry Mirror**.
3. Die Einrichtung sucht die Funke von selbst und trägt den Anschluss ein. Sonst **Funke suchen** drücken.

Ist das Flugzeug aus, kommen nur wenige Daten an. Das reicht für diesen Schritt. Kommt später zu wenig
Telemetrie, hilft ein engeres ELRS-Telemetrieverhältnis, zum Beispiel 1:8.

## Weitere Schritte

| Schritt | Inhalt |
|---|---|
| Weitere Bodenstation | Telemetrie zusätzlich an ein anderes Programm im Netz senden |
| OBS, Twitch, Spotify | [Stream und Twitch](Stream-und-Twitch.md) |
| Claude / KI | optionaler Chat im Cockpit mit eigenem Schlüssel. Alles andere arbeitet ohne |
| Watchdog | Notaus und Absturzalarm |
| Handy-App | [Handy-App](Handy-App.md) |
| tk-pilot Feldstation | Verkehr, Wetter und Geländehöhen an oder aus |
| Flugagent | Stimme und Sprachmodell laden, siehe [Flugagent](Flugagent.md) |
| Steuerung | [Steuerung einrichten](Steuerung-einrichten.md) |

## Läuft schon ein anderes tangokilo?

Dann startet tangokilo-gcs nichts und sagt es. Das andere beenden, danach **Erneut versuchen**.
