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
