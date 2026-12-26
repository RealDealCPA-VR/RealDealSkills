# Real Deal Skills

**Production-grade, model-agnostic agent skills built by operators, for operators.**

![License](https://img.shields.io/badge/license-MIT-blue)
![Model Agnostic](https://img.shields.io/badge/models-agnostic-orange)
![Skills](https://img.shields.io/badge/skills-16_in_production-brightgreen)
![Status](https://img.shields.io/badge/status-battle--tested-success)

Most skill libraries are built to show what's possible. This one is built to ship real work.

Every skill in this repo earned its spot in production by saving hours, catching expensive mistakes, or turning a sloppy multi-turn prompt into a repeatable, verifiable workflow. Every skill lives in its own standard `<skill-name>/SKILL.md` folder — clone once, auto-discover all 16, zero vendor lock-in.

---

## The Skill Catalog (16 Production Skills)

### Engineering & Shipping Ops

| Skill | What It Does | Try Saying |
| :--- | :--- | :--- |
| [**`project-operating-system`**](./project-operating-system/SKILL.md) | Multi-session continuity engine. Maintains 7 control files (`HANDOFF`, `Todo`, `ARCHITECTURE`, `DECISIONS`, `REQUIREMENTS`, checklists) and runs `PICKUP → WORK → VERIFY → HANDOFF` automatically so agents stop drifting across sessions. | *"Set up project OS and pick up the next task."* |
| [**`root-cause-debugger`**](./root-cause-debugger/SKILL.md) | Anti-shotgun debugging protocol: minimal reproduction first, competing hypotheses, runtime proof, surgical fix, regression test, and a hard two-strike stop rule. | *"Debug this failing webhook and prove the root cause."* |
| [**`pr-adversarial-reviewer`**](./pr-adversarial-reviewer/SKILL.md) | Read-only, skeptical PR and diff reviewer targeting silent regressions, edge cases, contract breaks, security boundaries, concurrency bugs, and weakened tests. | *"Run an adversarial review on this branch diff."* |
| [**`migration-safety-gate`**](./migration-safety-gate/SKILL.md) | Zero-downtime DB migration gate: locking hazard checks, expand-and-contract rollout sequence, chunked idempotent backfills, reconciliation queries, and rollback proof. | *"Audit this Postgres migration for zero-downtime safety."* |
| [**`app-hardening`**](./app-hardening/SKILL.md) | Evidence-driven hardening across 6 pillars — Security, Correctness, Reliability, Performance, Robustness, and LLM/MCP safety — backed by tests, scans, benchmarks, and independent verification. | *"Harden this app and produce a scorecard."* |
| [**`release-readiness-gate`**](./release-readiness-gate/SKILL.md) | Pre-deploy go/no-go gate covering commit scope, build/test/security checks, env/secret parity, migration safety, rollback compatibility, and first-15-minute smoke checks. | *"Run a release readiness gate — are we safe to deploy?"* |
| [**`technical-debt-payoff`**](./technical-debt-payoff/SKILL.md) | 7-phase technical debt sweep: baseline metrics, debt ledger, reversible batch refactors, independent verification, visual checks, and fresh-eyes adversarial review. | *"Run a technical debt sweep on `src/billing`."* |

### Finance, Accounting & AI Economics

| Skill | What It Does | Try Saying |
| :--- | :--- | :--- |
| [**`credit-card-qb-batch`**](./credit-card-qb-batch/SKILL.md) | Extracts transactions from messy bank/credit card statement PDFs or CSVs, cleans payees, and proves penny-exact beginning-to-ending balance tie-out before generating a QuickBooks-ready batch. | *"Convert these 3 credit card PDF statements into a reconciled QB batch."* |
| [**`qbo-feed-categorizer`**](./qbo-feed-categorizer/SKILL.md) | Maps a QuickBooks Online "For Review" bank feed (or reconciled batch) against a client's Chart of Accounts into a color-coded Excel workbook with confidence tiers, sign sanity checks, and bank rules. | *"Categorize this QBO bank feed using the attached COA."* |
| [**`month-end-close-auditor`**](./month-end-close-auditor/SKILL.md) | Audits Trial Balance, P&L, and Balance Sheet packages for broken tie-outs, stale clearing accounts, negative balances, missing recurring entries, and material variances before financials go out. | *"Audit this month-end close package before I send it to the client."* |
| [**`owner-financial-brief`**](./owner-financial-brief/SKILL.md) | Turns monthly P&L, Balance Sheet, and Cash Flow exports into a plain-English, 1-page owner memo: profitability, exact profit-to-cash bridge, cash runway, top drivers, and 3 Monday-morning actions. | *"Write a 1-page owner financial brief from these statements."* |
| [**`saas-spend-auditor`**](./saas-spend-auditor/SKILL.md) | Audits company card/bank feeds and AP vendor detail to expose zombie subscriptions, multi-card duplicates, overlapping tools, stealth price hikes, and annual-billing savings. | *"Audit our last 12 months of card spend and find SaaS waste."* |
| [**`ai-spend-auditor`**](./ai-spend-auditor/SKILL.md) | Reconciles what you pay across AI providers against true underlying compute cost — exposing subsidies, heavy markups, self-host breakevens, and Monday-morning cost actions. | *"Audit my AI spend and tell me where I'm overpaying."* |

### Creative, Brand & Media Production

| Skill | What It Does | Try Saying |
| :--- | :--- | :--- |
| [**`business-branding`**](./business-branding/) | Runs a hybrid brand intake, locks in a reusable brand DNA prefix, and generates cohesive logo concepts, social posts, display ads, and opt-in video promos via Pixio. | *"Build a brand kit for my new coffee roastery."* |
| [**`pixio-story`**](./pixio-story/) | End-to-end 6-stage story-to-video pipeline: shotlist, character bible, locked character anchors, image-to-video chaining, audio layering, and `ffmpeg` assembly. | *"Make a 60-second animated short from this premise."* |
| [**`pixio-song`**](./pixio-song/) | Programmatic full songs, instrumentals, AI-written lyrics, covers, extensions, and stem splits via Pixio — with verified model routing and audio gotchas baked in. | *"Generate an upbeat acoustic track with these lyrics."* |

---

## Composable Pipelines (How They Stack)

These skills aren't isolated tricks — they snap together into full operating loops:

- **Ship Without Regressions:**
  `project-operating-system` → `root-cause-debugger` → `pr-adversarial-reviewer` → `migration-safety-gate` → `app-hardening` → `release-readiness-gate` → `technical-debt-payoff`
- **Monthly Bookkeeping → CFO Brief:**
  `credit-card-qb-batch` → `qbo-feed-categorizer` → `month-end-close-auditor` → `owner-financial-brief` *(+ `saas-spend-auditor` & `ai-spend-auditor` to trim OpEx)*
- **Brand & Content Engine:**
  `business-branding` → `pixio-story` / `pixio-song`

---

## Quick Start (30 Seconds)

Clone the repo into your agent's skills directory (for example, `.agents/skills/` inside a project, or your global skills folder):

```bash
git clone https://github.com/RealDealCPA-VR/RealDealSkills.git <your-skills-dir>/realdeal
```

Or copy any single `<skill-name>/` folder into your skills path — every skill is self-contained.

### Works Anywhere `SKILL.md` Works

- **CLI & terminal coding agents** — auto-discovered on load or restart.
- **IDE & desktop agent workspaces** — project-local or machine-global.
- **Agent SDKs & custom harnesses** — point your skills directory at this repo for automatic progressive disclosure.
- **Self-hosted & local models** — pure Markdown + optional scripts; zero vendor-locked APIs.

---

## Why Skills Beat Prompt Libraries

- **Zero context bloat.** Only each skill's short `name` and `description` sit in context; full playbooks and reference docs load on demand.
- **Repeatable execution.** Encodes guardrails, checklists, verification gates, and failure-mode fixes so you get senior-level rigor every run — not just when you remember to prompt for it.
- **Portable & model-agnostic.** Switch models or agent runtimes without rewriting your workflows.
- **Version controlled.** Diff every refinement in Git and keep what moves the needle.

---

## Anatomy of a Skill

```text
skill-name/
├── SKILL.md          # Trigger description + core operating protocol
├── references/       # Deep-dive docs loaded only when needed
├── scripts/          # Deterministic helper scripts
└── examples/         # Worked before/after sessions
```

Every `SKILL.md` starts with YAML frontmatter and a tight operating body:

```markdown
---
name: skill-name
description: >-
  Describe what the skill does and exactly when to trigger (or not trigger) it.
---

# Skill Name

## Workflow
1. Gather inputs and establish a baseline.
2. Execute in small, verifiable steps.
3. Prove the result before declaring done.
```

---

## Design Principles

1. **One skill, one job.** If a skill tries to do two things, split it.
2. **Triggers over keywords.** `description` is the routing signal — state *when* to reach for it and when not to.
3. **Progressive disclosure.** Keep `SKILL.md` lean; push bulky tables, rubrics, and catalogs into `references/`.
4. **Opinionated beats generic.** Clear house standards and verification gates beat hedged advice every time.
5. **Retire ruthlessly.** If a skill stops earning its keep, delete it.

---

## Contributing

Fork freely, tune to your stack, or open a PR if you have a sharper workflow.

When submitting a skill:
- Place it in its own kebab-case folder (`<skill-name>/SKILL.md`).
- Write a sharp `description` with clear trigger boundaries.
- Keep it model- and runtime-agnostic (no hardcoded vendor tools or paths).
- Include at least one concrete example and note any external tools, APIs, or MCP servers required.

---

## License & Author

**MIT License** — use them, fork them, ship with them. Credit appreciated, never required.

Built and maintained by **The Real Deal** · X: [@realdealcpa](https://x.com/realdealcpa)

---

*Skills are the unit of agent capability. Treat them like production code: write them tight, test them in the field, version them, and retire them when they stop paying their way.*
