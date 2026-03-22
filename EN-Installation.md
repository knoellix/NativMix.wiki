# Installation

## Supported Operating Systems

> **Note on "Stable":** Unless otherwise noted, "Stable" means the package installs and no obvious errors appear on first use. Only **Arch Linux / CachyOS** is daily-driven and tested in production.

| OS | Status | Notes |
| :--- | :---: | :--- |
| **Arch Linux / CachyOS** | ✅ Stable | AUR package, daily driver |
| **Ubuntu 25.04 / 25.10** | ✅ Stable | OBS package, tested on Pop!_OS |
| **Pop!_OS 24.04 / COSMIC** | ✅ Stable | OBS (Ubuntu) package, GUI tested, no log errors |
| **openSUSE Tumbleweed** | ✅ Stable | OBS package, GUI tested, no log errors |
| **openSUSE Slowroll** | ❓ Untested | OBS package |
| **Fedora 42 / 43 / Nobara** | 🔧 In Progress | OBS package, being worked on |
| **Debian 12 / 13** | 🔧 In Progress | OBS package, untested |
| **Raspberry Pi OS** | ❓ Untested | Cannot verify — hardware not available |
| **Windows 10 / 11** | 🔧 In Progress | Early alpha — installer available, being actively worked on |

---

## Arch Linux / CachyOS (AUR)

```bash
paru -S nativmix
# or
yay -S nativmix
```

---

## OBS Packages (openSUSE, Fedora, Ubuntu, Debian, Raspberry Pi)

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

## Debian 13 / 12 / Raspberry Pi OS *(untested)*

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

---

## Dependencies

`python-pyqt6`, `python-pulsectl`, `python-pyserial`, `python-setproctitle`, `python-mido`, `python-rtmidi`

[![OBS Build Status](https://build.opensuse.org/projects/home:knoelliX/packages/nativmix/badge.svg)](https://software.opensuse.org/download.html?project=home%3AknoelliX&package=nativmix)

