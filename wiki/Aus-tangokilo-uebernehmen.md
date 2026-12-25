# Aus tangokilo übernehmen

Für alle, die tangokilo bisher aus einem Ordner mit `START_ALLES.bat` benutzen. Das Programm kopiert deine Daten und
Einstellungen, du richtest nichts neu ein. Der alte Ordner wird nur gelesen und bleibt, wie er ist.

## So geht es

1. Das alte tangokilo beenden (Taste **B** in seinem Fenster).
2. tangokilo-gcs öffnen, Reiter **tangokilo-gcs** → **Aus tangokilo übernehmen**.
3. Ordner prüfen oder eintragen, **Suchen** drücken.
4. Auswählen, was mitkommen soll, dann übernehmen. Die Programmteile halten kurz an und starten danach neu.

Solange das Flugzeug scharf ist, ist die Übernahme gesperrt.

## Was mitkommt

| Gruppe | Inhalt |
|---|---|
| Flugzeug und Einstellungen | Akku, Verbrauch, Grenzen, TKSoar, Follow, Verkehr, Watchdog-Werte, Anschluss der Funke |
| Steuerung | INAV- und Trainer-Kanäle, Kalibrierung, Kamera, ESP32-Anschluss |
| Flüge und Gelerntes | Flugtage, Routen, Lernwerte, Gedächtnis und Töne des Flugagenten, Rekorde |
| Karten | Satellitenbilder, Geländehöhen, Thermikkarte |
| Anmeldungen | Twitch, Spotify, eigene Schlüssel |
| Handy und Website | gekoppelte Handys, Tunnel |
| Stimmen und Sprachmodelle | Stimme, Sprachmodell, Videos |

Was dabei ersetzt wird, liegt vorher als Sicherung im [Datenordner](Updates-und-Daten.md).

## Was du danach selbst machst

Diese Punkte kommen absichtlich nicht mit, weil sie die Steuerung freigeben:

1. **ESP32** in der Einrichtung prüfen.
2. **Steuerung** einschalten.
3. Die **Bodenabnahme** im Reiter [Flugtest](Flugtest.md) einmal neu machen, ohne Propeller.

Höhengrenze und Zaun: Waren sie im alten tangokilo ausgeschaltet, wird das nicht übernommen. Stell sie hier passend ein.

## Danach

Alt und neu laufen nie gleichzeitig. Ab der Übernahme sammelt jedes Programm seine eigenen Daten, neue Flüge aus dem
einen erscheinen nicht im anderen. Du kannst die Übernahme wiederholen, sie ersetzt dann aber die Flüge, die du in der
Zwischenzeit mit tangokilo-gcs gemacht hast. Karten werden nur ergänzt.
