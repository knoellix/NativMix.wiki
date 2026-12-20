# Flatpak

NativMix is available as a Flatpak (`net.knoellix.NativMix`). Audio (PipeWire/PulseAudio), MIDI, and Arduino/USB work inside the sandbox.

> **Not on Flathub yet.** Build and install locally from the main repository for now.
> Planned: also publish via **OBS** (immutable distros / without Flathub) — see issue [#31](https://github.com/knoelliX/NativMix/issues/31).

---

## When to use Flatpak

Use the Flatpak build when:

- your distribution has **no suitable native package** (AUR, OBS, etc.), or
- native dependencies are hard to satisfy on your system, or
- you run an **immutable** or niche setup where native installs are awkward, or
- you **prefer Flatpak** as your install method.

If a native package exists for your distro, that remains the **preferred** path. Flatpak is the portable fallback — not a replacement for every Linux user.

---

## Requirements

- Linux with **PipeWire** or **PulseAudio**
- working audio routing on the host
- for Arduino faders: host permissions for serial devices (e.g. `/dev/ttyACM*`, often `dialout` / `uucp` group)
- Flatpak runtime: `org.kde.Platform//6.8` (see build docs in the main repo)

MIDI is **included** in the Flatpak bundle (`python-rtmidi`); no separate optional install step.

MIDI Actions user commands run on the **host** via `flatpak-spawn --host` (manifest talk-name `org.freedesktop.Flatpak`). Media transport uses the Flatpak MPRIS permission.

---

## Appearance (important difference from native installs)

**The Flatpak does not use your desktop's native Qt theme** (Breeze, Kvantum, GNOME styling, etc.).

Inside the sandbox, Qt typically only has the **Fusion** style available. NativMix therefore uses a **dedicated Flatpak light/dark palette** with a subtle cool-blue accent — not your full system theme.

What *does* follow the system:

- **Light vs dark** is read from the XDG Desktop Portal (`org.freedesktop.appearance color-scheme`) — **at startup and on live changes**.

What does *not* match the native app:

- KDE/GNOME accent colors, window decorations from your global theme, and full system styling like on a native install.

This is intentional: predictable UI inside the sandbox beats a half-broken “almost native” look.

---

## Autostart (Flatpak vs host)

- **Native install:** unchanged — `~/.config/autostart/` and/or systemd user unit from Settings.
- **Flatpak:** Background portal (`org.freedesktop.portal.Background`). Settings detects the portal-created host desktop file; if the portal is missing, a clear warning is shown instead of failing silently.

---

## Build and run (local)

Full step-by-step instructions, troubleshooting (`fchownat`, state dir), and permission notes:

**[packaging/FLATPAK.md](https://github.com/knoelliX/NativMix/blob/main/packaging/FLATPAK.md)** in the main repository.

Short version after cloning the repo:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install -y flathub org.kde.Platform//6.8 org.kde.Sdk//6.8

mkdir -p "$HOME/.cache/nativmix-flatpak/build" \
         "$HOME/.cache/nativmix-flatpak/repo" \
         "$HOME/.cache/nativmix-flatpak/state"

cd /path/to/nativmix
flatpak-builder --user --install --force-clean \
  --state-dir="$HOME/.cache/nativmix-flatpak/state" \
  "$HOME/.cache/nativmix-flatpak/build" \
  flatpak/net.knoellix.NativMix.yml \
  --repo="$HOME/.cache/nativmix-flatpak/repo"

flatpak run net.knoellix.NativMix
```

> Build on a **native Linux filesystem** (e.g. `$HOME`). Repositories on NTFS/exFAT under `/mnt/...` can break `flatpak-builder` unless build/state dirs are in `$HOME`.

---

## Sandbox permissions (overview)

The current manifest grants broad device access for Arduino serial (`--device=all`) plus PulseAudio/PipeWire socket access. This is a pragmatic first profile for hardware validation; permissions may be tightened in future releases without removing core functionality.

See the manifest at `flatpak/net.knoellix.NativMix.yml` in the main repo.

---

## See also

- [[Installation|EN-Installation]] — native packages (AUR, OBS)
- [[Permissions|EN-Permissions]] — udev / serial on the host
- [[Troubleshooting|EN-Troubleshooting]]
