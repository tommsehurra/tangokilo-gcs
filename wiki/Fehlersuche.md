# Fehlersuche

Zuerst im Reiter Watchdog nachsehen. Dort steht zu den meisten Problemen die Ursache und was hilft. Danach im Reiter
Konsole.

## Programm

| Problem | Lösung |
|---|---|
| Fenster öffnet sich nicht | Symbol neben der Uhr suchen, das Programm läuft vielleicht schon |
| „WebView2 fehlt“ | dem angebotenen Download folgen |
| „tangokilo läuft bereits“ | das andere tangokilo beenden, dann „Erneut versuchen“ |
| Reiter meldet „nicht erreichbar“ | kurz warten, der Watchdog startet den Teil neu |
| „Installation unvollständig“ | Setup noch einmal ausführen, die Einstellungen bleiben |

## Telemetrie

| Problem | Ursache | Lösung |
|---|---|---|
| Port lässt sich nicht öffnen | INAV Configurator oder EdgeTX Companion hält ihn | dort trennen oder schließen |
| Port wird nicht gefunden | falscher USB-Modus | an der Funke USB Serial wählen |
| kaum Daten | Flugzeug aus oder Telemetrieverhältnis zu klein | einschalten, ELRS auf 1:8 |
| kein Startpunkt | zu wenig Satelliten | warten |
| Karte bleibt grau | kein Netz und nichts vorgeladen | zu Hause vorladen |

## Steuerung

| Problem | Ursache | Lösung |
|---|---|---|
| Schalter unten, keine Übernahme | Flugtest nicht bestanden | Reiter Flugtest zeigt, was fehlt |
| Freigaben plötzlich weg | Werte oder Belegung geändert | [Flugtest](Flugtest.md) wiederholen |
| Schalterstellung unbekannt | `tkping.lua` fehlt | über die Einrichtung kopieren |
| ESP32 gibt nichts aus | neu gestartet | Cockpit → Technik → Werkbank → Ausgabe neu verriegeln |

## Flugagent

| Problem | Lösung |
|---|---|
| spricht nicht | Einrichtung → Flugagent → Stimme laden, danach neu starten |
| Laden bricht ab | Internet prüfen und noch einmal drücken, Fertiges wird übersprungen |
| antwortet langsam | großes Sprachmodell weglassen, die meisten Fragen gehen ohne |

## Fehler melden

Im Programm unter **Einstellungen** → Fehler melden. Schreib, was passiert ist, und drück **Senden**. Auf Wunsch gehen
technische Angaben und Fehlerzeilen aus der Konsole mit. Was genau mitgeht, siehst du vorher. Positionen, Schlüssel und
Adressen nimmt das Programm heraus.

Mit GitHub-Konto geht es auch unter [Issues](https://github.com/tommsehurra/tangokilo-gcs/issues). Dort ist alles
öffentlich, also keine Zugangsdaten und keine Orte mitschicken.
