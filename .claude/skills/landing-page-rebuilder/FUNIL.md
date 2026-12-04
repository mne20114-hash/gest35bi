# Skill de Funil de Vendas

> Uma landing page nunca vende sozinha: ela é **um passo** de um funil. Antes de reconstruir qualquer página, descubra **onde ela está no funil**, de onde o visitante vem e para onde ele vai depois do clique.
>
> Status: base inicial + treinamento concluído (seção 8, subseções 8.1 a 8.8).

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

## 8. Treinamento — Vídeos de Referência

> Frameworks extraídos de vídeos fornecidos pelo usuário (arquitetura de funis, upsell, e-mail, benchmarks). Cada vídeo vira uma subseção 8.x.
>
> **Divisão com LEAD.md:** captura, formulário, velocidade de resposta, qualificação e recuperação ficam em LEAD.md. Nutrição e cadência entre etapas aparecem nos dois arquivos (8.7 e 8.8 aqui; seção 4 e 9 de LEAD.md). **8.2 (processo comercial)** e **8.4 (critérios de passagem)** complementam LEAD 9.1 e 9.9 (prospecção B2B). Se as cadências divergirem, escolha pelo tipo de produto: infoproduto → 8.7; serviço com prospecção → LEAD 9.1 e 9.9.

### 8.1 O Funil Mais Simples para Infoprodutos: Direto + Remarketing e o "Empilhamento de Funis"
*Fonte: "O FUNIL DE VENDAS mais SIMPLES do mundo para VENDER INFOPRODUTOS" — LGUGYL6wehc (Método VTSD, PT, legenda automática, 16m22s)*

> O autor afirma ter operado funis perpétuos de infoprodutos por mais de 10 anos, com faturamento de seis dígitos mensais, e cita um caso de mais de R$ 150 milhões em um mesmo funil. **Esses números são declarações dele, não verificadas.** O que vale para a skill é a **lógica de priorização**: começar pelo funil mais simples e só depois empilhar complexidade.

#### 1. O "iceberg" da intenção de compra (teoria de Chet Holmes, como o autor apresenta)
Para cada 100 pessoas que poderiam comprar o seu tipo de produto:

| Fatia | Estado | O que fazer |
|-------|--------|-------------|
| **3%** | **Prontos para comprar agora** | Atacar **primeiro**: alta conversão, mas disputada |
| **7%** | Abertos à ideia de comprar em breve | Remarketing, conteúdo, isca |
| **30%** | Cientes do problema, sem buscar solução | Conteúdo/relacionamento |
| **30%** | Sem consciência do problema | Só com educação longa e cara |
| **30%** | Não vão comprar nunca | **Não gastar tempo nem dinheiro** |

- Percentuais são da teoria citada; use como **ordem de prioridade**, não como medição do seu nicho
- A maioria das empresas e dos infoprodutores monta **funis de conteúdo** (topo → meio → fundo) e disputa mal os 97% restantes
- **Tese do autor:** comece pelos 3%. A competição por eles é grande, mas são poucas as pessoas que se oferecem direto a eles com a oferta certa, e **o resultado vem daí**

#### 2. O erro: funil elaborado demais cedo
Exemplo do que **não** fazer de início: *Instagram → página de conversão → captura de e-mail → order bump → compra → upsell → produto barato → WhatsApp → 3 e-mails*.
- Difícil de **entender** (até para o time), de **configurar** e com muitos pontos de erro (público, pixel, upsell, e-mails, saída do lead)
- **Caso contado:** produto de ~R$ 500 (nicho de saúde íntima feminina). O autor montou um funil elaborado com **e-book de entrada** (~15 a 30 vendas/dia, margem apertada, ~10% convertiam para o produto principal = ~1 venda/dia) e restringia o anúncio a ~15 pessoas possíveis/dia. Ao **anunciar direto o produto principal**, passou a falar com **~70 mil pessoas/dia** (3.000 a 10.000 cliques/dia) e, mesmo com taxa de conversão menor, vendeu muito mais
- **Lição:** cada etapa extra **reduz o alcance** da oferta principal. O funil complexo limitou o tamanho do público endereçável

#### 3. O funil mais simples: Direto + Remarketing
```
Anúncio de conversão (Meta, Google, TikTok...) → Página de vendas → Compra
                                         └─ não comprou → anúncio de remarketing → página de vendas
```
- Todos podem fazer **hoje**. É, segundo o autor, o funil que ele operou por anos
- **Onde buscar os 3%:** termos de busca de quem já quer comprar → **vídeos no YouTube e anúncios no Google** para esses termos, **com oferta direta**. O autor cita clique a ~R$ 0,14 em produtos de R$ 97 a R$ 500 (valor dele, varia)
- **Por que o direto vence:** o algoritmo de anúncios (Meta/Google) acha os "3%" melhor do que qualquer funil de conteúdo/relacionamento montado à mão; esse público tem o orçamento do ticket e já compra no nicho
- **Conversão baixa é suficiente:** 0,3% a 0,6% em produto de ~R$ 500 já é muito lucrativo (declaração do autor)

#### 4. Melhorias incrementais sobre o direto
| Melhoria | O que faz |
|----------|-----------|
| **Pré-checkout** | Antes de pagar, abre popup que **pega o WhatsApp**; quem não comprou vai para um funil de WhatsApp (tirar dúvidas) |
| **Funil de WhatsApp** | Perguntar se há dúvidas, recuperar a venda |

#### 5. Empilhamento de funis (em paralelo, nunca no lugar do direto)
| Funil | Como funciona |
|-------|---------------|
| **Direto + remarketing** | Base. **Traz ~80% do resultado**, segundo o autor |
| **Conteúdo (descoberta + relacionamento)** | Anúncios de descoberta geram público que viu vídeo; depois relacionamento (lives, YouTube, conteúdo denso) → página de vendas |
| **Isca digital** | Ex.: pesquisa/diagnóstico do mercado → captura → e-mails → página de vendas |
| **Produto barato** (ex.: R$ 37) | Entrada em paralelo; depois outros produtos para encadear |
| **Pré-checkout / quiz / webinário** | Variações para captar telefone, segmentar ou educar |
| **Lançamento** | Pega a audiência que não comprou, com consciência maior e **oferta melhor** (mais bônus, mais produtos, mentoria) |

Ordem recomendada: **direto → + remarketing → + pré-checkout → + conteúdo/isca/produto barato → lançamento**, **um de cada vez**. Se já tem um funil complexo, pergunte: "eu tenho o simples também?"

#### 6. Os 4 pilares do funil direto (todos precisam funcionar)
| Pilar | O que é | Detalhe |
|-------|---------|---------|
| **Produto** | Interessante e que **gere desejo** | Precisa de **método/mecanismo único com nome próprio** (memorável) e promessa de **eficácia** (faz o que promete) ou **eficiência** (faz em menos tempo/esforço). **Escolha uma coisa para ser melhor**; não dá para ser melhor em tudo |
| **Copy** | Anúncio, **página de vendas** e **vídeo de vendas** | Se a copy é fraca, um produto bom não vende. Domine as 3 |
| **Oferta** | Preço, entregáveis, garantia | Precisa ser fácil de produzir e entregar |
| **Tráfego** | Subir anúncios, público certo, otimizar | Alguém tem que dominar o botão |

