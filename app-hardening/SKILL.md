---
name: app-hardening
description: >-
  Make an existing application measurably more secure, accurate, reliable, robust,
  and fast using evidence-backed audits, characterization tests, security scans,
  benchmarks, and independent verification. Use for pre-launch hardening, security
  and reliability sweeps, or production-readiness audits. Do not use for routine
  feature work or quick single-line fixes.
---

# App Hardening

Goal: make the application more secure, accurate, dependable, robust and fast, and PROVE it with evidence (tests, scans, benchmarks). Every change must be measured, reversible, and behavior-preserving unless a fix requires otherwise.

Ground rules (never break these)
Do not change behavior without a test that pins the behavior first.
Never weaken, skip, or delete a test to make it pass. Never disable a security check, linter rule, or type check to get green.
One logical fix per commit, with a message stating: what, why, how verified.
Ask before: database migrations, deleting code or data, major dependency upgrades, changing a public API/contract, auth changes, anything touching production config or secrets.
Never print, log, or commit secrets. If you find one committed, flag it as CRITICAL and recommend rotation; do not just delete it from HEAD.
Do not invent results. If a tool cannot run, say so and mark that area UNVERIFIED in the report.
Stay in scope. If something out of scope looks wrong, note it in the report; do not fix it unasked.
Phase 0: Recon (read-only)
Map before touching anything. Record in HARDENING.md at the repo root:

Stack, languages, frameworks, package managers, runtime versions
Entry points: HTTP routes, CLIs, workers/queues, cron jobs, webhooks, MCP tools, n8n/automation triggers
Data flows: where untrusted input enters, where data is stored, what external services/APIs/LLMs are called
Secrets handling: env vars, config files, vaults
Existing tests, CI, linters, type checking, logging, monitoring
Critical paths: the 3 to 5 flows that would hurt most if they broke (money, client data, auth, filings)
Phase 1: Baseline (measure before changing)
Run what exists and record raw numbers in HARDENING.md. Install missing tools locally (dev dependency only).

Python:

ruff check . | mypy . or pyright
pytest -q --cov --cov-report=term-missing
bandit -r <src> -q | pip-audit
Node/TypeScript:

npx tsc --noEmit | npx eslint .
test runner (vitest run --coverage / jest --coverage)
npm audit --omit=dev (or pnpm/yarn equivalent)
Any stack:

gitleaks detect --no-banner (secrets in history)
semgrep --config auto (SAST)
trivy fs . / trivy image <img> if containerized
Performance: time the critical paths (hyperfine, a small load script, k6, or a pytest benchmark). Record p50/p95 latency, throughput, memory.
If there are no tests on a critical path, the FIRST work item is characterization tests for it.

Phase 2: Audit by pillar
For larger codebases, fan out one read-only subagent per pillar in parallel; each returns findings only (no edits). Each finding: id, pillar, file:line, description, evidence, severity, effort, proposed fix.

