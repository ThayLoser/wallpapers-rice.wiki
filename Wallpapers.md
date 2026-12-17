# Wallpapers & Color Palettes

## Table of Contents

- [Choosing Effective Wallpapers](#choosing-effective-wallpapers)
- [Repository Storage & Naming Rules](#repository-storage--naming-rules)
- [Sample Color Palettes](#sample-color-palettes)

## Choosing Effective Wallpapers

`pywal16` pulls all 16 terminal and UI colors from your wallpaper, so the image affects the whole palette:

- Use a `.jpg`, `.png`, or `.webp` image at **1920x1080 or higher**.
- Look for clear separation between light and dark areas, plus a few accent colors. Flat or noisy images can make text harder to read.
- For a bright wallpaper, try `wal -i <image> -l` or `Apply-Wallpaper.ps1 -Light` to make a light palette.

## Repository Storage & Naming Rules

The main repository keeps its curated wallpapers in [`wallpapers/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/wallpapers):

- **File names**: Use lowercase kebab-case, such as `<category>-<name>.jpg` or `landscape-nordic-fjord.jpg`.
- **File size**: Keep each image at **5 MB or less** (`<= 5 MB`) so a clone stays small without Git LFS.
- **Attribution**: Add the filename, source URL, creator, and license or permission to [`wallpapers/README.md`](https://github.com/ThayLoser/wallpapers-rice/blob/main/wallpapers/README.md).
- **Image source**: AI-generated images aren’t allowed. Each wallpaper needs a verifiable human creator or photographer and traceable provenance.

## Sample Color Palettes

The main repository keeps portable `pywal16` JSON palettes in [`color_palettes/`](https://github.com/ThayLoser/wallpapers-rice/tree/main/color_palettes):

- Use [sample-nordic-slate.example.json](https://github.com/ThayLoser/wallpapers-rice/blob/main/color_palettes/sample-nordic-slate.example.json) as a reference schema.
- Always replace machine-specific `"wallpaper"` paths with portable placeholders (such as `%USERPROFILE%/Pictures/Wallpapers/...`) before committing.
