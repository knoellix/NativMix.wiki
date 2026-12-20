# Funktionen

## Hardware-Integration

- **deej-Kompatibilität** — Vollständig kompatibel mit dem Standard-deej-Arduino-Protokoll.
- **Physische Regler** — Weise jeden Arduino-Potentiometer einer oder mehreren Anwendungen zu.
- **Einstellbare Lautstärkekurve** — Anpassbare Fader-Kurve (Linear bis Kubisch) für ein natürliches Lautstärkeempfinden.
- **Poti-Invertierung** — Drehe die Richtung eines Potentiometers um (0 = 100%, 1023 = 0%), konfigurierbar pro Kanal oder global.
- **Auto-Erkennung & Hot-Plug** — Erkennt beliebige USB-Seriel-Geräte automatisch und verbindet sich nach einem Trennen selbstständig wieder.
- **Auto-Unmute** — Ein stummgeschalteter Kanal wird automatisch wieder laut, wenn der physische Regler deutlich bewegt wird.

## Audio-Routing

- **App-Modus** — Steuere die Lautstärke einzelner Anwendungs-Audiostreams direkt.
- **Multi-App-Gruppierung** — Weise mehrere Anwendungen einem einzigen Regler zu.
- **System Master** — Ein Kanal kann die Master-Lautstärke und den Mute-Status des Standard-Ausgabegeräts steuern.
- **Alle anderen Apps** — Ein Kanal steuert alle nicht explizit zugewiesenen Audiostreams als Gruppe.
- **Geräte-Modus** — Steuere die Lautstärke physikalischer Audio-Geräte direkt (Lautsprecher, Kopfhörer, Mikrofone). *(nur Linux)*
- **App-Pinning** — Apps können einem Kanal zugewiesen werden, auch wenn sie gerade nicht laufen. Im `+ App`-Dialog gibt es dazu den Eintrag „✏ App-Name eingeben…" am Ende der Liste.
- **Virtuelle Sinks (V-Sinks)** — Leitet eine App durch einen dedizierten PipeWire Null-Sink, sodass der Hardware-Regler die Sink-Lautstärke steuert, nicht direkt die App. Verhindert Lautstärke-Knalls bei Seek-Operationen. *(nur Linux / PipeWire)*
- **Easy-Effects-Koexistenz** — Streams, die bereits auf einem Easy-Effects-Sink liegen, bleiben dort (kein Zurückholen auf V-Sink oder Standard-Sink). Lautstärke/Mute steuern weiter den Stream. *(nur Linux / PipeWire)*
- **Routing-Pause pro App** — Rechtsklick auf eine App-Zeile → **Pause NativMix routing** / **Resume NativMix routing** (im Profil gespeichert). Label-Farbe: Akzent = von NM geroutet; abgedunkelt = pausiert oder extern gehalten.

> **PipeWire erforderlich für V-Sinks:** Virtuelle Sinks benötigen `pw-link` und `pw-dump` aus PipeWire. Nicht verfügbar auf reinen PulseAudio-Systemen oder Windows.

## Mute-Catch Reflex-System

Verhindert 100%-Lautstärke-Knalls, wenn neue Audiostreams starten:

- **Stufe 1 (Reflex)** — Schaltet jeden neuen Stream sofort stumm, bevor Metadaten verfügbar sind.
- **Stufe 2 (Auflösung)** — Sobald der App-Name ermittelt wurde, wird die gespeicherte Regler-Lautstärke gesetzt und der Stream wieder laut geschaltet.

## Intelligente App-Erkennung

- Identifiziert sandboxed Electron/Chromium-Apps (Discord, Spotify, Chrome) durch Auslesen von `/proc/<PID>/cmdline` und Durchlaufen des Prozessbaums.
- Handhabt generische Stream-Namen wie „Chromium" oder „WEBRTC Voice Engine" korrekt.

## VU-Meter (Echtzeit-Pegelanzeige)

> 🚧 **Experimentell** — Das VU-Meter ist im aktuellen Release nicht enthalten und wird noch aktiv erforscht. Kein geplantes Veröffentlichungsdatum.

## Natives System-Theming

- Liest Dark/Light-Mode und Akzentfarbe über das **XDG Desktop Portal** (`org.freedesktop.portal.Settings`) — funktioniert auf KDE, GNOME und allen XDG-konformen Desktops.
- Style-Priorität: **Kvantum** → **Breeze** → **Fusion** (mit dunkler Fallback-Palette).
- Regler-Farben nutzen die System-Akzentfarbe via `QPalette`.
- Optionaler halbtransparenter Fensterhintergrund.

## Profil-System

Profile speichern die Kanal-Konfiguration (App-Zuweisungen, V-Sink-Einstellungen, Invertierungsflags, Fader-Positionen) unabhängig voneinander. Profile werden als JSON-Dateien in `~/.config/nativmix/profiles/` gespeichert.

