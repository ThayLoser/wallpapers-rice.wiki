# What to Contribute

Looking to help improve Wallpaper Rice? Below are the highest-value areas currently open for contributions:

## Komorebi + whkd

Contributions of tested Komorebi + whkd configs would be appreciated. The [Komorebi module](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/komorebi) currently contains documentation only; companion configs are an open contribution opportunity.

- Share a sanitized `komorebi.json`, `whkdrc`, and any application rules required by your setup under `configs/software/komorebi/`.
- Document installation paths, config-directory overrides, startup/reload commands, and the included keybindings. Remove personal usernames, paths, and secrets.
- Test window management, workspace switching, and the existing YASB `komorebi_control` and `komorebi_workspaces` widgets on Windows 11. Record the Komorebi, whkd, and YASB versions tested.
- If you include `pywal16` border-color integration, document its templates and refresh steps and verify it after changing wallpapers.

## Priority Needs

1. **Tested Tool Configurations (`configs/`)**:
   - Exported, anonymized configurations (zero hardcoded local usernames or personal drive letters) for any of the 10 desktop apps or 4 CLI tools.
   - `pywal16` template snippets (`~/.config/wal/templates/`) that automatically regenerate tool configs when `wal -i` runs.
2. **Spicetify Integration (WIP)**:
   - Reliable `pywal16` → `spicetify` theme refresh flow on Windows 11 without breaking Spotify client updates.
3. **Desktop Showcase Screenshots (`assets/`)**:
   - Real Windows 11 desktop screenshots (`preview-dark.png`, `preview-light.png`) showcasing the setup with non-AI-generated wallpapers (no AI-generated images or mockups).
4. **Curated Wallpapers (`wallpapers/`)**:
   - Verified human-made (no AI-generated), high-contrast, `<= 5 MB` wallpapers accompanied by full source, creator, and license attribution in `wallpapers/README.md`.
5. **Documentation & Compatibility Notes**:
   - Troubleshooting tips, Windows 10 edge-case notes, or clearer per-module customization steps.

Before opening a pull request, read the [Contributing rules](https://github.com/ThayLoser/wallpapers-rice/wiki/Contributing).
