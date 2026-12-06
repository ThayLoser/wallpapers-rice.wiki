# Command-line Tools

## Table of Contents

- [Oh My Posh](#oh-my-posh)
- [Fastfetch](#fastfetch)
- [Cava](#cava)
- [Yazi](#yazi)

All four CLI tools integrate directly with `%USERPROFILE%\.cache\wal` palette outputs so your terminal stays visually cohesive with your desktop wallpaper.

## Oh My Posh

- **Upstream**: [jandedobbeleer/oh-my-posh](https://github.com/jandedobbeleer/oh-my-posh)
- **Module Slot**: [`configs/cli/oh-my-posh/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/cli/oh-my-posh)
- **Target Path**: `%USERPROFILE%\.config\oh-my-posh`
- **Role**: Low-latency prompt theme engine for PowerShell 7+. Uses ANSI 16-color palette slots (`p:color0`–`p:color15` or terminal ANSI defaults) that automatically shift whenever `pywal16` updates terminal colors.

## Fastfetch

- **Upstream**: [fastfetch-cli/fastfetch](https://github.com/fastfetch-cli/fastfetch)
- **Module Slot**: [`configs/cli/fastfetch/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/cli/fastfetch)
- **Target Path**: `%USERPROFILE%\.config\fastfetch`
- **Role**: Fast system information fetcher. Uses terminal ANSI colors or templated `config.jsonc` keys derived from `pywal16`.

## Cava

- **Upstream**: [karlstav/cava](https://github.com/karlstav/cava)
- **Module Slot**: [`configs/cli/cava/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/cli/cava)
- **Target Path**: `%USERPROFILE%\.config\cava`
- **Role**: Cross-platform console audio visualizer. Maps gradient stops and bar colors from `pywal16` template outputs.

## Yazi

- **Upstream**: [sxyazi/yazi](https://github.com/sxyazi/yazi)
- **Module Slot**: [`configs/cli/yazi/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/cli/yazi)
- **Target Path**: `%APPDATA%\yazi\config`
- **Role**: Async terminal file manager written in Rust. Pairs `theme.toml` color definitions with `pywal16` ANSI/hex outputs for cohesive directory listings and previews.
