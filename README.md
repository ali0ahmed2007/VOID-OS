# VOID//OS

A customizable dark fantasy system-monitoring wallpaper.

Developed by Game Hive Studios.

![Version](https://img.shields.io/badge/Version-2.3.1_Beta-red)
![Linux](https://img.shields.io/badge/Linux-Tested-green)
![Windows](https://img.shields.io/badge/Windows-Experimental-orange)
![Price](https://img.shields.io/badge/Price-Free-blue)

![VOID//OS Preview](preview.png)

> V2.3.1 Beta is currently being prepared for public release.

## Features

- Customizable clock and date
- Rain, particles and eye glow effects
- Custom colors and backgrounds
- CPU, GPU, RAM and storage monitoring
- Network speed, latency and battery information
- Music information and playback controls

## Standalone Mode

The wallpaper works without additional software.
Live system monitoring and music require VOID//OS Companion.

## Installation

1. Subscribe to VOID//OS on Steam Workshop:
   https://steamcommunity.com/sharedfiles/filedetails/?id=3865048489

2. Download VOID-OS-Companion.zip from GitHub Releases:
   https://github.com/ali0ahmed2007/VOID-OS/releases

3. Extract the Companion into a permanent folder.

### Linux

Open a terminal inside the extracted Companion folder:

    bash installers/install-linux.sh

### Windows (Experimental)

Install Python 3 and Wallpaper Engine first.

Open PowerShell inside the extracted Companion folder:

    powershell -ExecutionPolicy Bypass -File installers/install-windows.ps1

### Connect the wallpaper

1. Select VOID//OS in Wallpaper Engine.
2. Open the wallpaper settings.
3. Find Companion Security Key.
4. Paste the key copied by the installer.
5. Apply the settings.

If clipboard copying fails, find the key in control.key
inside the Companion folder.

Keep the Companion folder in its original location.
Automatic startup is configured by the installer.

## Compatibility

- Fedora KDE: Tested
- Other Linux distributions: Not fully tested
- Windows: Experimental and untested
- macOS: Unsupported

Some metrics and desktop interactions depend on platform support.

## Security and Privacy

The Companion service listens on localhost only.
A unique security key is generated during installation.
System information is not uploaded by the Companion.
Network latency is measured using 1.1.1.1.

Never share your security key or export it in wallpaper presets.
Clear the key from your clipboard history after configuration.

## Uninstallation

Linux:

    bash installers/uninstall-linux.sh

Windows:

    powershell -ExecutionPolicy Bypass -File installers/uninstall-windows.ps1

Uninstallation removes automatic startup without deleting
your wallpaper, security key or Companion folder.

## Credits

Game Hive Studios

