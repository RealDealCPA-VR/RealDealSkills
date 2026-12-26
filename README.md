# Real Deal Skills

**Production-grade, model-agnostic agent skills built by operators, for operators.**

![License](https://img.shields.io/badge/license-MIT-blue)
![Model Agnostic](https://img.shields.io/badge/models-agnostic-orange)
![Skills](https://img.shields.io/badge/skills-8_in_production-brightgreen)
![Status](https://img.shields.io/badge/status-battle--tested-success)

Most skill libraries are built to show what's possible. This one is built to ship real work.

Every skill in this repo earned its spot in production by saving hours, catching expensive mistakes, or turning a sloppy multi-turn prompt into a repeatable, verifiable workflow. No toy demos. No vendor lock-in. When a skill stops paying its way, it gets retired.

---

## The Skill Catalog

Drop any skill into your agent's skills directory and trigger it naturally in plain English.

### Engineering & Codebase Operations

| Skill | What It Does | Try Saying |
| :--- | :--- | :--- |
| [**`technical-debt-payoff`**](./technical-debt-payoff/SKILL.md) | 7-phase technical debt sweep: baseline metrics, debt ledger, reversible batch refactors, regression verification, and fresh-eyes adversarial review. | *"Run a technical debt sweep on `src/billing`."* |
| [**`project-operating-system`**](./project-operating-system.md) | Multi-session continuity engine. Maintains 7 control files (`HANDOFF`, `Todo`, `ARCHITECTURE`, `DECISIONS`, `REQUIREMENTS`, checklists) and runs `PICKUP → WORK → VERIFY → HANDOFF` automatically so agents stop drifting across sessions. | *"Set up project OS and pick up the next task."* |
| [**`App Hardening`**](./App%20Hardening) | Evidence-driven hardening across 6 pillars — Security, Correctness, Reliability, Performance, Robustness, and LLM/MCP safety — backed by tests, scans, benchmarks, and independent verification. | *"Harden this app and produce a scorecard."* |

### Finance, Accounting & AI Economics

| Skill | What It Does | Try Saying |
| :--- | :--- | :--- |
| [**`AI Spend Auditor`**](./Ai%20Spend%20Auditor) | Reconciles what you pay across AI providers against the true underlying compute cost — exposing subsidies, heavy markups, self-host breakevens, and Monday-morning actions. | *"Audit my AI spend and tell me where I'm overpaying."* |
| [**`QBO Bank Feed Categorizer`**](./QBO-FEED) | Maps a QuickBooks Online "For Review" bank feed against a client's Chart of Accounts into a color-coded Excel workbook with confidence tiers, sign sanity checks, and suggested bank rules. | *"Categorize this QBO bank feed using the attached COA."* |

### Creative, Brand & Media Production

| Skill | What It Does | Try Saying |
| :--- | :--- | :--- |
| [**`business-branding`**](./business-branding/) | Runs a hybrid brand intake, locks in a reusable brand DNA prefix, and generates cohesive logo concepts, social posts, display ads, and opt-in video promos via Pixio. | *"Build a brand kit for my new coffee roastery."* |
| [**`pixio-story`**](./pixio-story/) | End-to-end 6-stage story-to-video pipeline: shotlist, character bible, locked character anchors, image-to-video chaining, audio layering, and `ffmpeg` assembly. | *"Make a 60-second animated short from this premise."* |
| [**`pixio-song`**](./pixio-song/) | Programmatic full songs, instrumentals, AI-written lyrics, covers, extensions, and stem splits via Pixio — with verified model routing and audio gotchas baked in. | *"Generate an upbeat acoustic track with these lyrics."* |

---

## Quick Start (30 Seconds)

Clone the repository into your agent's skills directory (for example, `.agents/skills/` inside a project, or your global skills folder):

```bash
git clone https://github.com/RealDealCPA-VR/RealDealSkills.git <your-skills-dir>/realdeal
```

Or grab a single skill folder and drop it into your skills path — every skill is self-contained.

### Works Anywhere `SKILL.md` Works

- **CLI & terminal coding agents** — auto-discovered on load or restart.
- **IDE & desktop agent workspaces** — project-local or machine-global.
- **Agent SDKs & custom harnesses** — point your skills directory at this repo for automatic progressive disclosure.
- **Self-hosted & local models** — pure Markdown + optional scripts; zero vendor-locked APIs.

---

## Why Skills Beat Prompt Libraries

- **Zero context bloat.** Only each skill's short `name` and `description` sit in context; full playbooks and reference docs load on demand.
- **Repeatable execution.** Encodes guardrails, checklists, verification gates, and failure-mode fixes so you get senior-level rigor every run — not just when you remember to prompt for it.
- **Composable.** Stack them together: run `project-operating-system` across sprints, `App Hardening` before launch, and `technical-debt-payoff` between milestones.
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