- **Profile wechseln** über das Dropdown in der Titelleiste, den IPC-Befehl `--profile next/prev/name` oder zuweisbare MIDI-CCs.
- **Umbenennen** per Klick auf den Profilnamen im Dropdown — der neue Name wird automatisch gespeichert (500 ms Debounce).
- **Hinzufügen** eines neuen Profils über den **+**-Button neben dem Dropdown — das neue Profil übernimmt automatisch die aktuellen Kanal-Zuweisungen, V-Sink-Einstellungen und Fader-Positionen.
- **Löschen** des aktuellen Profils über den Profil-Bereich im Einstellungs-Panel (deaktiviert, wenn nur ein Profil vorhanden ist).
- **Profil speichern** — Speichert den aktuellen Zustand explizit über den **Profil speichern**-Button im Profil-Bereich des Einstellungs-Panels.
- **Fader-Positionen laden beim Wechsel** — wenn aktiviert (pro Profil gespeichert), werden beim Wechsel zu diesem Profil sofort die gespeicherten Fader-Pegel angewendet. Der Hardware-Input wird dann pro Kanal unterdrückt, bis die erste physische Bewegung erkannt wird (Fader-Takeover).
- **Lautstärke per CLI setzen** — `nativmix --vol KANAL PROZENT` setzt die Lautstärke eines Kanals sofort (1-basiert, 0–100 %). Die Hardware übernimmt automatisch wieder, sobald der Fader bewegt wird — ideal für motorisierte Fader-Setups.
- **MIDI-CC-Umschaltung** — globale Nächstes/Vorheriges-CCs und/oder ein direktes CC pro Profil über den ausklappbaren Bereich „Profile Switching (MIDI)" im Einstellungs-Panel zuweisen.

## Einstellungen

Das Einstellungs-Panel verwendet ausklappbare Bereiche — Klick auf den Bereichstitel zum Auf- oder Zuklappen.

| Einstellung | Beschreibung |
| :--- | :--- |
| Serielle Port-Auswahl | Port wählen oder Auto-Erkennung nutzen. Der verbundene Port wird mit ★ markiert. Das Feld ist editierbar (auch Symlinks wie `/dev/deej`). |
| Auto-discover Device | Wenn deaktiviert, verbindet sich NativMix nur mit dem eingetragenen Port — verhindert falsche Geräte bei mehreren USB-Serial-Adaptern. |
| Master-Ausgang | Wähle das Standard-Wiedergabegerät direkt aus NativMix. |
| Fader Curve Intensity | Anpassung der Lautstärkekurve (Linear » Quadratisch » Kubisch). |
| Don't hide | Beim Schließen (X) wird das Fenster nur in den System-Tray minimiert. |
| Autostart | Aktivieren/Deaktivieren. Nutzt `systemd --user` (bevorzugt, wenn `nativmix.service` vorhanden) oder XDG `~/.config/autostart/` als Fallback. Der Button zeigt „(systemd)" wenn der Systemd-Modus aktiv ist. |
| Transparenz | Fenstertransparenz ein-/ausschalten. |
| Invert-Option anzeigen | Zeigt oder verbirgt die „Invertieren"-Checkbox pro Kanal im Hauptmixer. |
| MIDI edit controls | Zeigt oder verbirgt **+ Add MIDI Channel** und **✏ Edit MIDI Channel** unter dem Mixer (`hybrid` / `midi_only`). Standard: an. Details: [[MIDI-Steuerung|DE-MIDI-Steuerung]]. |
| MIDI Actions | Öffnet das globale MIDI-Actions-Fenster: Mediensteuerung und benannte User-Befehle. Details: [[MIDI-Steuerung|DE-MIDI-Steuerung]]. |
| VU Meter (experimental) | Im aktuellen Release nicht enthalten — experimentell, kein geplantes Veröffentlichungsdatum. |
| **Profile** *(ausklappbar)* | Fader-Positionen laden beim Wechsel (pro Profil); Profil speichern; Aktuelles Profil löschen. |
| **Profile Switching (MIDI)** *(ausklappbar)* | MIDI-CCs für Nächstes Profil, Vorheriges Profil und ein direktes CC für das aktive Profil zuweisen. Alle per Learn-Button lernbar. |
| Sync fader position to MIDI controller | Sendet outbound MIDI-CC bei Lautstärkeänderungen an den physischen Controller (Standard: aus). Nur `hybrid` / `midi_only`. Details: [[MIDI-Steuerung|DE-MIDI-Steuerung]]. |
| **Debug Controls** *(ausklappbar)* | Panic Button (Audio-Routing zurücksetzen), MIDI Panic (MIDI-Thread neu starten), Debug-Logging-Toggle, Log-Ordner öffnen. |

