# Updates und Daten

## Updates

Das Programm sucht nach dem Start und alle sechs Stunden nach einer neuen Version und meldet sie. Installiert wird erst,
wenn du es willst: Reiter **tangokilo-gcs** → Update → **Aktualisieren**. Solange das Flugzeug scharf ist oder der
Flugagent fliegt, ist das gesperrt.

Jedes Update ist signiert. Passt die Signatur nicht, wird es verworfen.

## Wo was liegt

| Ordner | Inhalt |
|---|---|
| `%LOCALAPPDATA%\Programs\tangokilo-gcs` | das Programm, wird bei Updates ersetzt |
| `%APPDATA%\tangokilo-gcs\einstellungen` | deine Einstellungen |
| `%APPDATA%\tangokilo-gcs\daten` | Flüge, Routen, Karten, Gelerntes |
| `%APPDATA%\tangokilo-gcs\geheim` | Anmeldungen und Schlüssel, nicht weitergeben |
| `%APPDATA%\tangokilo-gcs\daten\sicherung-…` | was eine [Übernahme](Aus-tangokilo-uebernehmen.md) ersetzt hat |
| `%APPDATA%\tangokilo-gcs\logs` | Protokolle |
| `%APPDATA%\tangokilo-gcs\stimmen`, `tools`, `pakete` | Nachgeladenes für den Flugagenten |

Updates fassen den Datenordner nicht an. Für eine Sicherung kopierst du `%APPDATA%\tangokilo-gcs`, während das Programm
beendet ist.
