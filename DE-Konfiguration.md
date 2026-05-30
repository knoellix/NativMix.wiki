# Konfiguration

## Datei-Speicherorte

NativMix folgt der XDG Base Directory Specification:

| Typ | Pfad |
| :--- | :--- |
| Konfiguration | `~/.config/nativmix/config.json` |
| Logs | `~/.cache/nativmix/logs/nativmix.log` |
| Daten | `~/.local/share/nativmix/` |

Die Konfigurationsdatei wird beim ersten Start automatisch mit sinnvollen Standardwerten erstellt.

## Profile- & Kanaldaten (v7+)

Seit Config-Version 7 liegen **Kanalzuweisungen und kanalspezifische Einstellungen in Profil-Dateien**, nicht mehr in `config.json`. Die ID des aktiven Profils steht in der Hauptkonfiguration:

| Typ | Pfad |
| :--- | :--- |
| Profile | `~/.config/nativmix/profiles/*.json` |

Jede Profil-JSON enthält ihre eigene Kanalliste (App-Namen, V-Sink-Flags, Fader-Positionen, MIDI-CC-Zuweisungen usw.). Siehe [[Funktionen|DE-Funktionen]] für die Bedienung.

## Log-Rotation

Logs rotieren automatisch bei 5 MB, die letzten 3 Dateien werden behalten.
Den Log-Ordner kannst du direkt aus dem NativMix-Einstellungspanel über **Log-Ordner öffnen** aufrufen.

## Debug-Logging

Aktiviere ausführliches `DEBUG`-Level-Logging im Einstellungspanel. Die Änderung wirkt sofort ohne Neustart von NativMix.

