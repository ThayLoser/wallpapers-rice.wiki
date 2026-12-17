# Command-line Tools

## Table of Contents

- [Oh My Posh](#oh-my-posh)
- [Fastfetch](#fastfetch)
- [Cava](#cava)
- [Yazi](#yazi)

All four tools can use palette files from `%USERPROFILE%\.cache\wal` to bring your terminal colors in line with your wallpaper.

## Oh My Posh

- **Upstream**: [jandedobbeleer/oh-my-posh](https://github.com/jandedobbeleer/oh-my-posh)
- **Module Slot**: [`configs/cli/oh-my-posh/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/cli/oh-my-posh)
- **Target Path**: `%USERPROFILE%\.config\oh-my-posh`
- **Role**: Themes your PowerShell 7+ prompt. ANSI slots (`p:color0`–`p:color15`) follow the terminal colors when `pywal16` updates them.

## Fastfetch

- **Upstream**: [fastfetch-cli/fastfetch](https://github.com/fastfetch-cli/fastfetch)
- **Module Slot**: [`configs/cli/fastfetch/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/cli/fastfetch)
- **Target Path**: `%USERPROFILE%\.config\fastfetch`
- **Role**: Shows system details with terminal ANSI colors or `config.jsonc` values from a `pywal16` template.

## Cava

- **Upstream**: [karlstav/cava](https://github.com/karlstav/cava)
- **Module Slot**: [`configs/cli/cava/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/cli/cava)
- **Target Path**: `%USERPROFILE%\.config\cava`
- **Role**: Draws audio levels in the console. A `pywal16` template can set its gradient and bar colors.

## Yazi

- **Upstream**: [sxyazi/yazi](https://github.com/sxyazi/yazi)
- **Module Slot**: [`configs/cli/yazi/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/cli/yazi)
- **Target Path**: `%APPDATA%\yazi\config`
- **Role**: A Rust file manager for the terminal. Set colors in `theme.toml` from `pywal16` ANSI or HEX values.
