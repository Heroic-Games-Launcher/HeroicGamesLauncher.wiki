# Using Heroic on a Mac computer

## OS Version

We always recommend the latest macOS version. Heroic requires macOS 12 or newer.

## Compatibility Layers

Heroic supports several compatibility layers to run Windows games on macOS. Mac gaming is less mature than on Linux/Windows; you may need to try different layers.

### Wine-Crossover

Heroic installs `Wine-Crossover` builds from https://github.com/Gcenx/winecx/releases. Current mirrored build: 23.7.1-1 (based on Crossover 23). Works on Intel and Apple Silicon.

Limitations:
- Based on Crossover 23, while commercial Crossover is at 26.x (27 preview available).
- Does not support DX12.
- Many games show invisible content due to a DXVK-on-Mac issue.
- See the release notes for details.

This is NOT the commercial Crossover.

### Wine-Staging (Wine-Devel)

Heroic installs Wine-Staging from https://github.com/Gcenx/macOS_Wine_builds/releases (current 11.21). Based on Wine, more up-to-date. Intel and Apple Silicon. Supports Wined3d, DXVK, DXMT.

### Game Porting Toolkit (GPTK)

Heroic installs GPTK builds from https://github.com/Gcenx/game-porting-toolkit/releases (current Game-Porting-Toolkit-3.0-3). Based on Apple's Game Porting Toolkit. Modern DX11/DX12 games, Apple Silicon only, uses D3DMetal. Wired Xbox controller fix landed in 3.0.2+.

### Whisky

Heroic can use Whisky, but it is discontinued (April 2025; repo read-only since May 2025) and not recommended. Community forks exist but are unsupported. Prefer GPTK/Wine-Staging/Crossover.

### Crossover (commercial)

Heroic supports the commercial Crossover (14-day free trial, then paid) from https://www.codeweavers.com/crossover (current 26.x; 27 preview). Most powerful: frequent updates, Intel + Apple Silicon, multiple graphics layers. See Crossover's Heroic integration guide.

### Others

Tools like Sikarugir are not yet compatible with Heroic.

## Running DirectX games

- **DXVK (DXVK-MacOS)**: fork converting DX to Vulkan. Outdated (v1.10.3-20230507-repack) but works for many. DX10/11 only. Only option for Intel Macs.
- **DXMT**: Metal-based, more up-to-date (v0.80). DX10/11. Apple Silicon (experimental Intel). Last MIT-licensed release; v0.81 planned.
- **D3DMetal**: DX11/12. Apple Silicon only (GPTK + commercial Crossover).
- **Wined3d**: default, not recommended. DX11 and below.

## Will "my game" work?

Try the layers and hope for the best. Anti-cheat titles almost never work on macOS.

Resources:
- [Crossover compatibility](https://www.codeweavers.com/compatibility)
- [AppleGamingWiki](https://www.applegamingwiki.com/wiki/Home)
- Personal test spreadsheets (see original page)

## Apple Silicon (M chips)

### Rosetta

Required for x86/64 software. Install/update with `softwareupdate --install-rosetta`. Missing/outdated Rosetta shows `Error: spawn Unknown system error -86`.

### DXMT (M chips only)

Added in 2.19. Install a Wine-Staging version in the Wine/Proton Manager; two variants appear (DXVK and DXMT). Only applies to new Wine-Staging installs; reinstall an existing version to get the DXMT variant.

## Intel chips

No translation layer needed, but GPTK is unavailable. Use Wine-Crossover, Wine-Staging or commercial Crossover.

## Winetricks setup

Heroic applies known fixes from https://github.com/Heroic-Games-Launcher/known-fixes. For these, winetricks must be set up:

Warnings you may see:
- `7z not installed!`
- `cabextract not installed!`
- `zenity not installed!`

Fixes:
- `cabextract`: `brew install cabextract` (needed for d3dcompiler fixes).
- `zenity`: `brew install zenity` (GUI interface).
- `7z`: `brew install 7zip` then symlink: `sudo ln -s $(which 7zz) $(dirname $(which 7zz))/7z`.

MacPorts also works (post-PR #5353).

## Wired Xbox controller not working with GPTK

Known issue before GPTK 3.0.2. Update GPTK, use wireless, another controller, or switch to Crossover.

## Incorrect report of available empty space

Related to Time Machine snapshots. Disable or clean up old snapshots.

## Running Steam for Windows

See [Installing Steam for Windows on MacOS](Installing-Steam-for-Windows-on-MacOS). Heroic removed the "Install Steam" button in 2.19; install Steam manually via "Add Game → Run Installer First".