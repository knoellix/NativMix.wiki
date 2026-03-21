# Features

## Hardware Integration

- **deej Compatibility** — Fully compatible with the standard deej Arduino protocol.
- **Physical Slider Control** — Map each Arduino potentiometer to one or more audio applications.
- **Volume Curve Intensity** — Adjustable fader curve shape (Linear to Cubic) for natural volume perception.
- **Per-Channel Inversion** — Flip the direction of any potentiometer (0 = 100%, 1023 = 0%), configurable per channel or globally.
- **Auto-Detect & Hot-Plug** — Automatically detects any USB-serial device. Reconnects automatically if the Arduino is unplugged.
- **Auto-Unmute on Move** — A muted channel unmutes automatically when the physical slider is significantly moved.

## Audio Routing

- **App Mode** — Directly control the volume of individual application audio streams.
- **Multi-App Grouping** — Assign multiple applications to a single slider.
- **System Master** — One channel can control the system master volume and mute state of the default output device.
- **Other Apps** — Assign a channel to control all unmapped audio streams as a group.
- **Hardware Mode** — Directly control the volume of physical audio devices (speakers, headphones, or microphones).
- **App Pinning** — Apps can be assigned to a channel even when they are not currently running. Use the „✏ Enter App Name…" entry at the bottom of the `+ App` picker.

> **PipeWire required for V-Sinks:** Virtual Sinks (V-Sinks) require `pw-link` and `pw-dump` from PipeWire. On PulseAudio-only systems (e.g. Ubuntu 20.04, Debian Bullseye), V-Sink routing is unavailable. Basic per-app volume control works on any PulseAudio/PipeWire system.

## Mute-Catch Reflex System

Prevents 100% volume "audio blasts" when new audio streams start:

- **Stage 1 (Reflex)** — Immediately mutes any new audio stream before metadata is available.
- **Stage 2 (Resolution)** — Once the app name is resolved, applies the saved slider volume and unmutes.

## Intelligent App Resolution

- Identifies sandboxed Electron/Chromium apps (Discord, Spotify, Chrome) by parsing `/proc/<PID>/cmdline` and traversing the process tree.
- Handles generic stream names like "Chromium" or "WEBRTC Voice Engine" correctly.

## VU Meter (Real-Time Level Display)

> ⚠️ **Platform status:** The VU meter has been tested and confirmed stable on **CachyOS** only. On other distributions (openSUSE, Debian/Ubuntu, Pop!_OS, etc.) it may behave inconsistently, cause crashes, or increase memory usage. **Please disable the VU meter on those systems for now** (Settings → VU Meter (experimental) → uncheck). Feedback and reports from other distros are very welcome — feel free to open an issue in the [Issue Tracker](https://github.com/knoelliX/NativMix/issues).

Each channel shows an animated level bar integrated directly into the fader widget.

- **Visual Integration** — The VU animation is a transparent overlay on top of the native system fader, which retains its full appearance (Kvantum, Breeze, Fusion).
- **Peak-Hold Marker** — A 2 px line shows the most recent peak level and slowly falls back down.
- **Perceptual Scaling** — Uses a power curve (γ = 0.45) instead of linear mapping so mid-level signals are clearly visible on the bar.
- **V-Sink Channels** — Real audio peak from the null-sink's monitor source via `pulsectl.get_peak_sample()`. Measurement runs in an isolated subprocess — if PipeWire's libpulse crashes, the main app is unaffected. After 3 consecutive crashes the channel falls back to proxy mode automatically.
- **App Channels (no V-Sink)** — Shows the configured fader volume as an approximation. Per-stream peak detection triggers a known PipeWire crash and is therefore not used.
- **Enable / Disable** — Settings → **VU Meter (experimental)** checkbox. When disabled, all bars reset to 0 and the measurement thread stops.

> **Known limitation:** App channels without V-Sink show the fader position as the level indicator, not the actual audio signal — see [Known Bugs](#known-bugs) in the Troubleshooting page.

## Native System Theming

- Reads dark/light mode and accent color via the **XDG Desktop Portal** (`org.freedesktop.portal.Settings`) — works on KDE, GNOME, and all XDG-compliant desktops.
- Style priority: **Kvantum** → **Breeze** → **Fusion** (with a dark fallback palette).
- Fader colors use the system highlight/accent color via `QPalette`.
- Optional translucent window background.

## Settings Panel

| Setting | Description |
| :--- | :--- |
| Serial Port Selection | Choose port or leave on auto-detect. Connected port is marked with ★. |
| Master Output Selector | Choose the default playback device directly from NativMix. |
| Fader Curve Intensity | Adjust the volume curve (Linear » Quadratic » Cubic). |
| Don't hide | Closing the window (X) only hides it to the system tray. |
| Autostart | Toggle autostart on boot. Uses `systemd --user` (preferred, when `nativmix.service` is available) or XDG `~/.config/autostart/` as a fallback. The button shows "(systemd)" when running in systemd mode. |
| Transparency | Toggle window translucency. |
| Show Invert Option | Show or hide the „Invert" checkbox per channel in the main mixer. |
| VU Meter (experimental) | Enable/disable the real-time level bars on each fader. |
| Panic Button | One-click reset — evacuates all apps from V-Sinks, destroys sinks, resets routing. |
| MIDI Panic | One-click reset for the MIDI subsystem — restarts the MIDI thread and cleans up virtual ports. |
| Debug Logging | Enable verbose `DEBUG`-level logging (takes effect immediately). |
| Open Log Folder | Opens the log directory in the system file manager. |

## Channel Management

- **Channel Renaming** — Double-click a channel label (e.g. "CH 1") to rename it. The name is persisted and restored after a restart.
- **Channel Count (USB/Arduino)** — The number of channels is determined automatically by the Arduino. If the Arduino sends 5 values, 5 channels appear — no manual configuration needed.
- **MIDI Channels** — In MIDI mode, channels can be added and removed manually.

## Tray Icon

- Left-click or double-click to show/hide the main window.
- Right-click to open the tray menu: **Show / Hide** — **Settings …** — **Quit NativMix**.

