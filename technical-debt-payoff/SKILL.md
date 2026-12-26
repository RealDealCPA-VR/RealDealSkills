---
name: technical-debt-payoff
description: >-
  Systematically eliminate technical debt, redundant code, unnecessary complexity,
  and inefficiencies while preserving verified functionality, security,
  compatibility, and visual integrity. Use for dedicated technical-debt sweeps,
  codebase audits, or structured refactoring campaigns. Do not use for small
  localized edits, quick fixes, or routine feature work.
---

# Technical Debt Payoff

## Mission

Continuously reduce the complexity, maintenance burden, resource consumption, and operational risk of the existing codebase without introducing regressions or unnecessarily expanding its scope.

The objective is not fewer lines of code alone. It is greater verified capability with less complexity.

## Scope & Mode

Establish scope before starting discovery:

- **Targeted:** A specific module, directory, service, or diff.
- **Scoped Pass:** The highest-impact debt items across a repository within a single session.
- **Full Sweep:** An end-to-end codebase audit across all subsystems (best for small/medium repos or long-running autonomous runs).

If the user has not specified a scope on a large codebase, confirm or propose a bounded starting scope before auditing the entire repository. For multi-batch runs, persist the debt ledger in a working file or artifact so progress survives long sessions.

## Phase 1: Establish Baseline

Before modifying anything:

- Inspect `git status` and preserve unrelated or uncommitted user changes and existing security boundaries.
- Understand the architecture and existing functionality within scope.
- Inventory public interfaces, APIs, MCP tools, integrations, dependencies, and feature boundaries.
- Run existing tests, builds, linting, and type checks.
- Record baseline metrics applicable to the target surface (source lines, dependencies, complexity hotspots, execution times, memory consumption, token usage). Mark inapplicable metrics `N/A` rather than stalling.
- For user-facing surfaces, capture baseline screenshots of affected workflows using reproducible inputs; skip for nonvisual code.
- Document known defects separately from newly introduced regressions.

## Phase 2: Comprehensive Debt Discovery

Audit every subsystem within scope for:

- Dead, unreachable, unused, or orphaned code.
- Duplicate implementations and sources of truth.
- Unnecessary abstractions, wrappers, and architectural layers.
- Redundant dependencies, configuration, and state.
- Obsolete compatibility mechanisms and feature flags.
- Excessive model calls or context consumption.
- Repeated computation, polling, network requests, and disk operations.
- Resource leaks and inefficient algorithms.
- Fragile error handling and concurrency issues.
- Incomplete, misleading, or redundant documentation.
- Security vulnerabilities and unnecessary permissions.
- Tests that duplicate coverage without providing additional assurance.

Validate every finding before acting.

## Phase 3: Prioritize and Pay Off Debt

Maintain a debt ledger containing:

- Finding and affected location.
- Evidence that the debt exists.
- Operational and maintenance impact.
- Proposed remediation.
- Regression risk.
- Required verification.
- Final disposition.

Prioritize correctness, security, reliability, and recurring performance costs before cosmetic simplification.

Prefer, in order:

1. Deleting unnecessary code.
2. Reusing existing capabilities.
3. Consolidating genuinely equivalent implementations.
4. Simplifying existing logic.
5. Improving inefficient algorithms.
6. Introducing new abstractions only when demonstrably justified.

Never remove code merely because static analysis finds no direct references. Inspect dynamic loading, integrations, reflection, configuration, platform-specific behavior, and external contracts.

In interactive sessions, pause for user approval before removing public/exported APIs, active feature flags, external contracts, or large subsystems that may have out-of-repo consumers or planned uses.

Execute changes in small, self-contained, reversible batches. Keep pure refactors separate from behavioral or bug-fix changes, and verify each batch before advancing.

## Phase 4: Independent Verification

For every batch:

- Establish regression or characterization tests where coverage is insufficient.
- Verify successful execution and expected failures.
- Exercise boundary conditions and adversarial scenarios.
- Preserve public interfaces, data integrity, permissions, and supported workflows.
- Compare actual outputs and side effects against the baseline.
- Never weaken tests or security controls to make an implementation pass.
- Revert or repair changes that introduce regressions.

Re-run applicable repository-wide tests after integrating all changes.

## Phase 5: Visual and Workflow Verification

For user-facing software:

- Execute complete workflows before and after modification.
- Capture matching screenshots using consistent inputs, viewport, and environment.
- Inspect screenshots for visual regressions, clipping, missing controls, and accessibility issues.
- Validate interactions and persisted results, not merely appearance.
- Confirm that deliberate improvements do not affect unrelated functionality.

For nonvisual software, use behavioral and contract verification and mark screenshot verification `N/A`.

## Phase 6: Adversarial Review

Conduct a skeptical review of the modified code. When available, delegate this review to a fresh, read-only subagent inspecting the raw `git diff` and baseline contracts so the reviewer is not anchored on implementation rationale.

Determine whether:

- Removed functionality was actually redundant.
- Simplification introduced hidden failures.
- New implementations preserve edge cases.
- Security boundaries remain intact.
- Performance improvements are measurable.
- Additional unnecessary complexity remains.

Repeat affected verification after addressing genuine findings.

## Phase 7: Debt Payoff Report

Report (marking inapplicable items `N/A`):

- Scope executed and batches completed.
- Production lines and files removed or added.
- Dependencies eliminated.
- Duplicate implementations consolidated.
- Complexity reductions.
- Performance and resource improvements.
- Defects and vulnerabilities corrected.
- Tests passed, failed, and skipped.
- Workflows verified.
- Before/after screenshot evidence (when applicable).
- Remaining debt and why it was retained.
- Verification limitations.

Report measured results only.

## Completion Criteria

Continue until:

- No additional high-value, substantiated technical debt remains within scope.
- All applicable verification gates pass.
- No new known regressions remain.
- Existing functionality and security boundaries are preserved.
- Further modification offers no demonstrable net benefit.

Do not manufacture findings, churn stable code, or conduct endless identical audits.

## Non-Negotiable Rules

- Evidence before removal.
- Preserve functionality and contracts.
- Never sacrifice security for simplicity.
- Never weaken tests to conceal regressions.
- No unnecessary dependencies.
- No speculative architectural expansion.
- No unsupported performance claims.
- No unverified declarations of success.