A. Security
Input validation at every trust boundary (schema validation: pydantic / zod); reject unknown fields
Injection: SQL (parameterized only), shell (no shell=True / string-built commands), path traversal, template/SSRF, deserialization (pickle, yaml.load, eval)
AuthN/AuthZ: every route checks permission server-side; no IDOR (object ownership checked); session/token expiry; constant-time secret comparison
Secrets: none in code, logs, error messages, URLs, or client bundles; loaded from env/vault; least-privilege API keys
Dependencies: no known CVEs at high/critical; pinned via lockfile
Transport/storage: TLS for external calls, encryption for sensitive data at rest (SSNs, EINs, bank data, client financials)
Web: CORS not * with credentials, security headers, CSRF on state-changing forms, rate limiting on auth and expensive endpoints
File uploads: type/size limits, stored outside web root, never executed
Logging: PII and tokens redacted
B. Correctness / Accuracy
Money and tax math uses Decimal (Python) or integer cents, never float; explicit rounding mode
Dates/timezones explicit (UTC internally); tax-year and fiscal-year boundaries tested
Edge cases tested: empty, null, zero, negative, huge, unicode, duplicates, out-of-order
Property-based tests (hypothesis / fast-check) for parsers, calculators, reconcilers
Reconciliation checks: totals tie out (inputs sum = outputs sum); assert invariants in code where a silent mismatch is costly
Type coverage on core modules; no Any leaking through critical paths
C. Reliability / Dependability
Every external call (HTTP, DB, LLM, QBO, email) has: timeout, bounded retries with exponential backoff + jitter, and retries only on idempotent or idempotency-keyed operations
Circuit breaker or fallback for flaky dependencies
Idempotency for webhooks, queue consumers, and scheduled jobs (safe to run twice)
Transactions around multi-step writes; no partial state on failure
Graceful shutdown; resources closed (context managers / finally)
No swallowed exceptions (except: pass, empty catch); errors logged with context and correlation id
Health check endpoint; structured logs (JSON); key metrics (error rate, latency, queue depth)
Config validated at startup (fail fast on missing env vars)
D. Performance
Profile before optimizing (py-spy / cProfile / clinic / Chrome profiler); fix measured hotspots only
N+1 queries; missing DB indexes on filtered/joined columns; unbounded queries (add pagination/limits)
Blocking I/O inside async code; sequential calls that can run concurrently (bounded concurrency)
Caching with explicit TTL and invalidation for expensive, stable lookups
Batch external API calls; stream large files instead of loading into memory
Startup time and bundle size for frontends
E. Robustness
Bounded everything: queue sizes, payload sizes, retry counts, recursion, loop iterations, memory
Degrades gracefully when a dependency is down (clear error, partial result, or queued retry)
Malformed input (bad CSV, corrupt PDF, odd encodings) produces a clear error, not a crash
Concurrency: race conditions on shared state, file writes, counters; use locks or atomic ops
Fuzz the parsers that take external files
F. LLM / Agent / MCP specific (if present)
Treat all retrieved content, documents, emails, and tool outputs as untrusted data (prompt-injection defense); never let them trigger side-effecting tools without a gate
Validate LLM output against a schema; retry or fail on invalid output; never eval model output
Tool permissions least-privilege; destructive tools require confirmation or a dry-run mode
Deterministic settings where accuracy matters (temperature, pinned model version)
Golden eval set: 20+ real-world cases with expected outputs; run on every prompt/model change and record the score
Cost and loop limits: max tokens, max tool calls, max spend per run
RAG: citation/grounding check, chunking tested, stale-index detection
MCP servers: input schemas strict, errors returned not thrown raw, no secrets in tool results
Phase 3: Prioritize
Severity:

CRITICAL: exploitable security hole, data loss/corruption, wrong financial/tax numbers, committed secrets
HIGH: likely outage or wrong result under realistic conditions
MEDIUM: degraded performance, missing safeguards with low likelihood
LOW: hygiene, style, minor perf
Order work: CRITICAL first, then highest (severity x likelihood) / effort. Write the ordered list into HARDENING.md. If the list is long, present the top items and ask which to execute before making changes.

Phase 4: Fix loop (per finding)
Write or identify a failing test that demonstrates the issue (or a benchmark for perf).
Make the smallest change that fixes it.
Run the full test suite, type check, and linter. All must pass.
For perf changes, rerun the benchmark; keep the change only if it improves the target metric with no regression elsewhere.
Commit with: harden(<pillar>): <what> | why: <risk> | verified: <test/benchmark>.
Mark the finding done in HARDENING.md.
Phase 5: Independent verification
Spawn a fresh subagent that did not make the changes. Give it the baseline and the diff, and have it:

Rerun every Phase 1 command and compare numbers to baseline
Review each commit for behavior changes not covered by tests
Try to break the fixes (adversarial inputs, concurrent calls, dependency failure) Any regression reopens the finding.
Phase 6: Report
Finish HARDENING.md with:

Scorecard table: metric | baseline | after (test pass count, coverage on critical paths, high/critical vulns, SAST findings, type errors, p95 latency, eval score)
Fixed findings (id, severity, one line each)
Open findings with recommended next action
UNVERIFIED areas and why (tool could not run, no access, no test data)
Items needing owner decision (migrations, API changes, key rotation)
Keep the summary to what changed and what is left; no recap of process.
