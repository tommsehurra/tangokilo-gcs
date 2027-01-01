# FPV-Bild

Das Bild des USB-Videoempfängers im Cockpit und am Handy.

1. Empfänger anstecken, **Einstellungen → FPV-Bild → Empfänger suchen**, den richtigen auswählen. Fehlt ffmpeg, dort laden.
2. tangokilo-gcs neu starten. Unter **Bild** erscheint die Vorschau.

Das Programm erkennt den Empfänger an seiner USB-Kennung, egal an welchem Anschluss, und verbindet sich nach einem Ausfall neu.
Benutzt wird nur das ausgewählte Gerät.

**Im Cockpit** liegt das Bild unten in der rechten Leiste. Ein Klick ins Bild tauscht es mit der Karte. Am Handy siehst du es in
der [Handy-App](Handy-App.md).

## Bildeinstellungen

| Einstellung | Wofür |
|---|---|
| Helligkeit, Kontrast, Farbe | flaues oder zu dunkles Bild |
| Rand abschneiden | schwarze oder flimmernde Ränder |
| Format | 4:3 oder 16:9, je nach Kamera |
| Rauschen glätten, Nachschärfen | schwaches Signal, weiches Bild |
| Kammstreifen entfernen | feine Querstreifen bei schnellen Bewegungen |
| Spiegeln, Auf den Kopf drehen | Kamera verkehrt herum eingebaut |
| Bild auswerten | warnt bei schlechtem Bild und liest die Position aus dem OSD mit, falls die Telemetrie ausfällt |

Glätten, Schärfen und Kammstreifen unterbrechen das Bild beim Umschalten für etwa zwei Sekunden. Alles andere wirkt sofort.

## Kein Bild

| Anzeige | Bedeutung |
|---|---|
| Windows sieht ihn an keinem USB-Anschluss, sucht weiter | nicht angesteckt oder kein Kontakt. Die Suche läuft, bis er da ist, das Bild kommt dann von selbst |
| Windows erkennt ein angestecktes USB-Gerät nicht, oder meldet einen Fehler | abziehen, 5 Sekunden warten, anderer Anschluss oder anderes Kabel |
| brach in 10 Minuten mehrmals weg | meist ein Wackelkontakt am Stecker, Kabel oder Hub |
| ein anderes Gerät ist neu da | der Empfänger meldet sich unter anderem Namen, einmal neu auswählen |
| kein Videosignal | Empfänger da, aber kein Bild von der Kamera |
| ein anderes Programm benutzt den Empfänger | das andere Programm schließen, oft ist es die Kamera-App |
