# Fortnite on Linux (beta)

Fortnite runs on Linux in beta. Epic enabled Easy Anti-Cheat for Linux, and Heroic runs the Windows game through Proton.

Steam Deck, SteamOS and Steam Machine are not supported yet.

## Requirements

- Secure Boot on, using your distro's keys (not self-signed).
- TPM 2.0 on.
- IOMMU on (Intel VT-d or AMD-Vi).
- Kernel lockdown enabled, as part of your distro's Secure Boot setup.
- A distro covered by Epic's guide. It lists Bazzite, CachyOS, Fedora, Debian/Ubuntu and others; any distro with a key Epic recognizes should work.
- Heroic as AppImage, deb/rpm or Flatpak. Flatpak needs the EAC helper.

## Setup

Follow Epic's guide for your distro: https://www.easy.ac/support/articles#linux-setup

Flatpak needs the EAC helper on the system:

1. Download the EAC Linux service from Epic's guide.
2. Run `chmod +x easyanticheat_eos_setup`
3. Run `sudo ./easyanticheat_eos_setup install standalone`

In Heroic 2.x, open Settings → Advanced and enable **Allow installation of games with broken or denied anticheat** before installing. Heroic can still mark Fortnite as denied in its anticheat data, and the install is blocked until this option is on.

Then install Fortnite from Heroic.

## Known limitations

- Tournaments are not supported yet.
- Steam Deck, SteamOS and Steam Machine are not supported yet.
- Beta: Epic can change the requirements.
- Heroic's anticheat data (AreWeAntiCheatYet) may still list Fortnite as unsupported until it refreshes. If the install is blocked, enable the option above.

## If it does not work

Check Secure Boot with your distro's keys, TPM 2.0, IOMMU, kernel lockdown and, on Flatpak, the EAC helper. If all are set, follow Epic's guide for your distro.
