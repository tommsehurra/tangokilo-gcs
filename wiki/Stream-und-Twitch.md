# Stream und Twitch

Beides ist optional: beim Einrichten **Streamen** wählen, später Einstellungen → **Module**.

## Der Reiter Twitch

Ist das Modul Twitch an, gibt es auf der Flugtag-Seite den Reiter Twitch. Dort steuerst du den Stream:

| Karte | Wofür |
|---|---|
| Vorhersagen, Umfragen | starten und auswerten, erst ab dem Affiliate-Status |
| Overlay & Test | Test-Einblendung senden, Overlays ansehen, Rangliste einpassen |
| Spotify | was läuft, Song-Wünsche |
| Intro-Video | Videos hochladen, Reihenfolge |
| Live-Delay, Start | Bild und Daten gleich verzögern, Einblendung beim Scharfschalten |
| Chat-Kamera | ob Zuschauer die Kamera schwenken dürfen |
| Protokoll | was der Twitch-Agent gemacht hat |

## Overlay in OBS

In OBS eine Quelle **Browser** anlegen, 1920 × 1080:

| Quelle | Adresse |
|---|---|
| Telemetrie | `http://127.0.0.1:8600/` |
| Flugagent und Aufgaben | `http://127.0.0.1:8710/obs` |
| Einblendungen aus Twitch | `http://127.0.0.1:8750/overlay` |
| Start-Einblendung beim Scharfschalten | `http://127.0.0.1:8750/start` |
| Spotify | `http://127.0.0.1:8750/player` |

Die Telemetrie-Leiste sitzt oben links in der Quelle. Anpassen über die Adresse, zum Beispiel
`http://127.0.0.1:8600/?scale=1.5&cells=6`:

| Zusatz | Wirkung |
|---|---|
| `scale=1.5` | Größe |
| `layout=column` | senkrecht statt waagerecht |
| `cells=6` | Zellenzahl fest, statt aus der Spannung geschätzt |
| `units=imperial` | mph, Fuß, Meilen |
| `lang=en` | englische Beschriftung |

Der Pfeil bei „Home“ zeigt vom Flugzeug aus nach Hause, oben heißt geradeaus.

## FPV-Bild

Das Bild des USB-Videoempfängers im Cockpit und in OBS gleichzeitig. Den Empfänger öffnet nur das Programm, OBS bekommt das
reine Kamerabild als Quelle „tk-FPV“.

1. Empfänger anstecken, **Einstellungen → FPV-Bild → Empfänger suchen**, den richtigen auswählen. Fehlt ffmpeg, dort laden.
2. OBS schließen oder die alte Kamera-Quelle deaktivieren, tangokilo-gcs neu starten. Unter **Bild** erscheint die Vorschau.
3. OBS starten, unter **Einstellungen → OBS** den WebSocket einschalten, dann **In OBS einrichten**. „tk-FPV“ liegt danach
   genau dort, wo die alte Quelle war. Die alte bleibt ausgeblendet liegen.

Das Programm erkennt den Empfänger an seiner USB-Kennung, egal an welchem Anschluss, und verbindet sich nach einem Ausfall neu.
Benutzt wird nur das ausgewählte Gerät. Der Live-Delay gilt für die OBS-Quelle, das Bild im
Cockpit kommt sofort.

**Bildeinstellungen** stehen unter der Vorschau und gelten für Cockpit, OBS und Handy:

| Einstellung | Wofür |
|---|---|
| Helligkeit, Kontrast, Farbe | flaues oder zu dunkles Bild |
| Rand abschneiden | schwarze oder flimmernde Ränder |
| Format | 4:3 oder 16:9, je nach Kamera. In OBS ziehst du die Quelle stattdessen auf die passende Größe |
| Rauschen glätten, Nachschärfen | schwaches Signal, weiches Bild |
| Kammstreifen entfernen | feine Querstreifen bei schnellen Bewegungen |
| Spiegeln, Auf den Kopf drehen | Kamera verkehrt herum eingebaut |

