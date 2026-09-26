# IPC & CLI Control

NativMix features a built-in IPC (Inter-Process Communication) server listening on a Unix socket (`$XDG_RUNTIME_DIR/nativmix_ipc.sock`). This allows you to control the running instance from the command line — perfect for global hotkeys in your desktop environment.

## Available Commands

| Command | Description |
| :--- | :--- |
| `--hidden` | Start minimized to tray (no window shown). |
| `--toggle-mute <CHANNEL>` | Toggles mute for channel `CHANNEL` (1-based: 1 = first channel). |
| `--vol <CHANNEL> <PERCENT>` | Sets a channel's volume (1-based channel, 0–100 %). Hardware fader takeover resumes on the next physical fader movement. |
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

**Set channel 2 to 75 % (e.g. via hotkey or motorised fader script):**
```bash
nativmix --vol 2 75
```

**Mute channel 1 by setting volume to 0 %:**
```bash
nativmix --vol 1 0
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
Command: sh -c "/usr/bin/nativmix --toggle-mute 1"
```

**GNOME / Hyprland / Sway** — add a keybind pointing to the same command.

**Windows:** There is no KDE-style custom shortcut UI built in. Use **AutoHotkey v2** to bind F13–F24 (or other keys) to `nativmix.exe --toggle-mute N`, mic mute, or media keys — see [[Windows: AutoHotkey|EN-Windows-AutoHotkey]].

> [!NOTE]
> A second invocation of NativMix with an IPC command connects to the running instance and exits immediately — no second GUI window is opened.

