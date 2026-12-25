# Einrichtung

Die Einrichtung erscheint beim ersten Start. Später findest du sie auf der Flugtag-Seite im Reiter **tangokilo-gcs**.
Links stehen alle Schritte nach Gruppen, das Quadrat davor zeigt, was fertig ist. Die **Übersicht** fasst den Stand
zusammen. Jeder Schritt lässt sich überspringen und wiederholen.

Lieber zusehen? Das [Tutorial](https://github.com/tommsehurra/tangokilo-gcs#tutorial) zeigt Installation und Einrichtung in den ersten zwei Minuten.

Benutzt du schon ein tangokilo aus einem Ordner, übernimm zuerst die Daten:
[Aus tangokilo übernehmen](Aus-tangokilo-uebernehmen.md).

## Die wichtigsten Schritte

| Schritt | Was du brauchst |
|---|---|
| Willkommen | deinen Namen für Meldungen, Haftungshinweis bestätigen |
| Module | auswählen, was laufen soll |
| Funke | Funke per USB anschließen |
| Flugzeug | Akku (Zellen, Kapazität), Reisefahrt, geschätzter Verbrauch |
| Watchdog | Notaus und Absturzalarm, beides ist an |

Mit diesen Schritten sind Cockpit, Planung und Watchdog benutzbar.

## Funke verbinden

1. Funke mit dem USB-Kabel an den Laptop anschließen.
2. Auf dem Bildschirm der Funke **USB Serial (VCP)** wählen, je nach Version heißt der Eintrag **Telemetry Mirror**.
3. In der Einrichtung **Ports durchsuchen** drücken und den gefundenen Port nehmen.

Ist das Flugzeug aus, kommen nur wenige Daten an. „Nur Funke erkannt“ reicht für diesen Schritt. Kommt später zu wenig
Telemetrie, hilft ein engeres ELRS-Telemetrieverhältnis, zum Beispiel 1:8.

## Weitere Schritte

| Schritt | Inhalt |
|---|---|
| Weitere Bodenstation | Telemetrie zusätzlich an ein anderes Programm im Netz senden |
| OBS, Twitch, Spotify, Stimme | [Stream und Twitch](Stream-und-Twitch.md) |
| Claude / KI | optionaler Chat im Cockpit mit eigenem Schlüssel. Alles andere arbeitet ohne |
| Handy-App | [Handy-App](Handy-App.md) |
| tk-pilot Feldstation | Verkehr, Wetter und Geländehöhen an oder aus |
| Flugagent | Stimme und Sprachmodell laden, siehe [Flugagent](Flugagent.md) |
| Steuerung | [Steuerung einrichten](Steuerung-einrichten.md) |

## Läuft schon ein anderes tangokilo?

Dann startet tangokilo-gcs nichts und sagt es. Das andere beenden, danach **Erneut versuchen**.
