# FinFlow — Frontend Architecture

> **Agent:** @architect
> **Date:** 2026-03-12
> **Project type:** UI Prototype / Static Site

---

## Architecture Decision: Single-File SPA

**Decision:** Entire application in one `index.html` file.

**Rationale:** The scope is a mockup with static data, no auth, no backend. A build pipeline would add zero value and significant friction. One file = one deliverable, opens in any browser, zero ops.

**Trade-offs accepted:**
- No code splitting (irrelevant at this scale)
- No hot reload during development (save + refresh is fast enough)
- No TypeScript (pure JS is sufficient for ~100 lines of logic)

---

## Component Structure (Logical)

Even without a framework, the UI is structured as discrete sections:

```
index.html
├── <style>                       CSS layer
│   ├── :root                     Design tokens (colors, spacing)
│   ├── Layout (.page, grids)     CSS Grid structure
│   ├── Component styles          One block per section
│   └── Responsive (@media)       700px breakpoint
│
├── <body>                        HTML layer
│   ├── .topbar                   App name + current month
│   ├── .metrics-row              4 × .metric-card
│   ├── .main-row                 CSS Grid: 2fr + 1fr
│   │   ├── Spending by Category  .card + .month-tabs + #spending-list
│   │   └── .right-col
│   │       ├── Savings Opps      .card + 3 × .opportunity-item
│   │       └── Accounts          .card + 3 × .account-item
│   └── .bottom-row               CSS Grid: 1fr + 1fr
│       ├── Transactions          .card + 6 × .tx-row
│       └── Budget                .card + #budget-list + .budget-legend
│
└── <script>                      JS layer
    ├── Data constants            spending{}, budgets[]
    ├── renderSpending(month)     Builds bar chart HTML
    ├── switchMonth(month)        Tab handler + re-render
    ├── budgetColor(pct)          Color logic
    ├── renderBudgets()           Builds budget bars
    └── Init                     renderSpending('mar') + renderBudgets()
```

---

## Data Architecture

All state is static — no fetch, no localStorage, no reactive store.

```js
// Single source of truth
const spending = {
  mar: [{ name, amount }, ...],  // 7 categories
  feb: [...],
  jan: [...],
};

const budgets = [
  { name, spent, limit },        // 6 categories
];
```

**Rendering pattern:** `innerHTML` template strings. No virtual DOM needed for 6–7 items per list.

---

## Styling Architecture

CSS custom properties on `:root` act as the design token layer:

| Token group | Tokens |
|-------------|--------|
| Colors | `--text`, `--muted`, `--bg`, `--card`, `--border` |
| Status | `--green`, `--amber`, `--red`, `--blue` |
| Brand | `--accent` (#4f46e5), `--accent-light` |

Layout via CSS Grid (no flexbox hacks, no float):
- Metrics: `repeat(4, 1fr)` → `repeat(2, 1fr)` at 700px → `1fr` at 380px
- Main: `2fr 1fr` → `1fr` at 700px
- Bottom: `1fr 1fr` → `1fr` at 700px

---

## Interaction Architecture

| Interaction | Mechanism |
|-------------|-----------|
| Month tab switch | `onclick` → `switchMonth(month)` → `innerHTML` re-render |
| Budget bar animation | CSS `transition: width 0.6s` + `requestAnimationFrame` to set `data-width` |
| Transaction hover | Pure CSS `:hover` on `.tx-row` |

No event delegation, no custom event bus — direct inline handlers are sufficient at this scale.

---

## Scalability Notes

If this mockup were to evolve into a real product:

| Concern | Current | Production path |
|---------|---------|-----------------|
| Framework | None (vanilla) | React or Svelte |
| Data | Hardcoded JS | API calls + loading states |
| State | None | Zustand / signals |
| Styling | Inline CSS | CSS Modules or Tailwind |
| Build | None | Vite |
| Testing | Manual | Playwright e2e + Vitest |

**No premature architecture changes are needed for the mockup phase.**

---

## File Ownership

| File | Owner |
|------|-------|
| `index.html` | @dev |
| `docs/architecture/` | @architect |
| `docs/framework/` | @aiox-master |
| `.github/workflows/` | @devops |