- **Exemplo do mecanismo com nome:** a história de um shampoo cuja embalagem trouxe "tecnologia exclusiva" com nome inventado; as vendas subiram, e quando saiu, **caíram e houve reclamações**. Pessoas compram o que acreditam ter **um porquê**. (Relato do autor, não verificado.) O próprio produto dele tem "mecânica do crescimento exponencial estruturado"
- **Automatizar rápido não basta:** "automatizar o fracasso". Pense sempre em **velocidade com a maior taxa de conversão possível**

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Comece pelos 3% que já querem comprar** | O primeiro funil é direto, com oferta explícita para quem está no momento de compra |
| **Menos etapas = mais alcance** | Cada passo antes da oferta principal encolhe o público; não adie a oferta |
| **O mais simples primeiro** | Direto + remarketing antes de bump, upsell, quiz, webinar |
| **Empilhar, não substituir** | Novos funis em paralelo ao direto, um de cada vez |
| **Deixe o algoritmo achar o público** | Anúncio de conversão direto costuma superar funil de relacionamento montado à mão (segundo o autor) |
| **Termos de intenção de compra** | Vídeos e anúncios no Google/YouTube para o que o comprador pesquisa |
| **Baixa conversão pode ser rentável** | Em ticket alto, 0,3 a 0,6% sustenta o negócio |
| **Recupere quem quase comprou** | Remarketing + pré-checkout com WhatsApp |
| **Mecanismo único com nome** | Produto memorável e com razão de ser |
| **Copy e oferta são tão importantes quanto o funil** | Funil bom com produto, copy ou oferta fracos não salva |

#### Aplicação na reconstrução de LP
- **Classifique a página:** se o produto é de ticket baixo/médio e o tráfego é pago, a LP deve ser **página de vendas direta** (funil direto), não captura de lead
- **Corte etapas** entre o anúncio e a oferta; a página principal carrega a oferta completa
- **Entregue junto** a lista das páginas de apoio: **remarketing** (mesma página com urgência/prova), **pré-checkout** (popup de WhatsApp) e **funil de WhatsApp**
- **Cheque os 4 pilares** na análise: mecanismo único com nome (e está **na copy**), copy de página/vídeo, oferta clara, e se a LP responde ao termo de busca de quem já quer comprar
- Priorize prova e clareza de oferta sobre elaboração de funil

---

**Fonte**: *"O FUNIL DE VENDAS mais SIMPLES do mundo para VENDER INFOPRODUTOS" — LGUGYL6wehc (PT)* — 1 transcrição (auto-gerada), ~14KB. Treinado só pela transcrição (sem imagens). Números de faturamento, cliques e conversão são **declarações do autor**; percentuais do iceberg são da teoria citada. Trechos de divulgação de curso foram omitidos.

---

### 8.2 Funil de Vendas como Processo Comercial: Prospecção → Apresentação → Acompanhamento → Fechamento → Negociação → Pós-venda
*Fonte: "Como criar um FUNIL DE VENDAS para VENDER MUITO MAIS | VENDE-C" — n-uRU6hmlhg (VENDE-C, PT, legenda automática, 12m38s)*

> Complementa o 8.1: lá o foco é **funil de tráfego** de infoproduto; aqui é o **funil de processo comercial** (venda consultiva, equipe, WhatsApp/telefone, B2B ou serviço). Serve a LPs que **geram lead para um vendedor** (formulário, agenda, orçamento) e para entender **o que acontece depois do clique**.

#### Definição
- Funil de vendas = **representação visual da jornada de compra** do cliente, da hora em que ele mostra interesse até o fechamento e o pós-venda. É simples de entender e de **replicar para o time**
- Afunila: muita gente no topo, pouca no fim. Os fundamentos se repetem, mas **as etapas variam por negócio**
- **A venda concretizada não encerra o funil: abre o funil de pós-venda**

#### As etapas (como o autor ordena)
| # | Etapa | O que fazer | Erro comum |
|---|-------|-------------|------------|
| 1 | **Prospecção** | Atrair pessoas do **público-alvo** (qualificadas). **Passiva:** conteúdo, parcerias, vídeo → site. **Ativa:** abordar, eventos | Prospectar "qualquer um": "quem quer vender para todo mundo não vende para ninguém" |
| 2 | **Apresentação** | Mostrar a solução, os **diferenciais** e **como resolve a dor** | Falar das **características** do produto em vez da dor resolvida ("ele não quer o prego, quer o quadro na parede") |
| 3 | **Acompanhamento** | Contatos **cadenciados**, cada um trazendo **informação nova**, construindo "degraus" de confiança até a decisão | Sumir depois da apresentação; só gerar lead, apresentar e tentar fechar |
| 4 | **Fechamento** | **Pedir a venda** de forma direta ("pix ou cartão?", "vamos fazer o contrato agora para garantir as condições deste mês") | Terminar com "qualquer coisa me liga" |
| 5 | **Objeções** | Ver técnica abaixo | Responder cada objeção com desconto ou solução |
| 6 | **Negociação** | Chegar a um acordo bom para os dois | Entrar em embate "eu contra o cliente" |
| 7 | **Pós-venda** | Upsell, cross-sell, recompra/recorrência, **indicação** | Considerar a venda como fim |

- **80% das vendas ocorrem após o 5º contato** (estatística citada pelo autor como global, **não verificada**): por isso o **acompanhamento** é uma das etapas mais importantes. Sem ele, o funil "tem furos"
- **O pós-venda é a pré-venda da próxima venda.** O cliente satisfeito compra de novo e **indica**; indicações entram no topo do funil e o funil **se retroalimenta**. Trate indicação como etapa, de forma profissional

#### Técnica de contorno de objeção (a "maior dica" do autor)
Não saia "esbaforido" resolvendo a primeira objeção; toda objeção resolvida costuma trazer outra, o que mostra que ainda falta algo.
1. **Pedir a venda** para a objeção aparecer (é bom que apareça: só então dá para trabalhá-la)
2. **Isolar e confirmar** que é a objeção real:
   > "Entendi que o preço talvez não esteja adequado. Se resolvermos isso, **há alguma outra coisa** que te impeça de fechar comigo agora?"
3. Se não houver outra → resolver aquela objeção e fechar. Se houver → tratar a outra antes, sem desperdiçar tempo com a errada

