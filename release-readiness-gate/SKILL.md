---
name: release-readiness-gate
description: >-
  Run a pre-deploy go/no-go verification gate before shipping a release to
  staging or production. Audits commit scope, build/test/security checks,
  environment and secret parity, database migration readiness, rollback path,
  and post-deploy smoke checks. Use whenever preparing a deployment, cutting a
  release, or asking "are we ready to ship / deploy?". Do not use for routine
  local development commits or exploratory prototyping.
---

# Release Readiness Gate

## Mission

Eliminate avoidable production incidents by proving a release is tested, configured, compatible, observable, and safely reversible **before** traffic hits it.

Every gate is graded strictly from observed evidence: **`PASS`**, **`FAIL`**, or **`UNVERIFIED`** (never assume green).

## Phase 1: Release Scope & Blast Radius

1. Identify the exact release artifact / commit range (`git log <last-deployed-tag-or-sha>..HEAD --oneline`, `git diff --stat <last-deployed>..HEAD`).
2. Categorize every high-impact change in the diff:
   - Schema or data migrations
   - Auth, permissions, billing, or money/tax calculations
   - External API/webhook/contract changes
   - New or modified environment variables, secrets, or infrastructure config
   - Major dependency upgrades or runtime/build image changes
3. Confirm working tree is clean (`git status`) and no untracked/uncommitted edits are silently excluded from the release commit.

## Phase 2: Automated Quality & Security Gates

Run (or verify fresh CI results on the **exact release commit SHA** for) every applicable check:

- **Build / Compile / Bundle:** Clean production build with zero fatal errors.
- **Test Suites:** Unit, integration, and critical-path end-to-end tests pass with zero newly skipped or weakened tests.
- **Static Analysis & Types:** Type checker (`tsc`, `mypy`, `pyright`, etc.) and linter clean on changed files.
- **Dependency & Secret Hygiene:**
  - Dependency vulnerability check (`npm audit`, `pip-audit`, `trivy`, etc.) — no unaccepted `HIGH`/`CRITICAL` CVEs.
  - Secret scan across the release diff (`gitleaks` or explicit diff inspection) — zero committed API keys, tokens, private keys, or credentials.

Record exact commands run and raw pass/fail counts. If a gate could not run, mark it **`UNVERIFIED`** with the reason.

## Phase 3: Configuration & Environment Parity

Inspect all config, env, and infrastructure changes in the release diff:

- Every newly referenced env var is documented (e.g., `.env.example`) and flagged to be set in target environment **before** deploy.
- No localhost URLs, test API keys, debug modes (`DEBUG=true`), permissive CORS (`*` with credentials), or disabled auth flags leak into production config.
- External service quotas, webhook URLs, cron schedules, and feature flags match target environment state.
- Startup config validation fails fast if required secrets/env vars are missing.

## Phase 4: Data, Migration & Backward Compatibility

If the release includes database, cache, queue, or API changes:

- Verify schema/data migrations pass `migration-safety-gate` rules (lock-safe, backward-compatible with currently running app code, chunked backfill).
- Confirm cache key versioning / serialized job payload compatibility so old queued jobs or cached entries don't crash new workers (and vice versa).
- Confirm external/client API contracts remain backward-compatible or versioned.
- For any irreversible data operation, verify a fresh pre-deploy backup/snapshot is scheduled and owner-approved.

## Phase 5: Rollback & Incident Plan

Before deploying, document a concrete, tested rollback path:

- **Exact rollback action:** Previous release tag/SHA/image digest or platform rollback command.
- **Rollback safety check:** Can the previous version still run safely against the post-deploy DB schema and cache state? If **no**, flag explicitly and require a forward-fix or backup-restore plan before deploying.
- **Kill switches:** List any feature flags or config toggles that can disable new risky paths without a full redeploy.

## Phase 6: Post-Deploy Smoke & Monitoring Plan

Define **3 to 5 concrete post-deploy checks** to execute immediately after rollout (within 5–15 minutes):

1. Health / readiness endpoint returns `200 OK` on the new version/SHA.
2. Critical user path smoke test (e.g., login, core write flow, payment/webhook, primary read view).
3. Error logs & structured metrics check (5xx rate, latency p95, queue depth, worker errors, unhandled exceptions).
4. Explicit **abort / rollback trigger** (e.g., *"Any sustained 5xx spike >1%, auth failure, or migration error → roll back immediately"*).

## Verdict Rubric

- **`GO`:** All applicable gates `PASS`, rollback is safe, smoke plan is ready, zero open blockers.
- **`CONDITIONAL GO`:** Zero `FAIL` gates, but specific pre-deploy manual steps (e.g., setting a new env var in prod, taking a DB snapshot) or minor `UNVERIFIED` checks must be completed by the operator first.
- **`NO-GO`:** Any failing build/test/security gate, committed secret, unsafe blocking/breaking migration, or unverified critical path with high blast radius.

## Output Format

```text
RELEASE READINESS GATE: [GO | CONDITIONAL GO | NO-GO]
Release: [branch / tag / commit SHA] vs. [previous baseline]
Blast Radius: [Low | Medium | High]

1. GATE SCORECARD
   | Gate | Status | Evidence / Notes |
   | Scope & Clean Tree | PASS / FAIL / UNVERIFIED | ... |
   | Build & Tests | PASS / FAIL / UNVERIFIED | ... |
   | Security & Secrets | PASS / FAIL / UNVERIFIED | ... |
   | Config & Env Parity | PASS / FAIL / UNVERIFIED | ... |
   | Migrations & Compat | PASS / FAIL / N/A | ... |
   | Rollback Safety | PASS / FAIL / UNVERIFIED | ... |

2. BLOCKERS / PRE-DEPLOY ACTIONS REQUIRED
   [Ordered checklist — exact owner actions before hitting deploy]

3. ROLLBACK RUNBOOK
   [Exact rollback target + command + compatibility note]

4. POST-DEPLOY SMOKE CHECKS (First 15 Minutes)
   1. ...
   Rollback trigger: ...
```

## Non-Negotiable Rules

- **Never issue `GO` on stale or unrun tests.** If a check did not run on the release commit, mark it `UNVERIFIED`.
- **Never ignore a committed secret.** Flag immediately as `NO-GO` and recommend secret rotation.
- **Never deploy without a known-good rollback target.**
- **Report measured evidence only.**
