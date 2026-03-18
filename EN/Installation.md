# Installation

## Supported Operating Systems

| OS | Status | Notes |
| :--- | :---: | :--- |
| **Arch Linux / CachyOS** | ✅ Stable | AUR package, fully tested |
| **openSUSE Tumbleweed** | 🧪 Tested | OBS package |
| **openSUSE Slowroll** | 🧪 Tested | OBS package |
| **Pop!_OS 24.04 / COSMIC** | 🧪 Tested | OBS (Ubuntu) package, briefly tested |
| **Ubuntu 25.04 / 25.10** | 🔧 In Progress | OBS package, untested |
| **Fedora 42 / 43 / Nobara** | 🔧 In Progress | OBS package, fixes in progress |
| **Debian 12 / 13** | 🔧 In Progress | OBS package, untested |
| **Raspberry Pi OS** | 🔧 In Progress | OBS package, untested |
| **Windows** | 📋 Planned | — |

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

## Ubuntu 25.10 / 25.04 *(untested)*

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

## Dependencies

`python-pyqt6`, `python-pulsectl`, `python-pyserial`, `python-setproctitle`, `python-mido`, `python-rtmidi`

[![OBS Build Status](https://build.opensuse.org/projects/home:knoelliX/packages/nativmix/badge.svg)](https://software.opensuse.org/download.html?project=home%3AknoelliX&package=nativmix)
