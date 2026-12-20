# MIDI Control

NativMix has native MIDI support for controlling channel volumes via any MIDI CC device.

## Features

- **MIDI-Learn** — Dynamically assign MIDI CC knobs/faders to any channel directly from the GUI (MIDI channel 1–16 + CC). Mute, media, and user-command buttons also accept MIDI Note On.
- **MIDI Actions** — Global Play/Pause, Next, Previous, Stop, plus named user commands. Open from **Settings → MIDI Actions**.
- **Virtual MIDI Port** — A built-in virtual MIDI device ("NativMix") is available for headless routing (e.g., via `pw-link`) without needing physical cables or loopbacks.
- **Direct Integration** — Native support for ALSA and USB-MIDI controllers via `mido` / `python-rtmidi`.
- **High Precision** — Low-latency volume control with 7-bit MIDI resolution.
- **Feedback (optional)** — Outbound MIDI for volume (motorised faders) and mute state (button LEDs / Arduino example).

## Input Modes

NativMix supports three input modes configurable in settings:

| Mode | Description |
| :--- | :--- |
| `usb` | Only the Arduino potentiometers control volume. |
| `midi_only` | Only MIDI CC messages control volume. |
| `hybrid` | Both Arduino and MIDI control volume simultaneously. |

## Channel Controls

### MIDI edit chrome (Settings)

**+ Add MIDI Channel** and **✏ Edit MIDI Channel** under the mixer appear only in `hybrid` / `midi_only`. Use **Settings → MIDI edit controls** to hide that bar entirely (default: on) — useful for a cleaner mixer when you are not adding channels or changing Learn mappings.

### Showing / Hiding Per-Channel Buttons

With the bar visible, click **✏ Edit MIDI Channel** to show or hide the per-channel control buttons (Learn, Mute-CC, Delete) for all MIDI channels at once.

## MIDI-Learn (Volume)

1. Click **✏ Edit MIDI Channel** to reveal the per-channel buttons.
2. Click **Learn** on the target channel and move the desired knob/fader on your MIDI controller.
3. Both the **MIDI channel (1–16) and CC number** are assigned automatically.
4. Optionally use the **▼** menu on the Learn button to set the MIDI channel (1–16) manually.

> **Note:** “MIDI channel” means the protocol channel (1–16), not the NativMix strip index.

## MIDI Mute-CC

Assign a MIDI button or switch to mute-toggle a channel:

1. Click **✏ Edit MIDI Channel** to reveal the per-channel buttons.
2. Click **Mute** on the target channel, then press the desired button/switch on your MIDI controller. Learn accepts CC value **127** or **Note On** with velocity greater than 0.
3. Each press of that button will toggle the channel mute on and off.
4. Optionally set the MIDI channel via the **▼** menu on the Mute button.

> **Note:** CC mute triggers only at value 127. Note mute triggers on Note On (velocity > 0); Note Off and Note On with velocity 0 are ignored. Faders and knobs that pass through intermediate CC values (1–126) are ignored, so assigning a fader to Mute-CC is safe — it will only trigger when the fader is pushed to the top. Volume Learn stays CC-only.

## MIDI Actions

Open **Settings → MIDI Actions**. Bindings are global (not stored in the profile). Learn uses the same press rules as mute: CC **127** or Note On with velocity **> 0**. The Learn button has the same **▼** MIDI channel 1–16 menu as the strip controls. Labels show `M#/CC#` or `M#/N#`.

### Media transport

Four rows: **Play/Pause**, **Next**, **Previous**, **Stop**. A matched press controls the current media player (MPRIS on Linux/Flatpak, SMTC on Windows). These actions stay global — they are not per mixer channel.

### User commands

- Click **+** to add a command row. Edit the name in the row.
- **Command** opens a small editor: one command line, **OK** saves, **Cancel** discards.
- **Learn** / **Clear** work like media rows. **Clear** removes only the MIDI binding. **Delete** removes the whole command.
- A press runs the stored shell line: Linux `/bin/sh -c`, Windows `cmd.exe /c`. In Flatpak the line runs on the host via `flatpak-spawn --host`.
- Each command has its own **500 ms** cooldown. A second press of the same command inside that window is ignored and does not reset the timer. Other commands stay free.
- Learn refuses a key already used by volume, mute, crossfader, profile switch, a media action, or another user command.

## Feedback (NativMix → Controller)

NativMix can push volume and mute state to a physical controller as **outbound MIDI CC** — for example motorised faders or button LEDs.

Enable via **Settings → Sync fader position to MIDI controller** (default: off).

| | |
| :--- | :--- |
| Available in | `hybrid` and `midi_only` (not in pure `usb` mode) |
| Device | Physical MIDI controller with a matching **output port** (same device name as the input) |
| Virtual port | Input only — **no** outbound CC through "NativMix (Virtual Port)" |
| Fedora / Nobara | Same as all virtual-port features: `portmidi` backend — physical controllers work normally |

| Direction | Behaviour |
| :--- | :--- |
| Volume | Saved / GUI volume as the learned volume CC (motorised faders). |
| Mute | On mute changes (GUI, CLI/`--mute`, MIDI button): learned mute CC as **127 = muted**, **0 = unmuted**. |
| Arduino example sketch | Mute CC **5–8** also drive LED hue on CC **32–35** (hue 0 = red/muted, 42 = green/unmuted). See the Arduino README in the repo. |

**When is sync sent?** Among other cases: profile switch with saved fader positions, `nativmix --vol`, GUI slider/mute changes, after reopening from the tray, and shortly after startup (including initial mute/LED state).

**Feedback-loop protection:** When NativMix moves a fader via CC, inbound CC values within a 5 % tolerance are briefly ignored — similar to Arduino fader takeover. Mute outbound briefly suppresses echo toggles so LED updates do not re-trigger mute.

> **Tip:** Outbound sync may interfere while **MIDI-Learn** is active on a channel — disable the toggle temporarily if needed.

## Crossfader MIDI Learn

The A/B crossfader bar can learn its own MIDI CC (separate from per-channel volume Learn) via the **Learn** button or right-click. Requires Edit MIDI mode; in `midi_only` this is the way to drive the bar (Targets does not assign a USB fader as control). See [[A/B Crossfader|EN-Crossfader]].

## Trailing CC / throttle

Inbound volume CCs are coalesced so the **last** value in a burst is always applied after the throttle window — no stuck fader one step behind the hardware.

## Virtual MIDI Port

The built-in virtual port named **"NativMix"** is always available in ALSA/PipeWire. You can connect any MIDI source to it via `pw-link` or a patchbay like **Helvum** or **Carla**.
