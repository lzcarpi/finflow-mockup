# Padrões de Código — FinFlow

> Versão PT-BR para compatibilidade com AIOX devLoadAlwaysFilesFallback

## HTML

- Elementos semânticos: `<header>`, `<main>`, `<section>`
- Botões interativos sempre com `<button>` (não `<div onclick>`)
- `lang="pt-BR"` no `<html>`

## CSS

- Cores apenas via `var(--token)` — nunca hex direto nas regras
- Classes em kebab-case: `.card-title`, `.tx-row`
- Layout via CSS Grid; breakpoint responsivo: 700px

## JavaScript

- Vanilla ES6+, sem frameworks
- Dados hardcoded no topo do `<script>`
- `const`/`let` apenas — sem `var`
- Renderização via `innerHTML` template strings

→ Referência completa: `docs/framework/coding-standards.md`
