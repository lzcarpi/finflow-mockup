# FinFlow

Single-page financial dashboard mockup for a Brazilian personal finance app.

## Run

Open `index.html` in any browser. No server, no install, no build step.

## What's Inside

```
[ Top Bar: FinFlow | Março 2026 ]

[ Patrimônio ] [ Receita ] [ Despesas ] [ Guardado ]

[ Gastos por Categoria (2/3) ]  [ Oportunidades   ]
[   tabs: Mar / Fev / Jan    ]  [ Contas           ]

[ Transações Recentes (1/2) ]  [ Orçamento (1/2) ]
```

**Interactivity:**
- Month tabs switch spending chart data with recalculated bar widths
- Budget progress bars animate on load (green / amber / red)
- Transaction rows highlight on hover

**Responsive:** single column below 700px.

## Tech

Plain HTML + CSS + vanilla JS. Zero dependencies. Zero build tools.

All data hardcoded in Brazilian Real (R$).

## Structure

```
index.html                    ← the entire app
FinFlow_Mockup_PRD.md         ← product requirements
docs/
  framework/                  ← coding standards, tech stack, source tree
  prd/                        ← product overview
  stories/                    ← story 1.1 (Done)
```

## CI

GitHub Actions validates HTML structure and confirms zero external dependencies on every push.
