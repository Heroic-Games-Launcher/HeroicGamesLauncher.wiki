# Steam Deck

## Usage

Install and configure games from **Desktop Mode only**. Running Heroic itself in Game Mode is not supported. Install/update/manage games in Desktop Mode, then launch them from Game Mode.

## How to Install Heroic Games Launcher

### Flatpak (Recommended)

1. Switch to Desktop Mode.
2. Open Discover.
3. Search for "Heroic" and install **Heroic Games Launcher**.
4. Launch Heroic like any other app.

#### Flatpak Permissions

Purpose: access SD cards, other partitions, external drives.

**KDE (Steam Deck):**

1. System Settings → Applications → Flatpak Permission Settings.
2. Select Heroic Games Launcher.
3. Under Permissions → Filesystem Access → Add New → add your path → set to read/write → OK.
4. Restart Heroic.

**Non-KDE:** install Flatseal from Discover, select Heroic, add folders under Filesystem, restart Heroic.

### AppImage

1. Switch to Desktop Mode.
2. Download `Heroic-*.AppImage` from the [Releases page](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher/releases) ("Show all assets" if needed).
3. Move it to `/home/deck/Applications` (create the folder if needed).
4. Right-click → Properties → Permissions → check "Is Executable".
5. Double-click to run.

#### Game Mode (not recommended)

1. Desktop Mode: right-click the AppImage → Add to Steam.
2. Game Mode: open the shortcut → Gear icon → Properties → Shortcut → Launch Options → type `--no-sandbox`.

## How to Add Heroic Games to Steam / Game Mode

Non-Steam games appear under the "Non-Steam" tab.

### Manual

1. Desktop Mode: open Heroic.
2. Install or select a game.
3. Click the three vertical dots (top-right) → **Add to Steam**.

### Automatic

1. Desktop Mode: open Heroic → Settings → enable "Add games to Steam automatically".
2. Newly installed games are added to Steam automatically.

## HDR

### Flatpak

#### Installing Gamescope

Heroic Flatpak requires the Gamescope Flatpak for HDR. Versions now match (3.17.0), so no "close enough" caveat.

1. Desktop Mode → open Konsole.
2. Run: `flatpak install flathub org.freedesktop.Platform.VulkanLayer.gamescope/x86_64/26.08`
3. Select the runtime entry and confirm.
4. HDR now works in Game Mode.

#### Optional: Freezing Gamescope Updates

1. `sudo flatpak mask org.freedesktop.Platform.VulkanLayer.gamescope`
2. Unmask: `sudo flatpak --remove mask org.freedesktop.Platform.VulkanLayer.gamescope`

#### Validating Gamescope's Version

1. `gamescope --version` → expect `3.17.0` on current SteamOS.
2. Compare with Flathub; current versions match (3.17.0).

### AppImage

HDR works out of the box with the AppImage.

## Common Issues

### Mangohud does not work

Install the Flatpak MangoHud: `flatpak install flathub org.freedesktop.Platform.VulkanLayer.MangoHud/x86_64/26.08` (current version 0.8.4).

### Gamescope not available

Install the Flatpak Gamescope: `flatpak install flathub org.freedesktop.Platform.VulkanLayer.gamescope/x86_64/26.08`.

### Videos don't play (Steam Deck / Flatpak)

Enable **Prefer system libraries** in the game's settings.