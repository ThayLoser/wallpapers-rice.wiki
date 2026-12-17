# What to Contribute

Want to help out? These are the open spots that need work:

## Komorebi + whkd

The [Komorebi module](https://github.com/ThayLoser/wallpapers-rice/tree/main/configs/software/komorebi) has instructions but no config files yet. Tested Komorebi + whkd configs would fill that gap.

- Share a sanitized `komorebi.json`, `whkdrc`, and any application rules required by your setup under `configs/software/komorebi/`.
- Document installation paths, config-directory overrides, startup/reload commands, and the included keybindings. Remove personal usernames, paths, and secrets.
- Test window management, workspace switching, and the existing YASB `komorebi_control` and `komorebi_workspaces` widgets on Windows 11. Record the Komorebi, whkd, and YASB versions tested.
- If you include `pywal16` border-color integration, document its templates and refresh steps and verify it after changing wallpapers.

## Priority Needs

1. **Tool Configurations (`configs/`)**:
   - Anonymized configs for any of the 10 desktop apps or 4 CLI tools. Remove local usernames and drive letters.
   - `pywal16` templates (`~/.config/wal/templates/`) that regenerate tool configs when `wal -i` runs.
2. **Spicetify Integration (WIP)**:
   - A `pywal16` to Spicetify theme refresh that works on Windows 11 and survives Spotify client updates.
3. **Desktop Showcase Screenshots (`assets/`)**:
   - Real Windows 11 desktop screenshots (`preview-dark.png`, `preview-light.png`) with human-made wallpapers. No AI-generated images or mockups.
4. **Curated Wallpapers (`wallpapers/`)**:
   - Verified human-made wallpapers with clear contrast, a file size of `<= 5 MB`, and source, creator, and license details in `wallpapers/README.md`.
5. **Documentation & Compatibility Notes**:
   - Troubleshooting tips, Windows 10 edge-case notes, or clearer per-module customization steps.

Before opening a pull request, read the [contribution rules](https://github.com/ThayLoser/wallpapers-rice/wiki/Contributing).
