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
- **Hardware Mode** — Directly control the volume of physical audio devices (speakers, headphones, or microphones). *(Linux only)*
- **App Pinning** — Apps can be assigned to a channel even when they are not currently running. Use the „✏ Enter App Name…" entry at the bottom of the `+ App` picker.
- **Virtual Sinks (V-Sinks)** — Routes an app through a dedicated PipeWire null-sink so the hardware fader controls the sink volume, not the app directly. Prevents seek-related volume spikes. *(Linux / PipeWire only)*
- **Easy Effects coexistence** — Streams already on an Easy Effects sink are left there (no reclaim to V-Sink or default). Volume/mute still control the stream. *(Linux / PipeWire only)*
- **Per-app routing pause** — Right-click an app row → pause/resume NativMix destination routing (saved in the profile). Label color: accent = NM-routed; muted = paused or externally held.

> **PipeWire required for V-Sinks:** Virtual Sinks require `pw-link` and `pw-dump` from PipeWire. Not available on PulseAudio-only systems or Windows.

## Mute-Catch Reflex System

Prevents 100% volume "audio blasts" when new audio streams start:

- **Stage 1 (Reflex)** — Immediately mutes any new audio stream before metadata is available.
- **Stage 2 (Resolution)** — Once the app name is resolved, applies the saved slider volume and unmutes.

## Intelligent App Resolution

- Identifies sandboxed Electron/Chromium apps (Discord, Spotify, Chrome) by parsing `/proc/<PID>/cmdline` and traversing the process tree.
- Handles generic stream names like "Chromium" or "WEBRTC Voice Engine" correctly.

## VU Meter (Real-Time Level Display)

> 🚧 **Experimental** — The VU meter is not included in the current release and is still being worked on. No release date planned.

## Native System Theming

- Reads dark/light mode and accent color via the **XDG Desktop Portal** (`org.freedesktop.portal.Settings`) — works on KDE, GNOME, and all XDG-compliant desktops.
- Style priority: **Kvantum** → **Breeze** → **Fusion** (with a dark fallback palette).
- Fader colors use the system highlight/accent color via `QPalette`.
- Optional translucent window background.

## Profile System

Profiles store per-channel configuration (app assignments, V-Sink settings, inversion flags, fader positions) independently of each other. Profiles are saved as JSON files in `~/.config/nativmix/profiles/`.

- **Switch profiles** via the dropdown in the top bar, `--profile next/prev/name` IPC command, or assignable MIDI CCs.
- **Rename** a profile by clicking its name in the dropdown — the new name is saved automatically (with a 500 ms debounce).
- **Add** a new profile with the **+** button next to the dropdown — the new profile automatically inherits the current channel assignments, V-Sink settings, and fader positions.
- **Delete** the current profile via the Profile section in the settings panel (disabled when only one profile exists).
- **Save Profile** — explicitly saves the current state via the **Save Profile** button in the Profile section of the settings panel.
- **Load fader positions on switch** — when enabled (saved per profile), switching to that profile immediately applies the saved fader levels. Hardware input per channel is then suppressed until the first physical movement is detected (fader takeover).
- **Set volume via CLI** — `nativmix --vol CHANNEL PERCENT` sets a channel's volume immediately (1-indexed, 0–100 %). Hardware resumes control as soon as the fader is moved — ideal for motorised fader setups.
- **MIDI CC switching** — assign a global Next/Previous CC and/or a per-profile direct CC via the collapsible "Profile Switching (MIDI)" section in the settings panel.

## Settings Panel

The settings panel uses collapsible sections — click a section title to expand or collapse it.

