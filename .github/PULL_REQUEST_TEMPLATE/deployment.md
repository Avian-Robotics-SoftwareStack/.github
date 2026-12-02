<!-- Production release / promotion PR (e.g. develop → main or develop → master). Suggested title: [deploy] short description -->

## Summary

<!-- What is shipping to production and why? -->

## Included PRs / Changes

<!-- List the PRs, commits, or companion releases included in this deployment (e.g. - #123, org/repo#456). -->

## Verification

<!-- Link staging/develop CI or deployment runs and note what was validated. Explicitly note any pending hardware or post-deploy checks. -->

## Rollout Plan

<!-- List deploy ordering (e.g. companion repos), env/secret changes, migrations, release tags, or manual pre/post-merge steps. Write "Standard merge and automated deploy" if none. -->

## Rollback Plan

<!-- How to revert safely if production regresses (e.g. revert PR, pin previous release tag, restore env var). -->

## Checklist

- [ ] Reviewed the diff to confirm only intended changes are included
- [ ] Validated in `develop` / staging (with any unverified hardware or prod-only paths noted above)
- [ ] Reviewed rollout dependencies, config changes, and rollback steps
