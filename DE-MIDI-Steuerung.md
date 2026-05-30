# MIDI-Steuerung

NativMix hat native MIDI-Unterstützung zur Lautstärkeregelung über beliebige MIDI-CC-Geräte.

## Funktionen

- **MIDI-Learn** — Weise MIDI-CC-Regler oder Fader direkt aus der GUI dynamisch jedem Kanal zu.
- **Virtual MIDI Port** — Ein integriertes virtuelles MIDI-Gerät („NativMix") steht für headless Routing (z.B. via `pw-link`) zur Verfügung — ohne physische Kabel oder Loopbacks.
- **Direkte Integration** — Native Unterstützung für ALSA und USB-MIDI-Controller via `mido` / `python-rtmidi`.
- **Präzise Regelung** — Latenzarme Lautstärkeregelung mit 7-Bit MIDI-Auflösung.
- **Fader-Feedback (optional)** — NativMix kann Lautstärkeänderungen als outbound MIDI-CC an den Controller zurücksenden (motorisierte Fader, bidirektionale Controller).

## Eingabe-Modi

NativMix unterstützt drei Eingabe-Modi, die in den Einstellungen konfigurierbar sind:

| Modus | Beschreibung |
| :--- | :--- |
| `usb` | Nur die Arduino-Potentiometer steuern die Lautstärke. |
| `midi_only` | Nur MIDI-CC-Nachrichten steuern die Lautstärke. |
| `hybrid` | Arduino und MIDI steuern die Lautstärke gleichzeitig. |

## Kanal-Steuerung

### Buttons ein-/ausblenden

Klicke auf **✏ Edit MIDI Channel** in der Mixer-Toolbar, um die kanalspezifischen Buttons (Learn, Mute-CC, Delete) für alle MIDI-Kanäle gleichzeitig ein- oder auszublenden. So bleibt die Oberfläche übersichtlich, wenn keine Zuweisungen geändert werden müssen.

## MIDI-Learn (Lautstärke)

1. Klicke auf **✏ Edit MIDI Channel**, um die Kanal-Buttons einzublenden.
2. Klicke auf **Learn** beim gewünschten Kanal und bewege den Regler/Fader am MIDI-Controller.
3. Die CC-Nummer wird automatisch zugewiesen.

## MIDI Mute-CC

Weise einem MIDI-Taster oder -Schalter die Mute-Toggle-Funktion eines Kanals zu:

1. Klicke auf **✏ Edit MIDI Channel**, um die Kanal-Buttons einzublenden.
2. Klicke auf **Mute-CC** beim gewünschten Kanal und drücke dann den gewünschten Taster/Schalter am MIDI-Controller (er muss CC-Wert **127** senden).
3. Jeder Druck auf diesen Taster schaltet den Kanal stumm bzw. wieder laut.

> **Hinweis:** Nur CC-Wert 127 löst den Mute-Toggle aus (Standard-Tastendruck). Fader und Potis, die Zwischenwerte (1–126) senden, werden ignoriert — ein Fader auf Mute-CC ist also sicher und löst nur aus, wenn er ganz oben ist.

## Fader-Feedback (NativMix → Controller)

NativMix kann gespeicherte bzw. aktuelle Kanal-Lautstärken als **outbound MIDI-CC** an einen physischen Controller senden — z. B. damit motorisierte Fader oder bidirektionale Regler die Position in NativMix widerspiegeln.

Aktivierung: **Einstellungen → Sync fader position to MIDI controller** (Standard: aus).

| | |
| :--- | :--- |
| Verfügbar in | `hybrid` und `midi_only` (nicht im reinen `usb`-Modus) |
| Gerät | Physischer MIDI-Controller mit passendem **Output-Port** (derselbe Gerätename wie der Input) |
| Virtueller Port | Nur Eingang — **kein** outbound CC über „NativMix (Virtual Port)" |
| Fedora / Nobara | Wie bei allen virtuellen Ports: `portmidi`-Backend — physische Controller funktionieren normal |

**Wann wird synchronisiert?** u. a. beim Profilwechsel (mit gespeicherten Fader-Positionen), per `nativmix --vol`, bei GUI-Regleränderungen, nach dem Wiederöffnen aus dem Tray und kurz nach dem Start.

**Feedback-Schleifen-Schutz:** Wenn NativMix einen Fader per CC bewegt, werden eingehende CC-Werte in einer 5-%-Toleranz kurz ignoriert — analog zum Arduino-Fader-Takeover. Erst eine bewusste physische Bewegung über die Toleranz hinaus steuert NativMix wieder.

> **Tipp:** Während **MIDI-Learn** auf einem Kanal aktiv ist, kann outbound Sync stören — Toggle bei Bedarf kurz deaktivieren.

## Virtueller MIDI-Port

Der integrierte virtuelle Port **„NativMix"** ist immer in ALSA/PipeWire verfügbar. Du kannst beliebige MIDI-Quellen via `pw-link` oder einem Patchbay wie **Helvum** oder **Carla** damit verbinden.

