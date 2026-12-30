# Cockpit

Das Cockpit (tk-pilot) zeigt den Flug und rechnet mit. Ganz oben steht immer, wer gerade fliegt.

## Aufbau

Links stehen die Werte: Höhe, Tempo, Steigen, Akku, Entfernung, Wind. Darunter liegt der künstliche Horizont. In der Mitte ist die
Karte. Rechts sind die Bereiche, jeder mit eigenen Unterseiten:

| Bereich | Unterseiten |
|---|---|
| Fliegen | **Befehle** (Kreis, Warteschleife, Überflug, Spirale, Suchmuster, Anflug, Spur zurück, Umkehr), **Follow**, **Kamera** |
| Route | **Punkte**, **Erstellen**, **Ändern**, **Profil**, **Dateien** |
| Thermik | **Suche**, **Wetter**, **Leistung** |
| Luft | **Verkehr**, **Freunde**, **Radar** |
| Flugagent | **Status**, **Fragen**, **Töne**, **Gelernt**, **Mehr**, **Claude** (Chat und Anträge) |
| Flugtest | **Stufen**, **Boden**, **Bericht**, siehe [Flugtest](Flugtest.md) |
| Technik | **Akku**, **Ruder**, **Karte** (vorladen), **Werkbank** (Kalibrieren), **Werte**, **Log** |

Bei der Höhe steht auch die Höhe über dem Boden. Kommt auf deinem Kurs in der nächsten Minute Gelände zu nahe, steht dort in Rot, in wie
vielen Sekunden. Ohne Geländedaten bleibt die Zeile leer.

Unter **Technik → Werte** siehst du Höhe, Tempo, Spannung, Funk und mehr als Kurven, bis zu 15 Minuten zurück.

Solange das Flugzeug scharf ist, schläft der Laptop nicht ein. Den Deckel musst du offen lassen.

## Routen

Unter **Route → Punkte** Punkte auf die Karte setzen. Ein Klick auf die Linie fügt einen dazwischen ein. Das Cockpit rechnet jede
Änderung sofort durch: Strecke, Zeit mit Wind, Energie, Akku am Ende, Kurvenradius, Zaun und Höhenband. Passt etwas nicht, steht es
daneben. Rückgängig geht mit dem Knopf oder Strg+Z.

Zusätzlich zu Höhe, Tempo und Aktion je Punkt:

| Feld | Wirkung |
|---|---|
| Kamera | stellt Kamera, Pan und Tilt beim Erreichen |
| Akku unter … % nach Hause | liegt der Akku am Punkt darunter oder ist er unbekannt, geht es nach Hause statt weiter |
| Wiederholen … × ab Punkt … | fliegt den Abschnitt so oft noch einmal |

- **Erstellen** macht aus wenigen Klicks eine Route: Fläche in Bahnen, Kreis, Acht, Suchquadrat oder Schrift.
- **Ändern** dreht, vergrößert, verschiebt, spiegelt oder kehrt die ganze Route um.
- **Profil** zeigt Route und Boden im Schnitt, warnt vor zu tiefen Stellen und verdecktem Funk und hebt zu tiefe Punkte auf Knopfdruck an.
- **Dateien** öffnet GPX, KML, INAV, Mission Planner und QGroundControl, auch auf die Karte gezogen, und speichert GPX, KML und INAV.

> [!WARNING]
> Die Geländedaten kennen keine Bäume, Masten und Häuser. Das Profil ersetzt den Blick auf die Strecke nicht.

Sind Lufträume geladen, steht darunter auch, durch welche die Route geht, mit Unter- und Obergrenze. Ist die Höhe nicht
eindeutig, heißt es „nicht sicher“. Das ist nur ein Hinweis, er sperrt nichts.

## Karte und Ebenen

Der Knopf **Karte** öffnet die Auswahl. Sie bleibt gespeichert.

| Auswahl | Was sie zeigt | Ohne Internet |
|---|---|---|
| Satellit, Topo | Grundkarte. Topo zeigt Wege, Höhenlinien und Orte | ja, wenn vorgeladen |
| Eigene Karte | Kachel-Dienst deiner Wahl | ja, wenn vorgeladen |
| Regen | letzte Stunde gemessen, 2 Stunden Vorhersage, dazu 7 Tage | nein |
| Unwetterwarnungen | Warnungen des Deutschen Wetterdienstes | nein |
| Wind | Vorhersage als Pfeile mit km/h, auch für 7 Tage, Höhe über Grund wählbar | letzter Stand |
| Flugzonen | Gebiete der Plattform dipul, alle oder nur Luftfahrt | letzter Stand |
| Lufträume | Umrisse von OpenAIP | ja, wenn geladen |

- **Zeitleiste:** erscheint mit Regen oder Wind. Daneben steht immer, ob das Bild gemessen oder vorhergesagt ist. **7 Tage** schaltet beide
  auf die Wochenvorhersage um. Ab dem vierten Tag ist sie grob.
- **Was gilt hier?** oder ein Rechtsklick in die Karte zeigt Zonen, Lufträume und Warnungen an dieser Stelle.
- **Lufträume** brauchen einen kostenlosen Schlüssel von openaip.net: **Einstellungen → Karte**, eintragen, Länder angeben, laden.

