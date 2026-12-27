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
| Flugagent | wer fliegt, Aufgabe, Heimweg, Fragen |
| Soar | Thermiksuche, Suchgebiet, Thermik-Wetter |
| Kamera | Kamera 1 oder 2 wählen und schwenken, solange der Flugagent fliegt. Hier erlaubst du auch dem Chat das Schwenken |
| Verkehr | ADS-B und FLARM mit Warnstufen, Freunde in der Luft |
| Follow | dem Handy hinterherfliegen |
| Log | was das Cockpit gemacht und gemeldet hat |
| Flugtest | Bodenabnahme und Flugstufen, siehe [Flugtest](Flugtest.md) |
| System | Werkbank-Test, Kalibrierung, Akku heute, Karte vorladen |

## Routen

Im Reiter Route Punkte auf die Karte setzen. Das Cockpit rechnet jede Änderung sofort durch: Strecke, Zeit mit Wind,
Energie, Akku am Ende, Kurvenradius, Zaun und Höhenband. Passt etwas nicht, steht es daneben.

Sind Lufträume geladen, steht darunter auch, durch welche die Route geht, mit Unter- und Obergrenze. Ist die Höhe nicht
eindeutig, heißt es „nicht sicher“. Das ist nur ein Hinweis, er sperrt nichts.

## Karte und Ebenen

Der Knopf **Karte** öffnet die Auswahl. Sie bleibt gespeichert.

| Auswahl | Was sie zeigt | Ohne Internet |
|---|---|---|
| Satellit, Topo | Grundkarte. Topo zeigt Wege, Höhenlinien und Orte | ja, wenn vorgeladen |
| Regenradar | Regen der letzten Stunde und Vorhersage für 2 Stunden | nein |
| Unwetterwarnungen | Warnungen des Deutschen Wetterdienstes | nein |
| Wind | Vorhersage als Pfeile, Höhe über Grund wählbar | letzter Stand |
| Flugzonen | Gebiete der Plattform dipul, alle oder nur Luftfahrt | letzter Stand |
| Lufträume | Umrisse von OpenAIP | ja, wenn geladen |

- **Zeitleiste:** erscheint mit Regenradar oder Wind. Daneben steht immer, ob das Bild gemessen oder vorhergesagt ist.
- **Was gilt hier?** oder ein Rechtsklick in die Karte zeigt Zonen, Lufträume und Warnungen an dieser Stelle.
- **Lufträume** brauchen einen kostenlosen Schlüssel von openaip.net: **Einstellungen → Karte**, eintragen, Länder angeben, laden.

> [!WARNING]
> Zonen und Lufträume sind nicht verbindlich, und kurzfristige Sperrungen (NOTAM) fehlen. Verbindlich ist dipul.de.

Der Knopf **Messen** misst Strecken und Flächen: Punkte setzen, ziehen, fertig. Du siehst Länge und Richtung je Stück, die ganze
Strecke und die Luftlinie. Gehst du auf Punkt 1 zurück, wird daraus eine Fläche. Auf Start, Flugzeug und Wegpunkten rasten die Punkte ein.

## Karte vorladen

Am Platz fehlt oft das Netz. Zu Hause Grundkarte und Kartenausschnitt einstellen und unter System **Sichtbares Gebiet
vorladen** drücken.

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

## Thermikkarte

Die Thermikkarte färbt ein, wo Thermik wahrscheinlich entsteht, gerechnet aus Landnutzung, Gelände und Sonne. Beim Start
ist sie aus. Der Knopf **Thermikkarte** auf der Karte schaltet sie ein und aus. Soll sie immer gleich da sein:
**Einstellungen → Karte**.

## Eigene Quellen für Verkehr

Unter **Einstellungen → Verkehr** kommen zu ADS-B und FLARM bis zu 8 eigene Quellen dazu. Jedes Flugzeug erscheint
einmal, mit der frischesten Position aus allen Quellen.

1. Vorlage wählen oder Name und Adresse eintragen.
2. **Testen**. Dort steht, wie viele Flugzeuge die Adresse liefert.
3. **Hinzufügen**. Die Quelle gilt sofort und lässt sich jederzeit abschalten.

| Quelle | Adresse |
|---|---|
| eigener Empfänger (readsb, tar1090, dump1090-fa) | endet meist auf `/data/aircraft.json` |
| Dienst im Format von ADSBexchange | liefert `ac` |
| OpenSky | liefert `states` |

Platzhalter wie `{lat}` und `{lon}` ersetzt das Programm durch deine auf etwa 1 km gerundete Position. Ohne Platzhalter
erfährt die Quelle deine Position nicht.

## Freunde in der Luft

Mit [FormationFlight](https://github.com/FormationFlight/FormationFlight) (bis Version 5.0) sehen sich mehrere Flugzeuge gegenseitig im
OSD und hier auf der Karte. Dafür steckt am Laptop ein weiteres LilyGO LoRa32 v1.6 mit 433 MHz. Es hört nur zu.

1. Antenne anschrauben, dann erst anstecken.
2. **Einstellungen → ESP32 → Zweites Board**: Board suchen, Firmware aufspielen.
3. Reiter **Verkehr**, „Freunde in der Luft“, Einrichten.

Kein Kollisionsschutz: GPS ist auf einige Meter genau. Abstand hältst du mit den Augen.

### Radar statt Telemetrie

Fällt die Telemetrie aus, zeigt das Funkboard im Flugzeug weiter, wo es ist: hellblau auf der Karte, mit Höhe, Tempo und Entfernung, im
Cockpit und in der App. Das passiert von selbst, sobald 6 Sekunden nichts mehr kommt. Akku, Modus und Lage kennt das Board nicht, sie
bleiben grau auf dem letzten Stand. Kommt die Telemetrie zurück, gilt sie sofort wieder. Gesteuert wird damit nichts.

- Im Reiter **Verkehr** steht unter „Radar statt Telemetrie“, ob der Ersatz bereit ist und wie weit er neben der Telemetrie liegt.
- **Radar-Test** im Reiter **Flugagent**: Im Flug tut das Cockpit eine Minute lang so, als wäre die Telemetrie weg, und zeigt dein
  Flugzeug nur mit dem Radar. In Wirklichkeit läuft sie weiter, auch für Steuerung und Warnungen. Danach steht da, wie genau das Radar
  war. Der Test bricht ab, wenn das Radar nichts mehr hört, tk-pilot fliegt oder eine Warnung ansteht.
- Reißt die Telemetrie im Flug ab, meldet die App „fliegt weiter“ statt Absturz. Hört auch das Radar nichts mehr oder bewegt sich das
  Flugzeug nicht mehr, kommt die zweite Meldung mit der letzten Position.

## Position aus dem FPV-Bild

Zeigt dein OSD Breite und Länge, lernt das Programm im Flug, wo sie stehen. Reißt die Telemetrie ab, liest es sie weiter und zeigt die
Stelle als lila Kreis. Das hilft beim Wiederfinden, gesteuert wird damit nichts. Außerdem warnt der Flugagent, wenn das Bild schlecht wird.
