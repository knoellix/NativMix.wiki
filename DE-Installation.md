# Installation

## Unterstützte Betriebssysteme

> **Hinweis zu "Stabil":** Sofern nicht anders angegeben bedeutet "Stabil", dass das Paket installiert und beim ersten Start keine offensichtlichen Fehler auftreten. Nur **Arch Linux / CachyOS** wird täglich genutzt und produktiv getestet.

| Betriebssystem | Status | Hinweis |
| :--- | :---: | :--- |
| **Arch Linux / CachyOS** | ✅ Stabil | AUR-Paket, täglich genutzt |
| **Ubuntu 25.04 / 25.10** | ✅ Stabil | OBS-Paket, getestet auf Pop!_OS |
| **Ubuntu 24.04 / 24.10** | ✅ Stabil | OBS-Paket |
| **Linux Mint 22** | ✅ Stabil | Nutzt Ubuntu-24.04-OBS-Paket |
| **Pop!_OS 24.04 / COSMIC** | ✅ Stabil | OBS (Ubuntu)-Paket, GUI getestet, keine Log-Fehler |
| **openSUSE Tumbleweed** | ✅ Stabil | OBS-Paket, GUI getestet, keine Log-Fehler |
| **openSUSE Slowroll** | ❓ Ungetestet | OBS-Paket |
| **Fedora 42 / 43 / Nobara** | ✅ Stabil | OBS-Paket, Grundfunktionen getestet — nutzt portmidi statt rtmidi (kein virtueller MIDI-Port) |
| **Debian 12 / 13** | ✅ Stabil | OBS-Paket — basierend auf Ubuntu-Kompatibilität |
| **Raspberry Pi OS** | ❓ Ungetestet | Kann nicht verifiziert werden — Hardware nicht verfügbar |
| **Windows 10 / 11** | 🔧 In Arbeit | Frühe Alpha — Installer verfügbar, wird aktiv entwickelt |

