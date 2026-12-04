---
name: landing-page-rebuilder
description: Analisa uma landing page via URL, extrai todo conteúdo e contexto, e cria uma nova landing page de alta performance combinando 6 expertises: copywriting/vendas, estratégia low ticket, funil de vendas, conversão de leads, design de animações CSS/JS e web design 3D. Use when the user shares a landing page URL and asks to analyze, clone, improve or rebuild it. Triggers: "analisa essa landing", "recria essa página", "melhora essa LP", "clone this landing page", "rebuild landing page", landing page URL shared. Também quando o usuário informa só um nicho ou uma oferta e pede a página do zero, sem URL (ex.: "cria uma landing page para dentistas").
---

# Landing Page Rebuilder

Seis especialistas em um. **Modo principal:** você informa um nicho ou uma oferta, e a skill cria a página, o funil e os materiais de captação a partir do conhecimento dos treinamentos. **Modo URL (secundário):** se houver um link, a skill analisa e reconstrói a página. Clonar é só um caso, nunca o ponto de partida.

## Modo nicho (modo principal: criar a partir do nicho)

Use quando o usuário informa só um nicho ou uma oferta e pede a página. Não há análise de concorrente: a página nasce do conhecimento da skill (SALES, FUNIL, LEAD, DESIGN).

### Passo 1: briefing mínimo (perguntar antes de criar)
- **Oferta e ticket:** serviço, infoproduto, low ticket ou consultoria (FUNIL 8.5)
- **Público e dor principal:** quem decide e o que dói (LEAD 9.9)
- **Canal de captação:** anúncio, Instagram, Google, indicação ou prospecção ativa (LEAD 9.4, 9.5)
- **Prova disponível:** casos, números e depoimentos reais. Se não houver, use placeholder visível, nunca número inventado
- **Localização e porte**, se for negócio local ou B2B (LEAD 9.2, 9.10)

### Passo 2: diagnóstico do nicho
- Jargões, dores reais e objeções do setor (LEAD 9.9; SALES)
- Etapa do funil e página certa para ela (FUNIL 8.3, 8.6)

### Passo 3: montar o conjunto
- **Página principal:** headline com "para quem é" (LEAD 9.3, 9.8), prova, oferta e **um único CTA**
- **Captura:** formulário mínimo ou em duas etapas (LEAD 1, 9.8)
- **Página de obrigado:** entrega + uma pergunta que reabre a conversa (LEAD 2, 4)
- **Páginas que faltam:** upsell e downsell se for low ticket (FUNIL 4, 8.5)
- **Nutrição e cadência:** 5 mensagens (LEAD 4) e cadência de produto (FUNIL 8.7; LEAD 9.1 se for prospecção)
- **Anúncio:** 3 aberturas de criativo com "para quem é" nos 3 primeiros segundos (LEAD 9.3)
- **Design:** escolha a técnica pelo nicho. Negócio tradicional e local: animação leve (DESIGN 3.5, 3.7). Produto digital: 3D e scroll (DESIGN 3.8 a 3.15), com 3.15-B só com aviso

### Passo 4: entrega
- `index.html` completo, como na Fase 3
- **Dossiê** (arquivo separado) com: diagnóstico do nicho (LEAD 9.9), funil com ticket de entrada, upsell e downsell (FUNIL 8.5), 3 aberturas de criativo nos 3 primeiros segundos (LEAD 9.3), 5 mensagens de nutrição (LEAD 4), objeções e plano de prova
- Checklist
- Marcar o que é **hipótese a testar** e o que **precisa de dado real** antes de publicar

---

## Modo URL (secundário): análise e reconstrução de uma página existente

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

## Orquestração com agentes (as 6 habilidades)

Cada habilidade tem um agente próprio em `.claude/agents/`. A conversa principal coordena, chama os agentes com a ferramenta Agent (usando o nome do agente em `subagent_type`) e consolida o resultado num único `index.html`.

| Habilidade | Agente (`subagent_type`) | Fonte |
|---|---|---|
| Copy e vendas | `lp-copy` | SALES.md |
| Low ticket (oferta, upsell, downsell) | `lp-lowticket` | SALES.md seção 9, FUNIL 8.5 |
| Funil | `lp-funil` | FUNIL.md |
| Conversão de leads | `lp-conversao` | LEAD.md |
| Animações CSS/JS | `lp-animacao` | DESIGN.md seção 1, 3.5, 3.7 |
| Web design 3D | `lp-3d` | DESIGN.md seção 2 e 3 |

