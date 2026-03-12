# FinFlow — Mockup PRD

**What we're building:** A single-page financial dashboard. Static data, no backend, no auth. Just the UI working end-to-end in one HTML file.

---

## The 6 Sections to Build

### 1. Top Bar
- App name left, current month/date right
- No nav, no menu — keep it flat

### 2. Metric Cards (4 cards, top row)
- Net worth
- Income (current month)
- Expenses (current month)
- Saved + savings rate %
- Each card shows a label, a value, and a small trend line (up/down + delta)

### 3. Spending by Category (left column, main area)
- Month tabs: Mar / Feb / Jan — clicking switches the data
- Horizontal bar per category: name | bar | amount
- Bar width = proportional to highest category (that one = 100%)
- Total spent at the bottom
- Categories: Housing, Food, Transport, Shopping, Subscriptions, Health, Other

### 4. Right Column (stacked, 2 cards)

**Savings Opportunities**
- 3 hardcoded items
- Each has: colored dot (red/amber/blue by urgency) + title + description + "Save R$X/month"

**Accounts**
- 3 accounts: Checking, Credit Card, Investment
- Icon + name + type + balance
- Credit card balance shows negative in red

### 5. Bottom Row (2 cards side by side)

**Recent Transactions**
- 6 transactions
- Each: icon + merchant name + category & date + amount (green if income, red if expense)

**Budget This Month**
- 6 categories
- Each: category name | spent / limit | progress bar
- Bar color: green (< 70%), amber (70–99%), red (≥ 100%)
- Legend at the bottom: On track / Getting close / Over budget

---

## Interactivity (keep it minimal)

| Interaction | Behavior |
|-------------|----------|
| Month tabs (Mar/Feb/Jan) | Swap spending category data and update bars |
| Budget bars | Animate fill on load |
| Hover on transaction row | Subtle background highlight |

No modals, no forms, no routing. Everything visible at once.

---

## Data (hardcode these values)

**Metric cards**
- Net worth: R$84,320 · ↑ R$1,240
- Income: R$12,500
- Expenses: R$8,340 · ↑ 12% vs last month
- Saved: R$4,160 · 33% savings rate

**Spending — March**
Housing R$2,800 · Food R$2,010 · Transport R$1,320 · Shopping R$1,060 · Subscriptions R$620 · Health R$450 · Other R$180

**Spending — February**
Housing R$2,800 · Food R$1,740 · Transport R$980 · Shopping R$1,380 · Subscriptions R$620 · Health R$200 · Other R$310

**Spending — January**
Housing R$2,800 · Food R$1,920 · Transport R$860 · Shopping R$720 · Subscriptions R$575 · Health R$330 · Other R$95

**Savings opportunities**
1. (red) 4 unused subscriptions — Netflix, Adobe CC, Duolingo Plus, iCloud · Save R$184/month
2. (amber) Dining out spike — 24% of spend on restaurants · Save R$420/month
3. (blue) Rideshare vs. transit — R$680 on Uber, transit avg R$90 · Save R$590/month

**Accounts**
- Itaú Checking · R$14,200
- Nubank Credit Card · -R$3,140
- XP Investimentos · R$73,260

**Transactions**
- Pão de Açúcar · Groceries · Today · -R$187
- Uber · Transport · Yesterday · -R$34
- Salary deposit · Income · Mar 5 · +R$12,500
- Outback Jundiaí · Dining out · Mar 4 · -R$220
- Netflix · Subscriptions · Mar 3 · -R$44
- Droga Raia · Health · Mar 2 · -R$98

**Budgets**
- Housing: R$2,800 / R$2,800 (100% — red)
- Food: R$2,010 / R$2,500 (80% — amber)
- Transport: R$1,320 / R$1,000 (132% — red)
- Shopping: R$1,060 / R$1,500 (71% — green)
- Subscriptions: R$620 / R$600 (103% — red)
- Health: R$450 / R$800 (56% — green)

---

## Layout

```
[ Net Worth ]  [ Income ]  [ Expenses ]  [ Saved ]

[ Spending by Category (2/3 width) ]  [ Savings Opps    ]
[   - month tabs                    ]  [ Accounts        ]

[ Recent Transactions (1/2) ]  [ Budget This Month (1/2) ]
```

Responsive: stack everything to single column below 700px.

---

## Tech

- Single `.html` file
- Plain HTML + CSS + vanilla JS
- No frameworks, no build step, no dependencies
- Open in browser and it works

---

## Done When

- [ ] All 6 sections render correctly
- [ ] Month tabs switch spending data
- [ ] Budget bars show correct colors
- [ ] Works on mobile (single column)
- [ ] Opens in browser with no errors
