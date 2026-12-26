# Flugagent

Der Flugagent ist alles, was in tangokilo-gcs selbst mitdenkt, spricht und fliegt. Angesprochen wird er als „Hilde“.

## Ohne Steuerung

Auch wenn du selbst fliegst, schaut der Flugagent mit:

- **Vorausschau:** Heimweg gegen den Wind, Umkehrpunkt, Reichweite des Links, Gelände, Dämmerung.
- **Warntöne:** Die Zahl der Pulse sagt, wie dringend es ist. Ein Puls Hinweis, zwei Achtung, drei Warnung, fünf Alarm.
  Die Melodie sagt, worum es geht.
- **Ansagen:** spricht aus, was knapp wird.

## Stimme und Verstehen laden

**Einstellungen** → Einrichtung → **Flugagent**:

| Auswahl | Größe etwa | Wirkung |
|---|---|---|
| Stimme | 200 MB | Ansagen und Antworten werden gesprochen |
| Umschreibungen verstehen | 120 MB | versteht auch anders formulierte Fragen |
| Freie Antworten formulieren | 2,5 GB | kleines Sprachmodell, sinnvoll ab 16 GB Arbeitsspeicher |

Danach tangokilo-gcs einmal beenden und neu starten. Alles läuft offline auf dem Laptop und kostet nichts.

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

## Wann er fliegt

Nur wenn die [Steuerung](Steuerung-einrichten.md) eingerichtet ist, der [Flugtest](Flugtest.md) bestanden ist und dein
Schalter unten steht. Dann fliegt er Routen, Befehle, geplante Aufgaben oder folgt dir.

| Situation | Verhalten |
|---|---|
| Schalter zurück | du fliegst sofort selbst |
| Schalter wieder unten | kurz kreisen, dann weiter |
| Akku, Link, GPS oder Wind werden zum Problem | anhalten, kreisen, dich fragen |
| alle Aufgaben fertig | Kurs und Höhe halten |

## Was er nie tut

Scharf schalten, am Boden einen Motor starten, landen, ohne Stabilisierung fliegen (MANUAL oder ACRO), Grenzen ändern.
Das Sprachmodell formuliert nur Antworten. Es hat keinen Weg zu den Steuerbefehlen.
Auch auf Zuruf steuert er nichts: Auf „Flieg nach Hause“ nennt er dir den richtigen Knopf.

## Sprachmodell und Arbeitsspeicher

Das Sprachmodell braucht etwa 3,5 GB freien Arbeitsspeicher. Unter **Einstellungen → Sprachmodell** wählst du:

| Wahl | Wirkung |
|---|---|
| bei Bedarf | lädt bei der ersten Frage, die es braucht. Die Antwort kommt dann von selbst nach. Nach 10 Minuten Ruhe wird der Speicher wieder frei |
| immer | lädt nach dem Start |
| nie | der Flugagent antwortet nur aus seinen festen Antworten und der Hilfe |

Im Flug wird nie geladen.
