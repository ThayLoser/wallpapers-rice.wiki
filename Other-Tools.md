# Other Tools & Windows 11 Tweaks

## Table of Contents

- [Core Setup Utilities](#core-setup-utilities)
- [Recommended Fonts](#recommended-fonts)
- [Windows 11 Quality-of-Life Notes](#windows-11-quality-of-life-notes)

## Core Setup Utilities

The main repo has five PowerShell 7+ helpers in [`scripts/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/scripts). Here’s what each one does:

| Script | Purpose | Safety Mode |
|---|---|---|
| `Check-Prerequisites.ps1` | Verifies PowerShell 7+, Python, ImageMagick, `pywal16`, and optional tools | Read-only (`-Json` supported) |
| `Backup-Configs.ps1` | Saves timestamped backups under `%USERPROFILE%\.config\wallpapers-rice-backups\` | Supports `-WhatIf` and `manifest.json` |
| `Apply-Wallpaper.ps1` | Validates image path, invokes `wal -i`, and checks `.cache\wal\colors.json` | Supports `-WhatIf`, `-Light`, `-SkipWallpaperSet` |
| `Test-RepoQuality.ps1` | Validates links, anchors, JSON/YAML/PS1 syntax, secrets, and Wiki sync | Read-only (`-Json` supported) |
| `Show-Palette.ps1` | Previews saved palette swatches, HEX values, and foreground/background contrast | Read-only (`-PalettePath` or `-All`) |

## Recommended Fonts

- **Segoe Fluent Icons**: Windows 11 includes this font. Windows 10 users can install it from Microsoft’s font package. YASB and Windows Fluent UI widgets use it.
- **Nerd Fonts**: Install a patched font such as `JetBrainsMono Nerd Font` or `CaskaydiaCove Nerd Font` so Oh My Posh, Fastfetch, and Yazi can show their icons:

```powershell
# Example via Scoop (nerd-fonts bucket)
scoop bucket add nerd-fonts
scoop install nerd-fonts/JetBrainsMono-NF
```

## Windows 11 Quality-of-Life Notes

- Keep animations light. Running extra taskbar or launcher daemons alongside YASB, Komorebi, and THide can duplicate work.
- On Windows 10, check Windhawk and YASB transparency settings when acrylic effects look wrong.
