# Windows tips: AutoHotkey v2

On Windows, NativMix does not yet grab global hotkeys itself. If your Arduino (or other pad) already sends **F13–F24** as a USB keyboard — for example the repo sketch [`PyFader-4-sliders+keys_12.ino`](https://github.com/knoellix/NativMix/blob/main/arduino/PyFader-4-sliders+keys_12.ino) — you can map those keys with **[AutoHotkey v2](https://www.autohotkey.com/)**.

Use **v2 only**. AutoHotkey v1 uses a different language; do not paste v1 examples into v2.

Typical uses:

- Toggle **microphone** mute (Windows capture)
- Toggle a **NativMix channel** mute via CLI/IPC (`nativmix --toggle-mute N`)
- Send **media** keys (Play/Pause, Next) — same idea as a mouse with multimedia buttons

> **Linux note:** Prefer desktop shortcuts (e.g. KDE Custom Shortcuts) calling `nativmix --toggle-mute N`. See [[IPC & CLI|EN-IPC-and-CLI]]. This page is for Windows.

## Prerequisites

1. Install [AutoHotkey v2](https://www.autohotkey.com/).
2. NativMix installed and, for channel mute, **running**.
3. Arduino (or device) sending the keys you bind (F13–F24 or others).

Optional alternative for skip/pause only: flash the Arduino so a button sends real **HID media keys** (Play/Pause, Next). Windows then handles them like a multimedia mouse — no AHK needed for that button. Keep F-keys for mute / NativMix.

## Example script (AHK v2)

Save as e.g. `nativmix-hotkeys.ahk` and run with AutoHotkey **v2**. Adjust channel numbers and the path to `nativmix.exe` for your install.

```ahk
#Requires AutoHotkey v2.0
#SingleInstance Force

; Typical install paths (pick the one that exists on your PC):
;   A_ProgramFiles "\NativMix\nativmix.exe"
;   EnvGet("LocalAppData") "\Programs\NativMix\nativmix.exe"
NmExe := A_ProgramFiles "\NativMix\nativmix.exe"
if !FileExist(NmExe)
    NmExe := EnvGet("LocalAppData") "\Programs\NativMix\nativmix.exe"

; F13 → toggle default microphone mute (Windows)
; Device name is not always "Microphone" — see notes below.
F13:: {
    try SoundSetMute(-1, , "Microphone")
    catch
        SoundSetMute(-1)  ; fallback: last used / default — may hit the wrong device
}

; F14 → toggle mute on NativMix channel 3 (1-based; app must be running)
F14:: {
    if FileExist(NmExe)
        Run('"' NmExe '" --toggle-mute 3', , "Hide")
}

; F15 / F16 → media (like mouse Next / Play-Pause)
F15:: Send("{Media_Play_Pause}")
F16:: Send("{Media_Next}")
```

Bind each physical button to **one** job (mic mute **or** NativMix mute **or** media). If the same key is also bound elsewhere, you get double actions.

## Notes

| Topic | Detail |
| :--- | :--- |
| Mic device name | `"Microphone"` may not match your endpoint. If mute hits the wrong input, list/pick the correct device name in AHK v2 (`SoundGet` / device list in the [v2 docs](https://www.autohotkey.com/docs/v2/)). |
| `--toggle-mute N` | Same CLI as Linux. `N` is **1-based** (1 = first mixer channel). NativMix must already be running. Full command list: [[IPC & CLI|EN-IPC-and-CLI]]. |
| PATH | If `nativmix` is on your PATH you can use `Run('nativmix --toggle-mute 3', , "Hide")` instead of a full path. |
| Autostart | Put a shortcut to the `.ahk` file in the Windows Startup folder, or use Task Scheduler, if you want the bindings every login. |
| In-app hotkeys | Native mute hotkeys inside NativMix for Windows are a possible future feature; AHK v2 covers the gap today. |

## Related

- [[Installation|EN-Installation]] — Windows installer
- [[Hardware Setup|EN-Hardware-Setup]] — Arduino / deej protocol
- [[IPC & CLI|EN-IPC-and-CLI]] — `--toggle-mute`, `--vol`, `--profile`, …

> 🇩🇪 **Deutsch:** [[Windows: AutoHotkey|DE-Windows-AutoHotkey]]
