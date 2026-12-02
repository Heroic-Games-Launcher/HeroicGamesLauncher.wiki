# Fortnite on Linux (beta)

Epic has enabled Easy Anti-Cheat for Linux in Fortnite. Fortnite runs in Heroic through Proton on systems that meet Epic's requirements: Secure Boot (using your distro's keys), TPM 2.0, and IOMMU enabled.

Steam Deck and SteamOS are not supported for Fortnite yet.

## Requirements

- Secure Boot enabled and using the keys from your distribution, not self-signed keys generated on your machine.
- TPM 2.0 enabled.
- IOMMU enabled (Intel VT-d or AMD-Vi in the BIOS).
- A distribution that supports Epic's EAC Linux setup. Epic lists Bazzite, CachyOS, Fedora, Nobara, Omarchy and Ubuntu as supported at launch.
- Heroic installed as AppImage, deb/rpm or Flatpak. Flatpak also needs the EAC helper service, see below.

## Setup

Follow Epic's official guide for the exact steps for your distribution: https://www.easy.ac/support/articles#linux-setup

### Flatpak

Epic needs the EAC helper service installed on the system so the game inside the sandbox can talk to it:

1. Download the EAC Linux service from the link in Epic's guide.
2. Run `chmod +x easyanticheat_eos_setup`
3. Run `sudo ./easyanticheat_eos_setup install standalone`

Then install Fortnite from Heroic like any other Epic game.

## Known limitations

- This is a beta from Epic. The requirements can change.
- Steam Deck and SteamOS do not support the Secure Boot setup EAC needs yet.
- AreWeAntiCheatYet may still list Fortnite as unsupported. The data is updated by a third party and can lag behind.
- Multiplayer only works when the EAC setup is complete.

## Troubleshooting

If the game closes or EAC fails to start, check:

- Secure Boot is on and using your distribution's keys.
- TPM 2.0 and IOMMU are enabled in the BIOS.
- The EAC helper service is installed when using Flatpak.
- Epic's guide for the steps for your distribution.
