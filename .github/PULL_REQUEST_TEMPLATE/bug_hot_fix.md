<!-- Use for production incidents, hotfixes, or complex bugfixes needing root-cause and rollback tracking. For routine fixes, the default PR template is sufficient. Suggested title: [hotfix] or [bugfix] short description -->

## Problem & Root Cause

<!-- What broke, what was the user/system impact, and what caused it? -->

## Fix

<!-- How does this change resolve the root cause? -->

## Verification

<!-- How was the bug reproduced and the fix verified? Include regression tests added and call out anything not verified (e.g. hardware/device). -->

## Rollout & Rollback

<!-- Any pre/post-merge steps (config, env vars, deploy order) and how to roll back safely if needed. -->

## Related Issues / PRs

<!-- Optional — e.g. Fixes #123, Reverts #456, or link to incident/PostHog/Linear item. -->

## Checklist

- [ ] Reproduced the issue and verified the fix (or added a regression test)
- [ ] Self-reviewed the diff for scope, secrets, and unintended side effects
- [ ] Considered security, performance, and data-integrity impact