#### Números e a "lei dos números"
- **Falta de vendas costuma ser falta de prospecção**: funil vazio, pouca gente entra, pouca fecha, e qualquer objeção parece que "tudo deu errado"
- **Meça a conversão de cada etapa** e compare **você com você do passado**. Exemplo do autor: de 10 prospectados → 7 apresentações → 4 acompanhamentos → 3 negociações → 1 fechamento
- Com essa taxa dá para **prever**: "para fechar 3, preciso prospectar 30; para 5, 50", e aceitar os "nãos"
- **Melhoria por etapa:** 10 → 8 apresentações; 8 → 5 acompanhamentos; fechar **2 em 10 em vez de 1** com os mesmos leads = **dobra o resultado**. O ganho está em melhorar **cada número** do funil
- **Exercício:** desenhar o funil **no papel**, etapa por etapa, e passar a melhorar cada uma. Quem tem as etapas e as taxas discriminadas já está "à frente de 90%" (afirmação do autor)

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Funil = jornada visualizada** | Desenhe as etapas; todo o time precisa entender e replicar |
| **Qualifique antes de prospectar** | Público-alvo definido; LP e formulário filtram os desqualificados |
| **Venda a dor resolvida, não a característica** | Copy e apresentação começam pela dor e pelo resultado |
| **Acompanhamento cadenciado** | Cada contato traz algo novo; construa confiança em degraus |
| **Peça a venda** | CTA direto e claro; sem "qualquer coisa me avise" |
| **Objeção: isole e confirme antes de resolver** | "Se não fosse isso, fecharíamos?" |
| **Negociar é parceria** | Cliente e vendedor contra o problema, não um contra o outro |
| **Pós-venda abre o próximo funil** | Upsell, cross-sell, recorrência e indicação |
| **Meça a taxa de cada etapa** | Compare com o seu passado; melhore um número por vez |
| **Mais topo antes de "ajustar objeção"** | Com pouco lead, o problema é prospecção, não script |

#### Aplicação na reconstrução de LP
- **LP de geração de lead para venda consultiva** (formulário/WhatsApp/agenda): a página é a **prospecção passiva**. Deve **qualificar** (pergunta de qualificação, faixa de investimento, segmento) para não encher o funil de curiosos
- **Apresentação na página = dor + resultado + diferencial**, não lista de recursos (reforça SALES.md)
- **CTA de fechamento claro:** "agendar conversa/receber proposta", com o próximo passo explícito e o prazo de resposta
- **Prove que existe acompanhamento:** confirmação imediata (e-mail/WhatsApp), o que acontece em seguida e quando; prepare a **cadência de contatos** (D0, D1, D3, D5...; ver LEAD.md)
- **Antecipe objeções na própria LP** (FAQ, garantia, comparação de preço/valor) e **registre as taxas por etapa** (visita → lead → qualificado → reunião → fechamento) para saber onde o funil vaza (seção 6)
- **Pós-venda:** inclua na entrega a página/fluxo de **indicação, upsell e recompra**

---

**Fonte**: *"Como criar um FUNIL DE VENDAS para VENDER MUITO MAIS | VENDE-C" — n-uRU6hmlhg (PT)* — 1 transcrição (auto-gerada), ~11KB. Treinado só pela transcrição (sem imagens). Estatísticas (80% após o 5º contato; "à frente de 90%") são **declarações do autor**. A cadência D0/D1/D3/D5 e os itens de "aplicação na LP" são sugestões da skill, não do vídeo.

---

### 8.3 Funil em 3 Camadas: Topo = Promessa (Lide), Meio = Explicação (Mecanismo), Fundo = Oferta
*Fonte: "FUNIL DE VENDAS" — Vxr1GiYqCn4 (Conrado Adolpho, PT, legenda automática, 10m01s)*

> Vídeo curto cuja legenda automática tem **muitas falhas** (palavras trocadas, trechos truncados). O esqueleto abaixo é o que se sustenta com segurança; detalhes do exemplo estão marcados como aproximados.

#### Modelo central
Pessoas **fora** do funil (navegando, buscando) entram quando veem uma **comunicação** (anúncio, banner, post). Cada camada tem **uma pergunta** que o visitante precisa responder "sim" para avançar:

| Camada | Função da comunicação | Pergunta que o visitante faz | Ação que faz avançar |
|--------|----------------------|------------------------------|----------------------|
| **Topo** | **Promessa / "Lide"** (o início da comunicação): mostrar a **oportunidade**, só aventar | "Quero saber mais?" | Clicar, ver o vídeo, deixar e-mail/WhatsApp |
| **Meio** | **Explicação / mecanismo**: como funciona, quebra objeções, valoriza o produto | "Isso é para mim?" | Aceitar ouvir a oferta |
| **Fundo** | **Oferta**: produto, preço, condição especial, escassez | "Quero comprar?" | Comprar |

- **Topo é simples de propósito:** explique **pouco**; algumas comunicações de topo nem explicam, só **reforçam a promessa**
- **Página do topo:** pode pedir e-mail, WhatsApp ou endereço; ou **não pedir nada** (vídeo, conteúdo), o que é mais "frio" mas ainda dá informação. Quem assistiu 3m30s de um vídeo de 4 min já está dentro do funil
- **Passar de camada exige uma ação do visitante** ("quero saber mais"): desenhe um convite claro para ela ("deixe seu e-mail e receba o infográfico", "ligue para um consultor", "quer saber como funciona?")
- **Fundo:** é onde a oferta aparece; o autor diz que é onde está "o maior mercado" (quem já está pronto)

#### As 3 grandes fases operacionais
| Fase | O que é | Exemplo |
|------|---------|---------|
| **Atração** | Juntar as pessoas no funil | Anúncios |
| **Relacionamento** | Explicar, engajar, aquecer | Conteúdo, mecanismo, e-mails/WhatsApp |
| **Conversão** | Vender | Oferta, página de vendas, mesa de vendas |
Ordem: **atrair → relacionar → vender**.

#### Exemplo usado: "palestra beneficente" (resumo aproximado)
| Camada | Comunicação |
|--------|-------------|
| **Topo (anúncio)** | Só aventa a oportunidade: "gerar de R$ 10 a 50 mil em uma semana". **Não** diz como (nem "palestra") |
| **Meio (explicação)** | Convite para saber mais → explica o **mecanismo**: reunir ~20 a 60 pessoas num local (evento grátis na rede social, convite a amigos e amigos de amigos), 1h30: **~30 min de conteúdo (problema → solução, sem falar do produto)**, depois um **pitch de vendas** |
| **Fundo (oferta)** | Apresentação do produto com **oferta especial, exclusiva e com escassez** + **mesa de vendas** |
- **Dica de naming:** "**beneficente**" em vez de "gratuita": o autor afirma que as pessoas valorizam mais, e continua sendo barata
- **Conteúdo do meio:** problema → solução, **antes** do produto (a solução "dieta boa", depois o produto que a entrega)
- **Exposição de preço:** sempre mostrar o **preço real** e a oferta especial com **escassez** naquele momento

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Uma pergunta por camada** | "Quero saber mais?" → "É para mim?" → "Quero comprar?" |
| **Topo só promete** | A comunicação inicial aventa a oportunidade; não despeja explicação |
| **Cada passo exige uma ação** | Convite explícito para avançar (clicar, deixar contato, aceitar ouvir) |
| **Explicação = mecanismo** | O meio mostra **como** a promessa se cumpre e quebra objeções |
| **Conteúdo antes do produto** | Problema → solução primeiro; o produto entra como a forma de chegar à solução |
| **Oferta com escassez e preço real** | Condição especial e clara no fundo |
| **Atrair → relacionar → converter** | Todo funil tem as 3 fases; não pule o relacionamento quando o público é frio |
| **Nomeação importa** | "Beneficente" vs. "gratuita": o rótulo altera o valor percebido |

