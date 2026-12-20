# Flatpak

NativMix ist als Flatpak verfügbar (`net.knoellix.NativMix`). Audio (PipeWire/PulseAudio), MIDI und Arduino/USB funktionieren in der Sandbox.

> **Noch nicht auf Flathub.** Aktuell lokal aus dem Haupt-Repository bauen und installieren.
> Geplant: zusätzlich Veröffentlichung über **OBS** (immutable Distros / ohne Flathub) — siehe Issue [#31](https://github.com/knoelliX/NativMix/issues/31).

---

## Wann Flatpak sinnvoll ist

Flatpak lohnt sich, wenn:

- es für deine Distribution **kein passendes natives Paket** gibt (AUR, OBS, …), oder
- native Abhängigkeiten bei dir schwer auflösbar sind, oder
- du ein **immutable** oder exotisches Setup nutzt, oder
- du **Flatpak grundsätzlich bevorzugst**.

Wenn ein natives Paket verfügbar ist, bleibt das der **bevorzugte** Weg. Flatpak ist der portable Fallback — kein Ersatz für jeden Linux-Nutzer.

---

## Voraussetzungen

- Linux mit **PipeWire** oder **PulseAudio**
- funktionierendes Audio-Routing auf dem Host
- für Arduino-Regler: Host-Berechtigungen für Serial-Geräte (z. B. `/dev/ttyACM*`, oft Gruppe `dialout` / `uucp`)
- Flatpak-Runtime: `org.kde.Platform//6.8` (Details im Haupt-Repo)

MIDI ist im Flatpak **fest enthalten** (`python-rtmidi`); kein separates optionales Paket nötig.

MIDI-Actions-User-Befehle laufen auf dem **Host** über `flatpak-spawn --host` (Manifest-Talk-Name `org.freedesktop.Flatpak`). Die Mediensteuerung nutzt die Flatpak-MPRIS-Berechtigung.

---

## Erscheinungsbild (wichtiger Unterschied zur nativen Installation)

**Im Flatpak gibt es nicht dein natives Desktop-Qt-Theme** (Breeze, Kvantum, GNOME-Stil usw.).

In der Sandbox steht Qt meist nur der **Fusion**-Stil zur Verfügung. NativMix nutzt deshalb eine **eigene Flatpak-Hell/Dunkel-Palette** mit dezentem kühlem Blau als Akzent — nicht dein komplettes System-Design.

Was vom System übernommen wird:

- **Hell vs. Dunkel** wird über das XDG Desktop Portal (`org.freedesktop.appearance color-scheme`) gelesen — **beim Start und bei Live-Wechsel**.

Was nicht wie bei der nativen App ist:

- KDE/GNOME-Akzentfarben, globale Fenster-Dekorationen und vollständiges System-Styling wie auf dem Host.

Das ist Absicht: vorhersagbares UI in der Sandbox statt halb kaputtem „fast nativ“.

---

## Autostart (Flatpak vs. Host)

- **Native Installation:** unverändert — `~/.config/autostart/` und/oder systemd-User-Unit über die Einstellungen.
- **Flatpak:** Background-Portal (`org.freedesktop.portal.Background`). Die UI erkennt die portal-erzeugte Desktop-Datei auf dem Host; fehlt das Portal, erscheint eine klare Warnung statt stiller Fehlschlag.

---

## Bauen und starten (lokal)

Ausführliche Anleitung, Troubleshooting (`fchownat`, state dir) und Rechte-Hinweise:

**[packaging/FLATPAK.md](https://github.com/knoelliX/NativMix/blob/main/packaging/FLATPAK.md)** im Haupt-Repository.

Kurzfassung nach dem Klonen:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install -y flathub org.kde.Platform//6.8 org.kde.Sdk//6.8

mkdir -p "$HOME/.cache/nativmix-flatpak/build" \
         "$HOME/.cache/nativmix-flatpak/repo" \
         "$HOME/.cache/nativmix-flatpak/state"

cd /pfad/zu/nativmix
flatpak-builder --user --install --force-clean \
  --state-dir="$HOME/.cache/nativmix-flatpak/state" \
  "$HOME/.cache/nativmix-flatpak/build" \
  flatpak/net.knoellix.NativMix.yml \
  --repo="$HOME/.cache/nativmix-flatpak/repo"

flatpak run net.knoellix.NativMix
```

> Auf einem **nativen Linux-Dateisystem** bauen (z. B. `$HOME`). Repos unter NTFS/exFAT auf `/mnt/...` können `flatpak-builder` brechen, wenn Build/State nicht in `$HOME` liegen.

---

## Sandbox-Rechte (Überblick)

Das aktuelle Manifest erlaubt breiten Gerätezugriff für Arduino-Serial (`--device=all`) plus PulseAudio/PipeWire. Das ist ein pragmatischer erster Stand für Hardware-Tests; Rechte können später enger werden, ohne Kernfunktionen zu verlieren.

Manifest: `flatpak/net.knoellix.NativMix.yml` im Haupt-Repo.

---

## Siehe auch

- [[Installation|DE-Installation]] — native Pakete (AUR, OBS)
- [[Berechtigungen|DE-Berechtigungen]] — udev / Serial auf dem Host
- [[Fehlerbehebung|DE-Fehlerbehebung]]
