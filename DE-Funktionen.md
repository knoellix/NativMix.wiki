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
- **Geräte-Modus** — Steuere die Lautstärke physikalischer Audio-Geräte direkt (Lautsprecher, Kopfhörer, Mikrofone).
- **App-Pinning** — Apps können einem Kanal zugewiesen werden, auch wenn sie gerade nicht laufen. Im `+ App`-Dialog gibt es dazu den Eintrag „✏ App-Name eingeben…" am Ende der Liste.

> **PipeWire erforderlich für V-Sinks:** Virtuelle Sinks (V-Sinks) benötigen `pw-link` und `pw-dump` aus PipeWire. Auf reinen PulseAudio-Systemen (z.B. Ubuntu 20.04, Debian Bullseye) ist V-Sink-Routing nicht verfügbar. Die normale App-Lautstärkeregelung funktioniert auf jedem PulseAudio/PipeWire-System.

## Mute-Catch Reflex-System

Verhindert 100%-Lautstärke-Knalls, wenn neue Audiostreams starten:

- **Stufe 1 (Reflex)** — Schaltet jeden neuen Stream sofort stumm, bevor Metadaten verfügbar sind.
- **Stufe 2 (Auflösung)** — Sobald der App-Name ermittelt wurde, wird die gespeicherte Regler-Lautstärke gesetzt und der Stream wieder laut geschaltet.

## Intelligente App-Erkennung

- Identifiziert sandboxed Electron/Chromium-Apps (Discord, Spotify, Chrome) durch Auslesen von `/proc/<PID>/cmdline` und Durchlaufen des Prozessbaums.
- Handhabt generische Stream-Namen wie „Chromium" oder „WEBRTC Voice Engine" korrekt.

## VU-Meter (Echtzeit-Pegelanzeige)

> ⚠️ **Plattform-Status:** Das VU-Meter ist aktuell nur auf **CachyOS** stabil getestet. Auf anderen Distributionen (openSUSE, Debian/Ubuntu, Pop!_OS usw.) kann es zu abweichendem Verhalten, Abstürzen oder erhöhtem Speicherverbrauch kommen. **Bitte deaktiviere das VU-Meter auf diesen Systemen vorerst** (Einstellungen → VU Meter (experimental) → Checkbox ausschalten). Feedback und Erfahrungsberichte aus anderen Distros sind sehr willkommen — melde dich gerne im [Issue Tracker](https://github.com/knoelliX/NativMix/issues).

Jeder Kanal zeigt einen animierten Pegelbalken direkt im Fader-Widget.

- **Visuelle Integration** — Die VU-Animation liegt als transparentes Overlay über dem nativen System-Fader, der dabei sein volles Aussehen (Kvantum, Breeze, Fusion) behält.
- **Peak-Hold-Marker** — Ein 2-px-Strich zeigt den zuletzt erreichten Spitzenpegel an und fällt danach langsam ab.
- **Perceptual Scaling** — Die Anzeige nutzt eine Potenz-Kurve (γ = 0,45) statt linearer Skalierung, damit mittlere Pegel gut sichtbar sind.
- **V-Sink-Kanäle** — Echter Audiopegel vom Monitor-Source des Null-Sinks via `pulsectl.get_peak_sample()`. Die Messung läuft in einem isolierten Subprocess — stürzt PipeWires libpulse ab, bleibt die Haupt-App unberührt; nach 3 Abstürzen wechselt der Kanal automatisch auf den Proxy-Modus.
- **App-Kanäle (ohne V-Sink)** — Zeigt den konfigurierten Fader-Pegel als Näherungswert (kein echter Audiopegel, da die per-Stream-Messung in PipeWire derzeit einen Crash auslöst).
- **Aktivieren / Deaktivieren** — Einstellungen → **VU Meter (experimental)** Checkbox. Bei deaktiviertem VU-Meter werden alle Balken sofort auf 0 gesetzt und der Mess-Thread gestoppt.

> **Bekannte Einschränkung:** App-Kanäle ohne V-Sink zeigen den Fader-Pegel, nicht den tatsächlichen Audiosignalpegel — siehe [Bekannte Fehler](#bekannte-fehler) weiter unten in der Fehlerbehebung.

## Natives System-Theming

- Liest Dark/Light-Mode und Akzentfarbe über das **XDG Desktop Portal** (`org.freedesktop.portal.Settings`) — funktioniert auf KDE, GNOME und allen XDG-konformen Desktops.
- Style-Priorität: **Kvantum** → **Breeze** → **Fusion** (mit dunkler Fallback-Palette).
- Regler-Farben nutzen die System-Akzentfarbe via `QPalette`.
- Optionaler halbtransparenter Fensterhintergrund.

## Einstellungen

| Einstellung | Beschreibung |
| :--- | :--- |
| Serielle Port-Auswahl | Port wählen oder Auto-Erkennung nutzen. Der verbundene Port wird mit ★ markiert. |
| Master-Ausgang | Wähle das Standard-Wiedergabegerät direkt aus NativMix. |
| Fader Curve Intensity | Anpassung der Lautstärkekurve (Linear » Quadratisch » Kubisch). |
| Don't hide | Beim Schließen (X) wird das Fenster nur in den System-Tray minimiert. |
| Autostart | Aktivieren/Deaktivieren. Nutzt `systemd --user` (bevorzugt, wenn `nativmix.service` vorhanden) oder XDG `~/.config/autostart/` als Fallback. Der Button zeigt „(systemd)" wenn der Systemd-Modus aktiv ist. |
| Transparenz | Fenstertransparenz ein-/ausschalten. |
| Invert-Option anzeigen | Zeigt oder verbirgt die „Invertieren"-Checkbox pro Kanal im Hauptmixer. |
| VU Meter (experimental) | Aktiviert/deaktiviert die Echtzeit-Pegelbalken an jedem Fader. |
| Panic Button | Ein-Klick-Reset — evakuiert alle Apps aus V-Sinks, entfernt Sinks, setzt Routing zurück. |
| MIDI Panic | Ein-Klick-Reset für das MIDI-Subsystem — startet den MIDI-Thread neu und bereinigt virtuelle Ports. |
| Debug-Logging | Aktiviert ausführliches `DEBUG`-Level-Logging (wirkt sofort). |
| Log-Ordner öffnen | Öffnet das Log-Verzeichnis im System-Dateimanager. |

## Kanalverwaltung

- **Kanal umbenennen** — Doppelklick auf das Kanallabel (z.B. „CH 1") öffnet einen Dialog zum Umbenennen. Der Name wird gespeichert und bleibt nach einem Neustart erhalten.
- **Kanalanzahl (USB/Arduino)** — Die Anzahl der Kanäle wird automatisch vom Arduino bestimmt. Schickt der Arduino z.B. 5 Werte, erscheinen 5 Kanäle — keine manuelle Konfiguration nötig.
- **MIDI-Kanäle** — Im MIDI-Modus können Kanäle manuell hinzugefügt und entfernt werden.

## Tray-Icon

- Linksklick oder Doppelklick zum Ein-/Ausblenden des Hauptfensters.
- Rechtsklick öffnet das Tray-Menü: **Anzeigen / Ausblenden** — **Einstellungen …** — **NativMix beenden**.

