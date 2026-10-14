# A/B-Crossfader

NativMix kann zwischen zwei Kanalgruppen (Seite **A** und Seite **B**) mit einem horizontalen Crossfader unter den Mixer-Strips überblenden. Die Kanal-Fader behalten in der GUI ihren **Base**-Pegel; das Backend wendet `effective = base × side_gain` an — die Audio-Lautstärke folgt dem Crossfader, ohne gespeicherte Fader-Positionen zu überschreiben.

## Aktivieren

1. Mixer öffnen (Einrichtung nicht nur im Compact-Modus — die Bar bleibt danach auch in Compact sichtbar, wenn aktiviert).
2. Crossfader-Zeile unter den Kanal-Strips: Feature über die Bar / den zugehörigen Schalter aktivieren (gespeichert im **aktiven Profil**).
3. Kanäle über die Menüs **A** / **B** auf der Bar zuweisen (nur aktuell sichtbare Strips), oder im Strip-Menü **Targets** (**Send to crossfader A / B** — unter den USB-Control-Einträgen, falls vorhanden).

Kanäle mit Seite **none** bleiben vom Crossfader unberührt.

## USB-Steuerung (physischer Fader → Crossfader)

Nur in **`usb`** oder **`hybrid`**:

1. **Targets** auf einem **USB**-Strip öffnen (kein MIDI-Strip).
2. **Use this fader as crossfader control** wählen.
3. Der Strip friert ein (Anzeige **XF**); das Poti steuert die Crossfader-Position statt Mix-Lautstärke. Apps / Hardware / V-Sink auf diesem Index werden geleert.

Zurücksetzen: **Targets → Clear crossfader control**.

> Im Modus **`midi_only`** bietet Targets **keine** Fader→Crossfader-Zuweisung (kein USB-Control). Stattdessen MIDI Learn auf der Bar nutzen.

## MIDI Learn (Bar)

1. **`hybrid`** oder **`midi_only`**, **Einstellungen → MIDI edit controls** an, und **✏ Edit MIDI Channel** aktivieren (gleiche Edit-Mode-Sperre wie bei Strip-Learn).
2. Kompakten **Learn**-Button unter der Bar klicken (oder Rechtsklick → **Learn MIDI**), dann CC am Controller bewegen.
3. Die Bar speichert MIDI-Kanal + CC im aktiven Profil. Löschen über Rechtsklick → **Clear MIDI**.

Der Learn-Capture springt den Crossfader im selben CC-Tick nicht. Seiten-Labels zeigen zugewiesene Kanalnamen (bei schmalem Fenster gekürzt).

## Verhalten

| Thema | Detail |
| :--- | :--- |
| GUI vs. Audio | Fader-Widgets bleiben bei Base-%; Audio nutzt Effective-Gain. |
| Profil | Position, Aktiv-Flag, A/B-Seiten, USB-Control-Index und MIDI-Binding liegen im **Profil** (zusammen mit Labels / Mappings). |
| Windows | Gleiches Base×Gain-Modell unter WASAPI. |
| Seiten-Labels | Zeigen zugewiesene Kanalnamen (bei schmalem Fenster gekürzt). |
| Breite | Bar-Breite skaliert mit der Strip-Gruppe (ca. 2–6 Strip-Breiten), zentriert unter den Kanälen — nicht vollfensterbreit. |

Siehe auch [[MIDI-Steuerung|DE-MIDI-Steuerung]] und [[Funktionen|DE-Funktionen]].
