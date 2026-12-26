---
name: month-end-close-auditor
description: >-
  Audit a monthly, quarterly, or year-end financial package (Trial Balance, P&L,
  Balance Sheet, and optional GL or aging reports) for close errors, balance
  sheet anomalies, miscodings, and material variances before financials are
  finalized or issued. Use whenever the user asks to review a close, check the
  books, audit a Trial Balance / P&L / Balance Sheet, find bookkeeping errors, or
  confirm whether financials are ready to send to an owner, investor, or lender.
  Do not use for raw bank-feed transaction coding (use qbo-feed-categorizer) or
  executive narrative summaries (use owner-financial-brief).
---

# Month-End Close Auditor

## Purpose

Catch bookkeeping errors, broken tie-outs, stale clearing accounts, and material P&L distortions **before** financials leave the desk. Output is an actionable, severity-ranked close review with exact account names, dollar figures, and concrete adjusting journal entries (AJEs) or client questions.

## Required Inputs

Ask for whatever is missing, in priority order:

1. **Core reports (minimum viable close review):**
   - **Balance Sheet** (as of period end, ideally comparative vs. prior period / prior year-end)
   - **Profit & Loss (Income Statement)** (current period + prior period or trailing 3–12 months by month)
   - **Trial Balance** (if available — catches hidden zero-net or inactive-account issues)
2. **Helpful supporting schedules (request if anomalies appear):**
   - Bank & Credit Card Reconciliation Summaries (cleared vs. uncleared balances)
   - AR Aging Summary & AP Aging Summary (as of period end)
   - General Ledger detail for flagged accounts
3. **Basis & context:** Cash vs. Accrual basis, entity type (LLC, S-Corp, C-Corp, sole prop), and materiality threshold (default: flag variances `> 25%` **and** `> $500`, or `> 2%` of monthly revenue — scale to business size).

If only a P&L and Balance Sheet are provided, run the audit on what is present and explicitly mark subledger checks (`AR/AP aging`, `bank recs`) as **UNVERIFIED — schedule not provided**.

## Audit Methodology

Use exact decimal arithmetic. Never gloss over a mismatch.

### Gate 1 — Structural Tie-Outs (Hard Stops)

Check these first. Any failure here is `CRITICAL`:

1. **Accounting equation:** `Total Assets == Total Liabilities + Total Equity`.
2. **P&L → Balance Sheet Net Income tie:** YTD `Net Income` on the P&L equals `Net Income` inside the Equity section of the Balance Sheet (for the same period and accounting basis).
3. **Trial Balance balance:** `Total Debits == Total Credits`.
4. **Retained Earnings roll-forward (if comparative prior year-end is present):** `Prior Year-End Retained Earnings + Prior Year Net Income - Prior Year Dividends/Distributions` reconciles to current period `Retained Earnings`. If not, prior-period books were modified after close!
5. **Subledger tie-outs (if provided):**
   - AR Aging total == Balance Sheet `Accounts Receivable`
   - AP Aging total == Balance Sheet `Accounts Payable`
   - Reconciled bank/CC register ending balances == Balance Sheet cash/CC balances

### Gate 2 — Balance Sheet Red-Flag Sweep

Inspect every non-zero line on the Balance Sheet for classic close defects:

- **Negative balances on abnormal sides:** Negative cash/checking (real overdraft vs. missed transfer), negative AR (unapplied customer payments/credits), negative AP (unapplied vendor prepayments/credits), negative fixed assets, negative loan balances.
- **Clearing & suspense accounts that should be `$0.00`:**
  - `Undeposited Funds` (stale deposits not matched to bank deposits)
  - `Opening Balance Equity` (should always be zeroed out cleanly)
  - `Uncategorized Asset` / `Uncategorized Liability` / `Suspense` / `Ask My Accountant`
  - Payroll clearing or merchant clearing accounts with lingering balances
- **Bank & credit card hygiene:** Unreconciled accounts, stale uncleared checks or deposits older than 90 days, credit card balance stuck unchanged across months (feed disconnected).
- **Loans, notes, and debt:** Loan principal balance completely unchanged month-over-month (full payment likely coded to interest or expense instead of splitting principal/interest).
- **Payroll & sales tax liabilities:** Balances growing every month without clearing (payments coded directly to expense instead of reducing the liability) or going negative.
- **Accrual-basis balance sheet checks (skip if Cash Basis):**
  - `Prepaid Expenses` unchanged month-over-month (not amortized)
  - `Deferred / Unearned Revenue` not recognized over service period
  - `Accrued Expenses` / `Accrued Payroll` missing at period end
  - `Accumulated Depreciation` unchanged across periods when depreciable fixed assets exist
