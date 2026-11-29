# OASys Releases

Installers and signed self-update bundles for the **OASys** desktop app
(Operative Agentic System). This repository holds binaries only; there is no
source code here.

## Install

Download the installer for your platform from the
[latest release](https://github.com/WorldSlice/OASys-Releases/releases/latest):

| Platform | File |
| --- | --- |
| macOS (Apple Silicon) | `OASys_<version>_aarch64.dmg` |
| macOS (Intel) | `OASys_<version>_x64.dmg` |
| Windows | `OASys_<version>_x64-setup.exe` or `.msi` |
| Linux | `.AppImage` or `.deb` |

## Updates

Once installed, OASys checks this repository for new versions. On launch it
asks whether to update now or later; while it is open, a notice in the sidebar
offers **Restart to update**. Every update is verified against the signing key
built into the app before it is installed.

Web app: [oasys.run](https://oasys.run)
