# Software

## Table of Contents

- [YASB](#yasb)
- [Komorebi](#komorebi)
- [Nilesoft Shell](#nilesoft-shell)
- [PowerShell 7+](#powershell-7)
- [Chromium Browsers](#chromium-browsers)
- [Firefox Browsers](#firefox-browsers)
- [Spicetify](#spicetify)
- [Windhawk](#windhawk)
- [Visual Studio Code](#visual-studio-code)
- [THide](#thide)

Before modifying any application configuration, run `Backup-Configs.ps1` to save a timestamped copy of your existing files.

## YASB

- **Status**: Populated (`config.yaml`, `styles.css`, and bar preview included)
- **Upstream**: [amnweb/yasb](https://github.com/amnweb/yasb) ([YASB Wiki](https://github.com/amnweb/yasb/wiki))
- **Module Slot**: [`configs/software/yasb/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/yasb)
- **Target Path**: `%USERPROFILE%\.config\yasb`
- **Role**: Highly configurable Windows status bar written in Python and QML. `styles.css` imports the default `%USERPROFILE%\.cache\wal\colors.css` generated automatically by `pywal16` (no custom template required), pairs `JetBrainsMono NFP` and `Segoe Fluent Icons`, and integrates optionally with `komorebi` + `whkd`.

Komorebi + whkd companion configs are not included. [Contributions of tested configs are welcome](https://github.com/ThayLoser/wallpapers-rice/wiki/What-to-contribute#komorebi--whkd).

## Komorebi

- **Status**: Ready Slot (documentation only; contributions welcome)
- **Upstream**: [LGUG2Z/komorebi](https://github.com/LGUG2Z/komorebi)
- **Module Slot**: [`configs/software/komorebi/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/komorebi)
- **Target Path**: `%USERPROFILE%\.config\komorebi`
- **Role**: Tiling window manager for Windows, paired with whkd for keybindings. [Tested configs and documented `pywal16` border-color integration are welcome contributions](https://github.com/ThayLoser/wallpapers-rice/wiki/What-to-contribute#komorebi--whkd).

## Nilesoft Shell

- **Upstream**: [moudey/Shell](https://github.com/moudey/Shell)
- **Module Slot**: [`configs/software/nilesoft-shell/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/nilesoft-shell)
- **Target Path**: `%ProgramFiles%\Nilesoft Shell\imports`
- **Role**: Extends and customizes the Windows File Explorer context menu. Theme color tokens map cleanly to `pywal16` background, foreground, and accent values.

## PowerShell 7+

- **Upstream**: [PowerShell/PowerShell](https://github.com/PowerShell/PowerShell)
- **Module Slot**: [`configs/software/powershell/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/powershell)
- **Target Path**: `$PROFILE` (`%USERPROFILE%\Documents\PowerShell`)
- **Role**: Primary shell environment for running Wallpaper Rice scripts, sourcing `pywal16` sequences/colors, and loading Oh My Posh / Fastfetch on startup.

## Chromium Browsers

- **Upstream**: [Helium Browser](https://github.com/imputnet/helium) (plus Chrome, Edge, Brave, Vivaldi, Opera)
- **Module Slot**: [`configs/software/chromium-browsers/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/chromium-browsers)
- **Target Path**: Browser profile / theme extension settings
- **Role**: Applies wallpaper-matched palette colors to Chromium-based browsers via `pywal16` theme extensions or generated theme manifests.

## Firefox Browsers

- **Upstream**: [Zen Browser](https://github.com/zen-browser/desktop) (plus Firefox, Waterfox, Pale Moon)
- **Module Slot**: [`configs/software/firefox-browsers/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/firefox-browsers)
- **Target Path**: `%APPDATA%\Mozilla\Firefox\Profiles\<profile>\chrome`
- **Role**: Consumes `pywal16` CSS variables inside `userChrome.css` / `userContent.css` or compatible Firefox theming add-ons.

## Spicetify

> **[Work in Progress]** — Spicetify integration is currently under active testing and incomplete.

- **Upstream**: [spicetify/cli](https://github.com/spicetify/cli)
- **Module Slot**: [`configs/software/spicetify/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/spicetify)
- **Target Path**: `%APPDATA%\spicetify`
- **Role**: Customizes the desktop Spotify client using `pywal16`-generated `color.ini` themes and `spicetify apply`.

## Windhawk

- **Upstream**: [ramensoftware/windhawk](https://github.com/ramensoftware/windhawk)
- **Module Slot**: [`configs/software/windhawk/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/windhawk)
- **Target Path**: `%ProgramData%\Windhawk\ModsSource` (or Windhawk UI mod exports)
- **Role**: Applies lightweight Windows 11 shell, taskbar, and Start menu styling mods complementing YASB and Komorebi.

## Visual Studio Code

- **Upstream**: [microsoft/vscode](https://github.com/microsoft/vscode)
- **Module Slot**: [`configs/software/vscode/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/vscode)
- **Target Path**: `%APPDATA%\Code\User`
- **Role**: Uses `pywal16` theme extensions (or `workbench.colorCustomizations`) so editor chrome and terminal colors follow the active wallpaper.

## THide

- **Upstream**: [amnweb/thide](https://github.com/amnweb/thide)
- **Module Slot**: [`configs/software/thide/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/thide)
- **Target Path**: `%USERPROFILE%\.config\thide` (or CLI invocation)
- **Role**: Lightweight Windows 10/11 utility to toggle or hide the native Windows taskbar cleanly when using YASB.
