# Flugagent

Der Flugagent ist alles, was in tangokilo-gcs selbst mitdenkt, spricht und fliegt. Angesprochen wird er als „Hilde“.

## Ohne Steuerung

Auch wenn du selbst fliegst, schaut der Flugagent mit:

- **Vorausschau:** Heimweg gegen den Wind, Umkehrpunkt, Reichweite des Links, Gelände, Dämmerung.
- **Beste Höhe für den Heimweg:** aus Höhenwind, Strecke und Gelände. Er sagt sie an, stellt aber nichts um.
- **Warntöne:** Die Zahl der Pulse sagt, wie dringend es ist. Ein Puls Hinweis, zwei Achtung, drei Warnung, fünf Alarm.
  Die Melodie sagt, worum es geht.
- **Ansagen:** spricht aus, was knapp wird.

## Stimme und Verstehen laden

**Einstellungen** → Einrichtung → **Flugagent**:

| Auswahl | Größe etwa | Wirkung |
|---|---|---|
| Stimme | 250 MB | Ansagen und Antworten werden gesprochen |
| Umschreibungen verstehen | 120 MB | versteht auch anders formulierte Fragen |
| Freie Antworten formulieren | 2,5 GB | kleines Sprachmodell, sinnvoll ab 16 GB Arbeitsspeicher |

Danach tangokilo-gcs einmal beenden und neu starten. Diese drei laufen offline auf dem Laptop und kosten nichts.

## Fragen stellen

Am einfachsten über die [Handy-App](Handy-App.md): Mikrofon antippen und fragen.

- „Reicht der Akku noch für zwei Kilometer?“
- „Wie ist der Wind?“
- „Wo ist der nächste Verkehr?“
- „Was ist RTH?“
- „Sind wir startklar?“ oder „Aus welcher Richtung lande ich?“
- „Bin ich live?“, „Kommt das Bild an?“, „Warum ist der Laptop langsam?“
- „Was mache ich, wenn der Link abreißt?“ oder „Wie lagere ich einen LiPo?“
- „Erinnere mich in zehn Minuten“ oder „Was sind 15 m/s in km/h?“
- „Fass dich kurz.“ oder „Sprich lauter.“

## Auf Zuruf fliegen

Sag, was er tun soll. Er fliegt sofort los, ohne Freigabe-Knopf, und sagt zurück, was er verstanden hat. Dein Schalter muss unten
sein. Ist er es nicht, sagt er das; leg ihn um und sag „jetzt“.

- „Flieg nach Hause“, „Komm zu mir“, „Folge mir“
- „Dreh dich fünfmal im Kreis, 100 Meter Durchmesser“
- „Steig auf 800 Meter“, „Geh 200 Meter tiefer“
- „Flieg zwei Kilometer nach Norden, dann drei Kreise und dann nach Hause“
- „Halt die Position“, „Dreh um“, „Flieg eine Acht“, „Such Thermik“, „Bereite den Anflug vor“
- „Stopp“ bricht immer alles ab

Alle eingestellten Grenzen gelten weiter. Bei Fragen, „nicht“ und „wenn“ fliegt er nichts. Reicht der Akku für eine Strecke nicht hin
und zurück, fragt er nach. Ausschalten kannst du das unter **Einstellungen → Reden**.

## Selbst denken

Mit einem großen Sprachmodell im Internet denkt der Flugagent bei jedem Satz selbst: Er versteht auch freie Formulierungen, behält den
Faden, sieht Werte selbst nach und merkt sich, was du erzählst. Ohne das Modell antwortet er aus festen, geprüften Antworten.

1. Bei [Groq](https://console.groq.com/keys) ein Konto anlegen, kostenlos und ohne Kreditkarte. Unter 18 macht das ein Elternteil.
2. Den Schlüssel unter **Einstellungen → Flugagent → Frei reden** eintragen.

Fragen zum Programm und nach Flugwerten beantwortet er immer aus geprüften Texten und Messwerten. Frei formulierte Antworten liest ein zweites
Sprachmodell gegen die Fakten. Hält eine nicht stand, sagt er, dass er es nicht sicher weiß. Irren kann er sich trotzdem: Was mit Sicherheit zu
tun hat, prüfst du selbst.

Positionen werden entfernt, bevor etwas rausgeht. Ohne Schlüssel geht alles andere wie gewohnt.
„Merk dir, dass …“, „Was hast du dir gemerkt?“ und „Vergiss das mit …“ gehen immer. Die Liste steht unter **Einstellungen → Reden**.

Von selbst meldet er sich zur Begrüßung, bei Rekorden und nach auffälligen Flügen. Auch das schaltest du dort aus.

## Wann er fliegt

Nur wenn die [Steuerung](Steuerung-einrichten.md) eingerichtet ist, der [Flugtest](Flugtest.md) bestanden ist und dein
Schalter unten steht. Dann fliegt er Routen, Befehle, geplante Aufgaben oder folgt dir.

| Situation | Verhalten |
|---|---|
| Schalter zurück | du fliegst sofort selbst |
| Schalter wieder unten | kurz kreisen, dann weiter |
| Akku, Link, GPS oder Wind werden zum Problem | anhalten, kreisen, dich fragen; bei knappem Akku von allein heim |
| alle Aufgaben fertig | Kurs und Höhe halten |

## Was er nie tut

Scharf schalten, am Boden einen Motor starten, aufsetzen, ohne Stabilisierung fliegen (MANUAL oder ACRO), Grenzen ändern.
Von selbst fliegt das Sprachmodell nie etwas. Es darf nur deinen Auftrag weitergeben, und der geht durch dieselben Prüfungen wie ein
Knopf im Cockpit.

## Sprachmodell und Arbeitsspeicher

Das Sprachmodell auf dem Laptop braucht etwa 3,5 GB freien Arbeitsspeicher. Unter **Einstellungen → Reden** wählst du:

| Wahl | Wirkung |
|---|---|
| bei Bedarf | lädt bei der ersten Frage, die es braucht. Die Antwort kommt dann von selbst nach. Nach 10 Minuten Ruhe wird der Speicher wieder frei |
| immer | lädt nach dem Start |
| nie | der Flugagent antwortet nur aus seinen festen Antworten und der Hilfe |

Im Flug wird nie geladen.
