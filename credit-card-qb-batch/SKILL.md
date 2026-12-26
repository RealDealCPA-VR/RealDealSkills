---
name: credit-card-qb-batch
description: >-
  Extract transactions from bank or credit card statement PDFs, CSVs, or text
  exports, clean payee names, and prove penny-exact beginning-to-ending balance
  reconciliation before producing a QuickBooks-ready batch file. Use whenever
  the user uploads or pastes bank/credit card statements, asks to convert PDF
  statements into QuickBooks import format, reconcile statement totals, or build
  a batch upload before running qbo-feed-categorizer. Do not use for chart-of-accounts
  categorization alone when transactions are already clean and tied out (use
  qbo-feed-categorizer directly for that).
---

# Credit Card & Bank Statement Batch Reconciler

## Purpose

Turn raw bank or credit card statements (PDFs, CSVs, or pasted tables) into a verified, QuickBooks-ready transaction batch where every single statement period ties out to the penny.

Accuracy is non-negotiable. A batch file that is off by $0.01 is broken until the penny is found and explained.

## Scope

**In scope:**
- Extracting posted transactions from credit card and bank statements (single or multi-month packets).
- Normalizing dates, signed amounts, cleaned payees, and verbatim raw descriptions.
- Proving mathematical tie-out (`Beginning Balance` to `Ending Balance`) for every statement period and verifying continuity across consecutive statements.
- Producing an Excel or CSV batch file with `Account` populated as `Ask my accountant` so `qbo-feed-categorizer` can fill in accounts downstream.

**Out of scope:**
- Assigning Chart of Accounts categories (hand the verified output to `qbo-feed-categorizer`).
- Importing directly into QuickBooks Online.
- Guessing or fabricating balancing plug lines to force a tie-out.

## Required Inputs

Ask for anything missing before exporting:

1. **Statement source:** PDF(s), CSV(s), image scans, or pasted statement text.
2. **Account type:** Credit card (liability) vs. Checking/Savings (bank asset) — confirm if ambiguous from the header.
3. **Optional:** Client name, account label (e.g., `Chase Ink *4821`), and preferred output format (Excel workbook with proof tab, or QuickBooks 3-column / 4-column CSV).

## Sign Conventions (Verify Before Calculating)

Always confirm sign convention against the statement header and sample rows:

- **Credit Card Statement:**
  - `Beginning Balance` + `Purchases / Charges / Cash Advances` + `Interest & Fees` - `Payments & Credits` = `Ending Balance`
  - For QuickBooks batch export (signed single-column convention): purchases/fees are **negative** (outflows) or **positive** depending on target QBO CSV mode — state the chosen convention explicitly in the output header and keep it 100% consistent across every row. Default to standard bank-feed signed convention (charges/outflows negative, payments/refunds positive) so it feeds directly into `qbo-feed-categorizer`.
- **Bank (Checking / Savings) Statement:**
  - `Beginning Balance` + `Deposits & Credits` - `Withdrawals / Checks / Fees` = `Ending Balance`
  - Outflows negative, inflows positive.

## Workflow

### Step 1 — Extract Statement Summary Header

For every statement period, extract verbatim from the statement summary box:

- Account name / last 4 digits
- Statement period start date and end date
- `Beginning Balance`
- Statement-reported totals: `Total Charges / Withdrawals`, `Total Payments / Credits / Deposits`, `Interest`, `Fees`
- `Ending Balance`

Record every monetary figure using exact decimal / integer-cent arithmetic. Never use floating-point math.

### Step 2 — Extract Every Posted Transaction Line

Extract every posted transaction across all pages of the statement:

