# Watchdog

Der Watchdog überwacht alle Programmteile und die Telemetrie.

## NOTAUS

Oben rechts, zweimal klicken. Oder vom gekoppelten Handy.

Der NOTAUS schaltet nur die Steuerung durch das Programm ab. Das Flugzeug gehört dann wieder dir: Ab diesem Moment
gelten deine Knüppel, auch das Gas. Telemetrie, Karte und Stream laufen weiter. Erst **Notaus quittieren** gibt die Steuerung wieder frei.

Der Watchdog löst ihn auch selbst aus, wenn die Telemetrie unmögliche Werte zeigt oder das Flugzeug unter Steuerung
nicht macht, was es soll.

## Selbstheilung

Stürzt ein Teil ab oder hängt er, startet der Watchdog ihn neu. Nach zwei Versuchen meldet er sich bei dir. Ist das
Flugzeug scharf, fasst er Relay und Cockpit nur an, wenn sie wirklich tot sind.

Am Boden holt er außerdem beschädigte Programmdateien aus der Installation zurück, startet Teile nach, die beim Start nicht
hochkamen, und findet die Funke, wenn sie an einem anderen USB-Anschluss steckt. Fällt der Watchdog selbst aus, startet ihn
das Programmfenster neu.

## Meldungen

Unter jeder Meldung steht die Ursache und was hilft. Gelbe Warnungen lassen sich ausblenden, Alarme nicht. Welche
Meldungen aufs Handy gehen, stellst du unter **Einstellungen → Meldungen ans Handy** ein.

Kennst du die Ursache selbst, trag sie bei der Meldung ein. Der Watchdog prüft sie und fasst Meldungen mit derselben Ursache
zusammen, zum Beispiel „ESP32 nicht verbunden“ und „COM7 lässt sich nicht öffnen“. **Trennen** löst eine falsche Verbindung.

## Trainer-Signal

Der ESP32 schaltet seinen Ausgang ab, wenn das Programm länger als eine Sekunde nichts schickt, etwa weil der Laptop
überlastet ist. Du fliegst dann mit der Funke, der Flugagent kann nicht übernehmen.

| Lage | Was passiert |
|---|---|
| am Boden, unscharf | der Ausgang geht nach wenigen Sekunden von selbst wieder an, der Watchdog meldet es |
| scharf oder in der Luft | nichts geht von selbst an. Alarm, Ansage und ein rotes Feld im Cockpit |
| viertes Mal in 10 Minuten | der Ausgang bleibt zu, die Meldung nennt den Grund. Danach **Ausgabe neu verriegeln** |
| nach einem NOTAUS | bleibt aus, bis du ihn quittierst |

„Unscharf“ muss die Telemetrie sagen. Ohne Telemetrie gibst du den Ausgang von Hand frei.

## Absturzalarm

Reißt die Telemetrie im Flug ab und kommt nicht wieder, geht ein Alarm an die gekoppelten Handys. Die App öffnet dann
den Finder. Sieht das [Radar](Cockpit.md#radar-statt-telemetrie) das Flugzeug noch, meldet er „fliegt weiter“ und erst danach, wenn auch das
Radar nichts mehr hört.