#### Aplicação na reconstrução de LP
- **Posicione a LP na camada certa** (seção 1): se for **topo**, a página **promete** e pede **um** passo pequeno; se for **meio**, explica o **mecanismo** e responde "é para mim?"; se for **fundo**, vai direto à **oferta** com preço e escassez
- **Hero = promessa (lide)**; **seção seguinte = mecanismo**; **seção final = oferta** (reforça a estrutura de SALES.md)
- **CTA de transição** em cada camada, com linguagem de "quero saber mais" no topo e de "quero comprar" no fundo
- Ao reconstruir, **não misture** as três camadas na mesma página fria (promessa + mecanismo + oferta completa sem aquecimento), a menos que o público já esteja pronto

---

**Fonte**: *"FUNIL DE VENDAS" — Vxr1GiYqCn4 (PT)* — 1 transcrição (auto-gerada, qualidade baixa), ~8KB. Treinado só pela transcrição (sem imagens). Números do exemplo (R$ 10 a 50 mil, 20 a 60 pessoas) são **ilustrações do autor**, não verificadas. A divulgação de consultoria no fim foi omitida.

---

### 8.4 Funil na Prática: Processo Previsível e "Critérios de Passagem" entre Etapas
*Fonte: "Funil de Vendas na Prática: como estruturar um processo que vende todo dia" — 9Suilg7SufY (VENDE-C, PT, legenda automática, 6m35s)*

> **Sobreposição:** mesmo canal e mesmo esqueleto do 8.2 (prospecção → apresentação → acompanhamento → fechamento → pós-venda, com o "80% após o 5º contato"). O que este vídeo **acrescenta** está abaixo; para o detalhe das etapas e a técnica de objeções, veja o **8.2**.

#### Ideia nova 1: processo vs. tentativa e erro
- O erro que faz negócios perderem vendas todo dia: **não ter funil estruturado**. Falar com clientes aqui, mandar proposta ali e esperar que algumas vendas aconteçam = "sofrer vendas", **sem previsibilidade**
- **Contraste dos dois vendedores:**
  | Vendedor A | Vendedor B |
  |------------|------------|
  | Fala com clientes quando "aparece oportunidade" | Sabe **quantos entram**, **quantos avançam em cada etapa** e **quantos fecham** |
  | Não consegue prever | Prevê as vendas e trabalha com mais eficiência |
- O funil existe para **transformar venda em processo**; entender as etapas da jornada do cliente = controlar resultados

#### Ideia nova 2: critérios de passagem
Depois de desenhar o processo no papel, dê **um passo além**: para cada etapa, defina **o que precisa estar feito (e bem feito) para o cliente avançar à próxima**. Isso o autor chama de **critérios de passagem**.
- Servem para garantir qualidade em cada etapa e para **medir com números** o que funciona: **atividade, jeito de falar, melhor momento, melhor canal**
- Exemplos de critérios (sugestão da skill, **não do vídeo**; adapte ao negócio):
  | Etapa → próxima | Critério de passagem possível |
  |-----------------|-------------------------------|
  | Visita à LP → lead | Formulário enviado com dados qualificadores |
  | Lead → apresentação | Perfil dentro do público-alvo; dor identificada |
  | Apresentação → acompanhamento | Interesse confirmado; próximo contato agendado |
  | Acompanhamento → fechamento | Dúvidas respondidas; decisor identificado |
  | Fechamento → pós-venda | Pagamento/contrato confirmado |

#### Ideia nova 3: encontrar os "furos" do funil
- Meça a conversão de **cada etapa** (ex.: 10 → 7 apresentações → 4 acompanhamentos → 2 negociações → 1 fechamento) e **veja em qual etapa perde mais clientes**
- **Tapar furos** rende mais do que gerar mais leads: gerar demanda está "cada vez mais difícil e caro", então **trate muito bem quem já entrou** e reduza a dependência de novos leads
- **Ordem de trabalho:** (1) clareza das etapas → (2) medir cada uma → (3) melhorar a taxa de conversão etapa por etapa
- Acompanhamento: cada contato **tira dúvidas, mantém a conexão e o rapport** criados no começo; **não** espere que a apresentação já feche a venda

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Venda = processo, não sorte** | Etapas claras, números por etapa, previsibilidade |
| **Critérios de passagem** | Cada etapa tem uma "porta": só avança quem cumpre o critério |
| **Desenhar no papel antes de otimizar** | Fluxo: geração → apresentação → follow-up → negociação → fechamento → pós-venda |
| **Achar onde o funil vaza** | Comparar a conversão etapa a etapa |
| **Tapar furos antes de gerar mais demanda** | Lead está cada vez mais caro; aproveite o que já entrou |
| **Apresente benefícios e solução, não características** | Pensar na dor e no desejo do cliente |
| **Follow-up sustentado** | ~80% das vendas após o 5º contato (afirmação do autor, não verificada) |
| **Pós-venda retroalimenta** | Cliente satisfeito recompra e indica |

#### Aplicação na reconstrução de LP
- Para **cada LP**, anote seu papel no funil (seção 1) e o **critério de passagem** que ela cobra do visitante (ex.: "formulário com 3 campos qualificadores")
- Defina **o evento medido** na LP (visita → clique no CTA → lead → lead qualificado) para localizar o furo
- Inclua na entrega o **mapa do processo** (etapas + critérios + taxas-alvo) além do `index.html`

---

**Fonte**: *"Funil de Vendas na Prática: como estruturar um processo que vende todo dia" — 9Suilg7SufY (PT)* — 1 transcrição (auto-gerada), ~5KB. Treinado só pela transcrição (sem imagens). Em grande parte repete o 8.2; foram registradas só as ideias novas. A tabela de exemplos de critérios é sugestão da skill.

---

### 8.5 O Funil Low Ticket Mais Fácil: 1 Criativo + 1 Página de Vendas + Produto Barato (Leandro Ladeira)
*Fonte: "O Funil LOW TICKET Mais Fácil (Vende Há 7 Anos) | Leandro Ladeira" — b2rMw4GblwA (Hotmart, PT, legenda automática, 20m33s)*

