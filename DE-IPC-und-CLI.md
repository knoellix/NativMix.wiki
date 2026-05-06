# IPC & CLI-Steuerung

NativMix verfügt über einen integrierten IPC-Server (Inter-Process Communication), der auf einem Unix-Socket (`$XDG_RUNTIME_DIR/nativmix_ipc.sock`) lauscht. So kannst du die laufende Instanz über die Kommandozeile steuern — ideal für globale Hotkeys im Desktop-Environment.

## Verfügbare Befehle

| Befehl | Beschreibung |
| :--- | :--- |
| `--hidden` | Startet minimiert im System-Tray (ohne Fenster). |
| `--toggle-mute <INDEX>` | Schaltet Mute für Kanal `INDEX` um (0-basiert). |
| `--profile next` | Wechselt zum nächsten Profil (mit Überlauf). Keine Aktion bei nur einem Profil. |
| `--profile prev` | Wechselt zum vorherigen Profil (mit Überlauf). Keine Aktion bei nur einem Profil. |
| `--profile <name>` | Wechselt zum Profil mit dem angegebenen Namen (Groß-/Kleinschreibung egal) oder der ID. |
| `--list-sinks` | Zeigt alle aktiven Virtual Sinks und deren Indizes an. |
| `--list-apps` | Zeigt alle erkannten Audio-Anwendungen an. |
| `--show` | Bringt das bereits laufende Fenster in den Vordergrund. |
| `--restart` | Startet die laufende Instanz vollständig neu — alle Threads und Module werden neu geladen. |
| *(keine Argumente)* | Wie `--show`. |

## Beispiele

**Discord auf Kanal 1 stummschalten/aufheben:**
```bash
nativmix --toggle-mute 1
```

**Zum nächsten Profil wechseln:**
```bash
nativmix --profile next
```

**Zu einem Profil per Name wechseln:**
```bash
nativmix --profile "Gaming"
```

**Alle aktiven V-Sinks anzeigen:**
```bash
nativmix --list-sinks
```

**Alle erkannten Apps anzeigen:**
```bash
nativmix --list-apps
```

**Laufende Instanz neu starten:**
```bash
nativmix --restart
```

## Globale Hotkeys

Die Befehle lassen sich als Tastenkürzel im Desktop-Environment einrichten.

**KDE (Systemeinstellungen → Kurzbefehle → Eigene Kurzbefehle):**
```
Befehl: sh -c "/usr/bin/nativmix --toggle-mute 0"
```

**GNOME / Hyprland / Sway** — Keybind auf denselben Befehl setzen.

> [!NOTE]
> Eine zweite NativMix-Instanz mit einem IPC-Befehl verbindet sich mit der laufenden Instanz und beendet sich sofort — es wird kein zweites GUI-Fenster geöffnet.