- **Date** (normalize to `YYYY-MM-DD`; watch year rollovers on December–January statements where line items show `MM/DD` without a year).
- **Raw Description** (keep verbatim for the `Memo` column, joining wrapped multi-line descriptions cleanly).
- **Amount** (exact two-decimal signed value).
- **Section / Type** (Purchase, Payment, Refund/Credit, Fee, Interest, Check #, Transfer).

**Watch-outs during extraction:**
- Do **not** include pending transactions in posted totals.
- Do **not** miss fees or interest charges listed in a separate summary block rather than the main transaction table.
- Watch for credits/refunds printed with trailing minus signs (`45.00-`), parentheses (`(45.00)`), or `CR` suffixes.
- Watch for foreign-currency lines where the foreign amount appears on line 2 and only the USD amount posts to the balance.
- Watch for duplicate page-header subtotals (`Subtotal carried forward`) — never ingest subtotals as transactions.

### Step 3 — Clean Payee Names

Produce a clean `Payee` column while preserving the original statement text in `Memo`:

- Strip processor prefixes: `TST*`, `SQ *`, `SP*`, `PAYPAL *`, `PYPL*`, `STRIPE:`, `AMZN MKTP US*`, `APL*`, `GOOGLE *`, `UBER *`, `LYFT *`, `WWW.`, `CKE*`, `IN *`.
- Strip trailing 2-letter state codes and the city words preceding them, phone numbers, store numbers (`#1234`, `STORE 5678`), and reference IDs.
- Title-case the cleaned payee while preserving acronyms (`USPS`, `UPS`, `IRS`, `AWS`, `IBM`, `HEB`).

### Step 4 — Run the Tie-Out Proof (Mandatory Gate)

For each statement period, compute:

```text
computed_ending = beginning_balance + total_increases - total_decreases
variance        = computed_ending - statement_ending
```

Also cross-check section subtotals against the statement summary box:
- Extracted charges total vs. statement summary charges total
- Extracted payments/credits total vs. statement summary payments/credits total
- Extracted fees & interest vs. statement summary fees & interest
- For multi-month packets: verify `period[n].beginning_balance == period[n-1].ending_balance` and confirm no missing months or duplicate overlapping dates.

**If `variance != $0.00`:**
1. **STOP.** Do not export an un-reconciled batch as clean.
2. Check if `abs(variance)` equals a single transaction amount (dropped or duplicated line) or `2 * amount` (sign flip on one row!).
3. Re-inspect page breaks, fees/interest sections, foreign transaction fees, and OCR digit swaps (`3`/`8`, `5`/`6`, `1`/`7`, `.`/`,`).
4. If the source document is truncated, illegible, or genuinely missing pages, stop and report the exact variance, the affected period, and the suspected page/section so the user can supply a clean scan. **Never insert a plug transaction to force `$0.00`.**

### Step 5 — Generate the Deliverable

Output an Excel workbook (preferred) or CSV named:

`qb_batch_<client-slug>_<account-slug>_<YYYY-MM_to_YYYY-MM>.xlsx`

**Workbook sheets:**
1. **`QB Batch`** — Columns: `Date`, `Payee`, `Description`, `Amount`, `Account` (set to `Ask my accountant`), `Memo` (verbatim raw text), `Statement Period`, `Section`.
2. **`Reconciliation Proof`** — One row per statement period showing: `Period`, `Beginning Balance`, `Charges / Outflows`, `Payments / Inflows`, `Fees & Interest`, `Computed Ending`, `Statement Ending`, `Variance`, `Row Count`, `Status` (`TIED` or `VARIANCE`).
3. **`Exceptions` (only if needed)** — Any illegible scans, missing pages, or period gaps that prevented a `$0.00` tie-out.

If the user requested a raw QuickBooks CSV instead of Excel, also export a clean 3-column (`Date`, `Description`, `Amount`) or 4-column (`Date`, `Description`, `Credit`, `Debit`) CSV matching QBO import format.

### Step 6 — Summary & Next Step

Lead the chat summary with the tie-out verdict:
- Statement periods covered and total transaction count
- Compact reconciliation proof table (showing `$0.00` variance per period)
- Any period gaps, unusual fees, or duplicate-looking charges spotted
- Offer to run `qbo-feed-categorizer` next if the user provides the client's Chart of Accounts.

## Non-Negotiable Rules

- **Penny-exact or flag it.** Never declare a batch reconciled if `variance != $0.00`.
- **Never invent plug entries** to hide a variance.
- **Exact decimal math only** — never rely on float summation.
- **Preserve raw statement text** verbatim in `Memo`.
- **Verify year rollovers** on every Dec/Jan statement boundary.
