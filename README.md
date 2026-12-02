# Avian-Robotics-SoftwareStack

This repository contains the default community health files for the [Avian-Robotics-SoftwareStack](https://github.com/Avian-Robotics-SoftwareStack) organization.

These files include:
- Issue templates (`.github/ISSUE_TEMPLATE/`)
- Default pull request template (`.github/pull_request_template.md`)

These files are used by default for all repositories within the organization that do not define their own versions.

## Pull Request Template

All PR types (features, tasks, bugfixes, hotfixes, and `develop → main`/`master` deployments) share a single lightweight template in `.github/pull_request_template.md` so contributors never have to switch templates in the GitHub UI.

- For production release / promotion PRs (`develop → main` or `master`), prefix the title with `[deploy]`, list included PRs under **Related Issues / PRs**, and fill in **Rollout & Rollback**.
- When opening PRs via `gh pr create` or coding agents (Codex, Claude Code, Cursor), follow the same sections: **Summary**, **Verification** (including any unverified areas or limitations), **Rollout & Rollback** (if applicable), and **Related Issues / PRs**.
