# Freelancer: HD Edition
![Freelancer: HD Edition](.github/img/FreelancerHDE_logo_small.png)

[![GitHub latest release](https://img.shields.io/github/release/FLHDE/freelancer-hd-edition.svg)](https://github.com/FLHDE/freelancer-hd-edition/releases/latest)
[![Github all releases](https://img.shields.io/github/downloads/FLHDE/freelancer-hd-edition/total.svg)](https://GitHub.com/FLHDE/freelancer-hd-edition/releases/)
[![GitHub stars](https://img.shields.io/github/stars/FLHDE/freelancer-hd-edition?style=social)](https://GitHub.com/FLHDE/freelancer-hd-edition/stargazers/)
[![Discord](https://img.shields.io/discord/873144025350295612.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://discord.gg/HkAeTaFVQk)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](.github/CONTRIBUTING.md)

[![Mod DB](https://button.moddb.com/popularity/medium/mods/51151.png)](https://www.moddb.com/mods/freelancer-hd-edition)

Freelancer: HD Edition is a mod that aims to improve every aspect of the game [Freelancer (2003)](https://en.wikipedia.org/wiki/Freelancer_(video_game)) while keeping the look and feel as close to vanilla as possible. Experience enhanced visuals with HD textures, high-quality music, and smoother gameplay with bug fixes and quality of life improvements. The mod is fully compatible with the original game, allowing for seamless integration into vanilla servers. Easy to install and customize, it revitalizes the beloved Freelancer experience for modern systems.

Join the Discord community for Freelancer: HD Edition!

[![Freelancer: HD Edition Discord](https://img.shields.io/discord/873144025350295612.svg?label=Freelancer:%20HD%20Edition%20Discord&logo=Discord&colorB=7289da&style=for-the-badge)](https://discord.gg/HkAeTaFVQk)


## Table of Contents

- [Key Features](#key-features)
- [System Requirements](#system-requirements)
- [Installation](#installation)
  - [Option 1: Installer (Windows 11, 10, 8.1, and 7)](#option-1-installer-windows-11-10-81-and-7)
  - [Option 2: Basic installation (Windows Vista and XP)](#option-2-basic-installation-windows-vista-and-xp)
  - [Linux, Wine/Proton, and Steam Deck](#linux-wineproton-and-steam-deck)
- [Playing the Game](#playing-the-game)
- [Configuration](#configuration)
- [Updating](#updating)
- [Hosting a Server](#hosting-a-server)
- [Troubleshooting and Support](#troubleshooting-and-support)
- [Compatible Mods and Servers](#compatible-mods-and-servers)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

## Key Features

### Visuals
- **HD textures** for starspheres, planets, stations, ships, asteroids, nebulae, planetscapes, base interiors, character models, and the user interface
- **Full widescreen support**, including cutscene and planetscape fixes for 16:9 resolutions
- **Increased draw distances**
- **Anti-aliasing and anisotropic filtering** through modern rendering wrappers like [DxWrapper](https://github.com/elishacloud/dxwrapper)
- **[ReShade](https://reshade.me/)** support for optional post-processing effects
- **Optional visual extras**, such as improved reflections, new effects, a Dark HUD, and a Custom Interface

### Audio
- **High-quality music** based on the original soundtrack CD

### Gameplay and quality of life
- **[Jason's Freelancer Patch (JFLP)](https://adoxa.altervista.org/freelancer/index.html)**, which builds on the [SDK/QuickFix](https://lancersreactor.com/viewtopic.php_f=35_t=41458.html) and the [Unofficial FL SP patch](https://www.moddb.com/games/freelancer/downloads/freelancer-unofficial-patch-14), offering additional improvements and new features
- **[FLSharp](https://github.com/BC46/FLSharp) and [flplusplus](https://github.com/FLHDE/flplusplus) plugins**, which add many enhancements and technical bug fixes
- **A collection of client plugins** offering various quality of life improvements
- **Optional gameplay modes and challenges**, such as Open Single Player (no-story) modes and regenerating NPC shields
- **Optional [Text Strings Revision](https://github.com/FLHDE/freelancer-text-strings-revision)** for corrected and consistent English in-game text

### Fixes and compatibility
- **Official 1.1 Patch** and the **No-CD executable** included
- **Hundreds of bug fixes**, many of which fix long-standing issues from the original game
- **Compatibility fixes for Windows 10 and 11**
- **Easy customization:** many of the additions can be turned on or off in the installer

### Multiplayer
- **[FLListServer](https://fllistserver.com/)** support, so the in-game server list works again after Microsoft's original list server was shut down
- **Full vanilla multiplayer compatibility:** play on vanilla servers as normal
- **[FLHook 4.0](https://github.com/FLHDE/FLHook)** included for server-side enhancements

To learn more about all the changes made in this mod, please refer to the [Changelog](CHANGELOG.md).

## System Requirements

You need a legitimate copy of **Freelancer**. Freelancer: HD Edition is a modification and does not include the base game.

| Operating system | Supported | Installation method |
|---|---|---|
| Windows 11, 10, 8.1, 7 | ✅ Yes | [Installer](#option-1-installer-windows-11-10-81-and-7) (recommended) |
| Windows Vista, XP | ⚠️ Yes, but not recommended | [Basic installation](#option-2-basic-installation-windows-vista-and-xp) |
| Linux / Steam Deck (Wine/Proton) | 🚧 Guide in progress | See [Linux, Wine/Proton, and Steam Deck](#linux-wineproton-and-steam-deck) |

**Recommended hardware**
- **(M.2) SSD:** many of the included textures are large, so using an HDD instead can lead to significantly longer load times during gameplay.
- **A reasonably modern dedicated GPU:** this ensures the game runs smoothly with all the graphics enhancements enabled.

## Installation

### Option 1: Installer (Windows 11, 10, 8.1, and 7)

This is the recommended method. The installer sets up the entire mod for you and lets you choose from many custom options that are not available with a basic installation.

1. Download the latest installer from the [GitHub Releases page](https://github.com/FLHDE/freelancer-hd-edition/releases/latest) or from [Mod DB](https://www.moddb.com/mods/freelancer-hd-edition).
2. Run the setup file.
3. Follow the on-screen instructions carefully and choose the options you prefer.

The installer is developed in its own repository: [Freelancer: HD Edition Installer](https://github.com/FLHDE/freelancer-hd-edition-installer).

### Option 2: Basic installation (Windows Vista and XP)

The installer does not work on Windows Vista and XP, so use this method on those systems. It can also serve as a fallback on newer versions of Windows if the installer is not working properly. The mod works fine this way, but you will miss out on the installer-provided options that improve both the visuals and gameplay.

1. Start with a **clean** Freelancer installation. You may want to make a copy of your installation folder first, so the original stays intact.
2. Download the latest mod files linked on the [Wiki](https://github.com/FLHDE/freelancer-hd-edition/wiki/Freelancer:-HD-Edition-mod-files-download).
> [!WARNING]
> Do not use GitHub's **Download ZIP** button, as it may produce an incomplete download. If you need the latest files from this repository, use the `git clone` command instead.
3. Extract the files into your Freelancer installation directory and allow all existing files to be overwritten.

> [!CAUTION]
> While the mod technically runs on Windows Vista and XP, **we do not recommend playing it on these systems**. Freelancer: HD Edition is built for modern operating systems:
> - Running the mod on an older system offers no benefits, as the mod offers fixes which resolve all known compatibility issues on modern systems.
> - Several graphical enhancements do not work on Vista and XP, resulting in a worse experience.
> - The included version of [FLHook](https://github.com/FLHDE/FLHook) is not supported on Vista and XP.

### Linux, Wine/Proton, and Steam Deck

A guide for installing and running Freelancer: HD Edition with Wine/Proton, including on the Steam Deck, is in the works and will be linked here once it is available. Until then, run the [Installer](#option-1-installer-windows-11-10-81-and-7) and game using an easy-to-use Proton manager like [Heroic Games Launcher](https://heroicgameslauncher.com/), [Faugus](https://github.com/Faugus/faugus-launcher), or [Irori](https://irori.app/).

## Playing the Game

After installing, start the game by running the "Freelancer HD Edition" shortcut on your Desktop or in the Start menu. If neither is present, launch `Freelancer.exe` from the `EXE` folder of your Freelancer: HD Edition installation. The default installation directory is `C:\Games\Freelancer HD Edition`.

## Configuration

Most options can be chosen during installation. Several components can also be tuned afterwards by editing their configuration files in the `EXE` folder:

| File | What it controls |
|---|---|
| `flplusplus.ini` | Screenshot folder, save game folder, cursor confinement, touchpad support, VSync, and the framerate limit |
| `FLSharp.ini` | Settings for the FLSharp plugin |
| `dxwrapper.ini` | DxWrapper settings, such as anti-aliasing and anisotropic filtering (only applies if you selected the DxWrapper graphics renderer in the installer) |

**ReShade:** if you enabled ReShade in the installer, press the **Home** key in-game to open the ReShade overlay. From there you can turn effects on or off and change their settings.

> [!NOTE]
> A configurator that lets you change any of the installer options after installation is in the works and will be released in a future update.

## Updating

We recommend installing a new release of the mod into a clean directory rather than over an existing installation.
You can also have multiple copies of the mod installed at the same time. Check the [Changelog](CHANGELOG.md) to see what changed between versions.

## Hosting a Server

Freelancer: HD Edition includes [FLHook 4.0](https://github.com/FLHDE/FLHook) for server-side enhancements.

If you used the installer, everything needed to host a server is already set up. If you performed a basic installation, complete these steps first:

- Install the latest **[Microsoft Visual C++ Redistributable (x86)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-180)**, which FLHook 4.0 requires.
- (Optional) Install the Freelancer fonts [**Agency FB**, **Agency FB Bold**, and **Arial Unicode MS**](https://github.com/FLHDE/freelancer-hd-edition/tree/main/DATA/FONTS) on your system. Freelancer loads these fonts automatically, but FLServer does not.

To start the server, run the "FLServer HD Edition" shortcut in the Start menu. If this shortcut is not present, launch `FLServer.exe` from the `EXE` folder of your Freelancer: HD Edition installation.

## Troubleshooting and Support

If you run into any problems, check the [Wiki](https://github.com/FLHDE/freelancer-hd-edition/wiki) first. It covers common issues such as:
- Freelancer not starting
- Gameplay issues
- Save file issues
- Performance issues

Still stuck? Ask for help on [Discord](https://discord.gg/HkAeTaFVQk).

**Found a bug?** First make sure you are using the [latest release](https://github.com/FLHDE/freelancer-hd-edition/releases/latest), as older versions are not supported. Also check the [list of existing issues](https://github.com/FLHDE/freelancer-hd-edition/issues) to see if your bug has already been reported. If not, [open a new issue](https://github.com/FLHDE/freelancer-hd-edition/issues/new) and include:
- Your operating system and graphics card if relevant
- List of options selected during the installation, if you used the installer
- A description of the problem and steps to reproduce it
- Screenshots and/or the game's log file (`FLSpew.txt`, located in `%LocalAppData%\Freelancer`) if relevant

## Compatible Mods and Servers

For the best vanilla multiplayer experience with this mod, check out the [Zoner Universe server](https://www.zoneruniverse.com/).

The following mods are all compatible with Freelancer: HD Edition:
- [Project Reforge](https://www.moddb.com/mods/project-reforge)
- [Homeworld: Rise of Hiigara](https://riseofhiigara.com/)
- [Freelancer Universe mod and server](https://discord.com/invite/JY6xAyv8ay)
- [Frontierspace](https://discord.gg/XhPbHKRu8f)
- [Freelancer Co-op Campaign Mod](https://www.moddb.com/mods/freelancer-co-op-campaign-mod)
- [Leuchtfeuer](https://www.moddb.com/mods/leuchtfeuer)

## Contributing

Contributions are welcome! Whether it is a bug report, a feature request, or a pull request, we are always open to new suggestions and improvements. Please read the [Contributing Guidelines](.github/CONTRIBUTING.md) before getting started.

## Credits

Freelancer: HD Edition is built on the work of many talented people in the Freelancer community. See [CREDITS.md](CREDITS.md) for a full list of contributors and the parts they made.

## License

Files authored by the Freelancer: HD Edition Development Team and Contributors may be used, modified, and redistributed as part of any **non-commercial** Freelancer modification, provided that the authors are credited and the other conditions of the license are met. Open source software, plugins, and other third-party files included with the mod are covered by their own licenses. See [LICENSE.txt](LICENSE.txt) for the full terms.

The game [Freelancer](https://en.wikipedia.org/wiki/Freelancer_(video_game)) is developed by Digital Anvil and published by Microsoft Game Studios. Freelancer: HD Edition is a fan-made project and is not affiliated with or endorsed by Microsoft.
