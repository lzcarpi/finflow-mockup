# Pilha Tecnológica — FinFlow

> Versão PT-BR para compatibilidade com AIOX devLoadAlwaysFilesFallback

## Stack Principal

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| HTML5 | — | Estrutura e semântica |
| CSS3 | — | Layout, tokens de design, animações |
| JavaScript | ES6+ (Vanilla) | Interatividade e renderização de dados |

## Entrega

- `index.html` — aplicação completa (HTML + CSS + JS em um único arquivo)
- Abre diretamente no browser, sem servidor

## Decisões Técnicas

| Decisão | Escolha | Motivo |
|---------|---------|--------|
| Frameworks | Nenhum | Escopo de mockup — sem necessidade de React/Vue |
| Build tools | Nenhum | Arquivo único, sem compilação |
| Dependências | Nenhuma | Zero CDN, zero npm — totalmente autocontido |
| CSS | Custom properties + CSS Grid | Tokens via `:root`; sem pré-processador |

→ Referência completa: `docs/framework/tech-stack.md`
