# Fortnite on Linux (beta)

Fortnite runs on Linux in beta. Epic enabled Easy Anti-Cheat for Linux, and Heroic runs the Windows game through Proton.

Steam Deck and SteamOS are not supported yet.

## Requirements

- Secure Boot on, using your distro's keys (not self-signed).
- TPM 2.0 on.
- IOMMU on (Intel VT-d or AMD-Vi).
- A distro with Epic's setup: Bazzite, CachyOS, Fedora, Nobara, Omarchy or Ubuntu.
- Heroic as AppImage, deb/rpm or Flatpak. Flatpak needs the EAC helper.

## Setup

Follow Epic's guide for your distro: https://www.easy.ac/support/articles#linux-setup

Flatpak needs the EAC helper on the system:

1. Download the EAC Linux service from Epic's guide.
2. Run `chmod +x easyanticheat_eos_setup`
3. Run `sudo ./easyanticheat_eos_setup install standalone`

Then install Fortnite from Heroic.

## If it does not work

Check Secure Boot (with your distro's keys), TPM 2.0, IOMMU and, on Flatpak, the EAC helper. If all are set, follow Epic's guide for your distro.
