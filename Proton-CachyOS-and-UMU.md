# Proton-CachyOS and UMU

## Proton-CachyOS

A Proton fork by the CachyOS team (includes DXVK-Sarek and D7VK). Heroic supports downloading/updating it in the Wine/Proton Manager (`Proton-CachyOS` type). It has been the **default Proton** since 2.22.1. GE-Proton remains supported; Wine-GE was removed from manager options.

## UMU (umu-launcher)

UMU (`umu-run`) wraps Proton so it runs with a Steam-like environment (Steam Runtime + `GAMEID`) without Steam installed.

- Heroic auto-locates `umu-run` in PATH or uses the bundled `runtimePath/umu/umu_run.py`.
- UMU is **on by default** for Proton runners on Linux (`disableUMU` defaults to false).
- Heroic auto-downloads UMU if missing.
- Sets `GAMEID` from per-game `umuGameId` or fetches from the UMU database (cached).
- UMU supplies the Steam Runtime; Heroic avoids double-wrapping when `steamRuntime` is already enabled.
- Steam Runtime options: None, scout-on-soldier (1.0), soldier (2.0), sniper (3.0), steamrt4 (4.0).

## Settings

- Global: Settings → Games → **UMU (Proton)** → **Disable UMU** (launches Proton directly).
- Per game: Settings → Advanced → **UMU GAMEID override** (`umuGameId`).
- Per game: **Disable UMU game fixes** (`disableProtonFixes`).
- Native Linux games: **Steam runtime (native Linux games)** (`steamRuntime` / `defaultSteamRuntime`).

## Troubleshooting

- Native game launching through UMU unexpectedly: set Wine version to none / disable UMU; ensure Steam runtime not forced.
- UMU nesting fixed in 2.22.3/2.22.4. Update if on 2.22.2.