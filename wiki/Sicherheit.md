# Sicherheit

Du bist der Pilot, auch wenn der Flugagent fliegt.

![Die Sicherheitsebenen](img/sicherheitsebenen.svg)

## Schutzebenen

| Ebene | Wirkung |
|---|---|
| Dein Schalter | zurück, und alle Kanäle gehören dir |
| Gültigkeitskanal | ohne gültiges Signal übernimmt die Funke nichts vom Programm |
| ESP32 | nach 0,15 s ohne Daten neutral, nach 1 s stumm |
| Grenzen | Umkreis, Höhenband, Mindesthöhe, Akku, Freigabestufe |
| Watchdog | NOTAUS bei unmöglichen Werten oder Kontrollverlust |
| INAV | Lagebegrenzung und Failsafe RTH |

## Wenn die Verbindung abreißt

Dann sieht das Programm nichts mehr und kann nicht steuern. Nach Hause fliegt das Flugzeug allein mit INAV, aber nur,
wenn Failsafe auf RTH steht. Teste das am Boden: Propeller ab, Funke aus, INAV muss Failsafe und RTH melden. INAV kennt
dabei kein Gelände. Stelle die RTH-Höhe so ein, dass sie über allen Hindernissen liegt.

Fällt nur die Telemetrie aus, während der Flugagent steuert, kreist das Flugzeug nach 6 Sekunden an Ort und Stelle. Kommen wieder
Werte, geht es weiter. Bleiben sie eine Minute weg, fliegt es heim.

Geht im Flug das USB-Kabel zum ESP32 ab, sagt das Programm es an und du fliegst mit der Funke. Nach dem Einstecken bleibt der Ausgang zu,
bis du **Ausgabe neu verriegeln** drückst oder gelandet und unscharf bist.

## Nach einer Aufgabe

Ist eine Aufgabe zu Ende, fliegt das Flugzeug 20 Sekunden geradeaus und kreist dann. Legst du den Schalter ohne Aufgabe um, hält es Kurs und
Höhe, bis du etwas anderes sagst. Nach **ABBRUCH** oder einem quittierten NOTAUS beginnt der Flugagent erst wieder, wenn du den Schalter
neu umlegst.

## Gelände im Funkstrahl

Ragt auf dem Weg ein Hügel in die Funkstrecke zwischen Startplatz und Flugzeug, steigt es vorher einmal und bleibt so hoch bis zur nächsten
Aufgabe. Dem Gelände folgt es nicht, und es kennt nur den Boden, keine Bäume und Häuser. Ausschalten: **Einstellungen → Funkzone**.

## Wenn der Akku knapp wird

Reicht er nur noch für den Heimweg, fliegt der Flugagent ohne Nachfrage heim, wenn er gerade steuert. Gibst du danach einen anderen
Befehl, gilt der. Ob das Flugzeug zu Hause kreist oder landet, bestimmt INAV mit `nav_rth_allow_landing`.

## Vor der Thermiksuche: SOARING-Test

Im Quellcode von INAV 8.0.1 gibt es einen Ablauf, bei dem ein Linkverlust während SOARING mit Motor-Stopp zum
**Unscharfschalten statt zu RTH** führen kann. Das ist am Flugzeug noch nicht bestätigt. Prüfe es selbst:

1. **Propeller ab**, Flugzeug fixiert, GPS-Empfang vorhanden.
2. Scharf schalten, NAV CRUISE und SOARING einschalten.
3. Funke ausschalten.

Meldet INAV RTH, ist alles gut. Schaltet es unscharf, benutze die Thermiksuche nicht.

## Regeln

In der EU-Kategorie „offen“ muss das Flugzeug in Sichtweite bleiben. Ob ein Flug mit Flugagent an deinem Platz erlaubt
ist, klärst du mit Verein oder Verband. Das hier ist keine Rechtsberatung.
