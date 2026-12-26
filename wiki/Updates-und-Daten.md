# Updates und Daten

## Updates

Das Programm sucht nach dem Start und jede halbe Stunde nach einer neuen Version. Gibt es eine, erscheint unten im Fenster ein
Vorschlag mit **Jetzt aktualisieren**, **Ansehen** und **Später** (dann fragt es morgen wieder). Installiert wird erst,
wenn du es willst: **Einstellungen** → Update → **Aktualisieren**. Solange das Flugzeug scharf ist oder der
Flugagent fliegt, ist das gesperrt.

Ein Fenster zeigt dabei, wie weit das Update ist und was neu ist. Das Programm startet danach von selbst.

Jedes Update ist signiert. Passt die Signatur nicht, wird es verworfen.

Läuft eine neue Version bei dir schlechter, installiert **Einstellungen → Update → Zurück zu …** die vorige wieder. Einstellungen
und Daten bleiben. Weiter zurück als 0.4.5 geht es nicht.

Was sich geändert hat, steht bei jedem [Release](https://github.com/tommsehurra/tangokilo-gcs/releases) in der Datei
`CHANGELOG.md`: für tangokilo-gcs und für jedes Programm, das darin steckt.

## Fehlerberichte

Das Programm schickt von sich aus keine Fehlerberichte. Nur wenn du unter **Einstellungen** → Fehler melden auf
**Senden** drückst, geht der angezeigte Inhalt an den Entwickler. Dort wird er nach spätestens 90 Tagen gelöscht.

## Wo was liegt

| Ordner | Inhalt |
|---|---|
| `%LOCALAPPDATA%\Programs\tangokilo-gcs` | das Programm, wird bei Updates ersetzt |
| `%APPDATA%\tangokilo-gcs\einstellungen` | deine Einstellungen |
| `%APPDATA%\tangokilo-gcs\daten` | Flüge, Routen, Karten, Gelerntes |
| `%APPDATA%\tangokilo-gcs\geheim` | Anmeldungen und Schlüssel, verschlüsselt |
| `%APPDATA%\tangokilo-gcs\daten\sicherung-…` | was eine [Übernahme](Aus-tangokilo-uebernehmen.md) ersetzt hat |
| `%APPDATA%\tangokilo-gcs\logs` | Protokolle |
| `%APPDATA%\tangokilo-gcs\stimmen`, `tools`, `pakete` | Nachgeladenes für den Flugagenten |

Updates fassen den Datenordner nicht an. Für eine Sicherung kopierst du `%APPDATA%\tangokilo-gcs`, während das Programm
beendet ist. Auf einem anderen Laptop meldest du dich bei Twitch und Spotify neu an: Windows verschlüsselt die
Zugangsdaten so, dass nur dein Konto auf dem alten Laptop sie öffnen kann.
