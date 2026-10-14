# A/B Crossfader

NativMix can fade between two groups of channels (side **A** and side **B**) with a horizontal crossfader under the mixer strips. Channel faders keep their **base** level in the GUI; the backend applies `effective = base × side_gain` so audio follows the crossfader without rewriting stored fader positions.

## Enable

1. Open the mixer (not Compact-only for setup — the bar stays visible in Compact once enabled).
2. Use the crossfader row under the channel strips: enable the feature from the bar / settings path that toggles the crossfader (stored in the **active profile**).
3. Assign channels to **A** or **B** via the **A** / **B** menus on the bar (only currently visible strips appear), or from a strip’s **Targets** menu (**Send to crossfader A / B** — under the USB control items when those apply).

Channels with side **none** are unaffected by the crossfader.

## USB control (physical fader → crossfader)

In **`usb`** or **`hybrid`** mode only:

1. Open **Targets** on a **USB** strip (not a MIDI strip).
2. Choose **Use this fader as crossfader control**.
3. That strip freezes (shows **XF**); its poti drives the crossfader position instead of mix volume. Apps / hardware / V-Sink are cleared on that index.

Clear via **Targets → Clear crossfader control**.

> In **`midi_only`**, Targets does **not** offer fader→crossfader assignment (no USB control). Use MIDI Learn on the bar instead.

## MIDI Learn (bar)

1. Switch to **`hybrid`** or **`midi_only`**, keep **Settings → MIDI edit controls** on, and enable **✏ Edit MIDI Channel** (same edit mode that gates Learn on strips).
2. Click the compact **Learn** button under the bar (or right-click the bar → **Learn MIDI**), then move a CC on your controller.
3. The bar stores MIDI channel + CC in the active profile. Clear via right-click → **Clear MIDI**.

The Learn capture does not jump the crossfader on the same CC tick. Side labels show assigned channel names (elided when narrow).

## Behaviour notes

| Topic | Detail |
| :--- | :--- |
| GUI vs audio | Fader widgets stay at base %; audio uses effective gain. |
| Profile | Position, enabled flag, A/B sides, USB control index, and MIDI binding live in the **profile** (with channel labels / mappings). |
| Windows | Same base×gain model on WASAPI. |
| Width | Bar width scales with the strip group (about 2–6 strip widths), centered under the channels — not full window width. |

See also [[MIDI Control|EN-MIDI-Control]] and [[Features|EN-Features]].
