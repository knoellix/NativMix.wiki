# Fehlerbehebung

## Arduino / Serieller Port

**NativMix erkennt den Arduino nicht**
- Prüfe ob das Gerät unter `/dev/` erscheint (`ls /dev/ttyACM* /dev/ttyUSB*`).
- Stelle sicher, dass dein Benutzer Zugriff auf den Port hat — siehe [Berechtigungen](Berechtigungen.md).
- Wähle den Port manuell im NativMix-Einstellungspanel.

**Serieller Port trennt sich häufig**
- Meist ein USB-Kabel- oder Stromproblem. Die Hot-Plug-Wiederverbindung ist automatisch.

---

## Audio / PipeWire

**App-Lautstärke wird nicht gesteuert**
- Stelle sicher, dass die App unter `nativmix --list-apps` aufgeführt ist.
- Einige Electron/Chromium-Apps (Discord, Spotify) erscheinen möglicherweise unter einem anderen Stream-Namen. NativMix löst diese via `/proc` auf, was beim Stream-Start einen Moment dauern kann.

**Lautstärke-Spikes beim Spulen oder Vor-/Zurückspringen**
- Aktiviere einen **V-Sink** für diesen Kanal — siehe [Virtual Sinks](Virtual-Sinks.md).

**App ist stummgeschaltet und wird nicht wieder laut**
- Bewege den physischen Regler deutlich (>5% von der Position beim Stummschalten) — das löst den Auto-Unmute aus.
- Oder klicke den Mute-Button im NativMix-GUI.

---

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

## Logs

Aktiviere **Debug-Logging** im Einstellungspanel und prüfe die Log-Datei unter `~/.cache/nativmix/logs/nativmix.log` für detaillierte Ausgaben.

