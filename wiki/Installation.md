# Installation

## Voraussetzungen

- Windows 10 oder 11 (64 Bit)
- Microsoft Edge WebView2, bei Windows 11 normalerweise schon dabei. Fehlt es, bietet das Programm den Download an.
- Für Stimme und Sprachmodell des Flugagenten: Internet beim Einrichten, für das große Sprachmodell 16 GB Arbeitsspeicher

## Installieren

1. Unter [Releases](https://github.com/tommsehurra/tangokilo-gcs/releases) `tangokilo-gcs-…-setup.exe` laden.
2. Die Datei öffnen. Sie installiert nur für dich, Adminrechte sind nicht nötig.
3. Das Programm ist nicht signiert. Windows kann deshalb warnen. Prüfe, dass die Datei wirklich von der Release-Seite
   stammt, bevor du fortfährst.

Danach liegt **tangokilo-gcs** auf dem Desktop und im Startmenü.

## Starten und beenden

Ein Doppelklick öffnet das Programmfenster. Es startet alle gewählten Teile und zeigt dann die
[Flugtag-Seite](Flugtag-Seite.md). Beim ersten Mal kommt vorher die [Einrichtung](Einrichtung.md).

Das X schließt nur das Fenster. Alles läuft weiter, damit im Flug nichts ausfällt. Richtig beenden: Rechtsklick auf das
Symbol im Infobereich neben der Uhr, dann **Beenden**. Ist das Flugzeug in der Luft, fragt das Programm vorher nach.

## Ohne Hardware ausprobieren

Beim ersten Start auf **Ausprobieren** klicken. Später: Einstellungen → Werkzeuge → **Simulator**. Statt deiner Funke
liefert dann ein Simulator die Daten, auch ein erfundenes zweites Flugzeug.

- Oben steht die ganze Zeit eine schwarze Leiste mit **Simulator beenden**.
- Der Watchdog meldet den Simulator als Alarm. Das ist Absicht: So fliegt niemand aus Versehen mit erfundenen Werten.
- Der Simulator hat eigene Daten und eigene Einstellungen. Dein Logbuch bleibt sauber, und was du dort unter „Flug und
  Grenzen“ änderst, gilt nur im Simulator.
- Stream, Twitch und Handy-App sind solange getrennt. Das OBS-Overlay zeigt erfundene Werte.
- Ist dein Flugzeug scharf oder in der Luft, startet der Simulator nicht.

Der Simulator ersetzt keinen Testflug.

## Deinstallieren

Windows-Einstellungen → Apps → tangokilo-gcs. Du wirst gefragt, ob auch deine Einstellungen und Flugdaten weg sollen.
