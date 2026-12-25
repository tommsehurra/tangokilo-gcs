# Cockpit

Das Cockpit (tk-pilot) zeigt den Flug und rechnet mit. Ganz oben steht immer, wer gerade fliegt.

## Aufbau

Links stehen die Werte: Höhe, Tempo, Steigen, Akku, Entfernung, Wind. In der Mitte ist die Karte. Rechts sind die
Reiter:

| Reiter | Inhalt |
|---|---|
| Befehle | Kreis, Warteschleife, Überflug, Spirale, Suchmuster, Anflug, Spur zurück, Umkehr |
| Route | Wegpunkte planen, speichern, fliegen |
| Funk | Claude-Chat (optional) und Verlauf der Anträge |
| Flugagent | Lage, Vorausschau, Gespräch, Warntöne |
| Soar | Thermiksuche, Suchgebiet, Thermik-Wetter |
| Verkehr | ADS-B und FLARM mit Warnstufen |
| Follow | dem Handy hinterherfliegen |
| Flugtest | Bodenabnahme und Flugstufen, siehe [Flugtest](Flugtest.md) |
| System | Werkbank-Test, Kalibrierung, Akku heute, Karte vorladen |

## Routen

Im Reiter Route Punkte auf die Karte setzen. Das Cockpit rechnet jede Änderung sofort durch: Strecke, Zeit mit Wind,
Energie, Akku am Ende, Kurvenradius, Zaun und Höhenband. Passt etwas nicht, steht es daneben.

## Karte vorladen

Am Platz fehlt oft das Netz. Zu Hause den Kartenausschnitt einstellen und unter System **Sichtbares Gebiet vorladen**
drücken.

## Verkehr

Gezeigt werden nur Luftfahrzeuge, die ihre Position senden (ADS-B oder FLARM) und die gerade empfangen werden. Ein
leerer Himmel auf der Karte heißt nicht, dass der Himmel leer ist.

## Follow

Das Flugzeug fliegt dem Handy hinterher, mit einstellbarem Abstand. Ist es schneller als du, dreht es einen Wartekreis.
Die Höhe richtet sich nach dem Gelände. Die nächsten Schritte stehen im Reiter, jeder lässt sich abbrechen. Abgebrochen
heißt immer: kreisen.

## Thermiksuche

TKSoar steigt mit Motor, gleitet ohne Motor durch das Suchgebiet und kreist, wenn es Aufwind findet. Dafür muss INAV
SOARING eingerichtet sein. Vorher unbedingt den Test unter [Sicherheit](Sicherheit.md) machen.
