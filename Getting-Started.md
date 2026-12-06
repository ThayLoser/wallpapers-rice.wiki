# Getting Started

## Table of Contents

- [Prerequisites](#prerequisites)
- [Install pywal16](#install-pywal16)
- [Choose a Wallpaper and Generate a Color Palette](#choose-a-wallpaper-and-generate-a-color-palette)
- [Use the Color Palette](#use-the-color-palette)

## Prerequisites

Before generating palettes or applying configurations, verify your Windows 11 environment has:

- [PowerShell 7+](https://github.com/PowerShell/PowerShell) (`pwsh`)
- [Python 3.5+](https://www.python.org/downloads/) (current stable Python 3.x recommended)
- [ImageMagick](https://imagemagick.org)

If you have cloned the [main repository](https://github.com/ThayLoser/wallpapers-rice), run the read-only environment check script:

```powershell
pwsh -NoProfile -File .\scripts\Check-Prerequisites.ps1 -IncludeOptional
```

## Install pywal16

This setup uses [pywal16](https://github.com/eylles/pywal16), an actively maintained 16-color fork of `pywal`, to extract dominant tones from your wallpaper and export theme files on the fly.

Follow the upstream [pywal16 installation guide](https://github.com/eylles/pywal16#installation) or run these steps in PowerShell 7+:

1. Verify Python is installed:

   ```powershell
   python --version
   ```

2. Install [ImageMagick](https://imagemagick.org/script/download.php) via `winget`:

   ```powershell
   winget install ImageMagick.ImageMagick
   ```

3. Install `pywal16` via `pip`:

   ```powershell
   pip install pywal16
   ```

4. Verify `wal` is available on your `PATH`:

   ```powershell
   wal --help
   ```

## Choose a Wallpaper and Generate a Color Palette

Pick a wallpaper image to anchor your color scheme:

- Browse the [wallpapers directory](https://github.com/ThayLoser/wallpapers-rice/tree/main/wallpapers) in the main repository, or choose any high-resolution `.jpg` / `.png` / `.webp` image on your machine.
- Prefer images with clear contrast and distinct accent colors for the cleanest 16-color output.

You can use the repository's safe wrapper script (supports `-WhatIf` dry-runs) or invoke `wal` directly:

```powershell
# Using the repository wrapper (recommended)
pwsh -NoProfile -File .\scripts\Apply-Wallpaper.ps1 -WallpaperPath "$env:USERPROFILE\Pictures\Wallpapers\sample.jpg" -WhatIf
pwsh -NoProfile -File .\scripts\Apply-Wallpaper.ps1 -WallpaperPath "$env:USERPROFILE\Pictures\Wallpapers\sample.jpg"

# Or invoke pywal16 directly
wal -i "$env:USERPROFILE\Pictures\Wallpapers\sample.jpg"
```

Your desktop wallpaper updates and `pywal16` writes palette files (`.json`, `.css`, `.ps1`, `.sh`) under `%USERPROFILE%\.cache\wal`. Example `colors.json` output (also available in [sample-nordic-slate.example.json](https://github.com/ThayLoser/wallpapers-rice/blob/main/color_palettes/sample-nordic-slate.example.json)):

```json
{
  "checksum": "345700430452355fd27b7b2f620e6cf9",
  "wallpaper": "%USERPROFILE%/Pictures/Wallpapers/sample-nordic-slate.jpg",
  "alpha": "100",
  "special": {
    "background": "#151d33",
    "foreground": "#c4c6cc",
    "cursor": "#c4c6cc"
  },
  "colors": {
    "color0": "#151d33",
    "color1": "#5290B6",
    "color2": "#6EA7C6",
    "color3": "#A5A6A6",
    "color4": "#C2C1BA",
    "color5": "#8DB9CE",
    "color6": "#B2C7CD",
    "color7": "#c4c6cc",
    "color8": "#646b7b",
    "color9": "#5290B6",
    "color10": "#6EA7C6",
    "color11": "#A5A6A6",
    "color12": "#C2C1BA",
    "color13": "#8DB9CE",
    "color14": "#B2C7CD",
    "color15": "#c4c6cc"
  }
}
```

And voila! You now have a live wallpaper-derived palette ready for downstream tools.

## Use the Color Palette

Native Windows 11 surfaces (default taskbar, File Explorer context menus, and shell prompts) offer limited palette customization on their own. Wallpaper Rice pairs `pywal16` with lightweight, open-source Windows software and CLI tools that consume generated colors cleanly.

Continue to [Customization](https://github.com/ThayLoser/wallpapers-rice/wiki/Customization).
