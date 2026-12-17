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

Back up your current files with `Backup-Configs.ps1` before changing an application config.

## YASB

- **Status**: Populated (`config.yaml`, `styles.css`, and bar preview included)
- **Upstream**: [amnweb/yasb](https://github.com/amnweb/yasb) ([YASB Wiki](https://github.com/amnweb/yasb/wiki))
- **Module Slot**: [`configs/software/yasb/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/yasb)
- **Target Path**: `%USERPROFILE%\.config\yasb`
- **Role**: A Windows status bar built with Python and QML. `styles.css` imports `%USERPROFILE%\.cache\wal\colors.css` from `pywal16`, uses `JetBrainsMono NFP` and `Segoe Fluent Icons`, and can connect to Komorebi + whkd.

This repo doesn’t include Komorebi + whkd configs yet. [Tested configs are welcome](https://github.com/ThayLoser/wallpapers-rice/wiki/What-to-contribute#komorebi--whkd).

## Komorebi

- **Status**: Ready Slot (documentation only; contributions welcome)
- **Upstream**: [LGUG2Z/komorebi](https://github.com/LGUG2Z/komorebi)
- **Module Slot**: [`configs/software/komorebi/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/komorebi)
- **Target Path**: `%USERPROFILE%\.config\komorebi`
- **Role**: Tiles your Windows windows; whkd adds the keybindings. [Tested configs and `pywal16` border-color setup notes are welcome](https://github.com/ThayLoser/wallpapers-rice/wiki/What-to-contribute#komorebi--whkd).

## Nilesoft Shell

- **Upstream**: [moudey/Shell](https://github.com/moudey/Shell)
- **Module Slot**: [`configs/software/nilesoft-shell/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/nilesoft-shell)
- **Target Path**: `%ProgramFiles%\Nilesoft Shell\imports`
- **Role**: Lets you change the File Explorer context menu. Its theme colors can use `pywal16` background, foreground, and accent values.

## PowerShell 7+

- **Upstream**: [PowerShell/PowerShell](https://github.com/PowerShell/PowerShell)
- **Module Slot**: [`configs/software/powershell/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/powershell)
- **Target Path**: `$PROFILE` (`%USERPROFILE%\Documents\PowerShell`)
- **Role**: Runs the Wallpaper Rice scripts and can load `pywal16` colors, Oh My Posh, and Fastfetch when PowerShell starts.

## Chromium Browsers

- **Upstream**: [Helium Browser](https://github.com/imputnet/helium) (plus Chrome, Edge, Brave, Vivaldi, Opera)
- **Module Slot**: [`configs/software/chromium-browsers/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/chromium-browsers)
- **Target Path**: Browser profile / theme extension settings
- **Role**: Bring palette colors into Chromium browsers with a `pywal16` theme extension or generated theme manifest.

## Firefox Browsers

- **Upstream**: [Zen Browser](https://github.com/zen-browser/desktop) (plus Firefox, Waterfox, Pale Moon)
- **Module Slot**: [`configs/software/firefox-browsers/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/firefox-browsers)
- **Target Path**: `%APPDATA%\Mozilla\Firefox\Profiles\<profile>\chrome`
- **Role**: Use `pywal16` CSS variables in `userChrome.css`, `userContent.css`, or a compatible Firefox theme add-on.

## Spicetify

> **[Work in Progress]** — Spicetify support is still being tested.

- **Upstream**: [spicetify/cli](https://github.com/spicetify/cli)
- **Module Slot**: [`configs/software/spicetify/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/spicetify)
- **Target Path**: `%APPDATA%\spicetify`
- **Role**: Applies `color.ini` themes made from `pywal16` colors to the Spotify desktop client with `spicetify apply`.

## Windhawk

- **Upstream**: [ramensoftware/windhawk](https://github.com/ramensoftware/windhawk)
- **Module Slot**: [`configs/software/windhawk/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/windhawk)
- **Target Path**: `%ProgramData%\Windhawk\ModsSource` (or Windhawk UI mod exports)
- **Role**: Adds Windows 11 shell, taskbar, and Start menu mods that pair with YASB and Komorebi.

## Visual Studio Code

- **Upstream**: [microsoft/vscode](https://github.com/microsoft/vscode)
- **Module Slot**: [`configs/software/vscode/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/vscode)
- **Target Path**: `%APPDATA%\Code\User`
- **Role**: Use a `pywal16` theme extension or `workbench.colorCustomizations` to carry wallpaper colors into the editor and terminal.

## THide

- **Upstream**: [amnweb/thide](https://github.com/amnweb/thide)
- **Module Slot**: [`configs/software/thide/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/thide)
- **Target Path**: `%USERPROFILE%\.config\thide` (or CLI invocation)
- **Role**: Hide or show the Windows 10/11 taskbar when you use YASB.
