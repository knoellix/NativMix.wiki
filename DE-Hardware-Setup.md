# Hardware-Setup (Arduino)

NativMix ist kompatibel mit Standard-**[deej](https://github.com/omriharel/deej)**-Firmware.

## Protokoll

Der Arduino sendet pipe-separierte ADC-Werte (0–1023) als zeilengetrennte Zeichenkette:

```
512|0|1023|256\n
```

Jeder Wert entspricht einem Potentiometer / Kanal.

## Firmware

Grundsätzlich funktioniert jede deej-kompatible Firmware — auch die originale deej-Firmware oder eigene Sketches laufen problemlos, solange das Protokoll stimmt.

**[deejHotkey](https://github.com/knoellix/deejHotkey)** ist eine alternative Firmware mit einigen Extras, z.B. einem eingebauten Cooldown zwischen Wertänderungen. Wer bereits eine eigene Firmware mit Zusatzfunktionen (Schalter, LEDs, o.ä.) betreibt, kann gerne ein Feature-Request im [Issue Tracker](https://github.com/knoelliX/NativMix/issues) stellen.

Sketches, die **F13–F24** (oder HID-Media-Keys) als USB-Tastatur senden, laufen über das OS — nicht über das Serial-Volume-Protokoll. Unter **Windows** die Tasten mit AutoHotkey v2 belegen — siehe [[Windows: AutoHotkey|DE-Windows-AutoHotkey]]. Unter Linux: Desktop-Hotkeys auf `nativmix --toggle-mute N` ([[IPC & CLI|DE-IPC-und-CLI]]).

### Beispiel-Sketch (USB-MIDI)

Im NativMix-Repository liegt unter [`arduino/`](https://github.com/knoellix/NativMix/tree/main/arduino) ein **Referenz-Sketch** (`nativmix_midi_controller.ino`) für ein ATmega32u4-Board mit Potis, Tastern und WS2812B-LEDs. Die README dort beschreibt Verdrahtung und das CC-Protokoll.

> **Hinweis:** Dieser Sketch ist als Beispiel gedacht und vom Maintainer noch nicht im Alltag verifiziert — Hardware, CC-Zuweisungen und LED-Feedback bitte auf dem eigenen Setup prüfen.

## Baudrate

Die Standardbaudrate ist **9600** — passend zur originalen deej-Firmware und zu deejHotkey.

Falls dein Sketch eine andere Rate verwendet, wähle in **Einstellungen → Baudrate** den passenden Wert. NativMix verbindet sich danach automatisch neu.

Unterstützte Werte: `9600` · `19200` · `38400` · `57600` · `115200`

> **Hinweis:** Die Baudrate in NativMix muss exakt dem Wert in deinem `Serial.begin(...)` entsprechen. Bei Abweichung empfängt NativMix nur unlesbaren Datenmüll und erkennt keine Kanalwerte.

## Auto-Erkennung & Hot-Plug

NativMix erkennt `/dev/ttyACM0`, `/dev/ttyUSB0` oder beliebige USB-Serial-Geräte automatisch. Wird der Arduino getrennt, verbindet sich NativMix nach dem Wiederanstecken selbstständig neu.

## Mehrere USB-Geräte / Fester Port

Sind mehrere USB-Serial-Geräte gleichzeitig angeschlossen (z.B. Arduino + ESP32 oder ein anderer Serial-Adapter), kann NativMix beim Start das falsche Gerät verbinden und dabei die Kanalzuweisungen überschreiben.

**Lösung:** Trage den gewünschten Port unter **Einstellungen → USB-Port** ein und deaktiviere **Automatische Geräteerkennung**.

- Die Port-Auswahl ist editierbar — beliebige Pfade können direkt eingetippt werden, auch Symlinks (z.B. `/dev/deej`).
- Sobald ein Port gesetzt ist, deaktiviere **Automatische Geräteerkennung**, damit NativMix beim Start nicht nach anderen Geräten sucht.
- Mit deaktivierter Auto-Erkennung verbindet sich NativMix ausschließlich mit dem konfigurierten Port und überschreibt niemals die App-Zuweisungen.

Über eine udev-Regel lässt sich ein stabiler Symlink erstellen, sodass das Gerät immer unter demselben Pfad erscheint:

```bash
# /etc/udev/rules.d/99-nativmix-arduino.rules (idVendor/idProduct ans eigene Board anpassen)
SUBSYSTEM=="tty", ATTRS{idVendor}=="2341", ATTRS{idProduct}=="0043", SYMLINK+="deej"
```

Dann `/dev/deej` als Port in den NativMix-Einstellungen eintragen.

Der Wert `auto_search_device` wird in `~/.config/nativmix/config.json` gespeichert:

```json
"hardware": {
    "port": "/dev/deej",
    "auto_search_device": false
}
```

## Berechtigungen

Falls NativMix nicht auf den seriellen Port zugreifen kann, siehe [Berechtigungen](Berechtigungen.md).

