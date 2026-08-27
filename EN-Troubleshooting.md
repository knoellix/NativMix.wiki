# Troubleshooting

## Arduino / Serial Port

**NativMix does not detect the Arduino**
- Check that the device appears in `/dev/` (`ls /dev/ttyACM* /dev/ttyUSB*`).
- Make sure your user has permission to access the port — see [Permissions](Permissions.md).
- Try selecting the port manually in the NativMix settings panel.

**Serial port disconnects frequently**
- This is usually a USB cable or power issue. Hot-Plug reconnection is automatic.

**Briefly wrong fader values right after USB reconnect**
- Fixed in **v1.0.14**: transient reconnect frames with a mismatched channel count are discarded. On older versions, wait until the Arduino sends stable values again, or update to v1.0.14+.

---

## Audio / PipeWire

**App volume is not being controlled**
- Make sure the app is listed under **List Apps** (`nativmix --list-apps`).
- Some Electron/Chromium apps (Discord, Spotify) may appear under a different stream name. NativMix resolves these via `/proc`, but it may take a moment on stream start.

**Spotify (or another app) appears as `audio-src` or another generic name**

Since a recent Spotify update, Spotify registers its audio stream without a process ID (`pid=0`). NativMix cannot walk the process tree to identify the real application name — this is a platform limitation, not a bug.

What you will see in `nativmix --list-apps`:
```json
{
  "app_name": "audio-src",
  "pid": 0,
  "binary": "N/A",
  "anonymous": true
}
```

In the stream picker (`+ App` button), anonymous streams are labelled `[no process — map by name]`.

**What to do:** Map the stream by its reported name (e.g. `audio-src`) to a channel. NativMix will control it correctly once mapped. The name stays stable across restarts as long as the app does not change its PipeWire registration.

> **Note:** If you installed Spotify via AUR as `spotify-bin`, NativMix 1.0.11 and later recognises the binary name correctly and the stream will resolve to `"Spotify"` as expected — provided the stream has a valid PID.

**Volume spikes when seeking or rewinding**
- Enable a **V-Sink** for that channel — see [Virtual Sinks](Virtual-Sinks.md).

**App is muted and does not unmute**
- Move the physical slider significantly (>5% from the position when it was muted) to trigger auto-unmute.
- Or click the mute button in the NativMix GUI.

**GNOME: system volume feels sluggish or stutters**
- Fixed in **v1.0.14** (redundant Pulse volume writes). Most noticeable when a channel is mapped to **System Master** and volume is adjusted through NativMix. Update to v1.0.14+.

**Fader sliders show 100 % after hiding to tray and reopening, but audio levels are correct**
- Fixed in **v1.0.14** — only the on-screen slider position was stale; audio routing was already correct. Update to v1.0.14+.

---


**App jumps between Easy Effects and NativMix (ping-pong)**
- Fixed in **v1.0.19+**: if the stream is on an Easy Effects sink, NativMix leaves it there. Volume/mute still work on the stream.
- To keep an app on EE (or any non-NM sink) deliberately: right-click the app → **Pause NativMix routing**.
- To let NativMix reclaim routing again: move the app off Easy Effects (or resume routing), then NativMix will route to the channel V-Sink or the default sink as configured.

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
| Virtual Sinks (V-Sinks) | Supported | Not supported |
| Virtual MIDI Port | Supported (rtmidi + ALSA) | Not supported (WinMM has no virtual port support) |
| Autostart | systemd user service | Windows Registry `Run` key |
| IPC socket | Unix socket (`$XDG_RUNTIME_DIR/nativmix_ipc_<uid>.sock`) | Named Pipe (`\\.\pipe\nativmix_ipc_<uid>`) |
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

The VU meter is not included in the current release and is still being actively explored. No release date planned.

---

## Logs

Enable **Debug Logging** in the settings panel and check the log file at `~/.cache/nativmix/logs/nativmix.log` for detailed output.

On **Windows** the log file is at `%LOCALAPPDATA%\nativmix\logs\nativmix.log`.

