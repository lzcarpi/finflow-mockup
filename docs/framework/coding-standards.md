# FinFlow Coding Standards

> **Project:** FinFlow — Single-page financial dashboard mockup
> **Tech Stack:** HTML5 + CSS3 + Vanilla JS
> **Generated:** 2026-03-12

---

## HTML Standards

- Use semantic elements: `<header>`, `<main>`, `<section>`, `<article>`
- All interactive elements must be `<button>` (not `<div onclick>`)
- IDs for JS hooks; classes for CSS styling
- `lang="pt-BR"` on `<html>` (content is in Brazilian Portuguese)

## CSS Standards

| Rule | Value |
|------|-------|
| Variables | CSS custom properties on `:root` |
| Indentation | 2 spaces |
| Units | `px` for fixed; `%`/`fr` for layout |
| Colors | Via `var(--name)` tokens only — no raw hex in rules |
| Naming | kebab-case classes (`.card-title`, `.tx-row`) |

### Color Token Conventions

All colors defined as `--name` on `:root`. Status colors follow:

| Token | Meaning |
|-------|---------|
| `--green` | Positive / on-track |
| `--amber` | Warning / getting close |
| `--red` | Danger / over budget / negative balance |
| `--blue` | Informational |
| `--accent` | Brand primary (`#4f46e5`) |

## JavaScript Standards

| Rule | Value |
|------|-------|
| Style | Vanilla ES6+ (no frameworks) |
| Data | Hardcoded objects/arrays at top of `<script>` |
| DOM manipulation | `innerHTML` templating for list rendering |
| Event handling | `onclick` inline for simple tab switches |
| Animations | `requestAnimationFrame` + CSS `transition` |

### Data Format

All monetary values stored as integers (centavos not needed — values are whole reals):

```js
const spending = {
  mar: [{ name: 'Moradia', amount: 2800 }, ...],
  feb: [...],
  jan: [...],
};
```

### Rendering Pattern

```js
function renderSpending(month) {
  const data = spending[month];
  const max = Math.max(...data.map(d => d.amount));
  container.innerHTML = data.map(d => `
    <div class="row">
      <span>${d.name}</span>
      <div class="bar" style="width:${(d.amount/max)*100}%"></div>
      <span>${fmt(d.amount)}</span>
    </div>
  `).join('');
}
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Functions | camelCase | `renderSpending`, `switchMonth` |
| Data objects | camelCase | `spending`, `budgets` |
| DOM selectors | kebab-case IDs | `#spending-list`, `#budget-list` |
| CSS classes | kebab-case | `.card-title`, `.bar-fill` |

---

## Commit Conventions

Follow conventional commits:

```
feat: add month tab switching for spending chart
fix: correct budget bar color threshold (amber starts at 70%)
style: improve metric card spacing on mobile
```

---

## Anti-Patterns

- ❌ No external CDN links
- ❌ No `eval()` or `Function()` constructors
- ❌ No inline styles for theming (use CSS vars)
- ❌ No hardcoded hex colors outside `:root`
- ❌ No `var` — use `const`/`let` only
