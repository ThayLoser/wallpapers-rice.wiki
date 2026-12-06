# Other Tools & Windows 11 Tweaks

## Table of Contents

- [Core Setup Utilities](#core-setup-utilities)
- [Recommended Fonts](#recommended-fonts)
- [Windows 11 Quality-of-Life Notes](#windows-11-quality-of-life-notes)

## Core Setup Utilities

The main repository includes four safe PowerShell 7+ scripts under [`scripts/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/scripts):

| Script | Purpose | Safety Mode |
|---|---|---|
| `Check-Prerequisites.ps1` | Verifies PowerShell 7+, Python, ImageMagick, `pywal16`, and optional tools | Read-only (`-Json` supported) |
| `Backup-Configs.ps1` | Saves timestamped backups under `%USERPROFILE%\.config\wallpapers-rice-backups\` | Supports `-WhatIf` and `manifest.json` |
| `Apply-Wallpaper.ps1` | Validates image path, invokes `wal -i`, and checks `.cache\wal\colors.json` | Supports `-WhatIf`, `-Light`, `-SkipWallpaperSet` |
| `Test-RepoQuality.ps1` | Validates links, anchors, JSON/YAML/PS1 syntax, secrets, and Wiki sync | Read-only (`-Json` supported) |

## Recommended Fonts

- **Segoe Fluent Icons**: Included by default on Windows 11 and used by YASB and native Fluent UI widgets. Windows 10 users should install it manually from Microsoft's font package.
- **Nerd Fonts**: Install a patched Nerd Font (such as `JetBrainsMono Nerd Font` or `CaskaydiaCove Nerd Font`) so terminal prompts (Oh My Posh), Fastfetch, and Yazi icons render without missing-glyph boxes:

```powershell
# Example via Scoop (nerd-fonts bucket)
scoop bucket add nerd-fonts
scoop install nerd-fonts/JetBrainsMono-NF
```

## Windows 11 Quality-of-Life Notes

- Keep animations lightweight and avoid running redundant background taskbar/launcher daemons alongside YASB + Komorebi + THide.
- When running Windows 10, double-check transparency/acrylic compatibility in Windhawk and YASB before reporting UI glitches.