> Palestra de evento. O trecho de **high ticket** (convidar para uma aula pelo WhatsApp, sem página nem anúncio) **foi cortado**: o vídeo termina no começo dessa parte, com uma chamada da produtora para o próximo vídeo. Aqui só há conteúdo sólido sobre **low ticket**. Resultados e números de alunos são **declarações do palestrante**, não verificados.

#### Contexto de mercado (como ele apresenta)
- Era da **velocidade**, não da intensidade: ele diz ter criado neste ano mais cursos/produtos do que nos 4 anos anteriores
- O mercado está indo **para os extremos**: menos cursos de R$ 300 a 2.000 (ainda a maior parte do faturamento da plataforma), **mais low ticket e mais high ticket**
- **Referência de comportamento:** criar um produto e **colocar para vender no mesmo dia** (a "técnica da Lu Santana")
- **Tese "ser burro é vantagem":** o otimista que age vence o analítico que faz contas e desiste; **simplicidade** (funil "para burro") sustenta o negócio há 7 anos

#### O funil (3 peças)
```
Criativo (anúncio) → Página de vendas → Compra
```
É "o funil mais fácil do mundo": **um criativo, uma página de vendas e o produto low ticket**. Sem funil elaborado (ver 8.1).

#### 1. Produto low ticket
- Exemplos: **planilha**, **mapa mental** (ex.: apostila de concurso transformada em mapa mental, que gera faturamento alto segundo ele), apostila, template
- **Prefira o formato simples ao sofisticado:** uma aluna trocou a planilha por um aplicativo "mirabolante" e as vendas pararam; voltou à planilha e voltaram. "Nerds gostam do app, o mercado compra a planilha"

#### 2. Criativo
- **Criativo = ângulo.** A primeira decisão é o ângulo, não o formato. Ângulos citados (todos produzidos com **IA**):
  | Ângulo | Ideia |
  |--------|-------|
  | **Objeto estranho** | Imagem inusitada que intriga |
  | **Jogo dos 7 erros** | Interação visual |
  | **Fofinho** | Apelo emocional forte (ex.: filhotes) |
  | **Mental negativo** | Gatilho de dor/perda |
  | **Surreal** | Exagero visual (ex.: stories "10×") |
  | **UGC** | Estilo conteúdo de usuário |
  | **Jeito errado × certo** | Comparação |
  | **Notícia** | Formato jornalístico |
  | **Checklist de comparação** | Lista visual |
  | **Meme** | Ex.: "inveja" de quem chega antes do amigo |
  | **Exagero / Quadrinhos** | Estilo ilustrado |
  | **Autoridade** | "O curso que mais vende há X anos" |
  | **"Leia a legenda"** | A imagem convida a ler o texto (ex.: "você está mais doente que seus pacientes de tanto plantão. Você pode ir pro digital") |
- **"Criativo de IA não converte" é mito**, segundo ele: mostra criativos de IA vendendo desde o primeiro dia, com ROI
- **Criativo em vídeo:** fazer **quebra de padrão** nos primeiros segundos (algo visual inesperado) e **depois explicar o que você vende**. Exemplo: um pé ("pack do pezinho") + "se não der certo vou aprender a ganhar dinheiro com produtos digitais"
- **O começo do criativo decide o projeto.** Não comece com "**oi, gente**". Exemplo contado: um criativo estava fraco (faturou ~R$ 2.000) até trocar a abertura por **um padrão visual** (um doce de leite sendo comido), e passou a faturar ~R$ 20.000
- **Explique o produto no próprio criativo:** o Érico "não entendeu" o produto até ela dizer "é para quem tem barriguinha saliente igual à sua"; depois: **R$ 2.000 investidos → 75 vendas → R$ 37.000** (números dele)
- **Você não precisa atuar bem:** encenação simples funciona (aluna que ensina cachorro a passear sem latir, com **encenação** das vizinhas fofocando). Um criativo animado "difícil e trabalhoso" não é recomendado
- Estratégia de lançamento citada: **evento pago de R$ 97** em que "a pessoa te paga para virar um lead qualificado" (lançamento pago, 3 dias, 10h–18h, com material didático e planilhas)

#### 3. Página de vendas (por tipo de produto)
| Produto | O que a página precisa |
|---------|------------------------|
| **Planilha / ferramenta / software / app** | **Vídeo curto (≈2 min) de demonstração**, **headline simples**, alguns pontos de curiosidade e **mostrar como é barato**. Não precisa de VSL mirabolante |
| **Evento** | Explica que "você cria seu produto em 3 dias" e o participante sai vendendo. Página funcional: ele diz ter vendido **mais de 19 mil ingressos** com ela, mesmo com crítica de terceiros |
| **Produto educacional (ex.: aprender a "dropar" no surf)** | **"Dor espelhada":** texto que faz a pessoa **imaginar a si mesma tentando e falhando**. "Você precisa fazer a pessoa **sentir** para comprar, mesmo sendo barato" |
| **Utilitário/óbvio** | Não precisa fazer sentir; o público já sabe que precisa (ex.: faca) |

- **Caso do vídeo de demonstração:** um aluno que ensina a decorar a "lei seca" por app **não tinha mostrado o app na página**; ao incluir um vídeo de 2 min, passou de ~R$ 25 mil/dia para mais de R$ 80 mil/dia (declaração do palestrante)
- **Erro de promessa sem explicação:** "Faça seu filho obedecer de primeira, sem gritar", por R$ 39, sem explicar **como**. Faltou **o mecanismo**
- **Botão de compra na primeira dobra:** para produto educacional **não é obrigatório**; "quem diz que precisa deve vender faca" (produto óbvio)

#### 4. Tráfego (Meta Ads), versão simples
1. **Configurar a conta** (6 passos; a Hotmart fornece o passo a passo)
2. **Instalar o pixel e integrar à plataforma de vendas**: é "copiar e colar"; o pixel é quem precisa ser inteligente, você não
3. **Subir a campanha do jeito mais fácil**, sem "escala baiana" nem estruturas complexas: "não ensino a melhor, ensino a que você vai conseguir fazer; vende igual à complicada"
4. **Subir 10 criativos** (volume de ângulos)
- Exemplo de início: uma aluna investiu **R$ 160/dia**, fez os primeiros R$ 3.000, escalou até ~R$ 23 mil/dia em poucos dias; outra, com **817 seguidores**, faturou R$ 100.000. Mensagem: **não precisa de seguidor, precisa de anúncio**

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Funil mínimo** | Criativo + página de vendas + produto barato; nada de funil elaborado no início |
| **Ângulo antes de formato** | Defina o ângulo do criativo (dor, curiosidade, comparação, humor, autoridade) |
| **Teste volume de ângulos** | ~10 criativos por campanha |
| **Quebra de padrão nos primeiros segundos** | Visual inesperado primeiro; explicação do produto depois; nunca "oi, gente" |
| **Explique o produto no criativo** | Quem vê precisa entender para quem é e o que resolve |
| **Simples vence sofisticado** | Planilha > app; encenação simples > produção complexa |
| **Demonstração em vídeo na página (ferramentas/apps)** | Vídeo curto + headline simples + preço baixo visível |
| **Dor espelhada em produto educacional** | A página faz o leitor sentir o problema; promessa sem mecanismo não converte |
| **Botão na primeira dobra depende do produto** | Óbvio/utilitário: sim; educacional: deixe a dor trabalhar |
| **Pixel + campanha simples** | Configurar, integrar, subir, voltar a olhar os números |
| **Agir rápido** | Criar, colocar para vender no mesmo dia; ajustar depois com dado |

