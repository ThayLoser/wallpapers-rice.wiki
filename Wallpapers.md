# Wallpapers & Color Palettes

## Table of Contents

- [Choosing Effective Wallpapers](#choosing-effective-wallpapers)
- [Repository Storage & Naming Rules](#repository-storage--naming-rules)
- [Sample Color Palettes](#sample-color-palettes)

## Choosing Effective Wallpapers

Because `pywal16` derives all 16 terminal and UI colors directly from your wallpaper image:

- Prefer **1920x1080 (1080p) or higher** images in `.jpg`, `.png`, or `.webp` format.
- Images with **clear foreground/background separation** and distinct accent hues produce much cleaner text contrast than flat monochrome or heavily noisy images.
- For bright wallpapers, test `wal -i <image> -l` (or `Apply-Wallpaper.ps1 -Light`) to generate a light-mode palette.

## Repository Storage & Naming Rules

Curated wallpapers live directly in [`wallpapers/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/wallpapers) in the main repository:

- **Filename format**: `<category>-<name>.<jpg|png|webp>` in lowercase kebab-case (for example, `landscape-nordic-fjord.jpg`).
- **Size limit**: Keep committed images **5 MB or smaller** (`<= 5 MB`) so cloning remains lightweight without Git LFS.
- **Attribution required**: Every committed wallpaper must include its filename, source URL, artist/creator, and license/permission in [`wallpapers/README.md`](https://github.com/ThayLoser/wallpapers-rice/blob/main/wallpapers/README.md).
- **No AI-generated images**: AI-generated wallpapers and artwork are strictly not allowed. Every committed wallpaper must be verified human-made artwork or authentic photography with traceable provenance.

## Sample Color Palettes

Lightweight `pywal16`-compatible JSON palettes live in [`color_palettes/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/color_palettes):

- Use [sample-nordic-slate.example.json](https://github.com/ThayLoser/wallpapers-rice/blob/main/color_palettes/sample-nordic-slate.example.json) as a reference schema.
- Always replace machine-specific `"wallpaper"` paths with portable placeholders (such as `%USERPROFILE%/Pictures/Wallpapers/...`) before committing.
