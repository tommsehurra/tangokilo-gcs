# Glossar

| Begriff | Bedeutung |
|---|---|
| **ACRO** | INAV-Modus ohne Lagestabilisierung (nur Drehraten). tk-pilot wählt ihn im Flug nie |
| **ADS-B** | Positionsaussendung von Luftfahrzeugen (Transponder); Quelle für die Verkehrsanzeige |
| **ANGLE** | INAV-Modus mit Lagestabilisierung: Knüppel = Ziel-Lagewinkel, INAV begrenzt Quer-/Nicklage |
| **Antrag** | von Claude angeforderte Aktion; gilt nur nach Freigabe im Cockpit (F2), verfällt nach 20 s |
| **AUX-Port** | serieller Anschluss der Funke; hier für den SBUS-Trainer-Eingang |
| **CPA** | Closest Point of Approach – nächste Annäherung zweier Flugbahnen |
| **CRSF** | Crossfire-Protokoll; Telemetrie- und Steuerformat, das ELRS nutzt |
| **EdgeTX** | Betriebssystem der Funke |
| **ELRS** | ExpressLRS – Funkstrecke zwischen Funke und Flugzeug |
| **ESP32** | Mikrocontroller, der die Kanäle von tk-pilot als SBUS an die Funke gibt |
| **F2** | Freigeben im Cockpit |
| **Failsafe** | Verhalten von INAV bei Funkverlust; sollte auf RTH stehen |
| **FLARM** | Kollisionswarnsystem der Segelflieger; über das Open Glider Network |
| **Flugagent** | alles, was in tangokilo-gcs selbst mitdenkt, spricht und fliegt; Rufname Hilde |
| **Flugtag-Seite** | die Oberfläche im Programmfenster, mit allen Reitern |
| **Flugtest** | Bodenabnahme und Flugstufen vor dem ersten Einsatz der Steuerung |
| **GCS** | Ground Control Station – Bodenstation |
| **Geofence** | Zaun um den Startpunkt |
| **Gültigkeitskanal (TR8)** | Trainer-Kanal, den tk-pilot nur sendet, wenn alles stimmt; Teil von L01 |
| **INAV** | Firmware des Flugcontrollers |
| **K0/K1/K2** | Freigabestufen von tk-pilot: lesen / Korrekturen / Modi, Ziele, Manöver |
| **L01** | EdgeTX-Logikschalter: TR8 gültig UND Schalter in tk-pilot-Stellung |
| **LQ** | Link Quality – Anteil korrekt empfangener Pakete |
| **MANUAL** | INAV ohne Stabilisierung; überstimmt Nav-Modi. tk-pilot sendet es nie |
| **MCP** | Model Context Protocol – Anbindung von Claude Desktop an tk-pilot |
| **Polare** | Eigensinken über Fahrt (Gleitleistung) |
| **Relay** | Programmteil, der den USB-Anschluss der Funke einmal öffnet und die Telemetrie an alle anderen verteilt |
| **RTH** | Return to Home – INAV fliegt zum Startpunkt |
| **SBUS** | serielles Kanalprotokoll; hier vom ESP32 zur Funke |
| **Selbstheilung** | Watchdog repariert Programme selbst |
| **SOARING** | INAV-Modus: Motor aus zum Thermikfliegen (mit CRUISE/LOITER) |
| **Speed-to-fly** | optimale Fahrt zwischen Thermiken (MacCready) |
| **TE** | Total Energy – Vario-Korrektur um Fahrtänderungen |
| **tkping.lua** | EdgeTX-Skript, das tk-pilot die Schalterstellung meldet |
| **TKSoar** | Thermiksuche und -zentrierung in tk-pilot |
| **TR1…TR9** | Trainer-Eingänge der Funke (Kanäle von tk-pilot) |
| **Trainer (Master/Serial)** | EdgeTX-Funktion, die Kanäle von außen übernimmt |
| **VCP** | Virtual COM Port – USB-Modus der Funke für den Telemetrie-Spiegel |
| **Watchdog** | Überwachungsprogramm mit Notaus und Selbstheilung |
