# Linux Quick Start Guide

## Table of Contents

- How To Install Heroic Games Launcher
- Flatpak
- Non-Flatpak
- First Steps
- Wine and Proton
- How to Add Heroic Games to Steam
- Flatpak Permissions
- Troubleshooting

## How To Install Heroic Games Launcher

### Flatpak (recommended)

1. If you do not already have Flatpak installed, see [flatpak.org/setup](https://flatpak.org/setup/) for instructions.
   - On SteamOS (Steam Deck) or Bazzite, Flatpaks are pre-installed.
2. Open your software manager and search for "Heroic Games Launcher". Make sure it installs the Flatpak version.
   - KDE (SteamOS): "Discover". GNOME: "Software".
   - Or in a terminal: `flatpak install flathub com.heroicgameslauncher.hgl`
3. Open Heroic and continue to First Steps.

### Non-Flatpak

Heroic is also available as AppImage, deb, rpm, pacman and tar.xz. Download from [heroicgameslauncher.com/downloads](https://heroicgameslauncher.com/downloads). If you are not using the Flatpak, the Flatpak Permissions section does not apply. AppImage builds support auto-update (2.19+).

## First Steps

1. Open Heroic.
2. On the left sidebar, click **Log in** and log into your Epic, GOG, Amazon or Zoom Platform account.
3. On the left sidebar, open the **Wine/Proton Manager** (formerly "Wine Manager"), click **Proton** at the top and download **Proton-CachyOS** (default since 2.22.1) or **GE-Proton**.
   - Heroic uses the **umu launcher** by default with Proton runners, so no extra Wine dependencies are required.
4. Optional: enable **Zoom Platform** in Settings → Experimental Features.

## Wine and Proton

- Default Proton runner: **Proton-CachyOS** (2.22.1+).
- GE-Proton is still supported via the Wine/Proton Manager.
- Wine-GE was removed from the Wine/Proton Manager options.
- **umu** is on by default for Proton runners. It provides the Steam Runtime automatically. Disable per game in Game Settings → Advanced → "Disable umu" if needed.
- Native Linux games use the **Steam runtime** setting (None / scout / soldier / sniper / steamrt4).

See [Proton-CachyOS and UMU](Proton-CachyOS-and-UMU) for details.

## How to Add Heroic Games to Steam

Heroic has a built-in **Add to Steam** action:

1. Open a game page.
2. Click the three dots menu → **Add to Steam** (or enable "Add games to Steam automatically" in Settings).

Manual scripts (Heroic Bash Launcher) are a community option for advanced setups; the in-app flow is recommended.

## Flatpak Permissions

Flatpak containerization limits access. Grant extra filesystem permissions:

**KDE (including Steam Deck):**

1. System Settings → Applications → Flatpak Permission Settings.
2. Select Heroic Games Launcher → Filesystem Access → Add New → set your path to read/write → OK.
3. Restart Heroic.

**Other desktops:** use Flatseal (install from your store), select Heroic, add the needed folders under Filesystem, restart Heroic.

## Troubleshooting

See [Troubleshooting](Troubleshooting) and [Troubleshooting Heroic and Games](Troubleshooting-Heroic-and-Games).