> [!WARNING]
> Zonen und Lufträume sind nicht verbindlich, und kurzfristige Sperrungen (NOTAM) fehlen. Verbindlich ist dipul.de.

**Eigene Karte:** „Eigene Karte hinzufügen“, Name und Adresse eintragen, zum Beispiel `https://karte.example/{z}/{x}/{y}.png`. Beachte die
Bedingungen des Dienstes, vor allem beim Vorladen.

Unter **Anzeigen** im selben Fenster schaltest du Flugverkehr, Freunde, Thermiksuche, Thermikkarte, Funkqualität und Flugspur.

Der Knopf **Orte** sucht nach Namen oder Koordinaten und merkt sich Stellen. Gemerkte Orte bleiben auf deinem Laptop.

Der Knopf **Messen** misst Strecken und Flächen: Punkte setzen, ziehen, fertig. Du siehst Länge und Richtung je Stück, die ganze
Strecke und die Luftlinie. Gehst du auf Punkt 1 zurück, wird daraus eine Fläche. Auf Start, Flugzeug und Wegpunkten rasten die Punkte ein.

## Karte vorladen

Am Platz fehlt oft das Netz. Zu Hause Grundkarte und Kartenausschnitt einstellen und unter **Technik → Karte** auf
**Sichtbares Gebiet vorladen** drücken.

## Verkehr

Gezeigt werden nur Luftfahrzeuge, die ihre Position senden (ADS-B oder FLARM) und die gerade empfangen werden. Ein
leerer Himmel auf der Karte heißt nicht, dass der Himmel leer ist. Ohne Telemetrie zeigt das Cockpit den
Verkehr rund um die Mitte der Karte.

## Follow

Das Flugzeug fliegt dem Handy hinterher, mit einstellbarem Abstand. Ist es schneller als du, dreht es einen Wartekreis.
Die Höhe richtet sich nach dem Gelände. Die nächsten Schritte stehen unter **Fliegen → Follow**, jeder lässt sich abbrechen. Abgebrochen
heißt immer: kreisen.

### Einem Freund folgen

Statt dem Handy kann es einem Freund mit Funkboard folgen: bei „Wem“ den Namen wählen, in der App genauso, oder „Folge meinem
Freund“ sagen. Dein eigenes Board muss erkannt sein und zur Telemetrie passen.

- Die Höhe ist hier der Versatz zum Freund, mindestens 25 m darüber oder darunter.
- Kommt ein Flugzeug mit Board zu nah, weicht deins aus. Ohne Signal kreist es, wo es gerade ist.

> [!WARNING]
> Kein Kollisionsschutz. Positionen sind auf einige Meter genau und kommen verspätet an. Sprecht es vorher ab, haltet beide Flugzeuge
> in Sicht und fangt mit viel Abstand und Höhenversatz an.

## Thermiksuche

TKSoar steigt mit Motor, gleitet ohne Motor durch das Suchgebiet und kreist, wenn es Aufwind findet. Dafür muss INAV
SOARING eingerichtet sein. Vorher unbedingt den Test unter [Sicherheit](Sicherheit.md) machen.

## Thermikkarte

Die Thermikkarte färbt ein, wo Thermik wahrscheinlich entsteht, gerechnet aus Landnutzung, Gelände und Sonne. Beim Start
ist sie aus. Du schaltest sie mit dem Knopf **Karte** unter „Anzeigen“ ein, die Auswahl bleibt gespeichert.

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
3. Cockpit, **Luft → Freunde**, Einrichten.

Kein Kollisionsschutz: GPS ist auf einige Meter genau. Abstand hältst du mit den Augen.

### Radar statt Telemetrie

Fällt die Telemetrie aus, zeigt das Funkboard im Flugzeug weiter, wo es ist: hellblau auf der Karte, mit Höhe, Tempo und Entfernung, im
Cockpit und in der App. Das passiert von selbst, sobald 6 Sekunden nichts mehr kommt. Akku, Modus und Lage kennt das Board nicht, sie
bleiben grau auf dem letzten Stand. Kommt die Telemetrie zurück, gilt sie sofort wieder. Gesteuert wird damit nichts.

- Unter **Luft → Radar** steht, ob der Ersatz bereit ist und wie weit er neben der Telemetrie liegt.
- „Telemetrie-Ausfall testen“ ebenda: Im Flug tut das Cockpit eine Minute lang so, als wäre die Telemetrie weg, und zeigt dein
  Flugzeug nur mit dem Radar. In Wirklichkeit läuft sie weiter, auch für Steuerung und Warnungen. Danach steht da, wie genau das Radar
  war. Der Test bricht ab, wenn das Radar nichts mehr hört, tk-pilot fliegt oder eine Warnung ansteht.
- Reißt die Telemetrie im Flug ab, meldet die App „fliegt weiter“ statt Absturz. Hört auch das Radar nichts mehr oder bewegt sich das
  Flugzeug nicht mehr, kommt die zweite Meldung mit der letzten Position.

## Position aus dem FPV-Bild

Zeigt dein OSD Breite und Länge, lernt das Programm im Flug, wo sie stehen. Reißt die Telemetrie ab, liest es sie weiter und zeigt die
Stelle als lila Kreis. Das hilft beim Wiederfinden, gesteuert wird damit nichts. Außerdem warnt der Flugagent, wenn das Bild schlecht wird.