#### Aplicação na reconstrução de LP
- **Classifique o produto** (utilitário/ferramenta × educacional × evento) e escolha o modelo de página da tabela
- **Ferramenta/app/planilha:** hero com **headline simples + vídeo de demonstração (~2 min) + preço baixo + CTA**
- **Educacional:** abra com a **dor espelhada**; explique o **mecanismo** antes do preço
- **Evento:** promessa concreta de resultado ("crie seu produto em 3 dias"), prova e ingresso barato
- **Coerência anúncio → página:** repita o **ângulo do criativo** no hero para não quebrar a promessa (seção 5)
- Liste na entrega: **ângulos de criativo sugeridos (≥ 5)**, evento do pixel (compra) e a integração com a plataforma de vendas

---

**Fonte**: *"O Funil LOW TICKET Mais Fácil (Vende Há 7 Anos) | Leandro Ladeira" — b2rMw4GblwA (PT)* — 1 transcrição (auto-gerada), ~20KB. Treinado só pela transcrição (sem imagens dos slides e dos criativos). A parte de **high ticket** foi cortada no vídeo e **não foi treinada**. Números de faturamento e casos de alunos são **declarações do palestrante**. Trechos de prova social, humor e divulgação de evento foram resumidos ou omitidos; linguagem de palco foi neutralizada.

---

### 8.6 Conteúdo para Cada Etapa do Funil (Topo, Meio, Fundo), com o Exemplo da Compra de um Carro
*Fonte: "Funil de Vendas: Como Criar Conteúdo para Topo, Meio e Fundo do Funil" — ky1p6VlzQWs (Reportei, PT, legenda automática, 6m30s)*

> Complementa o 8.3: lá o foco é **a pergunta e a ação de cada camada**; aqui é **que tipo de conteúdo produzir em cada etapa** e como saber que o lead avançou. É um conceito de marketing geral (não só infoproduto).

#### O objetivo do funil
- Gerar mais vendas e **atrair quem você não estava conseguindo atingir**. Para vender é preciso **abrir o funil**: falar com mais gente e captar mais pessoas, para ter no final quem se quer como cliente
- O funil é uma **jornada**: todo consumidor passa pelas etapas ao longo da vida. O papel do marketing é **acelerar** a descida (trazer mais gente ao topo, ajudar a entender o produto e levar até virar cliente)
- **Ritmo varia:** alguns passam em dias, outros em anos, outros **saem para outra jornada** (desistem da compra). A função é **aumentar as possibilidades** para não terminar falando com poucas pessoas
- **Diagnóstico simples:** empresas **sem lead de topo** e sem trabalho de meio e fundo costumam ter **problema de crescimento**. Pergunta de checagem: "Minha empresa faz algo de **topo**? De **meio**? De **fundo**?"

#### As etapas e o conteúdo de cada uma (exemplo: Maria quer comprar um carro)
| Etapa | Nome alternativo | Objetivo | Tipo de conteúdo | Exemplos do vídeo |
|-------|------------------|----------|------------------|-------------------|
| **Topo** | Conscientização | **Despertar** a pessoa para a solução/possibilidades. **Sem promoção, sem comparar marcas** | **Aberto, informativo e educativo**: vídeos, podcasts, posts de rede social | "Diferença de consumo entre carro elétrico e a combustão", "Como escolher o carro ideal para o meu cenário" |
| **(passagem)** | | **Capturar o contato** (e-mail e/ou telefone): vira **lead** | Isca/CTA de captura | A pessoa passa a ser um lead identificável (ou segue nas redes) |
| **Meio** | Consideração | **Comparar e ajudar na decisão**; convidar para avançar | Comparativos, guias, checklists, convite para experimentar | "Tudo o que você precisa saber para comprar seu primeiro carro", checklist de custos do carro X vs. Y, **convite para test-drive** |
| **Fundo** | Decisão | A pessoa já sabe o que quer e o preço; falta **oferta** e **ação** | Oferta, proposta, conversa comercial | Oferta, agendamento de conversa, avaliação do seminovo; no caso de consultoria, **análise/consultoria gratuita de 1h** |

- **Atenção:** "comparar veículos" é conteúdo de **meio**; **promoção e oferta** são de **fundo**. Um tema como "elétrico × combustão" pode ficar na fronteira topo/meio, mas **despertar curiosidade** já é topo
- **O test-drive abre outra jornada:** levar a pessoa à loja inicia a **jornada presencial do vendedor**, que é o fundo do funil
- **Fim do funil:** quando o cliente já pede **orçamento** ou conversa com o comercial → entra a **negociação**

#### Vale além do digital
A mesma lógica serve para **eventos** (eventos de topo, abertos, e eventos de fundo, mais **intimistas**) e para vários canais de marketing e de vendas.

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Cada etapa tem um tipo de conteúdo** | Topo educa e desperta; meio compara e ajuda a decidir; fundo oferece |
| **Topo sem oferta** | Informação aberta; promoção no topo afasta quem ainda não está pronto |
| **Capture contato na passagem** | E-mail/telefone transformam visitante em lead rastreável |
| **Convite para a próxima etapa** | O meio termina com convite concreto (test-drive, conversa, demo) |
| **Aceite tempos diferentes** | Alguns decidem em dias, outros em anos; mantenha a presença |
| **Abra o funil** | Mais pessoas no topo = mais clientes no fim |
| **Diagnostique por etapa** | "Tenho algo para topo? meio? fundo?" |

#### Aplicação na reconstrução de LP
- **Classifique a LP e o conteúdo ao redor** pela tabela: página de captura com conteúdo educativo = **topo**; comparativo/guia/depoimentos = **meio**; página de oferta = **fundo**
- **LP de topo:** conteúdo ou isca que desperta, com **formulário curto** (e-mail/telefone) e **sem oferta pesada**
- **LP de meio:** checklist/comparativo e **convite claro para o próximo passo** (agendar demo, teste, conversa)
- **LP de fundo:** oferta, prazo e ação direta; para serviços, **diagnóstico/consultoria gratuita** como porta de entrada
- Na entrega, liste **o que falta em cada etapa** (ex.: "há fundo, falta topo") usando a pergunta de diagnóstico do autor

---

