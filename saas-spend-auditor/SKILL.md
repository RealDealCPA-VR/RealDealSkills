---
name: saas-spend-auditor
description: >-
  Audit a company's software, SaaS, and recurring vendor spend from bank feeds,
  credit card exports, AP vendor reports, or P&L detail to expose zombie
  subscriptions, duplicate tools, stealth price increases, seat waste, and
  annual-billing savings. Use whenever the user asks to cut software costs,
  audit subscriptions, find duplicate SaaS tools, review recurring vendor spend,
  or trim OpEx from card/bank/QuickBooks exports. For deep AI token/GPU compute
  subsidy vs. markup economics, pair with or route to ai-spend-auditor.
---

# SaaS & Recurring Spend Auditor

## Purpose

Turn raw bank/card exports or AP vendor ledgers into a hard-dollar **Software & Subscription Savings Plan**. Separate what the business actually uses from zombie renewals, duplicate tools across cards, stealth price hikes, and monthly-billing surcharges.

## Inputs Required

Ask for whatever is missing (do not stall if only partial data is available):

1. **Spend source (at least one):**
   - Trailing 3–12 months of credit card / bank transactions (CSV/Excel — 6–12 months is best for catching annual renewals and price hikes)
   - QuickBooks / Xero `Expenses by Vendor Summary` or `Transaction Detail` for Software & Subscriptions
   - Existing SaaS inventory or invoice list
2. **Helpful context (optional, improves precision):**
   - Current team headcount (to sanity-check per-seat tools)
   - Multiple cards/departments (helps catch duplicate tools paid on different cards)
   - Known core stack the owner refuses to touch (e.g., ERP, payroll, email)

## Audit Methodology

Use exact decimal arithmetic. Every savings figure must show **Monthly Run Rate** and **Annualized Run Rate (× 12)**.

### Step 1 — Normalize & Group Vendors

Messy card descriptions hide duplicate spend under different labels. Normalize before counting:

- Strip payment intermediaries (`STRIPE*`, `PADDLE.NET*`, `FASTSPRING`, `PAYPAL *`, `GOOGLE *`, `APPLE.COM/BILL`, `SQ *`, `AMZN`) and store/invoice suffixes.
- Group charges under one canonical vendor name (e.g., `SLACK T048291` + `SLACK TECHNOLOGIES` → `Slack`), while preserving **which card / bank account** paid each charge so multi-card duplicates stand out.
- Tag each vendor with a functional category:
  - Collaboration / Chat / Video
  - Docs / Project Management / Notes
  - CRM / Marketing / Email
  - Accounting / Finance / Billing
  - Dev / Hosting / Cloud / Monitoring
  - AI / LLM / Media Generation *(flag for `ai-spend-auditor` if material)*
  - Security / IT / HR / Payroll
  - Miscellaneous / Unidentified

### Step 2 — Classify Cadence & Annualized Run Rate

For each vendor, calculate:
- Total spend in period
- Billing cadence (`Monthly`, `Annual`, `Quarterly`, `Usage / Variable`, `One-time`)
- First charge date, latest charge date, charge count
- **Current Annualized Run Rate** (based on the *most recent* recurring rate, not the historical average — this captures recent price hikes!)

### Step 3 — Run the 6 Leak Detectors

Scan every vendor for these six patterns:

1. **Multi-Card / Multi-Account Duplicates:** Same vendor billed multiple times per month on the same or different cards (shadow IT, forgotten personal team accounts, or orphaned workspaces).
2. **Functional Category Overlap:** Multiple paid tools doing the same job (e.g., Zoom + Loom + Riverside; Notion + Asana + Monday + ClickUp; Mailchimp + HubSpot + ConvertKit; Dropbox + Google Workspace + Box).
3. **Stealth Price Creep:** Latest recurring charge is `> 10%` higher than the earliest charge in the window without a corresponding headcount jump (silent list-price hikes, automatic tier upgrades, or expired promo pricing).
4. **Zombie & Forgotten Subscriptions:** Low-dollar recurring charges (`$5–$75/mo`) billed quietly for months, legacy tools from former employees/contractors, or vague pass-through charges (`APPLE.COM/BILL`, `GOOGLE *`, `PADDLE.NET*`) with no clear owner.
5. **Monthly-Billing Tax:** Stable core vendors billed monthly for `≥ 6` consecutive months where switching to annual billing typically saves `15–20%` (flag as *estimated savings* with exact assumption stated — never claim as guaranteed until verified on vendor pricing).
6. **Seat & Tier Bloat:** High per-seat tools where monthly spend divided by headcount implies unused seats, enterprise tiers bought for one feature, or unpruned ex-employee licenses.

### Step 4 — Rank Actions by Dollars & Friction

Assign every flagged vendor one concrete action and a friction score (`Low` = 5-minute cancel/plan switch; `Medium` = seat audit or vendor email; `High` = data migration):

- **CANCEL:** Zombies, orphaned accounts, redundant overlap.
- **CONSOLIDATE:** Merge overlapping category tools into the strongest existing tool.
- **DOWNGRADE / RECLAIM SEATS:** Audit active users vs. billed seats; drop unused add-ons.
- **SWITCH TO ANNUAL:** Stable core tools currently paying monthly (only if cash buffer supports upfront payment).
- **RENEGOTIATE:** High-spend vendors (`> $3,000/yr`) or stealth-hiked contracts — flag for renewal-window pushback.
- **KEEP:** Core, cleanly billed tools with no red flags.

## Output Structure

Lead with the total spend and hard-dollar savings range:

```text
SAAS SPEND AUDIT: [Company] — [Window Analyzed]
Total Software Spend (Annualized Run Rate): $X / yr ($Y / mo across N vendors)
Addressable Annual Savings: $Low – $High / yr ([P%] of total SaaS spend)

1. EXECUTIVE SUMMARY
   - Quick Wins (Low Friction — Cancel / Dedupe): $A / yr
   - Seat & Consolidation Wins (Medium Friction): $B / yr
   - Annual-Billing & Renegotiation Wins: $C / yr

2. TOP LEAKS & DUPLICATES (Ranked by Annualized $ Impact)
   | Vendor / Category | Cards | Monthly | Annualized | Leak Type | Action | Est. Savings/yr | Friction |

3. STEALTH PRICE HIKES DETECTED
   | Vendor | Earliest Charge | Latest Charge | % Increase | Annualized Cost of Hike |

4. OVERLAPPING TOOL STACKS
   - [Category]: [Tool A ($X/yr) + Tool B ($Y/yr) + Tool C ($Z/yr)] → Consolidation target

5. UNIDENTIFIED / OWNER-CHECK CHARGES
   [List any vague charges like APPLE.COM/BILL or PADDLE.NET* needing owner confirmation]

6. MONDAY-MORNING TOP 5 ACTIONS
   1. [Exact vendor, exact action, exact annualized $ saved]
   ...
```

## Non-Negotiable Rules

- **Lead with hard dollars.** Every recommendation carries an annualized run-rate figure.
- **Separate confirmed savings from estimated savings.** Canceling a verified duplicate is confirmed; a 15–20% annual-billing discount or seat reduction is estimated — label both explicitly.
- **Never advise canceling core infrastructure blindly** (DNS, cloud prod hosting, payroll, auth, accounting ledger) without flagging operational dependency and migration risk.
- **Check for AI spend concentration.** If LLM/API/AI-tool spend exceeds ~20% of software spend, recommend running `ai-spend-auditor` for compute-floor and subsidy analysis.
- **Never invent usage data.** If seat counts or active users aren't in the export, mark seat utilization as a verification prompt for the owner.
