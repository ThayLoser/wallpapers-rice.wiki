# Customization

## Table of Contents

- [How Palette Integration Works](#how-palette-integration-works)
- [Back Up Your Existing Configs First](#back-up-your-existing-configs-first)
- [Pick Your Modules](#pick-your-modules)

## How Palette Integration Works

`pywal16` reads colors from your wallpaper. Run `wal -i` or `scripts/Apply-Wallpaper.ps1` and it writes palette files to `%USERPROFILE%\.cache\wal`. YASB imports the generated CSS. Other tools need a config or template of their own:

```mermaid
flowchart LR
  WP["Wallpaper Image"] --> WAL["pywal16 (wal -i)"]
  WAL --> CACHE["%USERPROFILE%\\.cache\\wal\\colors.json &amp; templates"]
  CACHE --> SW["Desktop Software (YASB, Komorebi, VS Code, Browsers)"]
  CACHE --> CLI["CLI Tools (Oh My Posh, Fastfetch, Cava, Yazi)"]
```

Komorebi + whkd configs and palette integration still need contributors. If you have a tested setup, [share the configs and setup steps](https://github.com/ThayLoser/wallpapers-rice/wiki/What-to-contribute#komorebi--whkd).

## Back Up Your Existing Configs First

Before you copy or link files into your setup, make a timestamped backup of your current settings:

```powershell
# Preview what will be backed up (dry-run)
pwsh -NoProfile -File .\scripts\Backup-Configs.ps1 -All -WhatIf

# Create timestamped backup under %USERPROFILE%\.config\wallpapers-rice-backups\
pwsh -NoProfile -File .\scripts\Backup-Configs.ps1 -All
```

## Pick Your Modules

Each tool has a separate module under [`configs/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs). Pick what you want, then browse the matching Wiki page:

- **[Software](https://github.com/ThayLoser/wallpapers-rice/wiki/Software)** — Desktop applications: [YASB](https://github.com/amnweb/yasb/wiki), [Komorebi](https://github.com/LGUG2Z/komorebi), [Nilesoft Shell](https://github.com/moudey/Shell), PowerShell 7+, Chromium & Firefox browsers, Spicetify *(WIP)*, Windhawk, VS Code, and THide.
- **[Command-line Tools](https://github.com/ThayLoser/wallpapers-rice/wiki/Command-line-Tools)** — Terminal utilities: Oh My Posh, Fastfetch, Cava, and Yazi.
- **[Other Tools](https://github.com/ThayLoser/wallpapers-rice/wiki/Other-Tools)** — System fonts, Windows 11 quality-of-life tweaks, and helper utilities.