**Fonte**: *"Funil de Vendas: Como Criar Conteúdo para Topo, Meio e Fundo do Funil" — ky1p6VlzQWs (PT)* — 1 transcrição (auto-gerada), ~6KB. Treinado só pela transcrição (sem imagens). Os exemplos (carro, consultoria) são os do autor; a coluna "Objetivo/Tipo de conteúdo" e a aplicação na LP organizam o que foi dito.

---

### 8.7 Funil de Infoproduto que Vende Todo Dia: Página + Vídeo + Pop-up de Captura + Upsell + Sequências de E-mail e WhatsApp
*Fonte: "Como criar um funil de vendas que vende todos os dias" — 33ZD-W2YrmY (Elton Luiz, PT, legenda automática, 8m57s)*

> Estrutura **sequencial completa** para quem já tem um produto e não sabe como fazê-lo vender todo dia. É a versão com **recuperação por mensagens** do funil direto do 8.1: tem a mesma base, com uma camada de **captura de contato antes do checkout** e **cadências longas**. Número de mensagens e prazos são **preferências do autor**, não regras.

#### Mapa do funil
```
Fontes: conteúdo orgânico (redes) + anúncios pagos
   ↓
Página de vendas (com vídeo de vendas)
   ↓ clique em "comprar"
Pop-up: nome + telefone + e-mail  (captura ANTES do checkout)
   ↓
Checkout ─── comprou ──→ Página de upsell (produto mais caro)
   │                          ├─ comprou: fim do fluxo
   │                          └─ não comprou: sequência "pós-compra" (30/60/90 dias)
   └── NÃO comprou
        ↓
   Sequência 1: 12 e-mails + 12 mensagens de WhatsApp (1 por dia), alternando
                conteúdo ↔ oferta especial
        ↓ (se comprar em qualquer ponto, volta e cai no upsell)
   Sequência 2: WhatsApp pausa 30 dias e volta; e-mail NÃO para (novo bloco de 12,
                novo tom de voz, novos incentivos)
```

#### Etapas e regras
| Etapa | O que o autor faz |
|-------|-------------------|
| **Fontes de tráfego** | Redes sociais (orgânico) e anúncios (pago): "a mesma coisa", só muda se há dinheiro. **Primeira alavanca de crescimento:** mais conteúdo/anúncio/investimento = mais gente na página |
| **Página de vendas** | Todo produto precisa de uma. Com um **vídeo de vendas** que explica o produto e eleva o nível de consciência |
| **Pop-up antes do checkout** | Ao clicar em comprar, abre **pop-up com nome, telefone e e-mail** para capturar o contato; depois segue ao pagamento. **Quem desiste do checkout já é lead recuperável** |
| **Upsell** | Quem comprou vê a oferta de um produto **mais caro** |
| **Sequência de recuperação (quem não comprou)** | **12 e-mails + 12 mensagens de WhatsApp, 1 por dia**, **alternando conteúdo e oferta especial** |
| **Oferta especial ≠ desconto** | São **condições**: +1 ano de acesso, um bônus específico, ou (se quiser) desconto. O ponto é ter **estímulos diferentes** ao longo dos 12 dias |
| **Depois dos 12 dias** | **WhatsApp:** pausa de **30 dias** e retoma. **E-mail:** não para; entra em **outra sequência de 12** com **outro tom de voz, incentivos e estímulos**, repetindo de 12 em 12 |
| **Quem comprou e recusou o upsell** | Nova sequência de **30, 60 ou 90 dias**: **e-mail diário** + **WhatsApp 1×/semana**, com estímulos para comprar o produto mais caro |
| **Quem compra em qualquer ponto** | Volta ao fluxo e cai no **upsell** |
| **Fim de linha** | Em algum momento a pessoa **bloqueia, sai ou compra** |

#### Aumentar o LTV com novos produtos (conforme o tempo)
- **Order bump:** produto extra oferecido **no checkout**
- **Downsell:** produto **mais barato** oferecido a quem recusou o upsell
- **Objetivo:** o dinheiro vem **do 1º produto + upsell** e de novos produtos que elevam o **LTV** (quanto a pessoa paga ao longo do tempo)

#### As 3 chaves para o funil funcionar (as mais difíceis)
O autor avisa que "funil é das coisas mais difíceis de implementar no digital; simples de dizer, difícil de fazer". As chaves:
1. **Oferta:** o que se entrega + o **preço** + o **discurso** que embala o produto. Exemplo: "curso de IA" vs. "**máquina de geração de conteúdo automática**"; "curso de crescer no Instagram" vs. "**metodologia validada por X pessoas** que já têm 100 mil seguidores e que leva a 100 mil inscritos em 1 ano"
2. **Anúncios**
3. **Vídeo de vendas**

#### Vídeo de vendas
- Peça central; **melhore dia a dia**
- Importa a **estrutura/roteiro com partes** que **elevam o nível de consciência rapidamente**: ao fim, a pessoa percebe **que precisa daquilo** e **que você tem o que ela precisa**
- **O tamanho não importa** (5, 10 min ou mais): o que importa é a estrutura que convence

#### Escrita das sequências
| Canal | Regra |
|-------|-------|
| **WhatsApp** | **Curto**, uma ideia rápida; pouco conteúdo |
| **E-mail** | **Liberdade para textos longos**, vários argumentos, **história que acompanha** de um e-mail ao outro (o 1º "chama" para o 2º, e assim por diante) |
| **Onde vender** | **No começo, no meio ou no fim** do e-mail; varie para não parecer sempre a mesma coisa |
| **Sensação desejada** | **Novidade** a cada e-mail, mensagem e estímulo |

#### Anúncios: variedade máxima
- Muitos formatos e cenários: **no escritório, na rua, no quarto, roupa formal e informal**
- Muitas narrativas e argumentos: **quebra de objeções**, **apresentação de oportunidades**
- **Sem medo de errar:** só se descobre o que funciona **testando muito**

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Capturar o contato antes do pagamento** | Pop-up no "comprar" recupera quem abandona o checkout |
| **Quem não comprou entra em sequência longa** | 12 mensagens/dia, depois novos blocos de 12 com novo tom |
| **Alternar conteúdo e oferta** | Evita sensação de "só querem vender" |
| **Oferta especial = condição, não só desconto** | Acesso extra, bônus, prazo |
| **WhatsApp curto, e-mail longo** | Cada canal no seu formato |
| **Variar a estrutura** | Venda no começo, meio ou fim; a história continua entre e-mails |
| **WhatsApp com pausa, e-mail contínuo** | Menos intrusivo em canal pessoal |
| **Upsell para todo comprador; estímulo contínuo para quem recusou** | 30/60/90 dias de e-mail + 1 WhatsApp por semana |
| **Aumentar LTV com bump, upsell e downsell** | Novos produtos ao longo do tempo |
| **Acertar oferta, anúncio e vídeo antes de complicar** | As 3 chaves |
| **Teste volumoso de anúncios** | Variedade de formatos e narrativas |

