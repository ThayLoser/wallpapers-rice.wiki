# Rules for Contributing

## Table of Contents

- [Contribution Workflow](#contribution-workflow)
- [Local Verification Requirements](#local-verification-requirements)
- [Commit Conventions](#commit-conventions)
- [AI Policy](#ai-policy)

## Contribution Workflow

1. Read [What to contribute](https://github.com/ThayLoser/wallpapers-rice/wiki/What-to-contribute) and the main repository's [CONTRIBUTING.md](https://github.com/ThayLoser/wallpapers-rice/blob/main/CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](https://github.com/ThayLoser/wallpapers-rice/blob/main/CODE_OF_CONDUCT.md).
2. Fork the repository and create a dedicated feature or fix branch.
3. Keep tool changes modular inside `configs/software/<slug>/` or `configs/cli/<slug>/`, using portable environment variables (`%USERPROFILE%`, `%APPDATA%`, `$PROFILE`) instead of hardcoded machine paths.
4. Back up existing local configurations with `Backup-Configs.ps1` before testing changes on your system.
5. Open a Pull Request clearly describing **what** changed, **why**, which tools are affected, and attach before/after screenshots for visual changes.

## Local Verification Requirements

Before submitting a Pull Request:

- Test configuration or script changes locally on **Windows 11** with a live `wal -i <image>` (or `Apply-Wallpaper.ps1`) run.
- Run the deterministic repository quality check from the repository root:

```powershell
pwsh -NoProfile -File .\scripts\Test-RepoQuality.ps1 -RepoPath .
```

If you also update Wiki pages, pass `-WikiPath ..\wallpapers-rice.wiki` to verify cross-repo tool and link synchronization.

## Commit Conventions

Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`) so changes map cleanly to `CHANGELOG.md`.

## AI Policy

AI tools are welcome to assist with drafting, learning, and scripting, **provided that**:

- You personally understand, review, and test every change you submit on Windows 11.
- All PR descriptions, issue reports, and discussion comments are written in your own voice with genuine human reasoning—not unedited AI-generated filler.
- **No AI-generated images or wallpapers**: AI-generated wallpapers, artwork, banners, screenshots, and derived color palettes are strictly prohibited anywhere in the repository. Verify image provenance before submitting.

Pull requests that violate these expectations may be closed without further notice.
