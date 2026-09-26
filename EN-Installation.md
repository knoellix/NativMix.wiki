# Installation

## Supported Operating Systems

> **Note on "Stable":** Unless otherwise noted, "Stable" means the package installs and no obvious errors appear on first use. Only **Arch Linux / CachyOS** is daily-driven and tested in production.

| OS | Status | Notes |
| :--- | :---: | :--- |
| **Arch Linux / CachyOS** | ✅ Stable | AUR package, daily driver |
| **Ubuntu 25.04 / 25.10** | ✅ Stable | OBS package, tested on Pop!_OS |
| **Ubuntu 24.04 / 24.10** | ✅ Stable | OBS package |
| **Linux Mint 22** | ✅ Stable | Uses Ubuntu 24.04 OBS package |
| **Pop!_OS 24.04 / COSMIC** | ✅ Stable | OBS (Ubuntu) package, GUI tested, no log errors |
| **openSUSE Tumbleweed** | ✅ Stable | OBS package, GUI tested, no log errors |
| **openSUSE Slowroll** | ❓ Untested | OBS package |
| **Fedora 42 / 43 / Nobara** | ✅ Stable | OBS package, core functions tested — uses portmidi instead of rtmidi (no virtual MIDI port) |
| **Debian 12 / 13** | ✅ Stable | OBS package — based on Ubuntu compatibility |
| **Raspberry Pi OS** | ❓ Untested | Cannot verify — hardware not available |
| **Windows 10 / 11** | 🔧 In Progress | Early alpha — installer available, being actively worked on |

> **Windows testers wanted!** The Windows backend works in basic testing but hasn't seen real daily-use feedback yet.
> If you run NativMix on Windows for more than a day or two, I'd love to hear how it holds up.
> Please open an issue: [GitHub Issues](https://github.com/knoellix/NativMix/issues)

> **Fedora & GNOME feedback welcome!** Fedora uses portmidi instead of rtmidi — the virtual MIDI port is not available there.
> If everything works for you (GUI, faders, MIDI), a quick note would be great: [GitHub Issues](https://github.com/knoellix/NativMix/issues)

---

## Arch Linux / CachyOS (AUR)

```bash
paru -S nativmix
# or
yay -S nativmix
```

---

## Flatpak (portable fallback)

NativMix can also be installed as a Flatpak when native packages are unavailable or you prefer sandboxed installs. **Not on Flathub yet** — local build from the repository.

→ **Full guide:** [[Flatpak|EN-Flatpak]]

**Theme note:** The Flatpak does **not** use your native desktop theme (Breeze/Kvantum). It uses a dedicated **light/dark** palette; light vs dark follows your system setting automatically at startup via the XDG portal.

---

## OBS Packages (openSUSE, Fedora, Ubuntu, Linux Mint, Debian, Raspberry Pi)

[![OBS Build Status](https://build.opensuse.org/projects/home:knoelliX/packages/nativmix/badge.svg)](https://software.opensuse.org/download.html?project=home%3AknoelliX&package=nativmix)

> **Easy install:** Select your distribution on the OBS download page — install commands are generated automatically:
>
> **[software.opensuse.org → NativMix](https://software.opensuse.org/download.html?project=home%3AknoelliX&package=nativmix)**

Or manually:

---

## openSUSE Tumbleweed / Slowroll

```bash
sudo zypper addrepo https://download.opensuse.org/repositories/home:knoelliX/openSUSE_Tumbleweed/home:knoelliX.repo
sudo zypper refresh
sudo zypper install nativmix
# or
sudo zypper addrepo https://download.opensuse.org/repositories/home:knoelliX/openSUSE_Slowroll/home:knoelliX.repo
sudo zypper refresh
sudo zypper install nativmix
```

---

## Fedora / Nobara

> **Note:** Fedora uses `portmidi` instead of `rtmidi` — the virtual MIDI port is not available. Physical MIDI devices work normally.

```bash
sudo dnf config-manager addrepo --from-repofile=https://download.opensuse.org/repositories/home:knoelliX/Fedora_43/home:knoelliX.repo
sudo dnf install nativmix
# or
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
# or
echo 'deb http://download.opensuse.org/repositories/home:/knoelliX/xUbuntu_25.04/ /' | sudo tee /etc/apt/sources.list.d/home:knoelliX.list
curl -fsSL https://download.opensuse.org/repositories/home:knoelliX/xUbuntu_25.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_knoelliX.gpg > /dev/null
sudo apt update
sudo apt install nativmix
```

---

## Ubuntu 24.10 / 24.04 — and Linux Mint 22

> **Linux Mint 22** is based on Ubuntu 24.04 — use the `xUbuntu_24.04` repository below.

```bash
echo 'deb http://download.opensuse.org/repositories/home:/knoelliX/xUbuntu_24.10/ /' | sudo tee /etc/apt/sources.list.d/home:knoelliX.list
curl -fsSL https://download.opensuse.org/repositories/home:knoelliX/xUbuntu_24.10/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_knoelliX.gpg > /dev/null
sudo apt update
sudo apt install nativmix
# or (Ubuntu 24.04 / Linux Mint 22)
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
# or
echo 'deb http://download.opensuse.org/repositories/home:/knoelliX/Debian_12/ /' | sudo tee /etc/apt/sources.list.d/home:knoelliX.list
curl -fsSL https://download.opensuse.org/repositories/home:knoelliX/Debian_12/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_knoelliX.gpg > /dev/null
sudo apt update
sudo apt install nativmix
```

---

## Windows 10 / 11 *(Early Alpha)*

> **Note:** Windows support is actively being worked on. Basic GUI functionality works; some features are not yet available.

**What works:**
- GUI, system tray, settings panel
- USB / Arduino faders (per-app volume control)
- System / Master volume control (WASAPI `IAudioEndpointVolume`)
- MIDI with physical devices
- WASAPI audio backend (implemented, long-term stability being evaluated)
- Config persistence

**Not available on Windows:**
- Virtual Sinks (requires PipeWire — Linux only, not planned)
- Virtual MIDI Port (WinMM limitation — not planned, use a physical MIDI device instead)
- Channel mapped to a hardware output device (not supported) — exception: "System Master" as the app name controls Windows system volume via WASAPI

**Install:**

1. Download `NativMix-<version>-Setup.exe` from [GitHub Releases](https://github.com/knoellix/NativMix/releases)
2. Run the installer
3. Launch NativMix from the Start Menu or Desktop shortcut

**Tips:** Arduino buttons that send F13–F24 (or media keys) can be wired to mic mute, NativMix `--toggle-mute`, or Play/Pause via **AutoHotkey v2** — see [[Windows: AutoHotkey|EN-Windows-AutoHotkey]].

---


## Dependencies

`python-pyqt6`, `python-pulsectl`, `python-pyserial`, `python-setproctitle`, `python-mido`, `python-rtmidi`

