<p align="center"><img src="wiki/img/icon.png" width="96" alt=""></p>

# tangokilo-gcs

Bodenstation für Modellflugzeuge mit INAV, ELRS und EdgeTX. Ein Windows-Programm, ein Fenster: Karte, Telemetrie,
Planung, Überwachung, Stream-Overlay und auf Wunsch ein Flugagent, der unter deiner Aufsicht fliegt.

**[⬇ Herunterladen](https://github.com/tommsehurra/tangokilo-gcs/releases)** · **[Wiki](wiki/Home.md)** ·
[Installation](wiki/Installation.md) · [Fehlersuche](wiki/Fehlersuche.md)

> **Beta.** Vor allem die Steuerung ist noch nicht an vielen Flugzeugen erprobt. Lies [Sicherheit](wiki/Sicherheit.md),
> bevor du sie einschaltest. Ohne Steuerung zeigt und rechnet das Programm nur.

## Tutorial

[![Tutorial ansehen, 8 Minuten](wiki/img/tutorial.jpg)](https://tangokilo.de/#tutorial)

**[▶ tangokilo-gcs erklärt](https://tangokilo.de/#tutorial)**: installieren, einrichten, Cockpit, Flugagent und Handy-App in 8 Minuten. Deutsch
gesprochen, Untertitel auf Deutsch und Englisch, jedes Kapitel einzeln anspringbar. Stimme: elevenlabs.io

![Das Cockpit im Simulator, Höhenprofil einer Route](wiki/img/flugtag.png)

## Was es kann

| Bereich | Kurz gesagt | Mehr |
|---|---|---|
| **Cockpit** | Karte, Flugdaten, Routen mit Zeit, Akku und Höhenprofil, Wetter und Lufträume, Verkehr (ADS-B, FLARM) | [Cockpit](wiki/Cockpit.md) |
| **Planung** | Wetter für 7 Tage, Aufgaben, Ergebnisse | [Planung](wiki/Planung.md) |
| **Flugagent** | Vorausschau, Warntöne und Ansagen, fliegt Routen, folgt dem Handy, antwortet auf Fragen | [Flugagent](wiki/Flugagent.md) |
| **Watchdog** | überwacht alle Programmteile, startet sie neu, NOTAUS | [Watchdog](wiki/Watchdog.md) |
| **Handy-App** | Karte, Meldungen, Steuern, Flugzeug wiederfinden (Android) | [Handy-App](wiki/Handy-App.md) |
| **Stream** | OBS-Overlay, Twitch-Agent mit Chat-Befehlen | [Stream und Twitch](wiki/Stream-und-Twitch.md) |
| **Werkzeuge** | Offline-Karten für die Funke, Flugpfad-Viewer | [Werkzeuge](wiki/Werkzeuge.md) |

## Voraussetzungen

- Windows 10 oder 11 (64 Bit)
- Funke mit EdgeTX und USB-Kabel, Telemetrie über ELRS
- Flugzeug mit INAV und GPS
- für die Steuerung zusätzlich ein ESP32-DevKitC
- für die Handy-App ein Android-Handy

Zum Ausprobieren reicht der Laptop, siehe [Simulator](wiki/Installation.md#ohne-hardware-ausprobieren).

## Loslegen

1. Unter [Releases](https://github.com/tommsehurra/tangokilo-gcs/releases) die Datei `tangokilo-gcs-…-setup.exe` laden.
2. Installieren. Adminrechte sind nicht nötig.
3. **tangokilo-gcs** auf dem Desktop öffnen. Die Einrichtung führt durch alles Weitere, jeder Schritt lässt sich
   überspringen und später nachholen.

Das Programm ist nicht signiert, deshalb kann Windows beim Installieren warnen. Lade es nur von dieser Seite.

## Lizenz und Haftung

[MIT](https://opensource.org/license/mit), ohne Gewährleistung. Du bist als Pilot verantwortlich, auch wenn der
Flugagent fliegt. Lizenzen mitgelieferter Software stehen nach der Installation in `LIZENZEN.txt`.