| Setting | Description |
| :--- | :--- |
| Serial Port Selection | Choose port or leave on auto-detect. Connected port is marked with ★. The field is editable (symlinks like `/dev/deej` work). |
| Auto-discover Device | When disabled, NativMix connects only to the configured port — prevents wrong device selection when multiple USB serial adapters are present. |
| Master Output Selector | Choose the default playback device directly from NativMix. |
| Fader Curve Intensity | Adjust the volume curve (Linear » Quadratic » Cubic). |
| Don't hide | Closing the window (X) only hides it to the system tray. |
| Autostart | Toggle autostart on boot. Uses `systemd --user` (preferred, when `nativmix.service` is available) or XDG `~/.config/autostart/` as a fallback. The button shows "(systemd)" when running in systemd mode. |
| Transparency | Toggle window translucency. |
| Show Invert Option | Show or hide the „Invert" checkbox per channel in the main mixer. |
| MIDI edit controls | Show or hide **+ Add MIDI Channel** and **✏ Edit MIDI Channel** under the mixer (`hybrid` / `midi_only`). Default: on. See [[MIDI Control|EN-MIDI-Control]]. |
| MIDI Actions | Opens the global MIDI Actions window: media transport and named user commands. See [[MIDI Control|EN-MIDI-Control]]. |
| VU Meter (experimental) | Not available in the current release — experimental, no release date planned. |
| **Profile** *(collapsible)* | Load fader positions on switch (per-profile toggle); Save Profile button; Delete current profile button. |
| **Profile Switching (MIDI)** *(collapsible)* | Assign MIDI CCs for Next profile, Previous profile, and a direct CC for the currently active profile. All learnable via Learn buttons. |
| Sync fader position to MIDI controller | Sends outbound MIDI CC on volume changes to the physical controller (default: off). `hybrid` / `midi_only` only. See [[MIDI Control|EN-MIDI-Control]]. |
| **Debug Controls** *(collapsible)* | Panic Button (reset audio routing), MIDI Panic (restart MIDI thread), Debug Logging toggle, Open Log Folder. |

## Channel Management

- **Drag-and-drop reorder** — Drag a channel strip by the grip/separator (not the label — that renames) to match physical MIDI/Arduino order. Disabled in compact mode. Order is stored in the profile as `channel_order`.
- **Channel Renaming** — Double-click a channel label (e.g. "CH 1") to rename it. The name is persisted and restored after a restart.
- **Channel Count (USB/Arduino)** — The number of channels is determined automatically by the Arduino. If the Arduino sends 5 values, 5 channels appear — no manual configuration needed.
- **MIDI Channels** — In MIDI mode, channels can be added and removed manually via **+ Add MIDI Channel** (visible only when **Settings → MIDI edit controls** is on). Click **✏ Edit MIDI Channel** to reveal per-channel Learn, Mute-CC, and Delete buttons.
- **MIDI Mute** — Assign a MIDI button or switch to mute-toggle any channel. Learn accepts CC value 127 or Note On (velocity > 0). Faders assigned to Mute-CC stay safe because intermediate CC values are ignored.
- **MIDI Actions** — Settings button for global Play/Pause, Next, Previous, Stop, and named shell commands. Details: [[MIDI Control|EN-MIDI-Control]].

## A/B Crossfader

Horizontal crossfader under the channel strips: assign channels to side **A** or **B** (bar menus or **Targets → Send to crossfader A/B**), drive the bar with a USB poti (**Targets → Use this fader as crossfader control**, `usb`/`hybrid` only) or MIDI Learn on the bar (`hybrid`/`midi_only` + Edit MIDI — **Learn** button or right-click). Side labels show channel names. GUI faders keep their base level; audio uses `base × side_gain`. Full details: [[A/B Crossfader|EN-Crossfader]].

## Compact Mode

Click the **Compact** toggle in the main window top bar to collapse the mixer to a fader-only view:

- App lists, channel toggles (Mode, V-Sink, Invert), and MIDI channel buttons are hidden.
- The window shrinks to the minimum size for the visible faders (+ crossfader) and **locks size** (no resize); previous width/height are restored when you leave Compact.
- Fader spacing and channel widths are preserved; equal left/right outer margins.
- Opening Settings turns Compact off (Settings needs a freely resizable window).
- The **Compact** and **Don't Close** toggles remain visible in the top bar at all times.

## Restart & Update Handling

- **`nativmix --restart`** — Fully restarts the running instance via IPC. All threads, modules, and audio state are reloaded cleanly (equivalent to quitting and relaunching). Useful after configuration changes that require a full reload.
- **Auto-restart after update** — NativMix checks every 60 seconds whether the installed package version has changed. If an update is detected (e.g. after `paru -Su`, `apt upgrade`, `zypper dup`), the process restarts itself automatically. Only active for properly installed packages; silently skipped in dev/editable mode.
- **PipeWire reconnect + V-Sink recovery** — If PipeWire restarts (e.g. after a crash or `systemctl --user restart pipewire`), NativMix reconnects automatically and re-runs the audio audit after 3 seconds, recreating all V-Sinks and restoring routing without requiring a manual restart.

## Tray Icon

- Left-click or double-click to show/hide the main window.
- After reopening from the tray, fader sliders reflect saved positions again (since v1.0.14).
- Right-click to open the tray menu: **Show / Hide** — **Settings …** — **Restart NativMix** — **Quit NativMix**.

