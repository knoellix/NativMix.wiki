# Fehlerbehebung

## Arduino / Serieller Port

**NativMix erkennt den Arduino nicht**
- Prüfe ob das Gerät unter `/dev/` erscheint (`ls /dev/ttyACM* /dev/ttyUSB*`).
- Stelle sicher, dass dein Benutzer Zugriff auf den Port hat — siehe [Berechtigungen](Berechtigungen.md).
- Wähle den Port manuell im NativMix-Einstellungspanel.

**Serieller Port trennt sich häufig**
- Meist ein USB-Kabel- oder Stromproblem. Die Hot-Plug-Wiederverbindung ist automatisch.

**Kurz falsche Fader-Werte direkt nach USB-Reconnect**
- Behoben in **v1.0.14**: Transiente Reconnect-Frames mit falscher Kanalanzahl werden verworfen. Bei älteren Versionen kurz warten, bis der Arduino wieder stabile Werte sendet, oder auf v1.0.14+ aktualisieren.

---

## Audio / PipeWire

**App-Lautstärke wird nicht gesteuert**
- Stelle sicher, dass die App unter `nativmix --list-apps` aufgeführt ist.
- Einige Electron/Chromium-Apps (Discord, Spotify) erscheinen möglicherweise unter einem anderen Stream-Namen. NativMix löst diese via `/proc` auf, was beim Stream-Start einen Moment dauern kann.

**Spotify (oder eine andere App) erscheint als `audio-src` oder unter einem generischen Namen**

Seit einem neueren Spotify-Update registriert Spotify seinen Audio-Stream ohne Prozess-ID (`pid=0`). NativMix kann den Prozessbaum dadurch nicht mehr zurückverfolgen — das ist eine Plattform-Einschränkung, kein Fehler.

Was `nativmix --list-apps` dann anzeigt:
```json
{
  "app_name": "audio-src",
  "pid": 0,
  "binary": "N/A",
  "anonymous": true
}
```

Im Stream-Picker (`+ App`-Schaltfläche) werden anonyme Streams mit `[no process — map by name]` gekennzeichnet.

**Was tun:** Den Stream über seinen angezeigten Namen (z.B. `audio-src`) einem Kanal zuweisen. NativMix steuert ihn dann korrekt. Der Name bleibt über Neustarts stabil, solange die App ihre PipeWire-Registrierung nicht ändert.

> **Hinweis:** Wer Spotify über den AUR als `spotify-bin` installiert hat, profitiert von NativMix 1.0.11 und neuer: Der Binary-Name wird korrekt erkannt und der Stream wird als `"Spotify"` aufgelöst — sofern der Stream eine gültige PID hat.

**Lautstärke-Spikes beim Spulen oder Vor-/Zurückspringen**
- Aktiviere einen **V-Sink** für diesen Kanal — siehe [Virtual Sinks](Virtual-Sinks.md).

**App ist stummgeschaltet und wird nicht wieder laut**
- Bewege den physischen Regler deutlich (>5% von der Position beim Stummschalten) — das löst den Auto-Unmute aus.
- Oder klicke den Mute-Button im NativMix-GUI.

**GNOME: Systemlautstärke reagiert träge oder stockt**
- Behoben in **v1.0.14** (redundante Pulse-Volume-Writes). Tritt vor allem auf, wenn ein Kanal auf **System Master** gemappt ist und die Lautstärke über NativMix gesteuert wird. Auf v1.0.14+ aktualisieren.

**Fader-Slider zeigen 100 % nach Tray-Schließen und Neuöffnen, obwohl die Lautstärke stimmt**
- Behoben in **v1.0.14** — nur die GUI-Position war veraltet, das Audio-Routing war korrekt. Auf v1.0.14+ aktualisieren.

---


**App springt zwischen Easy Effects und NativMix (Ping-Pong)**
- Behoben ab **v1.0.19+**: liegt der Stream auf einem Easy-Effects-Sink, lässt NativMix ihn dort. Lautstärke/Mute greifen weiter am Stream.
- App bewusst bei EE (oder einem anderen Nicht-NM-Sink) lassen: Rechtsklick auf die App → **NativMix-Routing pausieren**.
- Routing wieder von NativMix übernehmen: App von Easy Effects wegnehmen (oder Pause beenden) — danach routet NativMix wieder auf den Kanal-V-Sink bzw. den Standard-Sink.

## Virtual Sinks

**App ist nach dem Aktivieren eines V-Sinks stumm**
- Kurz warten — NativMix braucht ~50 ms, bis PipeWire den neuen Sink registriert hat und der Fader-Wert gesetzt wird.
- Hilft das nicht, nutze den **Panic Button** in den Einstellungen, um das gesamte V-Sink-Routing zurückzusetzen, und aktiviere dann erneut.

**System-Lautstärke ändert sich beim Bewegen eines Sliders nach V-Sink-Erstellung**
- Das war ein bekanntes Problem, das behoben wurde. Stelle sicher, dass du die neueste Version verwendest.

---

---

## Autostart

**NativMix startet doppelt (zwei Tray-Icons)**

Das passiert, wenn sowohl die alte XDG-Autostart-Datei als auch der systemd-Dienst aktiv sind. Bei einer Neuinstallation über den AUR wird automatisch ein `nativmix.service` eingerichtet — wenn gleichzeitig noch `~/.config/autostart/nativmix.desktop` existiert, startet NativMix zweimal.

NativMix erkennt das beim Start und migriert automatisch: Sobald der Autostart-Button einmal geklickt wird (ein- oder ausschalten), entfernt NativMix die XDG-Datei und wechselt auf systemd.

