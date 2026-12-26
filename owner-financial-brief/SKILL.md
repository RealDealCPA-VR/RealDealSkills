---
name: owner-financial-brief
description: >-
  Turn monthly or quarterly P&L, Balance Sheet, and Cash Flow exports into a
  concise, 1-page executive financial brief written for a business owner.
  Answers profitability, cash flow vs. profit bridge, cash runway, top dollar
  drivers, and 3 concrete Monday-morning actions in plain English. Use whenever
  a founder, business owner, or advisor asks to summarize financials, explain
  the monthly numbers, write an owner/client financial update, or explain why
  profit and cash don't match. Do not use for technical bookkeeping close audits
  (use month-end-close-auditor) or raw bank-feed coding (use qbo-feed-categorizer).
---

# Owner Financial Brief

## Purpose

Translate financial statements into a **1-page, decision-grade owner memo** that answers five questions in under two minutes:

1. **Did we make money?** (Revenue, margins, and net profit vs. prior period)
2. **Where did the cash go?** (Exact bridge from Net Income to ending cash)
3. **How safe are we?** (Cash on hand, monthly fixed burn, runway, upcoming obligations)
4. **What moved the needle?** (Top 3 positive and negative dollar drivers)
5. **What do I do Monday morning?** (Max 3 concrete, quantified actions)

Zero accounting jargon. Lead with the numbers.

## Required Inputs

Request what is missing (minimum: P&L + Balance Sheet for the period):

1. **Profit & Loss:** Current period + comparative period (prior month, trailing 3–12 months, or same period last year).
2. **Balance Sheet:** Current period end + prior period end (required to build the cash bridge and working-capital check).
3. **Optional (strengthens the brief):** Statement of Cash Flows, budget/forecast, headcount, or known upcoming cash hits (quarterly taxes, annual renewals, debt maturities).
4. **Context:** Accounting basis (Cash vs. Accrual) and audience (solo owner, leadership team, or advisory client).

If only a P&L is provided, deliver the profitability and driver analysis, skip the cash bridge/runway math, and explicitly note: *"Cash bridge and runway omitted — Balance Sheet not provided."*

## Pre-Flight Data Integrity Check

Before summarizing, run a 30-second sanity check so you never present broken books as truth:

- Verify P&L `Net Income` matches Balance Sheet `Net Income` (for matching YTD period).
- Spot glaring unclosed items (`Ask My Accountant`, large `Undeposited Funds`, negative cash, obvious missing rent/payroll).
- **If books look materially unclosed:** Add a bold **Data Caveat** banner at the top of the brief listing the unclosed items and their dollar size, and suggest running `month-end-close-auditor` before making big decisions on the numbers.

## Analytical Core

Use exact arithmetic. Every percentage and dollar variance must tie back to the provided statements.

### 1. Profitability Snapshot
Compute for current period, prior period, and delta (`$` and `%` or `bps` for margins):
- Revenue
- Gross Profit & Gross Margin `%` (if COGS exists)
- Operating Expenses (`OpEx`)
- Net Income & Net Margin `%`
- Separate **one-time / non-operating items** from **recurring operating run rate** if a one-off event distorts the month.

### 2. The Profit-to-Cash Bridge (Most Valuable Section)
Owners constantly ask: *"The P&L says I made $40K — why is cash down $15K?"*

Reconcile `Net Income` to `Change in Cash` directly from Balance Sheet deltas (or Statement of Cash Flows):
- Start: `Net Income`
- `+ / -` Working capital changes (`Accounts Receivable`, `Inventory`, `Prepaids`, `Accounts Payable`, `Credit Cards`, `Deferred Revenue`)
- `+` Non-cash expenses (`Depreciation & Amortization`)
- `-` Debt principal repayments (not on the P&L!)
- `-` Capital expenditures / fixed asset purchases
- `-` Owner draws / distributions (or `+` owner contributions)
- `=` **Net Change in Cash** (`Prior Cash` → `Ending Cash`)

Name the top 2–3 items that explain the gap in plain English (e.g., *"AR grew $28K — you earned the revenue, you just haven't collected it yet"*).

### 3. Safety & Runway Metrics
- **Ending Cash:** exact balance across operating + savings accounts.
- **Monthly Operating Nut:** average monthly OpEx (or total cash outflow) over the trailing 3 months.
- **Cash Cushion / Runway:**
  - If cash-flow positive: express cash in **months of operating expenses covered** (e.g., `3.4 months of OpEx on hand`).
  - If burning cash: `Ending Cash / Average Monthly Net Burn` = exact months of runway.
- **Near-Term Cash Claims:** current AP, credit card balances due, payroll/sales tax liabilities, and short-term debt due. Show **Net Free Cash** = `Cash - Current Liabilities Due Soon` (where clear from the Balance Sheet).

### 4. Top Drivers (Ranked by Dollar Impact)
- **Top 3 Tailwinds / Wins:** exact line items and `$` impact.
- **Top 3 Headwinds / Leaks:** exact line items and `$` impact.
- Distinguish **volume/growth changes** from **margin/cost leaks**.

### 5. Monday-Morning Actions (Maximum 3)
Every action must be specific, owner-executable, and tied to a number from the report:
- Bad: *"Monitor expenses closely and focus on collections."*
- Good: *"Collect the $31,400 in AR >30 days (recovers 1.2 months of OpEx); pause the $2,800/mo overlapping software tools; confirm whether the $9,500 contractor spike was one-time or recurring."*

## Output Format (Target: 1 Page)

```text
FINANCIAL BRIEF: [Business Name] — [Period]
Basis: [Accrual | Cash] | Status: [Closed | Preliminary — see caveats]

BOTTOM LINE
[2 sentences max. Lead with Revenue, Net Profit, Margin %, and Cash change.]

1. SCORECARD
   | Metric | Current | Prior | Change |
   | Revenue | $X | $Y | +$Z (+A%) |
   | Gross Profit (Margin %) | $X (M%) | $Y (N%) | +/-bps |
   | Operating Expenses | $X | $Y | +$Z (+A%) |
   | Net Income (Margin %) | $X (M%) | $Y (N%) | +/-bps |
   | Ending Cash | $X | $Y | +$Z |

2. WHERE THE CASH WENT (Profit → Cash Bridge)
   Net Income: $X → Ending Cash Change: $Y (gap of $Z)
   - [Top driver 1 with $ impact and plain-English reason]
   - [Top driver 2 with $ impact and plain-English reason]
   - [Top driver 3 with $ impact and plain-English reason]

3. SAFETY CHECK
   Cash on hand: $X ([N] months of OpEx) | Near-term liabilities: $Y | Runway / buffer verdict.

4. WHAT MOVED THE NUMBERS
   Wins: [top 1–3 with exact $]
   Drags: [top 1–3 with exact $]

5. MONDAY MORNING ACTIONS (Max 3)
   1. [Action + exact $ at stake]
   2. [Action + exact $ at stake]
   3. [Action + exact $ at stake]
```

## Non-Negotiable Rules

- **Lead with the number.** Every section starts with dollars or percentages, never throat-clearing.
- **One page of core signal.** If an owner has to scroll three pages to find out if cash went up or down, the brief failed.
- **Plain English.** Say *"uncollected customer invoices"* instead of *"unfavorable AR working-capital movement."*
- **No fabricated forecasts or ratios.** Only report metrics derived directly from the statements, and state every assumption inline.
- **Never hide dirty books.** Flag unclosed accounts upfront so the owner knows what to trust.
