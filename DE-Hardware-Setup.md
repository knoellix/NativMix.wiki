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

## Auto-Erkennung & Hot-Plug

NativMix erkennt `/dev/ttyACM0`, `/dev/ttyUSB0` oder beliebige USB-Seriel-Geräte automatisch. Wird der Arduino getrennt, verbindet sich NativMix nach dem Wiederanstecken selbstständig neu.

## Berechtigungen

Falls NativMix nicht auf den seriellen Port zugreifen kann, siehe [Berechtigungen](Berechtigungen.md).

