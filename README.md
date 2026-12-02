# Avian-Robotics-SoftwareStack

This repository contains the default community health files for the [Avian-Robotics-SoftwareStack](https://github.com/Avian-Robotics-SoftwareStack) organization.

These files include:
- Issue templates (`.github/ISSUE_TEMPLATE/`)
- Default pull request template (`.github/pull_request_template.md`)

These files are used by default for all repositories within the organization that do not define their own versions.

## Pull Request Template

All PR types share a single lightweight template in `.github/pull_request_template.md` so contributors never have to switch templates in the GitHub UI.

### Title Format

Prefix PR titles with `[tag] Short description`:

- `[feat]` — New feature or enhancement
- `[bugfix]` — Bug fix
- `[hotfix]` — Urgent production fix
- `[deploy]` — Release / promotion PR (e.g. `develop → main` or `master`)
- `[task]` — Refactor, tooling, chore, or maintenance
- `[docs]` — Documentation-only change

### CLI & AI-Assisted PRs

When opening PRs via `gh pr create` or coding agents (Codex, Claude Code, Cursor), use the same `[tag]` title prefix and sections: **Summary**, **Verification** (including any unverified areas or limitations), **Rollout & Rollback** (only for non-standard steps/caveats; omit when standard merge + revert is sufficient), **Related Issues / PRs**, and **Checklist**.
