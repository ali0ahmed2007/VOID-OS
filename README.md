# VOID//OS

A customizable dark fantasy system-monitoring wallpaper.

Developed by **Game Hive Studios**.

![Version](https://img.shields.io/badge/Version-2.3.1_Stable-green)
![Linux](https://img.shields.io/badge/Linux-Supported-green)
![Windows](https://img.shields.io/badge/Windows-Supported-green)
![Price](https://img.shields.io/badge/Price-Free-blue)
[![Support us on Ko-fi](https://img.shields.io/badge/Support%20us-Ko--fi-FFD600?logo=ko-fi&logoColor=black)](https://ko-fi.com/gamehivestudios)

![VOID//OS Preview](preview.png)

## About

VOID//OS transforms your desktop into a customizable dark fantasy interface with immersive visual effects and optional real-time system monitoring.

Officially available on Steam Workshop for Windows and compatible Linux systems.

## Features

### Visuals and Customization

- Customizable clock and date.
- Animated rain and particles.
- Glowing red eyes.
- Custom colors and backgrounds.
- Adjustable interface size and position.
- Adjustable transparency and visual effects.

### System Monitoring

- CPU and GPU usage.
- RAM and storage usage.
- Hardware temperatures.
- Download and upload speeds.
- Network latency.
- Battery information.
- System uptime.

### Music Integration

- Current track and artist.
- Album artwork.
- Playback progress.
- Play, pause, previous and next controls.
- Playback position control.

## Download

- [Steam Workshop — VOID//OS](https://steamcommunity.com/sharedfiles/filedetails/?id=3865048489)
- [GitHub Releases — VOID//OS Companion](https://github.com/ali0ahmed2007/VOID-OS/releases)

The Companion package is approximately **13.5 KB**, excluding dependencies downloaded during installation.

## Standalone Mode

VOID//OS works without additional software beyond a compatible wallpaper renderer.

The Companion is optional and is only required for live system monitoring and music integration.

## Companion Installation

1. Subscribe to VOID//OS on Steam Workshop.
2. Download `VOID-OS-Companion.zip` from GitHub Releases.
3. Extract the Companion into a permanent folder.

### Linux

Open a terminal inside the extracted Companion folder and run:

```bash
bash installers/install-linux.sh
```

The installer configures the required dependencies, generates a security key and enables automatic startup.

### Windows

Install Python 3 and Wallpaper Engine first.

Open PowerShell inside the extracted Companion folder and run:

```powershell
powershell -ExecutionPolicy Bypass -File installers/install-windows.ps1
```

Windows support has been tested and is no longer considered experimental.

## Connect the Wallpaper

1. Select VOID//OS in Wallpaper Engine.
2. Open the wallpaper settings.
3. Find **Companion Security Key**.
4. Paste the security key copied by the installer, if clipboard copying succeeded.
5. Apply the settings.

When the connection is successful, the wallpaper displays **LIVE SYSTEM DATA**.

Keep the Companion folder in its original location to avoid breaking automatic startup.

## Retrieve Your Security Key

If you lose the copied key or need to configure the wallpaper again, open a terminal inside the Companion folder.

### Linux — Wayland

```bash
tr -d '\r\n' < control.key | wl-copy
```

### Linux — X11

```bash
xclip -selection clipboard < control.key
```

### Windows — PowerShell

```powershell
Set-Clipboard -Value ((Get-Content .\control.key -Raw).Trim())
```

If clipboard tools are unavailable, open the `control.key` file manually and copy its contents.

Paste the key into **Companion Security Key** in the wallpaper settings.

You do not need to reinstall the Companion to retrieve your key.

## Compatibility

| Platform | Status |
|---|---|
| Fedora KDE | Tested and supported |
| Other Linux distributions | Not fully tested |
| Windows 10/11 | Supported |
| macOS | Unsupported |

Linux requires a compatible wallpaper renderer, such as the Wallpaper Engine KDE plugin.

Some hardware metrics and desktop interactions depend on platform support.

## Performance

VOID//OS is designed to minimize resource usage through:

- Adjustable visual effects.
- Configurable refresh intervals.
- Optimized system monitoring.
- Music artwork caching.
- Reduced background activity when the wallpaper is hidden.

Actual resource usage depends on your hardware, settings and wallpaper renderer.

## Security and Privacy

- The Companion communicates through localhost only.
- A unique security key is generated during installation.
- Existing security keys are preserved during reinstallation.
- System information is not uploaded by the Companion.
- Network latency is measured using `1.1.1.1`.
- No account registration is required.

**Never share your security key or export it in wallpaper presets. Clear your clipboard history after configuration.**

## Uninstallation

Open a terminal inside the Companion folder.

### Linux

```bash
bash installers/uninstall-linux.sh
```

### Windows

```powershell
powershell -ExecutionPolicy Bypass -File installers/uninstall-windows.ps1
```

Uninstallation stops the Companion and removes automatic startup without deleting your wallpaper, security key or Companion folder.

## Known Limitations

- Some hardware sensors may not be available.
- Music playback controls depend on desktop mouse interaction support.
- Security key persistence after reboot requires further testing.
- Compatibility with additional Linux distributions may vary.

## Roadmap

- [x] Customizable wallpaper interface.
- [x] Real-time system monitoring.
- [x] Music integration.
- [x] Visual effects.
- [x] Companion security system.
- [x] Automatic startup.
- [x] Lightweight Companion package.
- [x] Steam Workshop integration.
- [x] Windows compatibility testing.
- [x] Fedora KDE compatibility testing.
- [x] Official stable release.
- [ ] Improved desktop mouse interaction.
- [ ] Additional customization options.
- [ ] Broader Linux compatibility.
- [ ] Further performance improvements.

## Support

If you enjoy VOID//OS, consider giving this repository a star.

[Support Game Hive Studios on Ko-fi](https://ko-fi.com/gamehivestudios)

Report bugs, request features or share suggestions through [GitHub Issues](https://github.com/ali0ahmed2007/VOID-OS/issues).

## Credits

Developed by **Game Hive Studios**.

---

**VOID//OS — V2.3.1 Stable**

Free to download and use.
