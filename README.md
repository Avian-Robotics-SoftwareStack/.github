# Avian-Robotics-SoftwareStack

This repository contains the default community health files for the [Avian-Robotics-SoftwareStack](https://github.com/Avian-Robotics-SoftwareStack) organization.

These files include:
- Issue templates (`.github/ISSUE_TEMPLATE/`)
- Pull request templates (`.github/pull_request_template.md` and `.github/PULL_REQUEST_TEMPLATE/`)

These files are used by default for all repositories within the organization that do not define their own versions.

## Pull Request Templates

- **Default (`.github/pull_request_template.md`)** — Loaded automatically for all PRs (features, tasks, routine bugfixes, refactors, docs).
- **Deployment (`.github/PULL_REQUEST_TEMPLATE/deployment.md`)** — For production release / promotion PRs (`develop → main` or `develop → master`). Load in GitHub UI by appending `?expand=1&template=deployment.md` to the PR creation URL.
- **Bug / Hotfix (`.github/PULL_REQUEST_TEMPLATE/bug_hot_fix.md`)** — For production incidents, hotfixes, or complex bugs requiring root-cause and rollback tracking. Load by appending `?expand=1&template=bug_hot_fix.md`.

### CLI & AI-Assisted PRs

When opening PRs via `gh pr create` or coding agents (Codex, Claude Code, Cursor), follow the same concise sections as the default template: **Summary**, **Verification** (including any unverified areas or limitations), **Rollout & Risk** (if applicable), and **Related Issues / PRs**.
