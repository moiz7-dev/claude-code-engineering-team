# Changelog

## 1.1.0 - 2026-12-03

- Notes first: questions about the project are answered from `CLAUDE.md`, memory and the team board before any code is read.
- Project memory upkeep: the team keeps `CLAUDE.md` and auto-memory current. Turn it off with `project_memory: false`.

## 1.0.4 - 2026-11-23

- ClaudePluginHub listing badge.

## 1.0.3 - 2026-11-23

- README: added the personal note to the top of the page, under the badges.
- README: added a short personal note, "Why I built this".
- Community: enabled GitHub Discussions, added an issue template chooser (`.github/ISSUE_TEMPLATE/config.yml`), a README Community section and starter issues.

## 1.0.2 - 2026-11-23

- Repository renamed to claude-code-engineering-team; plugin name unchanged.
- Added a social preview banner (`docs/social-preview.png`, source `docs/social-preview.html`).
- Added a plugin icon (`docs/icon.png`, `docs/icon.svg`) and wired it in `plugin.json`.
- README: banner under the title and an illustrative "Example run" image.
- README: documented the tested plugin update/uninstall commands.

## 1.0.1 - 2026-11-23

- README: key strengths section and the low-cost motive.
- SEO and discoverability improvements (title, intro, FAQ, descriptions, keywords).
- Line-ending fix via `.gitattributes`.
- Added `llms.txt`, `SECURITY.md` and an issue template.

## 1.0.0 - 2026

Initial public release.

- Manager skill (`eng-team`) with kickoff, ticketing, QA gating and per-ticket reporting.
- Designer, Developer and QA subagents.
- Optional `.eng-team/config.md` (language, tone, model tiers, advisor, permissions); safe defaults ask before commits, pushes, deploys and destructive actions.
- Plugin and marketplace manifests; manual installers for Windows (PowerShell) and macOS/Linux (bash).
- Install check so the Manager uses `eng-team:`-prefixed agent names for plugin installs and bare names for manual installs.
