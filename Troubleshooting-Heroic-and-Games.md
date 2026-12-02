This page covers known issues and possible solutions.

# Troubleshooting Heroic

## Problem: Heroic won't open

- Run Heroic from a terminal to see errors.
- Windows Portable EXE: check your `TEMP` folder location (#2223).
- macOS: allow-list Heroic with `xattr -r -d com.apple.quarantine /Applications/Heroic.app`.

## Problem: Heroic window is blank/glitched

Known Electron GPU-cache corruption issue.

Solution: delete `$HOME/.config/heroic/GPUCache` or `$HOME/.var/app/com.heroicgameslauncher.hgl/config/heroic/GPUCache` (Flatpak), then reopen Heroic. If it persists, launch with `--disable-gpu` (UI only).

# Troubleshooting Games

## Known game issues

### Fall Guys missing files

This should not happen since Heroic 2.13.0. If it still occurs, see the Fall Guys manual setup guide.

### Known fixes

Many games have known fixes: https://github.com/Heroic-Games-Launcher/known-fixes  
Enable **Auto install known fixes** in Settings → Advanced → Experimental Features to apply them automatically.  
Other resources: https://github.com/CommandMC/EpicLinux/wiki and https://github.com/derrod/legendary/wiki

### Fortnite (anticheat)

Fortnite runs on Linux in beta with Epic's Easy Anti-Cheat setup. See [Fortnite on Linux](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher/wiki/Fortnite-on-Linux) for the requirements and steps. On macOS it still does not work.

### GOG login Cloudflare challenge (fixed in 2.22.4)

In 2.22.3 and earlier, Heroic set a custom user agent in the login webview, which triggered Cloudflare bot checks on GOG login. Fixed in 2.22.4 (custom user agent is now set only for Epic login).

- Update to 2.22.4 or newer.
- Do not set a custom user agent for GOG login.
- If you still see a Cloudflare challenge loop, update Heroic and retry login.

## General issues

### UMU / Proton issues (fixed in 2.22.3–2.22.4)

Symptoms in 2.22.2/2.22.3: native games accidentally launched through UMU; UMU nested inside itself when Steam Runtime was enabled on non-native games.

Fixed in 2.22.3/2.22.4. Relevant settings:

- Global: Settings → Games → **UMU (Proton)** → **Disable UMU** (`disableUMU`). Launches Proton directly instead of through the umu launcher.
- Per game: Settings → Advanced → **UMU GAMEID override** (`umuGameId`) — leave blank to use the UMU database value.
- Per game: **Disable UMU game fixes** (`disableProtonFixes`) — skips umu-protonfixes for that game.
- Native Linux games: **Steam runtime (native Linux games)** (`steamRuntime` / `defaultSteamRuntime`) — None, or Steam Linux Runtime 1.0 (scout-on-soldier) / 2.0 (soldier) / 3.0 (sniper) / 4.0.

If a native game is launching through Wine/UMU unexpectedly, set its Wine version to none / disable UMU and ensure Steam runtime is not forced.

### Problem: `Failed to open esync shared memory file`

Stale/zombie wineserver. Kill the process or restart.

### Problem: `No such file or directory: '.../bin/wine'`

- Native (non-Flatpak): missing Wine dependencies — install Wine deps.
- Flatpak: Heroic updated while running — restart Heroic.

### Problem: `ValueError: EGS ProgramData path does not exist`

Run `legendary egl-sync --disable-sync`, or reinstall the Epic Games Launcher.

### Problem: Videos don't play (Steam Deck / Flatpak)

Enable **Prefer system libraries** in the game's settings.

### Problem: Missing libs for a Linux native game

Enable a **Steam runtime (native Linux games)** in the game's settings, or globally in Settings → Games. Also try **Prefer system libraries**.

### Problem: Anti-tamper error (Denuvo)

Happens after reinstalling or changing Wine versions/prefixes repeatedly. Wait ~1 day for the security measure to reset.

### Environment variables

Set per game: Game page → Settings → Advanced → **Environment Variables**. Do **not** include `%command%` (Steam-only). Example: name `WINEDEBUG`, value `+fixme`; name `WINEDLLOVERRIDES`, value `winhttp=n,b`. Use the `+` button to save.