# ADR 0008: Use Dependabot for dependency updates; retire Renovate

- **Status:** Accepted
- **Date:** 2026-12-25
- **Decision by:** Eric Fitzgerald (human-made architectural decision)
- **Supersedes:** ADR 0004

## Context

ADR 0004 chose `ericfitz/deps-bump-bot`, a self-hosted Renovate runner that
signed in as the `ericfitz-deps-bot` GitHub App. That App no longer exists, so
the runner cannot open PRs, and its workflow is disabled.

## Decision

Replace `.github/renovate.json` with `.github/dependabot.yml`: weekly updates
for GitHub Actions, npm and uv. The alternatives were no automatic updates, and
keeping Renovate with a personal access token, a long-lived credential to rotate.

ADR 0004's constraints still hold:

- **Generator scripts own the version ranges.** npm and uv use
  `versioning-strategy: lockfile-only`, so Dependabot never edits a manifest
  that regeneration would overwrite.
- **Published Go modules are not bumped automatically**, because a `require`
  bump raises every consumer's minimum. They have no Dependabot entry.

## Consequences

- PRs no longer merge themselves; someone has to merge them.
- Nothing proposes new ranges in `regenerate_ts.py` or a new `GO_VERSION` in
  `regenerate_go.py`. `check_regen_drift.py` still reports npm pins that are a
  major version behind; `GO_VERSION` is a manual decision.
- Renovate opened fix PRs from security alerts within a day. The equivalent,
  Dependabot security updates, is a repository setting that ADR 0004 turned off
  and this change does not touch. While it is off, npm and Python fixes arrive
  with the weekly updates and Go fixes are manual. The weekly Security Audit
  workflow reports what is outstanding.
