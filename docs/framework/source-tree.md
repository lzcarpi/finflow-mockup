# FinFlow Source Tree

> **Project:** FinFlow — Single-page financial dashboard mockup
> **Generated:** 2026-03-12

## Directory Structure

```
Teste Controle Financeiro mockup/
│
├── index.html                         # ← THE APPLICATION (HTML + CSS + JS)
│
├── FinFlow_Mockup_PRD.md              # Product requirements — source of truth
├── CLAUDE.md                          # Claude Code guidance
│
├── docs/                              # AIOX project documentation
│   ├── framework/
│   │   ├── tech-stack.md              # Technology decisions
│   │   ├── coding-standards.md        # Code conventions
│   │   └── source-tree.md             # THIS FILE
│   ├── prd/
│   │   └── overview.md                # PRD summary (sharded)
│   └── stories/
│       └── 1.1.finflow-dashboard.md   # Story: Build FinFlow dashboard
│
└── .aiox-core/                        # AIOX framework (do not modify)
    ├── core-config.yaml               # Project configuration
    └── ...
```

## File Placement Rules

| File type | Location |
|-----------|----------|
| The app | `index.html` (root) |
| Product docs | `docs/prd/` |
| Dev stories | `docs/stories/` |
| Framework docs | `docs/framework/` |
| AIOX framework | `.aiox-core/` (protected) |

## Key Files

| File | Owner | Notes |
|------|-------|-------|
| `index.html` | @dev | Single deliverable — all HTML, CSS, JS |
| `FinFlow_Mockup_PRD.md` | @pm | Source of truth for all requirements |
| `CLAUDE.md` | @aiox-master | Claude Code session context |
| `.aiox-core/core-config.yaml` | @devops | AIOX project config |

## Anti-Patterns

- ❌ No `src/`, `dist/`, `build/` directories — single-file project
- ❌ No `package.json` — zero dependencies
- ❌ Do not split `index.html` into separate CSS/JS files
