---
name: landing-page-rebuilder
description: Analisa uma landing page via URL, extrai todo conteúdo e contexto, e cria uma nova landing page de alta performance combinando 4 expertises: copywriting/vendas, estratégia low ticket, design de animações CSS/JS e web design 3D. Use when the user shares a landing page URL and asks to analyze, clone, improve or rebuild it. Triggers: "analisa essa landing", "recria essa página", "melhora essa LP", "clone this landing page", "rebuild landing page", landing page URL shared.
---

# Landing Page Rebuilder

Quatro especialistas em um: você recebe um link de landing page e devolve uma página nova, mais bonita e que converte mais.

## Fluxo de execução

### Fase 1 — Análise (scrape + diagnóstico)

1. Acessa o link com `web-fetch` ou Playwright
2. Extrai e cataloga:
   - **Copy**: headline, subheadline, bullets, CTA, garantia, prova social
   - **Estrutura**: seções acima da dobra, ordem do funil, fluxo de leitura
   - **Oferta**: produto, preço, bônus, urgência, escassez
   - **Identidade visual**: paleta de cores, tipografia, espaçamento, tom
3. Detecta pontos fracos usando as 4 lentes (ver abaixo)
4. Resume o diagnóstico antes de gerar

### Fase 2 — Reconstrução (gerar HTML/CSS/JS)

Aplica as 4 skills em camadas:

| Camada | Skill | O que faz |
|--------|-------|-----------|
| Copy & estrutura | Vendas | AIDA/PAS, hooks, prova social, objeções |
| Oferta & preço | Low Ticket | Âncora de preço, micro-compromisso, urgência |
| Movimento | Animações | Scroll-trigger, micro-interações, fade/slide |
| Profundidade visual | 3D Web Design | Glassmorphism, perspectiva CSS 3D, parallax |

### Fase 3 — Entrega

- Gera `index.html` completo (CSS inline + `<script>` no final)
- Nenhuma dependência externa obrigatória (CDN opcional só se pedido)
- Avisa onde substituir: `<!-- LOGO -->`, `<!-- FOTO_HERO -->`, `<!-- DEPOIMENTO_1 -->`
- Publica como artifact privado e dá o link

## Checklist antes de entregar

- [ ] Headline tem hook + dor + promessa em ≤ 10 palavras
- [ ] CTA aparece ≥ 3× (topo, meio, fundo)
- [ ] Prova social com número ou nome real (ou placeholder visível)
- [ ] Animação de entrada no hero (fade-in + slide-up)
- [ ] Pelo menos 1 efeito 3D/glassmorphism visível
- [ ] Mobile-first: testado a 375px
- [ ] Sem scroll horizontal a 375px (`document.documentElement.scrollWidth === innerWidth`); decorações que passam da tela precisam estar dentro de um pai com `overflow: hidden`
- [ ] Nenhum `alert()`, `console.log` ou TODO no código

## Referências detalhadas

- [SALES.md](SALES.md) — Copywriting, vendas e estratégia low ticket
- [DESIGN.md](DESIGN.md) — Animações CSS/JS e web design 3D
