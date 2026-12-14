# WritRPG

**A Fantasy and LitRPG Author's Studio.** WritRPG is a desktop writing app for fantasy, LitRPG and web serial authors. Your manuscript is plain Markdown files in a project folder you own, and everything you need to write works offline.

This repository holds WritRPG's downloads: the installers, the signatures its updater checks, and the update manifest. Get them from the [latest release](https://github.com/Frailrain/writrpg-releases/releases/latest).

## Downloading

Open the [latest release](https://github.com/Frailrain/writrpg-releases/releases/latest) and download the file for your system:

| System                                          | File                                  |
| ----------------------------------------------- | ------------------------------------- |
| Linux, any distribution (x86-64)                | `WritRPG_<version>_amd64.AppImage`    |
| Debian, Ubuntu and similar                      | `WritRPG_<version>_amd64.deb`         |
| Fedora and similar                              | `WritRPG-<version>-1.x86_64.rpm`      |
| Windows 10 and 11                               | `WritRPG_<version>_x64-setup.exe`     |
| macOS 11 or later, Apple silicon and Intel Macs | `WritRPG_<version>_universal.dmg`     |

You don't need the `.sig` files, `WritRPG.app.tar.gz` or `latest.json`: they're for WritRPG's updater.

## Installing

- **AppImage:** make the file executable (in a terminal, `chmod +x WritRPG_*.AppImage`, or in your file manager's file properties), then open it. Nothing else to install.
- **Debian and Ubuntu:** `sudo apt install ./WritRPG_<version>_amd64.deb`
- **Fedora:** `sudo dnf install ./WritRPG-<version>-1.x86_64.rpm`
- **Windows:** run the `-setup.exe` installer. It installs WritRPG for your user account only, so it doesn't need an administrator.
- **macOS:** open the `.dmg` and drag WritRPG to Applications.

## Opening WritRPG the first time

WritRPG isn't code-signed yet, so Windows and macOS warn you the first time you open it.

- **macOS:** open WritRPG once; when macOS says it can't check it, choose Done. Then open System Settings › Privacy & Security, scroll down to the message about WritRPG, and choose Open Anyway.
- **Windows:** if SmartScreen says "Windows protected your PC", choose More info, then Run anyway.

## Updates

WritRPG looks for a new version at most once a day, in the background. To do that it downloads the update manifest (`latest.json`) from this repository's latest release. It sends nothing about you or your writing; as with any download, GitHub sees your IP address and the address requested. You can turn automatic checks off in Settings › General, and they pause while offline mode is on. You can always check by hand from the About window.

When there's a new version, WritRPG tells you and waits: nothing is installed until you choose Install and restart. It saves your work first. Every update is signed, and WritRPG refuses one whose signature doesn't match.

The AppImage, Windows and macOS versions update themselves. The `.deb` and `.rpm` packages ask for your password to install an update.