## Kanalverwaltung

- **Drag-and-Drop-Reihenfolge** — Ziehe einen Kanal-Strip am Grip/Separator (nicht am Label — das benennt um), damit die GUI zur physischen MIDI-/Arduino-Reihenfolge passt. Im Kompaktmodus deaktiviert. Reihenfolge im Profil als `channel_order`.
- **Kanal umbenennen** — Doppelklick auf das Kanallabel (z.B. „CH 1") öffnet einen Dialog zum Umbenennen. Der Name wird gespeichert und bleibt nach einem Neustart erhalten.
- **Kanalanzahl (USB/Arduino)** — Die Anzahl der Kanäle wird automatisch vom Arduino bestimmt. Schickt der Arduino z.B. 5 Werte, erscheinen 5 Kanäle — keine manuelle Konfiguration nötig.
- **MIDI-Kanäle** — Im MIDI-Modus können Kanäle manuell über **+ Add MIDI Channel** hinzugefügt und entfernt werden (sichtbar nur wenn **Einstellungen → MIDI edit controls** an ist). Mit **✏ Edit MIDI Channel** werden die kanalspezifischen Learn-, Mute-CC- und Delete-Buttons eingeblendet.
- **MIDI Mute** — Weise einem MIDI-Taster oder -Schalter die Mute-Toggle-Funktion eines Kanals zu. Learn akzeptiert CC-Wert 127 oder Note On (Velocity > 0). Fader auf Mute-CC bleiben sicher, weil Zwischenwerte ignoriert werden.
- **MIDI Actions** — Einstellungsbutton für globales Play/Pause, Next, Previous, Stop und benannte Shell-Befehle. Details: [[MIDI-Steuerung|DE-MIDI-Steuerung]].

## A/B-Crossfader

Horizontaler Crossfader unter den Kanal-Strips: Kanäle Seite **A** oder **B** zuweisen (Bar-Menüs oder **Targets → Send to crossfader A/B**), Bar per USB-Poti steuern (**Targets → Use this fader as crossfader control**, nur `usb`/`hybrid`) oder per MIDI Learn auf der Bar (`hybrid`/`midi_only` + Edit-MIDI — **Learn**-Button oder Rechtsklick). Seiten-Labels zeigen Kanalnamen. GUI-Fader behalten den Base-Pegel; Audio nutzt `base × side_gain`. Details: [[A/B-Crossfader|DE-Crossfader]].

## Kompaktmodus

Klicke auf den **Compact**-Toggle in der Fenster-Titelleiste, um den Mixer auf eine Fader-only-Ansicht zu reduzieren:

- App-Listen, Kanal-Toggles (Modus, V-Sink, Invertierung) und MIDI-Buttons werden ausgeblendet.
- Das Fenster schrumpft auf die Mindestgröße der sichtbaren Fader (+ Crossfader) und **sperrt die Größe** (kein Resize); die vorherige Breite/Höhe wird beim Ausschalten wiederhergestellt.
- Fader-Abstände und Kanalbreiten bleiben erhalten; links/rechts gleicher Außenabstand.
- Einstellungen öffnen beendet Compact (Settings brauchen ein frei skalierbares Fenster).
- Die **Compact**- und **Don't Close**-Toggles bleiben jederzeit in der Titelleiste sichtbar.

## Neustart & Update-Handling

- **`nativmix --restart`** — Startet die laufende Instanz per IPC vollständig neu. Alle Threads, Module und der Audio-Zustand werden sauber neu geladen (entspricht einem manuellen Beenden und Neustarten).
- **Automatischer Neustart nach Update** — NativMix prüft alle 60 Sekunden, ob sich die installierte Paketversion geändert hat. Wird ein Update erkannt (z.B. nach `paru -Su`, `apt upgrade`, `zypper dup`), startet sich der Prozess automatisch neu. Nur bei korrekt installierten Paketen aktiv — im Dev/Editable-Mode wird der Check still übersprungen.
- **PipeWire-Reconnect + V-Sink-Wiederherstellung** — Wenn PipeWire neu startet (z.B. nach einem Absturz oder `systemctl --user restart pipewire`), verbindet sich NativMix automatisch neu und führt nach 3 Sekunden ein Audio-Audit durch — alle V-Sinks werden neu erstellt und das Routing wird wiederhergestellt, ohne dass ein manueller Neustart nötig ist.

## Tray-Icon

- Linksklick oder Doppelklick zum Ein-/Ausblenden des Hauptfensters.
- Nach dem Wiederöffnen aus dem Tray zeigen die Fader-Slider wieder die gespeicherten Positionen (ab v1.0.14).
- Rechtsklick öffnet das Tray-Menü: **Anzeigen / Ausblenden** — **Einstellungen …** — **NativMix neu starten** — **NativMix beenden**.