**Ordem de execução:**
1. `lp-funil` primeiro: define as páginas, a etapa do funil e o que cada página faz
2. Em paralelo: `lp-copy`, `lp-lowticket`, `lp-conversao`, `lp-animacao` e `lp-3d`, cada um com o briefing completo e o resultado do `lp-funil`
3. Coordenação (a conversa principal): consolida. Regras de desempate: o funil decide quais páginas existem; a copy decide a headline; a conversão decide o formulário; a animação e o 3D nunca tiram o CTA da tela
4. Gera o `index.html` e o dossiê, e roda o checklist

**Briefing para os agentes:** nicho, oferta, público, preço, canal de captação, prova disponível e o que o usuário já forneceu. Dado que não existe vai como `[PRECISA DE DADO]`, nunca como número inventado.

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
- [ ] Captura com contato ativo: informar a origem, oferecer descadastro e coletar só o necessário (LEAD 9.2, 9.5)
- [ ] Ao citar raspagem ou envio em massa de perfis de terceiros, incluir os riscos (termos de uso, LGPD) (LEAD 9.2, 9.6, 9.7, 9.10)
- [ ] Números de vídeos (faturamento, conversão, CPL) citados como declaração do autor, nunca como fato da skill

## Referências detalhadas

- [SALES.md](SALES.md) — Copywriting, vendas e estratégia low ticket
- [FUNIL.md](FUNIL.md) — Funil de vendas: tipos, esteira, processo comercial, métricas. Treinamento na seção 8 (8.1 a 8.8)
- [LEAD.md](LEAD.md) — Converter lead: captura, velocidade, qualificação, nutrição e recuperação. Treinamento na seção 9 (9.1 a 9.10)
- [DESIGN.md](DESIGN.md) — Animações CSS/JS e web design 3D. Base na seção 2; treinamento na seção 3 (3.1 a 3.15)

## Quem é dono de cada assunto

| Assunto | Arquivo principal | Complemento |
|---------|-------------------|-------------|
| Copy, oferta, objeções | SALES.md | LEAD seção 5 (objeções de conversão) |
| Posição no funil, páginas que faltam, métricas | FUNIL.md | LEAD seção 7 |
| Formulário, obrigado, velocidade, nutrição, recuperação | LEAD.md (1, 2, 4, 6) | FUNIL 8.7 e 8.8 |
| Prospecção e listas (B2B e infoproduto) | LEAD.md 9.1, 9.9 e listas 9.2, 9.6, 9.10 | FUNIL 8.2 e 8.4 |
| Qualificar lead na origem (anúncio, objetivo, formulário) | LEAD.md 9.3, 9.4, 9.8 | — |
| Animação e 3D | DESIGN.md (seção 2 e 3) | — |

## Índice do treinamento

**DESIGN.md, seção 3:** 3.1 sites animados com Claude · 3.2 integração 3D com Spline · 3.3 produto 3D com scroll · 3.4 parallax 3D com mouse · 3.5 carrossel CSS/JS · 3.6 scroll 3D com Locomotive + GSAP · 3.7 microanimações (clone de agência) · 3.8 exploded view por frames · 3.9 GLB + Three.js · 3.10 clone de página de produto com R3F/GSAP · 3.11 hero 3D cinematográfico · 3.12 método ScrollCraft · 3.13 UI em vidro (After Effects) · 3.14 plataforma de IA com hero por frames · 3.15 UI "smooth" (After Effects) · **3.15-B** expressões do AE reconstruídas (não são do autor e não foram testadas no AE; usar com aviso)

**FUNIL.md, seção 8:** 8.1 direto + remarketing · 8.2 processo comercial · 8.3 promessa, mecanismo e oferta · 8.4 critérios de passagem · 8.5 low ticket (1 criativo + 1 página + produto barato) · 8.6 conteúdo por etapa · 8.7 infoproduto com cadências de 12 dias · 8.8 nutrição de leads

**LEAD.md, seção 9:** 9.1 prospecção B2B · 9.2 lista com Google Maps e Instagram + IA · 9.3 lead qualificado e custo por venda · 9.4 campanha de mensagem e página intermediária · 9.5 leads no Instagram sem tráfego pago · 9.6 lista com Claude + Apify · 9.7 perfis por comentários (baixa relevância) · 9.8 funil como peneira e formulário · 9.9 guia B2B e funil reverso · 9.10 Claude + Apify com briefing (prompt do usuário)
