# Skill de Converter Lead

> Lead é pessoa com interesse, não cliente. Converter lead é **reduzir o tempo e o atrito entre o interesse e a decisão**. Esta skill cobre três momentos: capturar bem, responder rápido e nutrir até a compra.
>
> Status: base inicial. Pronta para receber material de treinamento (vídeos, livros, cases) nas seções marcadas com "Treinamento".

## 1. Capturar: o formulário é a primeira venda

### Regras do formulário

| Regra | Por quê |
|-------|---------|
| **Peça o mínimo**: nome + e-mail ou WhatsApp | Cada campo extra derruba a conversão |
| **Campo certo para o canal**: WhatsApp se vai vender por WhatsApp | Contato errado = lead perdido |
| **Máscara e validação no campo** (telefone, e-mail) | Evita lead inútil |
| **Botão com benefício**, não "Enviar" | "Quero receber o guia" converte mais que "Enviar" |
| **Microcopy de segurança** abaixo do botão | "Sem spam. Cancele quando quiser." reduz o medo |
| **Mobile**: teclado certo (`type="email"`, `type="tel"`, `inputmode`) | Menos digitação, menos desistência |

### Promessa da captura (lead magnet)

Um bom lead magnet é: **específico** (resolve um problema pequeno), **rápido** (resultado em minutos), **ligado à oferta** (quem quer isso, quer o produto) e **entregue na hora**.

```html
<form class="lead-form" novalidate>
  <input name="nome" type="text" placeholder="Seu primeiro nome" autocomplete="given-name" required>
  <input name="whatsapp" type="tel" inputmode="tel" placeholder="WhatsApp com DDD" autocomplete="tel" required>
  <button type="submit">Quero receber o guia agora →</button>
  <small>Sem spam. Você pode sair quando quiser.</small>
</form>
```

## 2. Velocidade: o lead esfria em minutos

**Regra**: o primeiro contato deve acontecer **em até 5 minutos** da captura. O interesse cai muito nas primeiras horas.

| Momento | Ação automática |
|---------|-----------------|
| **0 s** | Página de obrigado com a entrega + próximo passo único |
| **0–1 min** | E-mail/WhatsApp de confirmação com o material |
| **5 min** | Mensagem pessoal curta (se o canal for venda humana) |
| **24 h** | Lembrete com um benefício novo, não repetição |

Página de obrigado é parte da conversão: confirme, entregue e **peça uma ação** (entrar no grupo, assistir ao vídeo curto, agendar).

## 3. Qualificar: nem todo lead é igual

Classifique por **intenção** e **adequação** antes de gastar esforço:

| Sinal | Quente | Morno | Frio |
|-------|--------|-------|------|
| **Ação** | Abriu checkout, voltou à página de preço | Abriu e-mails, clicou em links | Só baixou o material |
| **Resposta** | Respondeu a mensagem | Abriu, não respondeu | Não abriu |
| **Perfil** | Encaixa no público ideal | Parcial | Fora do perfil |
| **Tratamento** | Contato humano + oferta | Nutrição com prova e objeções | Conteúdo leve, sem pressão |

Para venda consultiva, 3–4 perguntas no formulário (orçamento, prazo, papel na decisão) filtram quem merece a call.

## 4. Nutrir: sequência de 5 mensagens

Um lead morno compra quando recebe **prova, resposta a objeções e prazo**, nessa ordem.

| # | Quando | Objetivo | Conteúdo |
|---|--------|----------|----------|
| 1 | Imediato | Entregar | O material + expectativa do que vem |
| 2 | Dia 1 | Identificar | História ou caso do mesmo perfil do lead |
| 3 | Dia 2 | Provar | Resultado, depoimento, número |
| 4 | Dia 3 | Quebrar objeção | A dúvida mais comum respondida de frente |
| 5 | Dia 4 | Convidar | Oferta com prazo ou bônus real |

Cada mensagem tem **um único CTA**. Mensagem curta, uma ideia, um link.

### Esqueleto de mensagem de WhatsApp

```
Oi, [Nome]! Aqui é o [Fulano] da [Marca].
Vi que você pegou o [material]. Conseguiu abrir?
[Pergunta simples sobre o objetivo da pessoa]
```

Pergunta curta e aberta gera resposta; texto longo com link gera silêncio.

## 5. Converter: quebrar o que trava a decisão

| Trava | Como responder |
|-------|----------------|
| **"Não tenho certeza que funciona"** | Prova específica + garantia visível |
| **"Está caro"** | Valor total antes do preço, parcela diária, comparação com o custo do problema |
| **"Não tenho tempo"** | Mostrar o tempo real até o primeiro resultado |
| **"Vou pensar"** | Pergunta calibrada: "O que faltaria para você ter certeza?" + prazo/bônus legítimo |
| **"Não confio"** | Garantia, prova social verificável, contato humano |

Técnicas de objeção e negociação: SALES.md, seções 7, 12 e 13.

## 6. Recuperar: o lead que quase comprou

| Situação | Ação | Quando |
|----------|------|--------|
| **Carrinho/checkout abandonado** | Lembrete com o motivo mais comum resolvido (meios de pagamento, garantia) | 15 min, 24 h, 72 h |
| **Pix/boleto gerado e não pago** | Lembrete com o código e o prazo | 1 h, antes do vencimento |
| **Visitou a página de preço e saiu** | Remarketing com prova e objeção, não com desconto | 1–3 dias |
| **Comprou e não acessou** | Mensagem de ajuda com o passo único de acesso | 24 h |

**Princípio**: recupere resolvendo o motivo da saída, não com desconto automático. Desconto treina o lead a esperar.

## 7. Métricas de lead

| Métrica | O que mostra |
|---------|--------------|
| **Taxa de captura** (visitas → lead) | Força da promessa e do formulário |
| **Custo por lead** | Eficiência do tráfego |
| **Tempo até o 1º contato** | Velocidade de resposta |
| **Lead → compra** | Qualidade do lead e da nutrição |
| **Taxa de abertura/resposta** por mensagem | Quais mensagens funcionam |

**Lead barato que não compra é caro.** Avalie pelo custo por **venda**, não por lead.

## 8. Aplicação na reconstrução de LP

1. **Análise**: o formulário tem mais campos do que o necessário? O botão diz "Enviar"? Há microcopy de segurança?
2. **Reconstrução**: formulário mínimo, botão com benefício, validação e teclado certo no mobile.
3. **Entrega**: junto com o `index.html`, entregue (a) o texto da página de obrigado e (b) as 5 mensagens de nutrição adaptadas ao produto.

Checklist rápido:

- [ ] Formulário com no máximo 2–3 campos (ou justificativa para mais)
- [ ] Botão com benefício, não "Enviar"
- [ ] Microcopy de segurança abaixo do botão
- [ ] Atributos `type`, `inputmode` e `autocomplete` corretos
- [ ] Página de obrigado com entrega + um próximo passo
- [ ] Sequência de nutrição (5 mensagens) e plano de recuperação listados

## 9. Treinamento (a preencher)

> Espaço reservado para frameworks de vídeos/livros que o usuário fornecer: scripts de WhatsApp, cadências de follow-up, qualificação, recuperação de carrinho, benchmarks por nicho.
