# Skill de Funil de Vendas

> Uma landing page nunca vende sozinha: ela é **um passo** de um funil. Antes de reconstruir qualquer página, descubra **onde ela está no funil**, de onde o visitante vem e para onde ele vai depois do clique.
>
> Status: base inicial. Pronta para receber material de treinamento (vídeos, livros, cases) nas seções marcadas com "Treinamento".

## 1. Primeira pergunta: em que ponto do funil está essa página?

| Posição | O que a página faz | Meta única da página | Métrica-chave |
|---------|--------------------|----------------------|---------------|
| **Captura** (topo) | Troca um benefício pequeno por contato | Gerar lead | Taxa de conversão da captura |
| **Venda direta** (low ticket) | Apresenta a oferta e fecha | Compra | Conversão página → checkout |
| **Checkout** | Remove atrito e reforça a decisão | Pagamento concluído | Checkout iniciado → pago |
| **Order bump / upsell** | Aumenta o ticket no mesmo momento | Aceite com 1 clique | Taxa de aceite |
| **Obrigado** | Confirma, entrega e abre o próximo passo | Próxima ação (acesso, grupo, upsell) | Taxa de engajamento pós-compra |
| **Aplicação / agendamento** (high ticket) | Qualifica e agenda conversa | Call agendada | Taxa de aplicação qualificada |

**Regra de ouro**: cada página tem **um único objetivo**. Se a página tenta captar, vender e agendar ao mesmo tempo, não faz nenhum dos três bem.

## 2. Os 6 tipos de funil e quando usar

| Funil | Sequência | Melhor para |
|-------|-----------|-------------|
| **Low ticket direto** | Anúncio → página de venda → checkout (+ bump) → upsell → obrigado | Produto digital de R$ 7–197, tráfego pago frio |
| **Lead magnet** | Anúncio/conteúdo → captura → entrega + e-mails/WhatsApp → oferta | Público que ainda precisa ser educado |
| **VSL** | Página com vídeo → botão → checkout | Oferta explicável em 5–20 minutos de vídeo |
| **Quiz** | Quiz → resultado personalizado → oferta ligada ao resultado | Muitos perfis diferentes, personalização vende |
| **Webinar / aula ao vivo** | Inscrição → aula → pitch → oferta com prazo | Ticket médio/alto que precisa de confiança |
| **Aplicação (high ticket)** | Página → formulário de qualificação → agenda → call | Ticket alto, venda consultiva |

Escolha pelo **ticket** e pelo **nível de consciência** do público (ver SALES.md, seção 1): quanto mais frio o público e maior o preço, mais etapas de confiança o funil precisa.

## 3. Anatomia do funil low ticket completo

```
Anúncio
  └─► Página de venda (1 objetivo: levar ao checkout)
        └─► Checkout (+ ORDER BUMP: oferta complementar de 1 clique)
              └─► UPSELL 1 (produto maior, logo após a compra)
                    ├─ aceitou ─► Obrigado + acesso
                    └─ recusou ─► DOWNSELL (versão menor/parcelada) ─► Obrigado + acesso
```

| Etapa | Regra |
|-------|-------|
| **Order bump** | Ticket 20–50% do principal, complementar, aparece **no checkout** |
| **Upsell** | Aparece **imediatamente** após o pagamento, sem pedir os dados de novo |
| **Downsell** | Só para quem recusou o upsell; preço ou escopo menor |
| **Obrigado** | Não é "fim": entrega o acesso, define o próximo passo e pode ter uma última oferta |

Detalhes de order bump, esteira e tráfego: SALES.md, seção 14.

## 4. Mapa de páginas do funil (o que construir)

Ao reconstruir uma landing page, avalie se faltam estas páginas:

- [ ] **Página principal** (captura ou venda)
- [ ] **Página de obrigado** com próximo passo claro
- [ ] **Página de upsell** (se há esteira)
- [ ] **Página de erro/recuperação** (boleto/pix pendente, pagamento recusado)
- [ ] **Política e termos** (exigência de plataformas de anúncio e checkout)

## 5. Coerência entre os passos (onde a maioria dos funis vaza)

| Vazamento | Como detectar | Correção |
|-----------|---------------|----------|
| **Promessa do anúncio ≠ promessa da página** | Cliques altos, conversão baixa | Repetir a mesma palavra-chave e a mesma imagem do anúncio acima da dobra |
| **Página lenta** | Cliques no anúncio ≫ visitas | Comprimir imagens, evitar bibliotecas pesadas no topo |
| **Muitos links de saída** | Visitantes que não chegam ao CTA | Remover menu e links que não levam ao CTA |
| **Checkout com surpresa** | Alta taxa de abandono no checkout | Mostrar preço final, frete/taxas e garantia antes |
| **Obrigado vazio** | Compra sem engajamento | Entregar acesso + um próximo passo único |

**Princípio da continuidade**: o visitante deve sentir que a página seguinte é a continuação natural da anterior (mesmo visual, mesma voz, mesma promessa).

## 6. Métricas do funil (ler de trás para frente)

```
Receita = Visitas × Conv. página × Conv. checkout × Ticket médio
```

Meça cada degrau separadamente, e **corrija o degrau com maior queda primeiro**.

| Degrau | Referência para sentir o problema* | Se estiver abaixo |
|--------|-----------------------------------|-------------------|
| Anúncio → clique (CTR) | 1–2% | Criativo/segmentação |
| Clique → visita carregada | > 80% | Velocidade da página |
| Visita → CTA clicado | 10–30% | Copy acima da dobra, oferta |
| CTA → checkout iniciado | 60–80% | Atrito entre página e checkout |
| Checkout → pago | 30–50% | Meios de pagamento, confiança |

\* Faixas orientativas, variam por nicho e origem do tráfego. Use como alerta, não como meta.

## 7. Aplicação na reconstrução de LP

1. **Fase de análise**: classifique a página na tabela da seção 1 e anote o que vem antes e depois.
2. **Fase de reconstrução**: deixe um único CTA primário (repetido ≥ 3×) e esconda tudo que desvia do objetivo.
3. **Entrega**: junto com o `index.html`, liste as páginas do funil que faltam (seção 4) e o que cada uma deve conter.

## 8. Treinamento (a preencher)

> Espaço reservado para frameworks de vídeos/livros que o usuário fornecer: arquitetura de funis, scripts de upsell, sequências de e-mail, benchmarks por nicho.
