# Rules for Contributing

## Table of Contents

- [Contribution Workflow](#contribution-workflow)
- [Local Verification Requirements](#local-verification-requirements)
- [Commit Conventions](#commit-conventions)
- [AI Policy](#ai-policy)

## Contribution Workflow

1. Read [What to contribute](https://github.com/ThayLoser/wallpapers-rice/wiki/What-to-contribute), the main repo’s [CONTRIBUTING.md](https://github.com/ThayLoser/wallpapers-rice/blob/main/CONTRIBUTING.md), and the [Code of Conduct](https://github.com/ThayLoser/wallpapers-rice/blob/main/CODE_OF_CONDUCT.md).
2. Fork the repository and create a dedicated feature or fix branch.
3. Keep each tool’s changes in `configs/software/<slug>/` or `configs/cli/<slug>/`. Use portable paths (`%USERPROFILE%`, `%APPDATA%`, `$PROFILE`) instead of paths tied to your machine.
4. Back up your current config with `Backup-Configs.ps1` before testing changes on your system.
5. In your pull request, say what changed, why, and which tools it affects. Add before-and-after screenshots for visual changes.

## Local Verification Requirements

Before you submit a pull request:

- Test configuration or script changes locally on **Windows 11** with a live `wal -i <image>` (or `Apply-Wallpaper.ps1`) run.
- Run the deterministic repository quality check from the repository root:

```powershell
pwsh -NoProfile -File .\scripts\Test-RepoQuality.ps1 -RepoPath .
```

If you update Wiki pages too, add `-WikiPath ..\wallpapers-rice.wiki` to check links and keep tool references in sync.

## Commit Conventions

Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`) so the changelog can group changes by type.

## AI Policy

AI tools can help with drafting, learning, and scripting. You’re still responsible for the changes you submit:

- Understand, review, and test every change you submit on Windows 11.
- Write PR descriptions, issue reports, and discussion comments in your own voice. Explain your reasoning yourself; don’t paste unedited AI filler.
- **No AI-generated images or wallpapers**: AI-generated wallpapers, artwork, banners, screenshots, and derived color palettes are prohibited anywhere in the repository. Check image provenance before submitting.

Pull requests that miss these rules may be closed without notice.
