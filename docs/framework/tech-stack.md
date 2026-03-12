# FinFlow Tech Stack

> **Project:** FinFlow — Single-page financial dashboard mockup
> **Mode:** Greenfield
> **Generated:** 2026-03-12

## Overview

FinFlow is a zero-dependency, single-file web UI. No runtime, no build step, no package manager.

---

## Core Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| HTML5 | — | Structure and semantics |
| CSS3 | — | Layout, theming, animation |
| JavaScript | ES6+ (Vanilla) | Interactivity and data rendering |

## Delivery

| Artifact | Description |
|----------|-------------|
| `index.html` | Complete application — HTML + CSS + JS in one file |

Open in any modern browser. No server required.

---

## Design Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Frameworks | None | Mockup scope — no need for React/Vue overhead |
| Build tools | None | Single file, no compilation needed |
| Dependencies | None | Zero CDN, zero npm — fully self-contained |
| CSS approach | Custom properties + utility classes | Theming via `:root` vars; no preprocessor |
| JS approach | Vanilla DOM + inline data | All data hardcoded; no fetch/state management |

---

## Browser Support

| Browser | Support |
|---------|---------|
| Chrome 90+ | ✅ |
| Firefox 88+ | ✅ |
| Safari 14+ | ✅ |
| Edge 90+ | ✅ |

Uses: CSS Grid, CSS custom properties, `requestAnimationFrame`, `classList` — all baseline modern.

---

## Configuration Files

| File | Purpose |
|------|---------|
| `.aiox-core/core-config.yaml` | AIOX configuration |
| `CLAUDE.md` | Claude Code guidance |
| `FinFlow_Mockup_PRD.md` | Product requirements (source of truth) |
