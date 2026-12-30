# Die Flugtag-Seite

Das Programmfenster zeigt die Flugtag-Seite. Alles liegt in Reitern:

| Reiter | Inhalt |
|---|---|
| tk-pilot | das [Cockpit](Cockpit.md) |
| Watchdog | Zustand aller Teile, Meldungen, [Selbstheilung](Watchdog.md) |
| Twitch | Dashboard des [Twitch-Agenten](Stream-und-Twitch.md) |
| Konsole | Ausgaben aller Programmteile |
| Planung | [Flugtage und Aufgaben](Planung.md) |

Der Punkt neben dem Namen zeigt, ob der Teil läuft.

## Obere Leiste

- **Watchdog-Status:** ein Satz, ob alles in Ordnung ist.
- **Einstellungen:** ein Menü für alles, siehe unten.
- **NOTAUS:** zweimal klicken. Schaltet nur die Steuerung durch das Programm ab, siehe [Watchdog](Watchdog.md).

## Einstellungen

Der Knopf **Einstellungen** neben NOTAUS öffnet ein Menü mit Suchfeld:

| Bereich | Inhalt |
|---|---|
| Stimme, Warntöne, Reden | wie der [Flugagent](Flugagent.md) spricht, was klingt, wann das Sprachmodell lädt |
| Verkehr | eingebaute und [eigene Quellen](Cockpit.md#eigene-quellen-für-verkehr) |
| Meldungen ans Handy | was die [App](Handy-App.md) meldet |
| Karte | Ausschnitt, Untergrund, Spur, Linien, Ringe, Verkehr und [Thermikkarte](Cockpit.md#thermikkarte) nach dem Start |
| Flug und Grenzen, Watchdog | alle Werte von tk-pilot und Watchdog, gelten nach dem nächsten Start |
| Einrichtung | jeder Schritt der [Einrichtung](Einrichtung.md), dazu [Werkzeuge](Werkzeuge.md) [Update](Updates-und-Daten.md) und Fehler melden |

![Einstellungsmenü, Bereich Verkehr](img/einstellungen.png)

Cockpit und NOTAUS laufen weiter, während das Menü offen ist.

## Tasten

| Taste | Wirkung |
|---|---|
| `Esc` | Abbruch: laufende Aufgabe beenden, abfangen, halten |
| `F2` | offenen Antrag freigeben |

## Ablauf am Platz

1. Laptop, Funke und, falls vorhanden, ESP32 anschließen. Handy-Hotspot einschalten.
2. tangokilo-gcs öffnen und warten, bis der Watchdog in Ordnung meldet.
3. Im Cockpit unter **Technik → Akku** die Kapazität prüfen.
4. Flugzeug einschalten. Der Startpunkt ist die Stelle, an der du zum ersten Mal scharf schaltest.
