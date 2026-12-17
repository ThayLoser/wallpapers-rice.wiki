# Getting Started

## Table of Contents

- [Prerequisites](#prerequisites)
- [Install pywal16](#install-pywal16)
- [Choose a Wallpaper and Generate a Color Palette](#choose-a-wallpaper-and-generate-a-color-palette)
- [Preview a Saved Palette](#preview-a-saved-palette)
- [Use the Color Palette](#use-the-color-palette)

## Prerequisites

Before you start, make sure Windows 11 has these tools installed:

- [PowerShell 7+](https://github.com/PowerShell/PowerShell) (`pwsh`)
- [Python 3.5+](https://www.python.org/downloads/) (current stable Python 3.x recommended)
- [ImageMagick](https://imagemagick.org)

If you cloned the [main repository](https://github.com/ThayLoser/wallpapers-rice), let the read-only check confirm what’s installed:

```powershell
pwsh -NoProfile -File .\scripts\Check-Prerequisites.ps1 -IncludeOptional
```

## Install pywal16

Wallpaper Rice uses [pywal16](https://github.com/eylles/pywal16), a 16-color fork of `pywal`, to pull colors from your wallpaper and write theme files.

You can follow the [pywal16 installation guide](https://github.com/eylles/pywal16#installation) or install it from PowerShell 7+:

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

Choose an image to set the colors for your desktop:

- Browse the main repository’s [wallpapers directory](https://github.com/ThayLoser/wallpapers-rice/tree/main/wallpapers), or use a high-resolution `.jpg`, `.png`, or `.webp` file from your machine.
- Images with clear contrast and a few distinct accent colors tend to produce the most useful palettes.

Use the repository wrapper to preview the change with `-WhatIf`, or run `wal` yourself:

```powershell
# Using the repository wrapper (recommended)
pwsh -NoProfile -File .\scripts\Apply-Wallpaper.ps1 -WallpaperPath "$env:USERPROFILE\Pictures\Wallpapers\sample.jpg" -WhatIf
pwsh -NoProfile -File .\scripts\Apply-Wallpaper.ps1 -WallpaperPath "$env:USERPROFILE\Pictures\Wallpapers\sample.jpg"

# Or invoke pywal16 directly
wal -i "$env:USERPROFILE\Pictures\Wallpapers\sample.jpg"
```

Your wallpaper changes, and `pywal16` writes palette files (`.json`, `.css`, `.ps1`, `.sh`) to `%USERPROFILE%\.cache\wal`. Here’s an example `colors.json`, also saved as [sample-nordic-slate.example.json](https://github.com/ThayLoser/wallpapers-rice/blob/main/color_palettes/sample-nordic-slate.example.json):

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

That’s it. Your new palette is ready for tools that use it.

## Preview a Saved Palette

Take a look at a saved palette before changing your wallpaper or live cache:

```powershell
# Preview one saved palette
pwsh -NoProfile -File .\scripts\Show-Palette.ps1 -PalettePath ".\color_palettes\landscape-golden-ridge.json" -NoColor

# Preview every JSON palette
pwsh -NoProfile -File .\scripts\Show-Palette.ps1 -All -NoColor
```

The read-only preview shows the wallpaper path, foreground/background contrast, and all 16 color slots in HEX. Leave off `-NoColor` in a terminal that supports ANSI true-color swatches.

## Use the Color Palette

Windows gives you few ways to recolor the taskbar, File Explorer menus, or shell prompts. Wallpaper Rice connects `pywal16` palettes to Windows apps and command-line tools that can use them.

Continue to [Customization](https://github.com/ThayLoser/wallpapers-rice/wiki/Customization).
