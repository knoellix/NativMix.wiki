# Hardware Setup (Arduino)

NativMix is compatible with standard **[deej](https://github.com/omriharel/deej)** firmware.

## Protocol

The Arduino sends pipe-separated ADC values (0–1023) as a newline-terminated string:

```
512|0|1023|256\n
```

Each value corresponds to one potentiometer / channel.

## Firmware

Any deej-compatible firmware works — including the original deej firmware or custom sketches, as long as the protocol is correct.

**[deejHotkey](https://github.com/knoellix/deejHotkey)** is an alternative firmware with some extras, such as a built-in cooldown between value changes. If you are running custom firmware with additional features (switches, LEDs, etc.), feel free to open a feature request in the [Issue Tracker](https://github.com/knoelliX/NativMix/issues).

Sketches that send **F13–F24** (or HID media keys) as a USB keyboard are handled by the OS, not by the serial volume protocol. On **Windows**, map those keys with AutoHotkey v2 — see [[Windows: AutoHotkey|EN-Windows-AutoHotkey]]. On Linux, use desktop hotkeys calling `nativmix --toggle-mute N` ([[IPC & CLI|EN-IPC-and-CLI]]).

### Example sketch (USB-MIDI)

The NativMix repository includes a **reference sketch** under [`arduino/`](https://github.com/knoellix/NativMix/tree/main/arduino) (`nativmix_midi_controller.ino`) for an ATmega32u4 board with pots, buttons, and WS2812B LEDs. The README there covers wiring and the CC protocol.

> **Note:** This sketch is provided as an example and has not been daily-driver tested by the maintainer yet — verify hardware, CC assignments, and LED feedback on your own setup.

## Baud Rate

The default baud rate is **9600**, which matches both the original deej firmware and deejHotkey.

If your sketch uses a different rate, open **Settings → Baud Rate** and select the matching value. NativMix will reconnect to the Arduino automatically.

Supported values: `9600` · `19200` · `38400` · `57600` · `115200`

> **Note:** The baud rate in NativMix must exactly match the value in your `Serial.begin(...)` call. A mismatch results in garbled data and NativMix will not recognise any channel values.

## Auto-Detect & Hot-Plug

NativMix automatically detects `/dev/ttyACM0`, `/dev/ttyUSB0`, or any USB-serial device. If the Arduino is unplugged, NativMix will reconnect automatically as soon as it is plugged back in.

## Multiple USB Devices / Locking to a Specific Port

If you have more than one USB serial device connected (e.g. an Arduino alongside an ESP32 or other serial adapter), NativMix may connect to the wrong one and overwrite your slider-to-app assignments.

**Solution:** Set the exact port in **Settings → USB Port** and disable **Auto-discover Device**.

- The port selector is editable — you can type any path directly, including symlinks (e.g. `/dev/deej`).
- Once a port is set, uncheck **Auto-discover Device** to prevent NativMix from scanning for other devices on startup.
- With auto-discovery disabled, NativMix will only connect to the configured port and never overwrite your channel mappings.

You can create a stable symlink via a udev rule so the device always appears at the same path regardless of plug order:

```bash
# /etc/udev/rules.d/99-nativmix-arduino.rules (adjust idVendor/idProduct for your board)
SUBSYSTEM=="tty", ATTRS{idVendor}=="2341", ATTRS{idProduct}=="0043", SYMLINK+="deej"
```

Then set `/dev/deej` as the port in NativMix settings.

The `auto_search_device` flag is stored in `~/.config/nativmix/config.json`:

```json
"hardware": {
    "port": "/dev/deej",
    "auto_search_device": false
}
```

## Permissions

See [Permissions](Permissions.md) if NativMix cannot access the serial port.

