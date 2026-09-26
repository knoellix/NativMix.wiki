# Windows-Tipps: AutoHotkey v2

Unter Windows fängt NativMix globale Hotkeys noch nicht selbst ab. Wenn dein Arduino (oder ein anderes Pad) bereits **F13–F24** als USB-Tastatur sendet — z. B. der Repo-Sketch [`PyFader-4-sliders+keys_12.ino`](https://github.com/knoellix/NativMix/blob/main/arduino/PyFader-4-sliders+keys_12.ino) — kannst du die Tasten mit **[AutoHotkey v2](https://www.autohotkey.com/)** belegen.

Bitte **nur v2** verwenden. AutoHotkey v1 ist eine andere Sprache; v1-Beispiele nicht in v2 einfügen.

Typische Einsatzfälle:

- **Mikrofon** stumm schalten (Windows-Capture)
- **NativMix-Kanal** per CLI/IPC muten (`nativmix --toggle-mute N`)
- **Media-Tasten** senden (Play/Pause, Next) — wie bei einer Maus mit Multimedia-Tasten

> **Linux:** Dort besser Desktop-Kurzbefehle (z. B. KDE → Eigene Kurzbefehle) auf `nativmix --toggle-mute N`. Siehe [[IPC & CLI|DE-IPC-und-CLI]]. Diese Seite gilt für Windows.

## Voraussetzungen

1. [AutoHotkey v2](https://www.autohotkey.com/) installieren.
2. NativMix installiert und für Kanal-Mute **gestartet**.
3. Arduino (oder Gerät) sendet die Tasten, die du bindest (F13–F24 o. ä.).

Optional nur für Skip/Pause: Sketch anpassen, sodass ein Button echte **HID-Media-Keys** (Play/Pause, Next) sendet. Windows behandelt das wie Multimedia-Maus — dafür kein AHK nötig. F-Tasten können für Mute / NativMix bleiben.

## Beispielskript (AHK v2)

Als z. B. `nativmix-hotkeys.ahk` speichern und mit AutoHotkey **v2** starten. Kanalnummern und Pfad zu `nativmix.exe` anpassen.

```ahk
#Requires AutoHotkey v2.0
#SingleInstance Force

; Typische Installationspfade (den vorhandenen wählen):
;   A_ProgramFiles "\NativMix\nativmix.exe"
;   EnvGet("LocalAppData") "\Programs\NativMix\nativmix.exe"
NmExe := A_ProgramFiles "\NativMix\nativmix.exe"
if !FileExist(NmExe)
    NmExe := EnvGet("LocalAppData") "\Programs\NativMix\nativmix.exe"

; F13 → Standard-Mikrofon mute togglen (Windows)
; Gerätename ist nicht immer "Microphone" — siehe Hinweise unten.
F13:: {
    try SoundSetMute(-1, , "Microphone")
    catch
        SoundSetMute(-1)  ; Fallback — kann das falsche Gerät treffen
}

; F14 → Mute auf NativMix-Kanal 3 umschalten (1-basiert; App muss laufen)
F14:: {
    if FileExist(NmExe)
        Run('"' NmExe '" --toggle-mute 3', , "Hide")
}

; F15 / F16 → Media (wie Maus Next / Play-Pause)
F15:: Send("{Media_Play_Pause}")
F16:: Send("{Media_Next}")
```

Jeden physischen Button nur **einer** Aufgabe zuordnen (Mic-Mute **oder** NativMix-Mute **oder** Media). Doppelbelegung führt zu doppelten Aktionen.

## Hinweise

| Thema | Detail |
| :--- | :--- |
| Mic-Gerätename | `"Microphone"` passt nicht immer. Wenn das falsche Input mutet: in AHK v2 den richtigen Endpunkt wählen ([v2-Doku](https://www.autohotkey.com/docs/v2/)). |
| `--toggle-mute N` | Wie unter Linux. `N` ist **1-basiert** (1 = erster Mixerkanal). NativMix muss bereits laufen. Alle Befehle: [[IPC & CLI|DE-IPC-und-CLI]]. |
| PATH | Wenn `nativmix` im PATH liegt: `Run('nativmix --toggle-mute 3', , "Hide")` statt Vollpfad. |
| Autostart | Verknüpfung der `.ahk`-Datei im Windows-Autostart-Ordner (oder Aufgabenplanung), wenn die Bindings bei jedem Login aktiv sein sollen. |
| In-App-Hotkeys | Native Mute-Hotkeys in NativMix für Windows sind ein mögliches späteres Feature; AHK v2 schließt die Lücke heute. |

## Mute-Hotkeys in der App (Windows)

NativMix kann Tasten auch ohne AutoHotkey binden:

1. Rechtsklick auf den Kanal-**Mute**-Button.
2. **Learn hotkey…** wählen und eine Taste drücken (z. B. F13 vom Arduino).
3. **Clear hotkey** entfernt die Bindung.

Die App muss laufen. Media-Keys (Play/Pause/Next) weiterhin besser per AHK oder Firmware — siehe oben.
