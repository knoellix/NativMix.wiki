# MIDI-Steuerung

NativMix hat native MIDI-Unterstützung zur Lautstärkeregelung über beliebige MIDI-CC-Geräte.

## Funktionen

- **MIDI-Learn** — Weise MIDI-CC-Regler oder Fader direkt aus der GUI dynamisch jedem Kanal zu (MIDI-Kanal 1–16 + CC).
- **Virtual MIDI Port** — Ein integriertes virtuelles MIDI-Gerät („NativMix") steht für headless Routing (z.B. via `pw-link`) zur Verfügung — ohne physische Kabel oder Loopbacks.
- **Direkte Integration** — Native Unterstützung für ALSA und USB-MIDI-Controller via `mido` / `python-rtmidi`.
- **Präzise Regelung** — Latenzarme Lautstärkeregelung mit 7-Bit MIDI-Auflösung.
- **Feedback (optional)** — Outbound MIDI für Volume (Motorfader) und Mute-Status (Button-LEDs / Arduino-Beispiel).

## Eingabe-Modi

NativMix unterstützt drei Eingabe-Modi, die in den Einstellungen konfigurierbar sind:

| Modus | Beschreibung |
| :--- | :--- |
| `usb` | Nur die Arduino-Potentiometer steuern die Lautstärke. |
| `midi_only` | Nur MIDI-CC-Nachrichten steuern die Lautstärke. |
| `hybrid` | Arduino und MIDI steuern die Lautstärke gleichzeitig. |

## Kanal-Steuerung

### MIDI-Edit-Leiste (Einstellungen)

Unter dem Mixer erscheinen **+ Add MIDI Channel** und **✏ Edit MIDI Channel** nur in `hybrid` / `midi_only`. Über **Einstellungen → MIDI edit controls** kannst du diese Leiste komplett ausblenden (Standard: an) — praktisch für einen aufgeräumten Mixer, wenn keine Kanäle hinzugefügt oder Learn-Zuweisungen geändert werden.

### Buttons ein-/ausblenden

Steht die Leiste sichtbar, klicke auf **✏ Edit MIDI Channel**, um die kanalspezifischen Buttons (Learn, Mute-CC, Delete) für alle MIDI-Kanäle gleichzeitig ein- oder auszublenden.

## MIDI-Learn (Lautstärke)

1. Klicke auf **✏ Edit MIDI Channel**, um die Kanal-Buttons einzublenden.
2. Klicke auf **Learn** beim gewünschten Kanal und bewege den Regler/Fader am MIDI-Controller.
3. Die **MIDI-Kanalnummer (1–16) und die CC-Nummer** werden automatisch zugewiesen.
4. Optional: Über das **▼**-Menü am Learn-Button den MIDI-Kanal manuell setzen (1–16).

> **Hinweis:** „MIDI-Kanal“ meint den Protokoll-Kanal (1–16), nicht den NativMix-Strip.

## MIDI Mute-CC

Weise einem MIDI-Taster oder -Schalter die Mute-Toggle-Funktion eines Kanals zu:

1. Klicke auf **✏ Edit MIDI Channel**, um die Kanal-Buttons einzublenden.
2. Klicke auf **Mute** beim gewünschten Kanal und drücke dann den gewünschten Taster/Schalter am MIDI-Controller (er muss CC-Wert **127** senden).
3. Jeder Druck auf diesen Taster schaltet den Kanal stumm bzw. wieder laut.
4. Optional: MIDI-Kanal manuell über das **▼**-Menü am Mute-Button wählen.

> **Hinweis:** Nur CC-Wert 127 löst den Mute-Toggle aus (Standard-Tastendruck). Fader und Potis, die Zwischenwerte (1–126) senden, werden ignoriert — ein Fader auf Mute-CC ist also sicher und löst nur aus, wenn er ganz oben ist.

## Feedback (NativMix → Controller)

NativMix kann Lautstärke und Mute-Status als **outbound MIDI-CC** an einen physischen Controller senden — z. B. motorisierte Fader oder Button-LEDs.

Aktivierung: **Einstellungen → Sync fader position to MIDI controller** (Standard: aus).

| | |
| :--- | :--- |
| Verfügbar in | `hybrid` und `midi_only` (nicht im reinen `usb`-Modus) |
| Gerät | Physischer MIDI-Controller mit passendem **Output-Port** (derselbe Gerätename wie der Input) |
| Virtueller Port | Nur Eingang — **kein** outbound CC über „NativMix (Virtual Port)" |
| Fedora / Nobara | Wie bei allen virtuellen Ports: `portmidi`-Backend — physische Controller funktionieren normal |

| Richtung | Verhalten |
| :--- | :--- |
| Volume | Gespeicherte / GUI-Lautstärke als gelerntes Volume-CC (Motorfader). |
| Mute | Bei Mute-Änderung (GUI, CLI/`--mute`, MIDI-Taste): gelerntes Mute-CC mit **127 = muted**, **0 = unmuted**. |
| Arduino-Beispiel-Sketch | Mute-CC **5–8** steuern zusätzlich LED-Farbe auf CC **32–35** (Hue: 0 = rot/muted, 42 = grün/unmuted). Siehe Arduino-README im Repo. |

**Wann wird synchronisiert?** u. a. beim Profilwechsel (mit gespeicherten Fader-Positionen), per `nativmix --vol`, bei GUI-Regler-/Mute-Änderungen, nach dem Wiederöffnen aus dem Tray und kurz nach dem Start (inkl. initialem Mute-/LED-Stand).

**Feedback-Schleifen-Schutz:** Wenn NativMix einen Fader per CC bewegt, werden eingehende CC-Werte in einer 5-%-Toleranz kurz ignoriert — analog zum Arduino-Fader-Takeover. Mute-Outbound unterdrückt kurz Echo-Toggles, damit LED-Updates nicht erneut muten.

> **Tipp:** Während **MIDI-Learn** auf einem Kanal aktiv ist, kann outbound Sync stören — Toggle bei Bedarf kurz deaktivieren.

## Crossfader MIDI Learn

Die A/B-Crossfader-Bar kann ein eigenes MIDI-CC lernen (getrennt vom Volume-Learn pro Kanal) über den **Learn**-Button oder Rechtsklick. Benötigt Edit-MIDI-Modus; in `midi_only` ist das der Weg, die Bar zu steuern (Targets weist keinen USB-Fader als Control zu). Siehe [[A/B-Crossfader|DE-Crossfader]].

## Trailing CC / Throttle

Eingehende Volume-CCs werden zusammengefasst, sodass der **letzte** Wert eines Bursts nach dem Throttle-Fenster immer ankommt — kein hängender Fader einen Schritt hinter der Hardware.

## Virtueller MIDI-Port

Der integrierte virtuelle Port **„NativMix"** ist immer in ALSA/PipeWire verfügbar. Du kannst beliebige MIDI-Quellen via `pw-link` oder einem Patchbay wie **Helvum** oder **Carla** damit verbinden.