Glätten, Schärfen und Kammstreifen unterbrechen das Bild beim Umschalten für etwa zwei Sekunden, auch im Stream. Alles andere
wirkt sofort.

**Koordinaten abdecken** ist ab Werk an: Stehen Breite und Länge im OSD, liegt in OBS ein Balken in der Farbe des Bildes darüber.
Cockpit und Handy zeigen sie weiter. Die Stelle findet das Programm selbst. Ohne OSD bleibt das Bild scharf. Taucht eines auf, ist es für ein paar Sekunden unscharf,
damit nie etwas zu lesen ist. Gibst du den Empfänger direkt an OBS, gibt es keinen Balken.

**Im Cockpit** liegt das Bild unten in der rechten Leiste. Ein Klick ins Bild tauscht es mit der Karte.

| Anzeige | Bedeutung |
|---|---|
| Windows sieht ihn an keinem USB-Anschluss, sucht weiter | nicht angesteckt oder kein Kontakt. Die Suche läuft, bis er da ist, das Bild kommt dann von selbst |
| Windows erkennt ein angestecktes USB-Gerät nicht, oder meldet einen Fehler | abziehen, 5 Sekunden warten, anderer Anschluss oder anderes Kabel |
| brach in 10 Minuten mehrmals weg | meist ein Wackelkontakt am Stecker, Kabel oder Hub |
| ein anderes Gerät ist neu da | der Empfänger meldet sich unter anderem Namen, einmal neu auswählen |
| kein Videosignal | Empfänger da, aber kein Bild von der Kamera |
| ein anderes Programm benutzt den Empfänger | meist hält OBS ihn noch in der alten Quelle fest |

**Empfänger direkt an OBS geben** macht alles rückgängig. Steckt der Empfänger dann an einem anderen Anschluss, trägt das
Programm ihn in OBS neu ein.

Am Handy siehst du das Bild in der [Handy-App](Handy-App.md).

**Schutz:** Solange OBS läuft, ist das Programmfenster in Streams, Aufnahmen und Screenshots unsichtbar. Das braucht Windows 10
ab Version 2004, ältere zeigen eine schwarze Fläche. Abschalten geht auf derselben Seite.

## OBS auf einem anderen Rechner

Einstellungen → OBS → **OBS läuft auf einem anderen Rechner** einschalten und das Programm neu starten. In OBS statt
`127.0.0.1` die Adresse des Laptops nehmen. Das gilt für die Telemetrie, die übrigen Quellen gibt es nur auf dem Laptop
selbst.

## Bild und Daten gleich verzögern

Das FPV-Bild kommt später an als die Telemetrie. Im Reiter Twitch unter Live-Delay stellst du die Verzögerung ein. Mit
aktiviertem OBS-WebSocket (OBS → Werkzeuge → WebSocket-Server-Einstellungen) setzt das Programm sie selbst.

## Twitch verbinden

Einrichtung → Twitch → **Mit Twitch verbinden**. Den angezeigten Code auf `twitch.tv/activate` eingeben.

| Befehl | Antwort |
|---|---|
| `!help` | alle Befehle |
| `!download` | Link zur Downloadseite des Programms, in der Befehlstafel abschaltbar |
| `!stats`, `!speed`, `!hoehe`, `!dist`, `!akku` | Flugdaten |
| `!aufgabe`, `!plan`, `!wahl <n>` | Aufgaben des Flugagenten, Abstimmung |
| `!einsteigen`, `!aussteigen` | Watchtime sammeln, nur wenn der Stream live ist. Rangliste unter `/leaderboard` |
| `!song`, `!request Lied, Künstler` | Spotify: aktueller Titel, Wunsch. Ohne Künstler das passendste Lied, ein Spotify-Link geht auch |
| `!cam links/rechts/hoch/runter` | Kamera, nur wenn du es erlaubst. Geht es gerade nicht, nennt der Chat den Grund |

Umfragen und Vorhersagen erlaubt Twitch erst ab dem Affiliate-Status.
