# Troubleshooting

## Arduino / Serial Port

**NativMix does not detect the Arduino**
- Check that the device appears in `/dev/` (`ls /dev/ttyACM* /dev/ttyUSB*`).
- Make sure your user has permission to access the port — see [Permissions](Permissions.md).
- Try selecting the port manually in the NativMix settings panel.

**Serial port disconnects frequently**
- This is usually a USB cable or power issue. Hot-Plug reconnection is automatic.

---

## Audio / PipeWire

**App volume is not being controlled**
- Make sure the app is listed under **List Apps** (`nativmix --list-apps`).
- Some Electron/Chromium apps (Discord, Spotify) may appear under a different stream name. NativMix resolves these via `/proc`, but it may take a moment on stream start.

**Volume spikes when seeking or rewinding**
- Enable a **V-Sink** for that channel — see [Virtual Sinks](Virtual-Sinks.md).

**App is muted and does not unmute**
- Move the physical slider significantly (>5% from the position when it was muted) to trigger auto-unmute.
- Or click the mute button in the NativMix GUI.

---

## Virtual Sinks

**App is silent after enabling a V-Sink**
- Wait a moment — NativMix needs ~50 ms for PipeWire to register the new sink before applying the fader volume.
- If the issue persists, use the **Panic Button** in settings to reset all V-Sink routing, then re-enable.

**System volume changes when moving a slider after V-Sink creation**
- This was a known issue that is fixed. Make sure you are running the latest version.

---

---

## Autostart

**NativMix starts twice (two tray icons)**

This happens when both the legacy XDG autostart file and the systemd service are active at the same time. AUR installations set up a `nativmix.service` systemd user unit — if `~/.config/autostart/nativmix.desktop` still exists from a previous installation, NativMix will start twice.

NativMix detects this automatically and migrates on first use: clicking the Autostart button once (on or off) removes the XDG file and switches to systemd.

To fix it manually:

```bash
rm ~/.config/autostart/nativmix.desktop
```

Check which method is currently active:

```bash
systemctl --user is-enabled nativmix.service   # systemd
ls ~/.config/autostart/nativmix.desktop         # XDG
```

**Autostart does not work (systemd)**

```bash
systemctl --user enable nativmix.service
systemctl --user start nativmix.service
```

If `nativmix.service` is not found, the package may not have been installed correctly. Check your AUR installation.

---

## Platform & Desktop Environment Notes

### Fedora / Nobara

**Virtual MIDI Port is greyed out in Settings**

Fedora and Nobara use `portmidi` as the default MIDI backend. Virtual MIDI ports require `rtmidi` with ALSA support — `portmidi` does not provide this. NativMix detects the active backend automatically and disables the "NativMix (Virtual Port)" option with a tooltip.

This is a platform limitation. Virtual MIDI Ports are not available on Fedora/Nobara and there is no supported workaround. All physical MIDI controllers work normally.

---

### Windows (Alpha)

NativMix on Windows is in early alpha. The following differences apply:

| Feature | Linux | Windows |
|---|---|---|
| Audio backend | PipeWire / PulseAudio | WASAPI (pycaw) — implemented, stability testing |
| Per-app volume control via Arduino | Supported | Implemented (early alpha) |
| System / Master volume control | Supported | Supported (WASAPI) |
| Channel mapped to a hardware output device | Supported | Not supported |
| Virtual Sinks (V-Sinks) | Supported | Not planned |
| Virtual MIDI Port | Supported (rtmidi + ALSA) | Not planned (WinMM has no virtual port support) |
| Autostart | systemd user service | Windows Registry `Run` key |
| IPC socket | Unix socket (`/tmp/nativmix_ipc_<uid>.sock`) | Named Pipe (`\\.\pipe\nativmix_ipc_<uid>`) |
| Log file | `~/.cache/nativmix/logs/nativmix.log` | `%LOCALAPPDATA%\nativmix\logs\nativmix.log` |
| Config file | `~/.config/nativmix/config.json` | `%APPDATA%\nativmix\config.json` |

**NativMix disappears when the window is closed**
- This is expected — NativMix minimizes to the system tray. Click the tray icon to show the window again. Use "Quit" from the tray icon's right-click menu to exit fully.
- If no tray icon appears, enable the system tray in your taskbar settings.

---

## Known Bugs

### Faders lose their accent color on focus loss

**Symptom:** The fader sliders switch from the system accent color to a desaturated/grey appearance whenever another window takes focus.

**Cause:** Some Qt styles — most notably **Kvantum** and **Breeze** — intentionally render slider grooves in a dimmed state when the parent window is not the active window. This behavior is hardcoded in the C++ rendering layer of these styles and cannot be reliably overridden from Python/PyQt6 without destabilizing the application.

**Impact:** Cosmetic only — all faders work normally. Volume, routing, and the VU meter are unaffected.

**Workaround:** None currently known. A possible mitigation on KDE: go to *System Settings → Appearance → Colors → Options* and disable "Apply inactive window effects" — this helps with some Kvantum themes.

---

## Configuration

**Settings are lost after a crash or power loss**

NativMix saves the configuration atomically. If the file is corrupted (e.g., truncated during a crash), NativMix automatically renames it to `config.json.bak` and starts with defaults. You can find the backup at:

- Linux: `~/.config/nativmix/config.json.bak`
- Windows: `%APPDATA%\nativmix\config.json.bak`

---

## VU Meter

**VU meter is unstable, causes crashes, or high memory usage**

The VU meter is an experimental feature currently confirmed stable on **CachyOS** only. On other distributions the following issues may occur:

- Sporadic crashes of the peak-worker subprocess (NativMix itself stays stable and falls back to proxy mode after 3 crashes automatically)
- Elevated or steadily growing RAM usage
- No level movement despite active audio output

**Quick fix:** Disable the VU meter under Settings → **VU Meter (experimental)** → uncheck the checkbox.

**Feedback welcome:** If you have tried the VU meter on another distribution — whether it works or not — please open a report in the [Issue Tracker](https://github.com/knoelliX/NativMix/issues). Useful info: distribution, PipeWire version (`pw-cli --version`), and whether V-Sinks were active.

---

## Logs

Enable **Debug Logging** in the settings panel and check the log file at `~/.cache/nativmix/logs/nativmix.log` for detailed output.

On **Windows** the log file is at `%LOCALAPPDATA%\nativmix\logs\nativmix.log`.

