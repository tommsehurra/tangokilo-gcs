# tangokilo-gcs

tangokilo-gcs ist eine Bodenstation für Modellflugzeuge mit INAV. Das Programm liest die Telemetrie aus der Funke und
gibt sie an alles weiter, was sie braucht: Cockpit, Watchdog, Stream-Overlay und Handy.

```mermaid
flowchart LR
    F["Flugzeug (INAV)"] -- "ELRS" --> T["Funke (EdgeTX)"]
    T -- "USB" --> R["Relay"]
    R --> C["Cockpit und Flugagent"]
    R --> W["Watchdog"]
    R --> O["OBS-Overlay"]
    W --> H["Handy-App"]
    C -. "nur mit Steuerung" .-> E["ESP32"] -. "Trainer-Eingang" .-> T
```

## Anfangen

[![Tutorial ansehen, 8 Minuten](img/tutorial.jpg)](https://github.com/tommsehurra/tangokilo-gcs#tutorial)

Am schnellsten geht es mit dem **[Tutorial](https://github.com/tommsehurra/tangokilo-gcs#tutorial)**: 8 Minuten, jedes Kapitel einzeln anspringbar.

1. [Installation](Installation.md)
2. [Einrichtung](Einrichtung.md)
3. [Die Flugtag-Seite](Flugtag-Seite.md)

## Benutzen

- [Cockpit](Cockpit.md)
- [Planung](Planung.md)
- [Flugagent](Flugagent.md)
- [Watchdog](Watchdog.md)
- [Handy-App](Handy-App.md)
- [Stream und Twitch](Stream-und-Twitch.md)
- [Werkzeuge](Werkzeuge.md)

## Steuern lassen

- [Steuerung einrichten](Steuerung-einrichten.md)
- [Flugtest](Flugtest.md)
- [Sicherheit](Sicherheit.md)

## Nachschlagen

- [Updates und Daten](Updates-und-Daten.md)
- [Fehlersuche](Fehlersuche.md)
- [Glossar](Glossar.md)
