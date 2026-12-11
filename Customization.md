# Customization

## Table of Contents

- [How Palette Integration Works](#how-palette-integration-works)
- [Back Up Your Existing Configs First](#back-up-your-existing-configs-first)
- [Pick Your Modules](#pick-your-modules)

## How Palette Integration Works

Wallpaper Rice uses `pywal16` as the source of desktop colors. Running `wal -i` (or `scripts/Apply-Wallpaper.ps1`) generates palette files in `%USERPROFILE%\.cache\wal`. YASB imports the generated CSS; other modules need their own configuration or templates. The diagram shows the intended integration flow:

```mermaid
flowchart LR
  WP["Wallpaper Image"] --> WAL["pywal16 (wal -i)"]
  WAL --> CACHE["%USERPROFILE%\\.cache\\wal\\colors.json &amp; templates"]
  CACHE --> SW["Desktop Software (YASB, Komorebi, VS Code, Browsers)"]
  CACHE --> CLI["CLI Tools (Oh My Posh, Fastfetch, Cava, Yazi)"]
```

Komorebi + whkd companion configs and palette integration are open contribution opportunities. [Tested configs and setup instructions would be appreciated](https://github.com/ThayLoser/wallpapers-rice/wiki/What-to-contribute#komorebi--whkd).

## Back Up Your Existing Configs First

Before copying or linking any configuration files on your system, always create a timestamped backup of your existing settings:

```powershell
# Preview what will be backed up (dry-run)
pwsh -NoProfile -File .\scripts\Backup-Configs.ps1 -All -WhatIf

# Create timestamped backup under %USERPROFILE%\.config\wallpapers-rice-backups\
pwsh -NoProfile -File .\scripts\Backup-Configs.ps1 -All
```

## Pick Your Modules

Every component in Wallpaper Rice is modular under [`configs/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs). You do not have to adopt everything at once—explore each category page on this Wiki:

- **[Software](https://github.com/ThayLoser/wallpapers-rice/wiki/Software)** — Desktop applications: [YASB](https://github.com/amnweb/yasb/wiki), [Komorebi](https://github.com/LGUG2Z/komorebi), [Nilesoft Shell](https://github.com/moudey/Shell), PowerShell 7+, Chromium & Firefox browsers, Spicetify *(WIP)*, Windhawk, VS Code, and THide.
- **[Command-line Tools](https://github.com/ThayLoser/wallpapers-rice/wiki/Command-line-Tools)** — Terminal utilities: Oh My Posh, Fastfetch, Cava, and Yazi.
- **[Other Tools](https://github.com/ThayLoser/wallpapers-rice/wiki/Other-Tools)** — System fonts, Windows 11 quality-of-life tweaks, and helper utilities.
