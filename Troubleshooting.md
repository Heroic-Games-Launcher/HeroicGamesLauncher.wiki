## General Debugging tips

Heroic is a GUI. It does not call Wine/Proton directly; it uses Legendary (Epic), gogdl (GOG), and Nile (Amazon) under the hood. Many game issues come from the runner or the game itself, not Heroic.

### Config files

Stored under:

Primary config folder:
- **Linux (native):** `~/.config/heroic`
- **Linux (Flatpak):** `~/.var/app/com.heroicgameslauncher.hgl/config/heroic/`
- **Windows:** `%APPDATA%\heroic`
- **macOS:** `~/Library/Application Support/heroic`

Additional Heroic-managed data:

- **Epic Games (Legendary):** `<heroic config>/legendaryConfig` (Epic installed games, metadata, user info).
- **GOG (gogdl):** `<heroic config>/gogdlConfig/heroic_gogdl` (manifests), plus Heroic's GOG store data in Electron `userData/gog_store`.
- **Amazon (Nile):** `<heroic config>/nile_config/nile`.
- **Zoom:** Electron `userData/zoom_store`.

Key files:

- General settings: `config.json`
- Cache: `store_cache/`
- Per-game settings and logs: `GameConfig/`
- GOG installed-game manifests: `gogdlConfig/heroic_gogdl/manifests`

### Not supported / requires manual setup

Heroic supports Epic, GOG, Amazon, and Zoom. Some titles still need an external launcher (EA App, Ubisoft Connect). These are now installable using Heroic's EA/Ubisoft setup guides, but may require manual steps. Not every game works; check ProtonDB and the known-fixes list.

### How to read output from a game launch

Open the game page → **Report a problem running this game**. All logs are also available in **Heroic Settings → Logs**.

Use these logs when asking for help. Many common fixes are documented on [AnswersOverflow](https://www.answeroverflow.com/c/812703221789097985) or in the Heroic Discord channel.

### Game won't launch

- Check ProtonDB compatibility (Epic/GOG versions may differ from Steam).
- Check the latest log.
- Some games (e.g. Borderlands 2 / Pre-Sequel) need redists installed into the prefix: Game Settings → **Wine** tab → **Install EXE on prefix**.
- Expired credentials: log out, restart Heroic, log in again. Your installed games are not removed.

### Wine not found error

Older than 2.3.0: change the Wine version in Game Settings → Wine, or download a new one from the Wine/Proton Manager.

### Game shows installed/uninstalled incorrectly

Refresh the library (⟳ button in the library). If that fails, ask in Discord.

### Game installed on a different path

If you have moved a game manually (by moving the folder with your file manager), you have to tell Heroic about the new location.

On the game details page, click the 3-dot menu -> "Change install path". Then select the new install path.

If you instead *want to* move the game (meaning you have not moved the folder yourself), choose "Move Game" instead.

### Heroic doesn't open / blank window

- Close/kill Heroic.
- Delete `GPUCache`: `$HOME/.config/heroic/GPUCache` or `$HOME/.var/app/com.heroicgameslauncher.hgl/config/heroic/GPUCache` (Flatpak).
- If still broken, launch with `--disable-gpu` (UI only; does not affect game performance).
- As a last resort, rename/remove the Heroic config folders and log in again.

### Running Heroic from a terminal

- Linux (native): `heroic` (or run the AppImage from the terminal)
- Linux (Flatpak): `flatpak run com.heroicgameslauncher.hgl`
- Windows: `%USERPROFILE%\AppData\Local\Programs\heroic\Heroic.exe`
- macOS: `/Applications/Heroic.app/Contents/MacOS/Heroic`

### Frontend logs

Launch with `--enable-logging`, or `ELECTRON_ENABLE_LOGGING=true heroic` on Linux/macOS.

### Known solved issues

- Protocol not registered: #577
- Locale issue preventing library load: #526
- Missing Python libs (openSUSE Tumbleweed): #310
- Library not loading: #1097