Alternativ kann die XDG-Datei manuell entfernt werden:

```bash
rm ~/.config/autostart/nativmix.desktop
```

Prüfen, welcher Dienst aktiv ist:

```bash
systemctl --user is-enabled nativmix.service   # systemd
ls ~/.config/autostart/nativmix.desktop         # XDG
```

**Autostart funktioniert nicht (systemd)**

```bash
systemctl --user enable nativmix.service
systemctl --user start nativmix.service
```

Falls `nativmix.service` unbekannt ist, ist das Paket möglicherweise nicht korrekt installiert. Prüfe die AUR-Installation.

---

## Plattform- & Desktop-Besonderheiten

### Fedora / Nobara

**"Virtual MIDI Port" ist in den Einstellungen ausgegraut**

Fedora und Nobara verwenden standardmäßig `portmidi` als MIDI-Backend. Virtuelle MIDI-Ports benötigen `rtmidi` mit ALSA-Unterstützung — `portmidi` bietet das nicht. NativMix erkennt das aktive Backend automatisch und deaktiviert die Option „NativMix (Virtual Port)" mit einem erklärenden Tooltip.

Das ist eine Plattform-Einschränkung. Virtuelle MIDI-Ports sind auf Fedora/Nobara nicht verfügbar und es gibt keinen unterstützten Workaround. Alle physischen MIDI-Controller funktionieren normal.

---

### Windows (Alpha)

NativMix unter Windows befindet sich in einer frühen Alpha-Phase. Folgende Unterschiede gelten:

| Funktion | Linux | Windows |
|---|---|---|
| Audio-Backend | PipeWire / PulseAudio | WASAPI (pycaw) — implementiert, Stabilität wird evaluiert |
| App-Lautstärkeregelung via Arduino | Unterstützt | Implementiert (frühe Alpha) |
| System- / Master-Lautstärke | Unterstützt | Unterstützt (WASAPI) |
| Kanal auf Hardware-Ausgabegerät gemappt | Unterstützt | Nicht unterstützt |
| Virtual Sinks (V-Sinks) | Unterstützt | Nicht unterstützt |
| Virtual MIDI Port | Unterstützt (rtmidi + ALSA) | Nicht unterstützt (WinMM hat keine virtuellen Ports) |
| Autostart | systemd User-Service | Windows Registry `Run`-Schlüssel |
| IPC-Socket | Unix Socket (`$XDG_RUNTIME_DIR/nativmix_ipc_<uid>.sock`) | Named Pipe (`\\.\pipe\nativmix_ipc_<uid>`) |
| Log-Datei | `~/.cache/nativmix/logs/nativmix.log` | `%LOCALAPPDATA%\nativmix\logs\nativmix.log` |
| Konfigurationsdatei | `~/.config/nativmix/config.json` | `%APPDATA%\nativmix\config.json` |

**NativMix verschwindet, wenn das Fenster geschlossen wird**
- Das ist erwartetes Verhalten — NativMix minimiert sich in den System-Tray. Klicke auf das Tray-Icon, um das Fenster wieder anzuzeigen. Über das Rechtsklick-Menü des Tray-Icons kann NativMix vollständig beendet werden.
- Wenn kein Tray-Icon erscheint, aktiviere den System-Tray in den Taskleisteneinstellungen.

---

## Bekannte Fehler

### Fader verlieren ihre Akzentfarbe bei Fokusverlust

**Symptom:** Die Fader-Slider wechseln von der System-Akzentfarbe zu einer ausgegrauten Darstellung, sobald ein anderes Fenster den Fokus erhält.

**Ursache:** Einige Qt-Styles (insbesondere **Kvantum** und **Breeze**) rendern Slider-Grooves im inaktiven Zustand absichtlich abgeblendet, sobald das übergeordnete Fenster nicht mehr das aktive Fenster ist. Dieses Verhalten ist tief im C++-Rendering der jeweiligen Styles verankert und lässt sich aus Python/PyQt6 heraus nicht zuverlässig überschreiben.

**Auswirkung:** Rein kosmetisch — alle Fader funktionieren normal. Lautstärke, Routing und VU-Meter sind nicht betroffen.

**Workaround:** Keiner bekannt. Als mögliche Abschwächung kann in den KDE-Systemeinstellungen unter *Erscheinungsbild → Farben → Optionen* „Inaktive Farben anwenden" deaktiviert werden — das hilft in einigen Kvantum-Themes.

---

## Konfiguration

**Einstellungen gehen nach einem Absturz oder Stromausfall verloren**

NativMix speichert die Konfiguration atomar. Wenn die Datei beschädigt ist (z.B. durch einen unvollständigen Schreibvorgang), benennt NativMix sie automatisch in `config.json.bak` um und startet mit Standardwerten. Das Backup befindet sich unter:

- Linux: `~/.config/nativmix/config.json.bak`
- Windows: `%APPDATA%\nativmix\config.json.bak`

---

## VU-Meter

Das VU-Meter ist im aktuellen Release nicht enthalten und wird noch aktiv erforscht. Kein geplantes Veröffentlichungsdatum.

---

## Logs

Aktiviere **Debug-Logging** im Einstellungspanel und prüfe die Log-Datei unter `~/.cache/nativmix/logs/nativmix.log` für detaillierte Ausgaben.

Unter **Windows** befindet sich die Log-Datei unter `%LOCALAPPDATA%\nativmix\logs\nativmix.log`.

