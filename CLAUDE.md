# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**FinFlow** is a single-page financial dashboard mockup for a Brazilian personal finance app. The entire project is a single `index.html` file — no build tools, no frameworks, no dependencies.

To run: open `index.html` directly in a browser. No server needed.

## Constraints

- **Single file** — all HTML, CSS, and JS in one `index.html`
- **No external dependencies** — no CDN links, no npm packages
- **Static data only** — all values hardcoded in JS (Brazilian Real, R$)
- **Vanilla JS** — no React, Vue, or any framework

## Layout Structure

```
[ Top Bar: App name | current date ]

[ Net Worth ]  [ Income ]  [ Expenses ]  [ Saved ]   ← 4 metric cards

[ Spending by Category (2/3) ]  [ Savings Opportunities ]
[   Month tabs: Mar/Feb/Jan   ]  [ Accounts               ]

[ Recent Transactions (1/2) ]  [ Budget This Month (1/2) ]
```

Responsive breakpoint: single column below 700px.

## Interactivity Rules

- **Month tabs** (Mar/Feb/Jan): swap spending category bar data and recalculate bar widths (widest bar = 100%)
- **Budget bars**: animate fill on load via CSS
- **Transaction rows**: subtle hover highlight
- Nothing else — no modals, no forms, no routing

## Budget Bar Color Logic

- Green: spent < 70% of limit
- Amber: 70–99%
- Red: ≥ 100%

## Hardcoded Data

**Metric cards**
- Net worth: R$84,320 · ↑ R$1,240
- Income: R$12,500
- Expenses: R$8,340 · ↑ 12% vs last month
- Saved: R$4,160 · 33% savings rate

**Spending by category**

| Category      | March   | February | January |
|---------------|---------|----------|---------|
| Housing       | R$2,800 | R$2,800  | R$2,800 |
| Food          | R$2,010 | R$1,740  | R$1,920 |
| Transport     | R$1,320 | R$980    | R$860   |
| Shopping      | R$1,060 | R$1,380  | R$720   |
| Subscriptions | R$620   | R$620    | R$575   |
| Health        | R$450   | R$200    | R$330   |
| Other         | R$180   | R$310    | R$95    |

**Savings opportunities** (colored dot: red/amber/blue)
1. 🔴 4 unused subscriptions — Netflix, Adobe CC, Duolingo Plus, iCloud · Save R$184/month
2. 🟡 Dining out spike — 24% of spend on restaurants · Save R$420/month
3. 🔵 Rideshare vs. transit — R$680 on Uber, transit avg R$90 · Save R$590/month

**Accounts**
- Itaú Checking · R$14,200
- Nubank Credit Card · -R$3,140 (show negative in red)
- XP Investimentos · R$73,260

**Recent Transactions**
- Pão de Açúcar · Groceries · Today · -R$187
- Uber · Transport · Yesterday · -R$34
- Salary deposit · Income · Mar 5 · +R$12,500
- Outback Jundiaí · Dining out · Mar 4 · -R$220
- Netflix · Subscriptions · Mar 3 · -R$44
- Droga Raia · Health · Mar 2 · -R$98

**Budgets** (spent / limit)
- Housing: R$2,800 / R$2,800 — 100% → red
- Food: R$2,010 / R$2,500 — 80% → amber
- Transport: R$1,320 / R$1,000 — 132% → red
- Shopping: R$1,060 / R$1,500 — 71% → amber
- Subscriptions: R$620 / R$600 — 103% → red
- Health: R$450 / R$800 — 56% → green

## Completion Checklist

- [ ] All 6 sections render correctly
- [ ] Month tabs switch spending data
- [ ] Budget bars show correct colors
- [ ] Works on mobile (single column)
- [ ] Opens in browser with no errors
