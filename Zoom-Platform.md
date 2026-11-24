# Zoom Platform (experimental)

Heroic has an experimental integration with the Zoom Platform store.

## Enable

Settings → Experimental Features → toggle "Zoom Platform support (only linux)" (default off). Stored as `experimentalFeatures.zoomPlatform`.

## What it provides

- Zoom Platform as a store alongside Epic, GOG, Amazon.
- Login flow in the Login screen.
- Library refresh from zoom-platform.com.
- Store web view, import/export wizard, console mode, filters, store badge/logo support.

## Install / launch

- Install platforms: Windows or Linux.
- Linux: downloads/extracts `.tar.xz` (or runs installer), finds `start.sh` or DOSBox `.conf`.
- Windows: runs installer under Wine, then detects DOSBox games or picks the game `.exe`.
- DOSBox games are detected via new `.conf` files.
- Launch: native when possible; otherwise through Wine/Proton with UMU support.

## Limitations

- No cloud saves.
- No game updates, repair or move install.
- Import is partial; stop is partial.
- UI labels it Linux-only, but backend is platform-aware (Windows native installs, Linux native, others via Wine/Proton). Treat as experimental on all platforms.