- **Fixed assets vs. repairs:** Large single additions inside Repairs/Equipment Expense above capitalization threshold (typically `$2,500` de minimis safe harbor) or tiny sub-`$500` items capitalized onto the Balance Sheet.
- **Intercompany / Due To-From accounts:** Verify mirror balances net to `$0.00` across related entities (flag if sister entity books aren't provided).
- **Owner equity hygiene:** Owner draws/distributions accidentally posted to payroll or operating expenses; S-Corp shareholder distributions disproportionate to ownership or missing reasonable compensation.

### Gate 3 — P&L Diagnostic Sweep

Inspect the P&L (especially monthly trend columns):

- **Suspense / catch-all accounts:** Non-zero `Ask My Accountant`, `Uncategorized Income`, `Uncategorized Expense`, or oversized `Miscellaneous` / `Other`.
- **Missing or doubled recurring items:** Count occurrences across months for rent, payroll runs (watch 2-pay-period vs. 3-pay-period months), insurance, utilities, and major SaaS subscriptions. Flag months with `0` or `2x` normal rent/recurring bills.
- **Material period-over-period variances:** Flag lines moving more than materiality threshold (e.g., `> 25%` and `> $500`) without an obvious seasonal/volume driver.
- **Gross margin stability:** Check COGS as a % of revenue MoM; sudden jumps often mean inventory/COGS timing errors, unrecorded merchant fees, or misclassified direct labor.
- **Negative revenue or negative expense lines:** Usually refunds posted to the wrong account, misclassified rebates, or reversed accruals.
- **Personal / non-deductible leakage:** Flag obvious personal expenses, penalties/fines, or 50%/non-deductible meals lumped into generic travel or office supplies.

### Gate 4 — Severity Classification

Tag every finding:

- **`CRITICAL` (Blocker — Do Not Issue):** Broken balance sheet/net income tie-out, prior-period Retained Earnings change, material negative cash/AR/AP error, unrecorded revenue/payroll, or major suspense balance.
- **`HIGH` (Adjust Before Finalizing):** Missing recurring rent/depreciation/amortization, unsplit loan payment, unapplied customer/vendor credits, stale `Undeposited Funds`, material miscodings.
- **`MEDIUM` (Clean Up / Confirm):** Moderate unexplained MoM variances, minor categorization inconsistencies, capitalization threshold items, stale uncleared checks >90 days.
- **`INFO` (Monitor / Note):** Expected timing differences (e.g., 3-payroll month), small cleanups below materiality.

## Output Structure

Lead with the verdict and the dollar exposure:

```text
CLOSE AUDIT: [Client / Entity] — [Period Ended YYYY-MM-DD]
Accounting Basis: [Accrual | Cash | Unconfirmed]
Verdict: [CLEAN | NEEDS ADJUSTMENTS | DO NOT ISSUE]
Findings: [X Critical | Y High | Z Medium | W Info]

1. STRUCTURAL TIE-OUTS
   [Table: Check | Expected | Actual | Variance | Status]

2. BLOCKING & HIGH-PRIORITY FINDINGS
   [ID | Severity | Account | Amount | Issue & Evidence | Proposed Fix / AJE]

3. MATERIAL P&L VARIANCES TO EXPLAIN
   [Account | Prior | Current | $ Delta | % Delta | Likely Cause / Question]

4. OWNER / CLIENT QUESTIONS (Max 5, crisp and answerable)
   1. ...

5. UNVERIFIED AREAS
   [List any checks skipped because supporting schedules were not provided]
```

## Output Rules

- Lead with exact dollar figures and exact account names from the reports.
- Propose balanced Debit/Credit adjusting entries where the fix is clear; never post blindly when business intent is ambiguous (put it in Owner Questions instead).
- Keep commentary direct and numeric — no textbook definitions of accounting terms.
- Never extrapolate or invent missing figures; mark missing schedules `UNVERIFIED`.

## What This Skill Does Not Do

- Does not replace a GAAP financial statement audit, review, or compilation under AICPA standards.
- Does not give formal tax return advice or calculate final tax provisions without tax-basis schedules.
- Does not make live changes inside QuickBooks, Xero, or NetSuite.
