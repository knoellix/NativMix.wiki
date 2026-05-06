# IPC & CLI Control

NativMix features a built-in IPC (Inter-Process Communication) server listening on a Unix socket (`$XDG_RUNTIME_DIR/nativmix_ipc.sock`). This allows you to control the running instance from the command line — perfect for global hotkeys in your desktop environment.

## Available Commands

| Command | Description |
| :--- | :--- |
| `--hidden` | Start minimized to tray (no window shown). |
| `--toggle-mute <INDEX>` | Toggles mute for channel `INDEX` (0-indexed). |
| `--profile next` | Switch to the next profile (wraps around). No-op if only one profile exists. |
| `--profile prev` | Switch to the previous profile (wraps around). No-op if only one profile exists. |
| `--profile <name>` | Switch to the profile with the given name (case-insensitive) or ID. |
| `--list-sinks` | Returns a list of all active Virtual Sinks and their indices. |
| `--list-apps` | Returns a list of all detected audio applications. |
| `--show` | Brings the already-running window to the foreground. |
| `--restart` | Fully restarts the running instance — all threads and modules are reloaded. |
| *(no arguments)* | Same as `--show`. |

## Examples

**Mute/unmute Discord on channel 1:**
```bash
nativmix --toggle-mute 1
```

**Switch to the next profile:**
```bash
nativmix --profile next
```

**Switch to a profile by name:**
```bash
nativmix --profile "Gaming"
```

**List all active V-Sinks:**
```bash
nativmix --list-sinks
```

**List all detected apps:**
```bash
nativmix --list-apps
```

**Restart the running instance:**
```bash
nativmix --restart
```

## Global Hotkeys

You can bind any of these commands to keyboard shortcuts in your desktop environment.

**KDE (System Settings → Shortcuts → Custom Shortcuts):**
```
Command: sh -c "/usr/bin/nativmix --toggle-mute 0"
```

**GNOME / Hyprland / Sway** — add a keybind pointing to the same command.

> [!NOTE]
> A second invocation of NativMix with an IPC command connects to the running instance and exits immediately — no second GUI window is opened.

