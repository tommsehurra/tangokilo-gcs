# Flugtest

Bevor der Flugagent fliegt, prüft der Flugtest am echten Flugzeug, ob jede Achse und jeder Modus richtig wirkt.

![Ablauf der Flugtest-Sequenz](img/flugtest.svg)

## Bodenabnahme

Propeller ab, unscharf. Im Cockpit unter Flugtest oder am Handy unter **Mehr → Flugtest** Ruderrichtungen, Modi, Übergabe und Failsafe einzeln bestätigen. Dieser
Teil lässt sich nicht überspringen.

## Flugstufen

1. **Testflug scharf** wählen, selbst starten und über 80 m steigen.
2. Schalter runter. Die Stufe läuft allein durch.
3. Bei der ersten Auffälligkeit bricht sie ab, fängt ab und hält, bis du übernimmst.
4. Für die nächste Stufe den Schalter hochlegen, auf „Bereit für Stufe …“ warten und wieder runterlegen.

**Gas:** In ANGLE regelt INAV das Gas nicht, das macht das Programm. Es beginnt etwas über deinem Reisegas (`nav_fw_cruise_thr`) und gibt
mehr, wenn das Flugzeug sinkt oder langsamer wird. Reicht auch viel Gas nicht, bricht die Stufe ab. Lies deshalb vor dem ersten
Flugtest den `diff all` ein.

| Stufe | Inhalt |
|---|---|
| S0 | fünf Sekunden Übernahme, Flügel waagerecht |
| S1 | Achsen, erst kleine, dann mittlere Ausschläge |
| S2 | Modi CRUISE, LOITER, RTH |
| S3 | Kurs und Höhe |
| S4 | Einmessen |

**Einmessen (S4):** Das Programm fliegt rund zwei Minuten Kurven und Höhenwechsel und misst, wie stark sich dein Flugzeug auf
seine Befehle hin neigt. Weicht das ab, gleicht es das aus und fliegt eine Probe. Geht die schief, gelten die alten Werte. In INAV
ändert sich nichts. Kommt dein GPS spät an, rechnet das Programm danach mit der gemessenen Verzögerung. Dafür muss die Telemetrie schnell genug sein: bei ELRS 1:2, mit 1:8 fällt S4 durch.

**Dauer-Einmessen:** eingeschaltet unter **Flugtest → Bericht**, misst das Programm in jedem Flug weiter und passt den Wert in
kleinen Schritten an. **Gelerntes vergessen** stellt den Wert aus dem Flugtest wieder her.

## Erstflug-Log

Den ersten Flug, bei dem der Flugagent steuert, schreibt das Programm von allein mit. Nach der Landung liegt unter
**Flugtest → Bericht** eine Textdatei mit Auswertung, **Log speichern** legt sie ab. Orte stehen nur in Metern vom Start drin.
Hat er weniger als eine Minute gesteuert, wird auch der nächste Flug aufgezeichnet.

## Wann neu testen

Nach Änderungen an Kalibrierung, Ruderrichtungen, Modus-Werten oder Kanalbelegung verfallen die Freigaben von selbst. Auch
ein Update, das die Steuerung ändert, weist darauf hin.
