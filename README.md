# Spotify + Spicetify Lock

Keep Spotify and Spicetify on a stable, compatible version by preventing unwanted automatic updates.

## Overview

Spotify updates can sometimes break Spicetify customizations, themes, and extensions. This project aims to provide a reliable way to keep Spotify on a fixed version while maintaining Spicetify compatibility.

## Features

- **Version Locking:** Keep Spotify on a specific version.
- **Automatic Updates Control:** Prevent unwanted Spotify updates.
- **Spicetify Compatibility:** Preserve custom themes, extensions, and settings.
- **PowerShell Automation:** Automate configuration through scripts.
- **Version Verification:** Check the installed Spotify version.
- **Restore Option:** Re-enable automatic updates when needed.

## Requirements

- Windows 10 / Windows 11
- Spotify Desktop (official installer)
- PowerShell
- Spicetify CLI

## Installation

1. Download or clone this repository.
2. Open PowerShell as Administrator.
3. Run the installation script:

```powershell
.\scripts\install.ps1
```

4. Follow the instructions on screen.
5. Restart Spotify if necessary.

## Project Structure

```text
Spotify-Spicetify-Lock/
├── config/
├── scripts/
│   ├── install.ps1
│   ├── disable-updates.ps1
│   ├── install-spicetify.ps1
│   ├── verify-version.ps1
│   └── restore-updates.ps1
├── docs/
├── README.md
└── LICENSE
```

## Disclaimer

This is an unofficial community project and is not affiliated with Spotify or Spicetify.

Disabling automatic updates may prevent you from receiving security fixes and new features. Update manually when appropriate.

## License

MIT License.
