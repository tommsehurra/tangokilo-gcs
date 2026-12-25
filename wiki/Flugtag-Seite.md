# Die Flugtag-Seite

Das Programmfenster zeigt die Flugtag-Seite. Alles liegt in Reitern:

| Reiter | Inhalt |
|---|---|
| tk-pilot | das [Cockpit](Cockpit.md) |
| Watchdog | Zustand aller Teile, Meldungen, [Selbstheilung](Watchdog.md) |
| Twitch | Dashboard des [Twitch-Agenten](Stream-und-Twitch.md) |
| Konsole | Ausgaben aller Programmteile |
| Planung | [Flugtage und Aufgaben](Planung.md) |
| Einstellungen | Grenzen, Modi und Werte des Flugzeugs |
| Agenten | Kennzahlen zu Flugagent und Watchdog |
| tangokilo-gcs | [Einrichtung](Einrichtung.md), [Werkzeuge](Werkzeuge.md), [Updates](Updates-und-Daten.md) |

Der Punkt neben dem Namen zeigt, ob der Teil läuft.

## Obere Leiste

- **Watchdog-Status:** ein Satz, ob alles in Ordnung ist.
- **Zahnrad:** alles, was nicht fliegt. Stimme, Lautstärke, Warntöne und welche Meldungen aufs Handy gehen.
- **NOTAUS:** zweimal klicken. Schaltet nur die Steuerung durch das Programm ab, siehe [Watchdog](Watchdog.md).

## Tasten

| Taste | Wirkung |
|---|---|
| `Esc` | Abbruch: laufende Aufgabe beenden, abfangen, halten |
| `F2` | offenen Antrag freigeben |

## Ablauf am Platz

1. Laptop, Funke und, falls vorhanden, ESP32 anschließen. Handy-Hotspot einschalten.
2. tangokilo-gcs öffnen und warten, bis der Watchdog in Ordnung meldet.
3. Im Cockpit unter System **Akku heute** prüfen.
4. Flugzeug einschalten. Der Startpunkt wird beim ersten guten GPS-Empfang gesetzt.
