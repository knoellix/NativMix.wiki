# MIDI Control

NativMix has native MIDI support for controlling channel volumes via any MIDI CC device.

## Features

- **MIDI-Learn** — Dynamically assign MIDI CC knobs/faders to any channel directly from the GUI.
- **Virtual MIDI Port** — A built-in virtual MIDI device ("NativMix") is available for headless routing (e.g., via `pw-link`) without needing physical cables or loopbacks.
- **Direct Integration** — Native support for ALSA and USB-MIDI controllers via `mido` / `python-rtmidi`.
- **High Precision** — Low-latency volume control with 7-bit MIDI resolution.

## Input Modes

NativMix supports three input modes configurable in settings:

| Mode | Description |
| :--- | :--- |
| `usb` | Only the Arduino potentiometers control volume. |
| `midi_only` | Only MIDI CC messages control volume. |
| `hybrid` | Both Arduino and MIDI control volume simultaneously. |

## Channel Controls

### Showing / Hiding Per-Channel Buttons

Click **✏ Edit MIDI Channel** in the mixer toolbar to show or hide the per-channel control buttons (Learn, Mute-CC, Delete) for all MIDI channels at once. This keeps the interface clean when no mapping changes are needed.

## MIDI-Learn (Volume)

1. Click **✏ Edit MIDI Channel** to reveal the per-channel buttons.
2. Click **Learn** on the target channel and move the desired knob/fader on your MIDI controller.
3. The CC number is assigned automatically.

## MIDI Mute-CC

Assign a MIDI button or switch to mute-toggle a channel:

1. Click **✏ Edit MIDI Channel** to reveal the per-channel buttons.
2. Click **Mute-CC** on the target channel, then press the desired button/switch on your MIDI controller (it must send CC value **127**).
3. Each press of that button will toggle the channel mute on and off.

> **Note:** Only CC value 127 triggers the mute toggle (standard button-press). Faders and knobs that pass through intermediate values (1–126) are ignored, so assigning a fader to Mute-CC is safe — it will only trigger when the fader is pushed to the top.

## Virtual MIDI Port

The built-in virtual port named **"NativMix"** is always available in ALSA/PipeWire. You can connect any MIDI source to it via `pw-link` or a patchbay like **Helvum** or **Carla**.

