## General Debugging tips

Heroic is a GUI. It does not call Wine/Proton directly; it uses Legendary (Epic), gogdl (GOG), and Nile (Amazon) under the hood. Many game issues come from the runner or the game itself, not Heroic.

### Config files

Stored under:

- **Linux (native):** `~/.config/heroic` (settings, cache, GOG metadata/logs) and `~/.config/legendary` (Epic installed games, metadata, user info).
- **Linux (Flatpak):** `~/.var/app/com.heroicgameslauncher.hgl/config/heroic/` and `~/.var/app/com.heroicgameslauncher.hgl/config/legendary/`.
- **Windows:** `%APPDATA%\heroic` (cache/settings) and `%USERPROFILE%\.config\legendary`.
- **macOS:** `~/Library/Application Support/heroic` (cache/settings) and `~/.config/heroic` / `~/.config/legendary`.

Additional Heroic-managed data:

- **GOG (gogdl):** `<heroic config>/gogdlConfig/heroic_gogdl` (manifests), plus Heroic's GOG store data in Electron `userData/gog_store`.
- **Amazon (Nile):** `<heroic config>/nile_config/nile`.
- **Zoom:** Electron `userData/zoom_store`.

Key files:

- General settings: `config.json`
- Cache: `store/`
- Per-game settings and logs: `GameConfig/`
- GOG installed-game manifests: `gogdlConfig/heroic_gogdl/manifests`

### Not supported / requires manual setup

Heroic supports Epic, GOG, Amazon, and Zoom. Some titles still need an external launcher (EA App, Ubisoft Connect). These are now installable using Heroic's EA/Ubisoft setup guides, but may require manual steps. Not every game works; check ProtonDB and the known-fixes list.

### How to read output from a game launch

Open the game page → **Tools** tab → **Latest Log**. All logs are also available in **Heroic Settings → Logs**.

Use these logs when asking for help. Many common fixes are documented on [AnswersOverflow](https://www.answeroverflow.com/c/812703221789097985) or in the Heroic Discord channel.

### Game won't launch

- Check ProtonDB compatibility (Epic/GOG versions may differ from Steam).
- Check the latest log.
- Some games (e.g. Borderlands 2 / Pre-Sequel) need redists installed into the prefix: Game Settings → **Wine** tab → **Install EXE on prefix**.
- Expired credentials: log out, restart Heroic, log in again. Your installed games are not removed.

### Wine not found error

Older than 2.3.0: change the Wine version in Game Settings → Wine, or download a new one from the Wine/Proton Manager.

### Game shows installed/uninstalled incorrectly

Refresh the library (user submenu → Refresh Library). If that fails, ask in Discord.

### Game installed on a different path

Use the "fix installed path" helper on the game page, or edit `.config/legendary/installed.json`.

### Heroic doesn't open / blank window

- Close/kill Heroic.
- Delete `GPUCache`: `$HOME/.config/heroic/GPUCache` or `$HOME/.var/app/com.heroicgameslauncher.hgl/config/heroic/GPUCache` (Flatpak).
- If still broken, launch with `--disable-gpu` (UI only; does not affect game performance).
- As a last resort, rename/remove the Heroic and Legendary config folders and log in again.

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