#### Aplicação na reconstrução de LP
- **Página de vendas com vídeo de vendas** no topo; CTA abre **pop-up de captura (nome, telefone, e-mail)** antes do checkout (e **não** perca o contato de quem fecha o pop-up e abandona)
- **Peça as páginas de apoio** na entrega: **upsell**, **downsell** e **obrigado**; defina o **order bump** do checkout
- **Escreva a cadência:** calendário de 12 dias (e-mail + WhatsApp), alternando **conteúdo e oferta especial**, e o bloco seguinte com **novo tom** (ver LEAD.md para scripts e cadências)
- **Oferta:** reescreva o **discurso** (nome do mecanismo/resultado) além de preço e entregáveis
- **Anúncios:** proponha **variações de formato e narrativa** (objeção, oportunidade, cenário)

---

**Fonte**: *"Como criar um funil de vendas que vende todos os dias" — 33ZD-W2YrmY (PT)* — 1 transcrição (auto-gerada), ~8KB. Treinado só pela transcrição (sem imagens). Quantidades (12 mensagens, 30/60/90 dias) são **preferências do autor**. A divulgação de produto no fim foi omitida. A parte de "aplicação na LP" é sugestão da skill.

---

### 8.8 Funil de Conversão Básico + Nutrição de Leads (e o Funil que Se Alimenta)
*Fonte: "O QUE É UM FUNIL DE VENDAS E COMO CRIAR O MELHOR DELES!" — IuwgrZu-DlA (Nerds de Negócios, PT, legenda automática, 10m29s)*

> A legenda automática desse vídeo está **muito corrompida** (frases quebradas, palavras trocadas, trechos sem sentido). Registrei só as ideias que se sustentam. Boa parte repete o que já está no 8.2, 8.3 e 8.6; o que **acrescenta** é a ênfase na **nutrição de leads** e no funil **que se retroalimenta**.

#### Definição e sequência
- Funil de conversão = **sequência de etapas** que vai da **prospecção/captação** de possíveis clientes até a ponta estreita, onde estão **os que realmente compram**. Serve para **qualquer negócio** (inclusive canal de YouTube e perfil de Instagram)
- **Topo:** começa com uma **chamada/promoção** que leva muita gente a clicar para saber do que se trata
- **Lead** = potencial cliente que entrou no funil. **Trabalho do funil: transformar lead em cliente**
- **Passagem:** o lead vai a um **formulário** e deixa **contato (e-mail, telefone)**. Depois disso você **tem acesso a ele**, o que é muito importante adiante
- **Chamada para ação (CTA):** mais abaixo no funil, você **pede que a pessoa faça algo** (clique, inscreva-se, compre)
- **Analogia do próprio vídeo:** o título e a capa atraem (topo), o conteúdo prende (meio), e **no fim vem o pedido** (inscrever-se). "Isso também é um funil"

#### Taxa de conversão (com ressalva)
- O autor cita uma pesquisa estrangeira com **média de conversão de e-commerce de ~4,3%** e diz que o valor varia por segmento. **Não verificado**; a legenda também está confusa nesse trecho. Use apenas como lembrete de que **é preciso comparar com um benchmark do seu nicho** (ver seção 6)
- **Diagnóstico:** se o funil está feito e **cada etapa executada**, mas não converte, o que costuma faltar **não é um erro**, e sim **nutrição**

#### Nutrição de leads (a ideia nova)
- **Não basta prospectar e capturar:** é preciso **nutrir o relacionamento** com o lead e **engajá-lo**
- **Por quê (segundo o autor):** a maioria dos leads (**"mais de 70%" em uma pesquisa estrangeira citada; não verificado**) **simplesmente não está preparada para comprar** naquele momento, ou não tem dinheiro ou intenção real. Então é preciso trabalhar antes
- **O que é nutrir:** **passar confiança** e **entregar conteúdo/valor**, ouvir o lead (pesquisa, análise de dados), entender **o que ele quer e precisa** e **não só empurrar o link da próxima etapa**
- **Efeitos:** **fideliza** o futuro cliente e **aumenta a chance** da 1ª compra e das seguintes
- **Exemplo no vídeo:** o canal entrega muito conteúdo gratuito para converter o espectador em inscrito, "uma bola de neve" ("assim funciona o marketing digital: entregar valor para ter algo em troca")

#### O funil que se retroalimenta
- Depois da compra, as etapas extras formam um **segundo funil**, que pode **voltar ao primeiro**
- **Upsell** (produto/serviço mais caro) e **cross-sell** (vários produtos/serviços): "o cliente chega por causa de uma coisa e **fica por causa de outra**"
- **Meta:** identificação do cliente com a marca, com o cliente **fazendo propaganda de graça**. Para isso é preciso **entregar muito**, ter **engajamento** e **um produto bom que resolve a dor**

#### Funil vs. venda rápida
- O autor compara "jogar um vídeo com propaganda rápida" com um **funil de verdade**; a diferença é passar de **vender 1 produto** a **vender centenas** por cobrir **toda a jornada**
- Afirma ter participado de lançamentos de **7 e até 8 dígitos**, e diz que é "trabalho árduo" com **estratégia e um bom produto**, para a pessoa **perceber que funcionou** (o 2º lançamento rende mais por isso). Declaração do autor, **não verificada**

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Funil vale para qualquer negócio** | Inclusive conteúdo (YouTube/Instagram): atrair → prender → pedir |
| **Capture o contato** | Passagem por formulário, para ter como falar com o lead depois |
| **Nutra antes de vender** | A maioria não está pronta; entregue valor e confiança |
| **Ouça o lead** | Pesquisa/dados para saber o que ele quer e precisa |
| **Cada etapa executada e ainda assim não converte?** | Provável falta de nutrição |
| **O cliente vira o topo do próximo funil** | Upsell, cross-sell e indicação realimentam |
| **Produto bom sustenta o funil** | Sem entrega, o funil não se repete |

#### Aplicação na reconstrução de LP
- Na LP de **captura**, planeje **o que acontece depois do formulário**: sequência de **nutrição** (conteúdo, prova, perguntas ao lead), não só um e-mail de "obrigado"
- Inclua **pergunta/pesquisa curta** (ex.: "qual seu maior desafio?") no formulário ou na página de obrigado para **ouvir o lead**
- Na página de **obrigado** (ou de confirmação), abra o **segundo funil**: upsell/cross-sell ou indicação
- Para scripts e cadências de nutrição, ver **LEAD.md** e os exemplos de 12 dias no **8.7**

---

**Fonte**: *"O QUE É UM FUNIL DE VENDAS E COMO CRIAR O MELHOR DELES!" — IuwgrZu-DlA (PT)* — 1 transcrição (auto-gerada, **qualidade muito baixa**), ~8KB. Treinado só pela transcrição (sem imagens). Números (4,3%, 70%, 7 a 8 dígitos) são **declarações do autor** ou citações de pesquisa não identificada; **não foram verificados**. Divulgação de curso foi omitida.
