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

## Baud Rate

The default baud rate is **9600**, which matches both the original deej firmware and deejHotkey.

If your sketch uses a different rate, open **Settings → Baud Rate** and select the matching value. NativMix will reconnect to the Arduino automatically.

Supported values: `9600` · `19200` · `38400` · `57600` · `115200`

> **Note:** The baud rate in NativMix must exactly match the value in your `Serial.begin(...)` call. A mismatch results in garbled data and NativMix will not recognise any channel values.

## Auto-Detect & Hot-Plug

NativMix automatically detects `/dev/ttyACM0`, `/dev/ttyUSB0`, or any USB-serial device. If the Arduino is unplugged, NativMix will reconnect automatically as soon as it is plugged back in.

## Permissions

See [Permissions](Permissions.md) if NativMix cannot access the serial port.

