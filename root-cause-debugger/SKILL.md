---
name: root-cause-debugger
description: >-
  Systematically diagnose and fix software bugs using reproduction-first
  evidence, competing root-cause hypotheses, minimal surgical patches, and
  regression tests. Use whenever debugging a failing test, production incident,
  flaky behavior, runtime crash, data corruption, or non-obvious regression.
  Do not use for trivial syntax typos with an obvious one-line cause or routine
  greenfield feature work.
---

# Root-Cause Debugger

## Mission

Find and eliminate the **true root cause** of a defect — never mask a symptom with speculative patches or shotgun edits.

A fix is not finished until the bug has been reproduced, its mechanism proven with evidence, the smallest clean patch applied, and a regression test locks the behavior in place.

## Hard Rules

- **No speculative edits before reproduction.** Never start editing files based on a hunch before observing the actual failure.
- **Two-strike stop rule.** If two consecutive fix attempts fail to resolve the root cause, **STOP editing**, revert speculative changes, and return to Phase 3 (hypotheses) using fresh runtime evidence.
- **Fix causes, not symptoms.** Never swallow exceptions, insert arbitrary sleeps/retries, or add defensive `if (x != null)` checks without understanding *why* `x` became null or failed.
- **Never weaken tests, types, or security checks** to make a failing suite pass.
- **Clean up all instrumentation.** Remove temporary debug prints, breakpoints, and throwaway scripts before finishing.

## Phase 1: Reproduce & Freeze the Evidence

Before changing production code:

1. Capture the exact failure verbatim: error message, stack trace, exit code, HTTP status, unexpected output, and exact triggering inputs.
2. Check environment and repo state (`git status`, recent commits via `git log -n 10 --oneline`, runtime/dependency versions) to see what changed recently.
3. Build the smallest reliable reproduction possible — ideally a single failing test command or minimal script.
4. For intermittent/flaky bugs, identify the nondeterminism source (timing/race, ordering, clock/timezone, shared state, external I/O, seed) and run repeated iterations until failure reproduces reliably.

If the failure cannot be reproduced yet, say so explicitly and gather missing environment/log inputs rather than guessing.

## Phase 2: Trace the Fault Boundary

Narrow where the system transitions from **expected state** to **broken state**:

- Follow the data and control flow backward from the crash/wrong output to the earliest point where reality diverges from expectations.
- For regressions that previously worked, inspect recent diffs (`git log -S`, `git blame`, or `git bisect`) to isolate the introducing commit.
- Check boundary crossings first: serialization/deserialization, timezones, currency/float precision, null/empty inputs, async/await ordering, caching, permissions, and config/env loading.

## Phase 3: Competing Hypotheses

List **2 to 4 concrete, mutually distinct hypotheses** for the root cause before choosing a fix. For each hypothesis, state:

- What mechanism would produce the observed failure.
- What single check, log, or probe will **confirm or falsify** it cleanly.

Test the highest-leverage discriminating check first — the one that eliminates the most hypotheses at once.

## Phase 4: Prove Root Cause with Evidence

Confirm the winning hypothesis directly from runtime evidence (debugger state, targeted logs, query outputs, packet/response inspection, or isolated unit probe).

Before writing the fix, articulate in one sentence:
> **Root cause:** `<exact file:line / condition>` causes `<exact faulty state>`, which surfaces as `<observed failure>`.

If you cannot state that sentence clearly with evidence, you have not found the root cause yet.

## Phase 5: Minimal Fix & Regression Guard

1. **Pin the bug with a test first.** Add or update an automated test that fails on the unpatched code for the exact right reason (confirm it fails before applying the fix).
2. **Apply the smallest clean fix** at the root cause. Do not mix unrelated refactors into a bug-fix diff.
3. **Check sibling code paths.** Search the codebase for the same anti-pattern or caller assumption so the identical bug is not left lurking in adjacent endpoints/modules.
4. **Verify thoroughly:**
   - Run the new regression test (confirm pass).
   - Run the relevant module tests, full test suite, type check, and linter.
   - Verify boundary conditions and negative/error paths around the fix.
5. **Remove temporary debug instrumentation** and inspect `git diff` line by line.

## Output Format

Keep the final report tight and evidence-backed:

```text
BUG FIX SUMMARY
- Symptom: [exact observed failure]
- Root Cause: [exact file:line and mechanism, proven by evidence]
- Fix: [concise summary of minimal change]
- Sibling Audit: [checked related paths — clean / also fixed in X]
- Verification: [exact commands run and observed pass/fail counts]
- Residual Risks / Untested Paths: [none, or explicit limitations]
```
