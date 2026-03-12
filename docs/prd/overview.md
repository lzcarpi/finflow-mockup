# FinFlow PRD — Overview

> **Source of truth:** `FinFlow_Mockup_PRD.md` at project root
> **Status:** Complete — dashboard built at `index.html`

## What We Built

A single-page financial dashboard mockup for a Brazilian personal finance app.

- Single `.html` file — no backend, no auth, no dependencies
- Static data in Brazilian Real (R$)
- Vanilla HTML + CSS + JS

## The 6 Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | Top Bar | App name left, current month/date right |
| 2 | Metric Cards | Net worth, Income, Expenses, Saved (4 cards) |
| 3 | Spending by Category | Month tabs Mar/Feb/Jan, horizontal bars |
| 4 | Right Column | Savings Opportunities + Accounts |
| 5 | Recent Transactions | 6 transactions with icons and amounts |
| 6 | Budget This Month | 6 categories with progress bars + legend |

## Key Data

- Net worth: R$84.320 · ↑ R$1.240
- Income: R$12.500 · Expenses: R$8.340 · Saved: R$4.160 (33%)
- 3 months of spending data (March / February / January)
- 3 accounts: Itaú Checking, Nubank Credit Card (negative), XP Investimentos

## Interactivity

| Feature | Implementation |
|---------|---------------|
| Month tabs | Switch spending bar data + recalculate widths |
| Budget bars | Animate fill on load via CSS transition |
| Transaction rows | Hover background highlight |

## Completion Status

- [x] All 6 sections render correctly
- [x] Month tabs switch spending data
- [x] Budget bars show correct colors
- [x] Works on mobile (single column below 700px)
- [x] Opens in browser with no errors