> **Windows-Tester gesucht!** Das Windows-Backend funktioniert in ersten Tests, hat aber noch kein echtes Alltagsfeedback bekommen.
> Wer NativMix auf Windows ein paar Tage nutzt — ich freue mich über Rückmeldungen.
> Bitte einfach ein Issue öffnen: [GitHub Issues](https://github.com/knoellix/NativMix/issues)

> **Fedora & GNOME — Feedback willkommen!** Fedora nutzt portmidi statt rtmidi — virtueller MIDI-Port ist dort nicht verfügbar.
> Wenn bei dir alles funktioniert (GUI, Fader, MIDI), kurze Rückmeldung wäre super: [GitHub Issues](https://github.com/knoellix/NativMix/issues)

---

## Arch Linux / CachyOS (AUR)

```bash
paru -S nativmix
# oder
yay -S nativmix
```

---

## Flatpak (portabler Fallback)

NativMix gibt es auch als Flatpak, wenn native Pakete fehlen oder du Sandbox-Installationen bevorzugst. **Noch nicht auf Flathub** — lokal aus dem Repository bauen.

→ **Ausführliche Anleitung:** [[Flatpak|DE-Flatpak]]

**Hinweis zum Design:** Im Flatpak gibt es **kein natives Desktop-Theme** (Breeze/Kvantum). Es gibt eine eigene **Hell/Dunkel**-Palette; Hell vs. Dunkel wird beim Start automatisch über das XDG-Portal ans System angepasst.

---

## OBS-Pakete (openSUSE, Fedora, Ubuntu, Linux Mint, Debian, Raspberry Pi)

[![OBS Build Status](https://build.opensuse.org/projects/home:knoelliX/packages/nativmix/badge.svg)](https://software.opensuse.org/download.html?project=home%3AknoelliX&package=nativmix)

> **Einfache Installation:** Wähle deine Distribution auf der OBS-Downloadseite — die Installationsbefehle werden automatisch angepasst:
>
> **[software.opensuse.org → NativMix](https://software.opensuse.org/download.html?project=home%3AknoelliX&package=nativmix)**

Oder manuell:

---

## openSUSE Tumbleweed / Slowroll

```bash
sudo zypper addrepo https://download.opensuse.org/repositories/home:knoelliX/openSUSE_Tumbleweed/home:knoelliX.repo
sudo zypper refresh
sudo zypper install nativmix
# oder
sudo zypper addrepo https://download.opensuse.org/repositories/home:knoelliX/openSUSE_Slowroll/home:knoelliX.repo
sudo zypper refresh
sudo zypper install nativmix
```

---

## Fedora / Nobara

> **Hinweis:** Fedora nutzt `portmidi` statt `rtmidi` — der virtuelle MIDI-Port ist nicht verfügbar. Physische MIDI-Geräte funktionieren normal.

```bash
sudo dnf config-manager addrepo --from-repofile=https://download.opensuse.org/repositories/home:knoelliX/Fedora_43/home:knoelliX.repo
sudo dnf install nativmix
# oder
sudo dnf config-manager addrepo --from-repofile=https://download.opensuse.org/repositories/home:knoelliX/Fedora_42/home:knoelliX.repo
sudo dnf install nativmix
```

---

## Ubuntu 25.10 / 25.04

```bash
echo 'deb http://download.opensuse.org/repositories/home:/knoelliX/xUbuntu_25.10/ /' | sudo tee /etc/apt/sources.list.d/home:knoelliX.list
curl -fsSL https://download.opensuse.org/repositories/home:knoelliX/xUbuntu_25.10/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_knoelliX.gpg > /dev/null
sudo apt update
sudo apt install nativmix
# oder
echo 'deb http://download.opensuse.org/repositories/home:/knoelliX/xUbuntu_25.04/ /' | sudo tee /etc/apt/sources.list.d/home:knoelliX.list
curl -fsSL https://download.opensuse.org/repositories/home:knoelliX/xUbuntu_25.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_knoelliX.gpg > /dev/null
sudo apt update
sudo apt install nativmix
```

---

## Ubuntu 24.10 / 24.04 — und Linux Mint 22

> **Linux Mint 22** basiert auf Ubuntu 24.04 — das `xUbuntu_24.04`-Repository unten verwenden.

```bash
echo 'deb http://download.opensuse.org/repositories/home:/knoelliX/xUbuntu_24.10/ /' | sudo tee /etc/apt/sources.list.d/home:knoelliX.list
curl -fsSL https://download.opensuse.org/repositories/home:knoelliX/xUbuntu_24.10/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_knoelliX.gpg > /dev/null
sudo apt update
sudo apt install nativmix
# oder (Ubuntu 24.04 / Linux Mint 22)
echo 'deb http://download.opensuse.org/repositories/home:/knoelliX/xUbuntu_24.04/ /' | sudo tee /etc/apt/sources.list.d/home:knoelliX.list
curl -fsSL https://download.opensuse.org/repositories/home:knoelliX/xUbuntu_24.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_knoelliX.gpg > /dev/null
sudo apt update
sudo apt install nativmix
```

---

## Debian 13 / 12 / Raspberry Pi OS

```bash
echo 'deb http://download.opensuse.org/repositories/home:/knoelliX/Debian_13/ /' | sudo tee /etc/apt/sources.list.d/home:knoelliX.list
curl -fsSL https://download.opensuse.org/repositories/home:knoelliX/Debian_13/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_knoelliX.gpg > /dev/null
sudo apt update
sudo apt install nativmix
# oder
echo 'deb http://download.opensuse.org/repositories/home:/knoelliX/Debian_12/ /' | sudo tee /etc/apt/sources.list.d/home:knoelliX.list
curl -fsSL https://download.opensuse.org/repositories/home:knoelliX/Debian_12/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_knoelliX.gpg > /dev/null
sudo apt update
sudo apt install nativmix
```

---

## Windows 10 / 11 *(Frühe Alpha)*

> **Hinweis:** Windows-Unterstützung wird aktiv entwickelt. Grundlegende GUI-Funktionen laufen; einige Features sind nicht verfügbar.

**Was funktioniert:**
- GUI, System-Tray, Einstellungen
- USB / Arduino-Fader (App-Lautstärkeregelung)
- System- / Master-Lautstärke (WASAPI `IAudioEndpointVolume`)
- MIDI mit physischen Geräten
- WASAPI-Audio-Backend (implementiert, Langzeit-Stabilität wird evaluiert)
- Konfiguration wird gespeichert

**Nicht verfügbar auf Windows:**
- Virtual Sinks (erfordert PipeWire — nur Linux, nicht geplant)
- Virtueller MIDI-Port (WinMM-Einschränkung — nicht geplant, physisches MIDI-Gerät verwenden)
- Kanal auf Hardware-Ausgabegerät gemappt (nicht unterstützt) — Ausnahme: „System Master" als App-Name steuert die Windows-Systemlautstärke über WASAPI

**Installation:**

1. `NativMix-<version>-Setup.exe` von [GitHub Releases](https://github.com/knoellix/NativMix/releases) herunterladen
2. Installer ausführen
3. NativMix über das Startmenü oder den Desktop-Shortcut starten

**Tipp:** Arduino-Buttons, die F13–F24 (oder Media-Keys) senden, lassen sich per **AutoHotkey v2** auf Mic-Mute, NativMix `--toggle-mute` oder Play/Pause legen — siehe [[Windows: AutoHotkey|DE-Windows-AutoHotkey]].

---


## Abhängigkeiten

`python-pyqt6`, `python-pulsectl`, `python-pyserial`, `python-setproctitle`, `python-mido`, `python-rtmidi`

