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

## Baudrate

Die Standardbaudrate ist **9600** — passend zur originalen deej-Firmware und zu deejHotkey.

Falls dein Sketch eine andere Rate verwendet, wähle in **Einstellungen → Baudrate** den passenden Wert. NativMix verbindet sich danach automatisch neu.

Unterstützte Werte: `9600` · `19200` · `38400` · `57600` · `115200`

> **Hinweis:** Die Baudrate in NativMix muss exakt dem Wert in deinem `Serial.begin(...)` entsprechen. Bei Abweichung empfängt NativMix nur unlesbaren Datenmüll und erkennt keine Kanalwerte.

## Auto-Erkennung & Hot-Plug

NativMix erkennt `/dev/ttyACM0`, `/dev/ttyUSB0` oder beliebige USB-Seriel-Geräte automatisch. Wird der Arduino getrennt, verbindet sich NativMix nach dem Wiederanstecken selbstständig neu.

## Berechtigungen

Falls NativMix nicht auf den seriellen Port zugreifen kann, siehe [Berechtigungen](Berechtigungen.md).

