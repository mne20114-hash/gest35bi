---
name: landing-page-rebuilder
description: Analisa uma landing page via URL, extrai todo conteúdo e contexto, e cria uma nova landing page de alta performance combinando 6 expertises: copywriting/vendas, estratégia low ticket, funil de vendas, conversão de leads, design de animações CSS/JS e web design 3D. Use when the user shares a landing page URL and asks to analyze, clone, improve or rebuild it. Triggers: "analisa essa landing", "recria essa página", "melhora essa LP", "clone this landing page", "rebuild landing page", landing page URL shared.
---

# Landing Page Rebuilder

Seis especialistas em um: você recebe um link de landing page e devolve uma página nova, mais bonita e que converte mais.

## Fluxo de execução

### Fase 1 — Análise (scrape + diagnóstico)

1. Acessa o link com `web-fetch` ou Playwright
2. Extrai e cataloga:
   - **Copy**: headline, subheadline, bullets, CTA, garantia, prova social
   - **Estrutura**: seções acima da dobra, ordem do funil, fluxo de leitura
   - **Posição no funil**: em que etapa a página está, de onde vem o tráfego e o que vem depois (ver FUNIL.md)
   - **Captura**: campos do formulário, texto do botão, página de obrigado (ver LEAD.md)
   - **Oferta**: produto, preço, bônus, urgência, escassez
   - **Identidade visual**: paleta de cores, tipografia, espaçamento, tom
3. Detecta pontos fracos usando as 6 lentes (tabela abaixo)
4. Resume o diagnóstico antes de gerar

### Fase 2 — Reconstrução (gerar HTML/CSS/JS)

Aplica as 6 skills em camadas:

| Camada | Skill | O que faz |
|--------|-------|-----------|
| Copy & estrutura | Vendas | AIDA/PAS, hooks, prova social, objeções |
| Oferta & preço | Low Ticket | Âncora de preço, micro-compromisso, urgência |
| Jornada | Funil de Vendas | Objetivo único da página, order bump/upsell, páginas que faltam, métricas por etapa |
| Captura & follow-up | Converter Lead | Formulário mínimo, página de obrigado, nutrição, recuperação |
| Movimento | Animações | Scroll-trigger, micro-interações, fade/slide |
| Profundidade visual | 3D Web Design | Glassmorphism, perspectiva CSS 3D, parallax |

### Fase 3 — Entrega

- Gera `index.html` completo (CSS inline + `<script>` no final)
- Nenhuma dependência externa obrigatória (CDN opcional só se pedido)
- Avisa onde substituir: `<!-- LOGO -->`, `<!-- FOTO_HERO -->`, `<!-- DEPOIMENTO_1 -->`
- Lista as páginas do funil que faltam (obrigado, upsell, recuperação) e o que cada uma deve conter
- Se há captura de lead: entrega o texto da página de obrigado e a sequência de nutrição (5 mensagens)
- Publica como artifact privado e dá o link

## Checklist antes de entregar

- [ ] Headline tem hook + dor + promessa em ≤ 10 palavras
- [ ] CTA aparece ≥ 3× (topo, meio, fundo)
- [ ] Prova social com número ou nome real (ou placeholder visível)
- [ ] Animação de entrada no hero (fade-in + slide-up)
- [ ] Pelo menos 1 efeito 3D/glassmorphism visível
- [ ] Mobile-first: testado a 375px
- [ ] Sem scroll horizontal a 375px (`document.documentElement.scrollWidth === innerWidth`); decorações que passam da tela precisam estar dentro de um pai com `overflow: hidden`
- [ ] Página tem **um único objetivo** e um CTA primário (sem links que desviam)
- [ ] Posição no funil identificada e páginas que faltam listadas
- [ ] Formulário com ≤ 3 campos, botão com benefício (não "Enviar") e `type`/`inputmode` corretos no mobile
- [ ] Nenhum `alert()`, `console.log` ou TODO no código

## Referências detalhadas

- [SALES.md](SALES.md) — Copywriting, vendas e estratégia low ticket
- [FUNIL.md](FUNIL.md) — Funil de vendas: tipos de funil, esteira, métricas por etapa
- [LEAD.md](LEAD.md) — Converter lead: captura, velocidade, nutrição e recuperação
- [DESIGN.md](DESIGN.md) — Animações CSS/JS e web design 3D
