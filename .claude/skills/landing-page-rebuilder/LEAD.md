# Skill de Converter Lead

> Lead é pessoa com interesse, não cliente. Converter lead é **reduzir o tempo e o atrito entre o interesse e a decisão**. Esta skill cobre três momentos: capturar bem, responder rápido e nutrir até a compra.
>
> Status: base inicial + treinamento concluído (seção 9, subseções 9.1 a 9.10).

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

## 9. Treinamento — Vídeos de Referência

> Frameworks extraídos de vídeos fornecidos pelo usuário (captação, velocidade de resposta, qualificação, cadências, recuperação). Cada vídeo vira uma subseção 9.x. Para **cadência de recuperação por e-mail e WhatsApp**, veja também FUNIL.md, seção 8.7.
>
> **Agrupamento:** 9.1 e 9.9 são os guias de prospecção B2B (9.9 aprofunda 9.1). 9.2, 9.6 e 9.10 tratam de montar listas com ferramentas (9.2 manual; 9.6 e 9.10 com IA e Apify; 9.10 complementa 9.6). 9.3, 9.4 e 9.8 tratam de qualificar na origem (anúncio, objetivo de campanha, formulário). 9.5 é captação orgânica. 9.7 tem baixa relevância e não deve entrar nas entregas. Para o funil e os critérios de passagem, ver FUNIL.md 8.2 e 8.4.

### 9.1 Prospecção: Volume de Atividade, Lead Time, Indicação, Base Inativa e o Passo a Passo B2B
*Fonte: "Tá faltando cliente? Essa é a melhor forma de prospectar | Thiago Concer" — w-zDbEIuuQk (PT, legenda automática, 10m01s)*

> Palestra de vendas sobre **gerar oportunidades** (prospecção). Cobre os dois lados: **inbound** (quem levanta a mão) e **outbound** (prospecção ativa). Números citados são **declarações do palestrante**, não verificados.

#### Ideias-base
| Ideia | O que o autor diz |
|-------|-------------------|
| **Prospecção é o oxigênio da venda** | Vender é trabalhar com **oportunidades**; só "pinga venda" se há gente entrando. Prospectar mais = vender mais |
| **Oferta é a 1ª lei de vendas** | Quem **faz oferta** vende muito mais que quem não faz (ele cita ~35% a mais). **Falta de oferta** é o problema da maioria das empresas |
| **Volume de atividade não se negocia** | Primeiro garanta o **volume** necessário para o número acontecer; **depois** melhore script e gatilhos. Em uma mesma empresa, um vendedor fazendo 50 atividades e outro fazendo 8 é **anomalia**; o de menor volume vende menos, por mais habilidoso que seja |
| **Atividade tem teto** | O dia tem 24 horas; volume resolve muito, mas não resolve tudo. Combine com técnica |
| **Prospecção também é marketing** | Cada contato (mensagem, visita, ligação) **torna você e sua marca conhecidos**; a 2ª vez é mais fácil que a 1ª, e assim por diante. "Quantas pessoas ouvem seu nome e sua história por dia?" |
| **Venda é um jogo por etapas** | E se vence atuando em cada etapa (ver FUNIL.md, 8.2 e 8.4) |

#### Inbound: o lead time (tempo de resposta)
- Empresas gastam em tráfego e **demoram a atender** quem levanta a mão (o lead clica e vai ao WhatsApp, e responde-se "em 1 ou 2 dias")
- **Dado citado:** responder em até **4 minutos** daria **~4× (400%) mais chance** de conectar do que responder após **1 hora**. (Estatística do palestrante, **não verificada**; a direção é coerente com a seção 2 desta skill)
- **"Lead time longo"**: o lead **esfria**, abre o concorrente em outra aba. Produto, preço e equipe bons **não salvam** a venda se a resposta é lenta
- Com **CRM cheio** (nome, telefone, data da última compra) e loja/atendimento vazio: **ligue e mande oferta**. "Olhe o celular como um caixa eletrônico lotado de dinheiro". **Se você não mandar, não vende**

#### Outbound: prospecção ativa (ligar, visitar, mandar mensagem)
**Passo a passo (B2B, e a 1ª etapa vale para B2C):**
| # | Etapa | Como |
|---|-------|------|
| 1 | **Perfil de cliente ideal (ICP)** | Segmentação: **tamanho da empresa, segmento, região, faturamento, nº de funcionários**. Se já há base, use os **clientes da curva A** (os que mais compram, pagam melhor e dão mais margem) e observe segmento, forma de pagamento, crédito. Sem ICP o marketing sai caro e a mensagem "não casa" |
| 2 | **Geração de lista** | **A 2ª coisa mais importante.** Prospecção é a atividade mais desagradável (rejeição **dói**), e o cérebro foge da dor: sem lista pronta o vendedor trava, vai tomar café. Com lista, faz-se 40 a 50 contatos por dia em vez de 4 a 6 |
| 3 | **Ferramentas de lista** | Por exemplo: ferramentas de dados de contato e de prospecção e o LinkedIn; **extrator do Google Maps** (plugin gratuito que baixa nome e telefone de negócios por região). Os nomes na legenda estão distorcidos |
| 4 | **Canal** | Quem define é o **ICP**: onde o cliente responde (LinkedIn, Instagram, ligação, presencial). Ex.: no agro, "se eu não bater na porta, o cara não abre" |
| 5 | **Mensagem / script** | Uma por canal (e-mail ≠ telefone); também definida pelo ICP |
| 6 | **Meta de prospecção** | Defina meta de **atividades e oportunidades**, não só de venda |

- **Livro citado para canais:** *Traction* (**19 canais** para conseguir leads); a lista serve de exercício com a equipe
- **Indicação:** cita que ~**91%** dos clientes indicariam, mas só ~**11%** dos vendedores pedem indicação (números do palestrante, não verificados). Quem chega por indicação ("quem mandou foi o Fernando") tem **muito mais peso** do que a abordagem fria
- **Base ativa, inativa e ex-clientes:** vender mais aos **mesmos clientes** (e aos inativos) é a maior mina. Exemplo: corretora com 32 produtos em que ~95% dos clientes têm só um e o menos lucrativo; ao ligar para os **melhores clientes** oferecendo os outros produtos, eles dizem "nem imaginava"

#### Gestão por atividade, não por cobrança de resultado
- **Venda é consequência**; atue na **causa** (atividades). Reunião para **cobrar venda** é a mais ineficiente, "como lembrar alguém que ele precisa emagrecer"
- Olhe o **faturamento por último**; olhe **atividades** e **oportunidades** do período, cruze com o **tempo de ciclo** e obtenha um **forecast**
- Reunião de vendas deve ter **indicador, atividade e compromisso**, e não "motivação" em grito

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Volume primeiro, refinamento depois** | Garanta a quantidade de contatos; só então otimize script e gatilhos |
| **Responda o lead em minutos** | Lead time curto; automatize a 1ª resposta |
| **Lista pronta tira o atrito do outbound** | Gere a lista antes de ligar |
| **ICP define tudo** | Canal, mensagem e onde investir em marketing |
| **Use a base que você já tem** | CRM, inativos e ex-clientes recebem oferta |
| **Peça indicação** | Poucos pedem; indicação converte mais que frio |
| **Meta de atividade, não só de resultado** | Controle a causa; venda é consequência |
| **Faça oferta** | Sem oferta explícita não há venda |

#### Aplicação na reconstrução de LP
- **Página de captura = inbound.** Garanta a **resposta imediata**: confirmação automática + 1ª mensagem personalizada em ≤ 5 min (seção 2)
- **Formulário que coleta o que o ICP exige** (segmento, porte, cargo, região) para qualificar (seção 3) e **definir o canal**
- Na página de **obrigado**, **peça indicação** ("conhece alguém que precise?") e ofereça a próxima ação
- **Plano de reativação da base:** inclua na entrega uma mensagem de oferta para **clientes inativos/ex-clientes** (CRM) apontando para a nova LP
- Registre as **metas de atividade** (contatos/dia, respostas, reuniões) ao lado das métricas da seção 7

---

**Fonte**: *"Tá faltando cliente? Essa é a melhor forma de prospectar | Thiago Concer" — w-zDbEIuuQk (PT)* — 1 transcrição (auto-gerada), ~9KB. Treinado só pela transcrição (sem slides). Números (35% a mais com oferta, 4 min → 400%, 91% × 11% de indicação) são **declarações do palestrante**, não verificados. Nomes de ferramentas aparecem distorcidos na legenda. Linguagem de palco foi neutralizada.

---

### 9.2 Geração de Lista de Prospecção com Google Maps, Instagram e IA (ChatGPT)
*Fonte: "Como Gerar Leads Ilimitados Para Prospecção Utilizando ChatGPT" — Lo_lYsxWhR0 (Victor Peixoto, PT, legenda automática, 13m10s)*

> Complementa a 9.1 (etapas 2 e 3, "geração de lista" e "ferramentas"). Mostra **como** montar a lista: copiar resultados de busca, colar numa IA e receber uma tabela pronta para CRM. Nome "Turbo" e a assistente paga citada são divulgação do autor e foram descartados.

#### Método (declarado pelo autor)
| # | Passo | Detalhe |
|---|-------|---------|
| 1 | **Escolher o segmento** | Profissionais de serviço (médico, advogado, dentista, nutricionista, psicólogo). Motivo do autor: dá para **agregar valor rápido** e o cliente **percebe** esse valor |
| 2 | **Buscar** | **Google Maps**: "dentista em [cidade]" (bom para WhatsApp e ligação). **Instagram via Google**: busca do tipo `instagram.com` + termo de contato (WhatsApp) + profissão (bom para WhatsApp, ligação e e-mail) |
| 3 | **Ampliar a busca** | Extensão de navegador de **rolagem infinita** para listar várias páginas de resultado de uma vez, em vez de paginar |
| 4 | **Copiar tudo** | Selecionar toda a página (Ctrl/Cmd+A), copiar, colar no chat da IA |
| 5 | **Prompt de formatação** | Pede uma **tabela** com colunas fixas e 3 regras: ordem **decrescente por nº de avaliações**; **descartar** quem não tem telefone; **sem duplicatas** (vale a 1ª ocorrência) |
| 6 | **Variar** | Repetir por **segmento × cidade** |
| 7 | **Importar no CRM** | Baixar a tabela e iniciar a **cadência** |

- **Colunas, Google Maps:** número, nome, empresa, telefone, nº de avaliações, nota em estrelas
- **Colunas, Instagram:** nome, empresa, telefone, link do Instagram, e-mail
- O prompt exato não aparece na legenda (o autor o leu na tela); acima está a **descrição** dele, não o texto literal

#### Cadência e script
- **Cadência** = etapas definidas de antemão (ex.: 1ª ligar, 2ª e-mail, 3ª mensagem, ligar de novo), cada uma com **script/modelo de abordagem**
- Motivo: registrando o que foi enviado em cada etapa, você descobre **o que funciona** e ajusta
- Falha comum apontada: gerar boas oportunidades e **não gerar conexão (rapport)**. Pensar, enquanto a IA formata, em cadência ideal, rapport e **provas sociais** disponíveis para aquele nicho
- A IA também pode gerar **mensagem inicial personalizada** (nome + segmento) e **sequência de follow-up** por segmento. O autor mostra isso numa assistente própria (paga); o mesmo resultado sai com um prompt seu

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Lista pronta tira o atrito** | A IA transforma texto bagunçado em tabela em segundos; já é a "etapa 2" da 9.1 |
| **Ordene por sinal de tração** | Nº de avaliações como proxy de negócio ativo (**sugestão do autor**; não prova intenção de compra) |
| **Regras explícitas no prompt** | Colunas, ordenação, descarte e deduplicação evitam lixo na lista |
| **Segmento com valor percebido rápido** | Escolha nicho em que o ganho é visível logo |
| **Lista sem cadência não vende** | Cada contato precisa de etapa, canal e script |
| **Personalize a 1ª mensagem** | Nome + segmento, pelo menos |

#### Aplicação na reconstrução de LP
- **Entrega opcional de outbound:** junto com a LP, entregar (a) o **prompt de formatação** adaptado ao ICP do cliente, (b) a **cadência** (etapas × canal) e (c) a **mensagem inicial** apontando para a nova LP
- A LP é o **destino da cadência**: o link deve levar a uma página que repete a promessa da mensagem (mesma linguagem do segmento), com formulário mínimo (seção 1)
- Rastrear a origem (UTM por canal: Maps, Instagram, ligação) para saber qual **canal** converte, na linha da seção 7

#### Ressalvas
- **LGPD/privacidade:** telefone e e-mail de negócios são dados pessoais quando identificam uma pessoa. O vídeo não trata disso. Ao contatar por WhatsApp/e-mail, informe a origem do contato, ofereça **descadastro** e siga as regras da plataforma. Copiar resultados em massa pode ferir os **termos de uso** do Google/Instagram: **alerta da skill**, não do autor
- Dados copiados da página precisam ser **conferidos**: a IA pode errar ou inventar campos faltantes (**sugestão da skill**)
- A extensão de rolagem infinita e a busca por Instagram são **dependentes da interface atual** e podem mudar

---

**Fonte**: *"Como Gerar Leads Ilimitados Para Prospecção Utilizando ChatGPT" — Lo_lYsxWhR0 (PT)* — 1 transcrição (auto-gerada), ~10KB. Treinado só pela transcrição (sem ver a tela). Sem números de resultado citados. Divulgação de assistente paga e de outras aulas cortada. Alertas de LGPD/termos de uso são da skill.

---

### 9.3 Captar Lead Qualificado: Custo por Venda, Criativo como Segmentação e Análise de Dados
*Fonte: "Como Captar Leads Qualificados em 2026 (Guia Completo e Atualizado)" — 3tloEGD3tEg (João Lima | Tráfego Pago, PT, legenda automática, 12m25s)*

> Visão de **gestor de tráfego** sobre captação para vendas. Reforça as seções 1 e 7 e a 9.1: aqui o foco é **atrair** o lead certo (anúncio e página), antes de nutrir. Números de mercado e de carteira de clientes são **declarações do autor, não verificadas**. Divulgação de curso e de agência cortada.

#### Tese
| Ideia | O que o autor diz |
|-------|-------------------|
| **Lead pelo lead não faz sentido** | Mil leads e 10 vendas é pior que 200 leads e 20 vendas. Capturar sem qualificar é "rasgar dinheiro" |
| **O lead ficou mais caro** | Exemplo dele: lead de R$ 2 virou R$ 6; com a mesma verba (R$ 1.000), 500 leads viram ~166. Para ter os mesmos 500, gasta-se R$ 3.000 (R$ 2.000 a mais) |
| **Causas citadas** | CPM em alta (exemplo: de R$ 5 para R$ 20 a cada mil impressões); novo imposto sobre anúncios da Meta no Brasil (ele cita **12,15%**, **não verificado**); mais concorrência todo ano; atenção dividida (eleição, Copa, feriados) |
| **Regra 20/80** | ~**20%** do resultado vem da **segmentação do gerenciador** (interesses, públicos, lookalike); ~**80%** vem de **criativos** e **análise de dados**. Proporção é **opinião do autor**, não medida |

#### Como qualificar (segundo o autor)
1. **Segmentação do gerenciador o mais simples possível**: sem exclusões e ultrassegmentação; vários interesses e públicos personalizados juntos. Mexer pouco aqui
2. **O criativo é a segmentação**: diga **para quem é** nos **3 primeiros segundos** (vídeo), na **headline** e em destaque na imagem. Exemplos dele: "atenção, pais de crianças de até 5 anos"; "exclusivo para engenheiras e arquitetas". Mesmo assim entra gente fora do perfil, mas é o melhor filtro
3. **Analise por público e criativo quem vira venda**, não quem dá lead barato
4. **Evite o público Advantage+ para captar leads**: na experiência dele traz lead barato e raramente qualificado (funcionou em 1 cliente de uma carteira grande; ele cita ~R$ 500–700 mil/mês de mídia). Para outros objetivos, "é outra história". **Depende do momento e da conta**; vale como hipótese a testar

#### Exemplo de análise (do autor)
| | Público A | Público B |
|---|-----------|-----------|
| Custo por lead | R$ 5 | R$ 8 |
| Conversão lead → venda | 1% | 2,5% (usa 3% na conta) |
| Custo de 100 leads | R$ 500 | R$ 800 |
| **Custo por venda** | **R$ 500** | **~R$ 320 (2,5%) ou ~R$ 267 (3%)** |

Conclusão: o público mais caro por lead (B) vence **por venda**. Observação da skill: ele alterna 2,5% e 3% na fala; usei os dois para mostrar o intervalo.

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Meça custo por venda, não por lead** | Confirma a seção 7 ("lead barato que não compra é caro") |
| **Filtre no anúncio e na página** | A mensagem diz para quem é e para quem não é |
| **Criativo > segmentação fina** | O texto e a imagem fazem a triagem antes do clique |
| **Cruze público × criativo × venda** | Só dá para decidir com dado de venda, não de lead |
| **Qualificação pesa mais com lead caro** | Quanto maior o CPL, menos espaço para lead fraco |

#### Aplicação na reconstrução de LP
- **Headline e 1ª dobra com o "para quem é"** na primeira linha, igual ao primeiro segundo do vídeo. Repita a **mesma frase do anúncio** (continuidade de mensagem)
- **Filtro na própria página:** seção "Para quem é / para quem não é" e 2–3 perguntas de qualificação no formulário (seção 3), sem exagerar nos campos
- **UTM por público e criativo** em todos os links, e o **ID do lead** levado até a venda no CRM, para calcular custo por venda
- **Taxa de conversão da LP** (seção 7) é a variável que muda a conta do exemplo A × B: melhorar a LP reduz o custo por venda sem mexer no anúncio
- Entrega sugerida: lista de **3 variações de abertura de criativo** (primeiros 3 segundos) que chamem o público certo da LP

---

**Fonte**: *"Como Captar Leads Qualificados em 2026 (Guia Completo e Atualizado)" — 3tloEGD3tEg (PT)* — 1 transcrição (auto-gerada), ~10KB. Treinado só pela transcrição. Números (CPL R$ 2→6, CPM R$ 5→20, imposto 12,15%, 20/80, verba da carteira, resultado do Advantage+) são **declarações do autor, não verificadas**. A tabela A × B é exemplo hipotético dele. A divisão entre 2,5% e 3% é da fala. Divulgação de curso e de agência cortada.

---

### 9.4 Leads de Campanha de Mensagem: Por que Chegam Desqualificados e a Página Intermediária
*Fonte: "A MELHOR ESTRATÉGIA PARA GERAR LEADS QUALIFICADOS" — 3a2aTUxRVIw (Filipe Detrey, PT, legenda automática, 10m54s)*

> Mesmo tema da 9.3 (qualificar na origem), agora para **campanhas de clique para WhatsApp/Direct**. Conteúdo para quem já anuncia; interessa à skill pela **página intermediária**, que é exatamente o que ela reconstrói. Afirmações são **experiência do autor** (testes em clientes, sem dados mostrados) e dependem da interface do Meta no momento da gravação.

#### Diagnóstico (do autor)
- O algoritmo de IA da plataforma é **literal**: entrega o que o objetivo pede. Com objetivo de **engajamento + "maximizar o número de conversas"**, chegam muitas conversas **baratas** e muitos "leads fantasmas" (clicam, não respondem ou não compram)
- Observação sobre a plataforma: orçamento no nível da campanha estaria entregando melhor que no conjunto (**afirmação dele**)

#### Três saídas, da mais simples à mais forte
| # | Saída | Como funciona | Observação |
|---|-------|---------------|------------|
| 1 | **IA/automação no atendimento inicial** | Agente de IA (do próprio WhatsApp ou ferramenta de automação) atende e **qualifica** antes de o comercial entrar | Útil quando há **alto volume** de conversas baratas; economiza tempo com "fantasmas" |
| 2 | **Trocar o objetivo da campanha** | Campanha de **vendas** ou **leads** com destino em mensagem: o algoritmo busca gente **mais pronta para comprar**. Melhor ainda: otimizar por **conversão** (exige pixel e um evento no fim da conversa, ex.: link de cadastro ou avaliação que dispara a conversão) | Só trocar para vendas com "maximizar conversas" já melhora um pouco, mas o algoritmo continua literal |
| 3 | **Página no meio do caminho** | Anúncio → **página** (captura de dados **ou** botão para WhatsApp) → conversa. A página recebe mais informação e **vídeo** do produto | **A mais eficiente segundo ele**, mas pede mais estrutura |

#### Exemplo numérico (hipotético, do autor)
| | Clique direto no WhatsApp | Via página intermediária |
|---|---------------------------|---------------------------|
| Conversas/dia | 100 | 20 |
| Potenciais clientes | ~10 (10%) | ~18 (90%) |

O volume cai, a **qualidade sobe**. Ele diz ter reduzido o volume em todos os clientes testados. **Números ilustrativos, não medição.**

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **A plataforma otimiza o que você pede** | Objetivo "conversas" traz quem conversa, não quem compra |
| **Uma etapa de informação filtra curioso** | Página com explicação/vídeo antes do contato |
| **Menos conversas, mais qualificadas** | Julgue pelo custo por venda e pela taxa de aproveitamento (9.3), não pelo nº de conversas |
| **Evento no fim da conversa devolve sinal** | Um link ao final (cadastro, avaliação, checkout) alimenta a otimização |
| **Qualifique antes do humano** | Triagem automática ou formulário antes da conversa |

#### Aplicação na reconstrução de LP
- **Se a LP original leva a um botão de WhatsApp direto:** a reconstrução deve **explicar a oferta antes do botão** (promessa, prova, FAQ, vídeo curto) e só então liberar o contato. Combine com 2–3 perguntas de qualificação (seção 3)
- **Botão com mensagem pré-preenchida** (`wa.me/...?text=`) contendo a **origem/oferta**, para o atendimento já saber qual página e público originou o lead
- **Disparar evento de conversão** (pixel) ao clicar no WhatsApp ou ao enviar o formulário, e um evento mais forte em etapa posterior (ex.: cadastro/avaliação enviada). **Sugestão da skill** que aplica a ideia do autor
- Conversão da LP (visita → clique) pode **cair** de propósito; avalie pela taxa **conversa → venda** (seção 7)
- Entrega: texto da 1ª resposta automática de qualificação (3 perguntas curtas) para a IA/atendimento

---

**Fonte**: *"A MELHOR ESTRATÉGIA PARA GERAR LEADS QUALIFICADOS" — 3a2aTUxRVIw (PT)* — 1 transcrição (auto-gerada), ~9KB. Treinado só pela transcrição (sem ver a tela). O exemplo 100→20 conversas é **ilustrativo do autor**. Comportamento da plataforma e do orçamento por campanha são **afirmações dele**, não verificadas, e podem ter mudado. Divulgação de curso e pedidos de inscrição cortados. Linha sobre mensagem pré-preenchida e eventos de pixel são da skill.

---

### 9.5 Gerar Leads no Instagram sem Tráfego Pago: Bio, Oferta no Conteúdo, Live, Isca e Direct
*Fonte: "COMO GERAR LEADS NO INSTAGRAM: 5 MELHORES ESTRATÉGIAS PARA AUMENTAR AS CONVERSÕES DO SEU NEGÓCIO!" — cLgkIf_1AR4 (Rodrigo Vences, canal Stint Educação, PT, legenda automática, 11m18s)*

> Captação **orgânica** em redes sociais: o lead nasce no perfil, no conteúdo, na live e no Direct, e só depois vai para a página. Na legenda, "lead" aparece muitas vezes distorcido como "vídeo"; o sentido foi reconstruído pelo contexto. O título diz 5 estratégias, mas o autor percorre 6 passos mais tráfego pago. Números são **declarações do autor, não verificadas**; divulgação da plataforma de cursos cortada.

#### Tese
- **Lead** = pessoa que "levanta a mão" (pergunta preço, pede informação), em qualquer canal: WhatsApp, e-mail ou Direct
- Antes de buscar mais seguidores, **venda para quem já te segue**: "se você não consegue vender para 80 pessoas, não venderá para 80 mil". Argumento do autor, sem dados

#### Os passos
| # | Passo | O que fazer |
|---|-------|-------------|
| 1 | **Clareza na bio** | Bio, destaques e posts fixados = 1ª impressão. O visitante deve pensar "isso é para mim". Dizer **o que vende e para quem**, não só "faça seu pedido no WhatsApp". Ele cita que ~**60%** de quem vê um anúncio clica no **perfil** antes do anúncio (declaração dele, não verificada). Ex.: ele separa por estágio do público (quem quer começar, quem não lucra, quem quer manter) |
| 2 | **Oferta dentro do conteúdo** | No fim de cada post, em vez de "curta, comente e compartilhe", **oferecer algo**: "comente 'eu quero' que mando o link/material no Direct". Abre **conversa direta** com a pessoa |
| 3 | **Live** | Dá 30–60 min de atenção e **eleva o nível de consciência** sobre o produto (muita gente segue e não entende o que você vende). Ele cita ~100–150 pessoas em live sem divulgação (**declaração dele**). Dá o exemplo de loja de roupas: provador ao vivo com modelo; nos intervalos, conta a história da loja e tira dúvidas. Faça com público pequeno também |
| 4 | **Isca magnética** | Material que dá motivo para conversar: ex.: nutricionista oferece **livro de receitas** (e não plano alimentar). "Comente e eu envio"; quem comenta entra no Direct e a conversa começa |
| 5 | **Direct sem fechar o ciclo** | Quando o lead pergunta "como funciona" e você só responde, a conversa morre. **Termine sempre com uma pergunta** para reabrir |
| 6 | **Caixinha de perguntas para captar WhatsApp** | Gere curiosidade ("vou liberar condição especial para poucos") e peça o WhatsApp na caixinha, com promessa de contato em até 1 hora (exemplo dele). Quem deixa o número tem **muito interesse** |
| 7 | **Tráfego pago** (fecha o vídeo) | Usar "de maneira estratégica". Cita curso próprio com custo "< R$ 1 por seguidor novo" (**declaração dele**, divulgação, sem detalhe) |

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Aproveite a audiência que já existe** | Antes de gastar para crescer, ofereça a quem já te segue |
| **O perfil é uma landing page** | Bio, destaques e fixados dizem o que, para quem e o próximo passo |
| **Todo conteúdo termina em oferta/CTA de conversa** | Substitui "curta e compartilhe" por "comente X que eu envio" |
| **Isca específica abre conversa** | Material pequeno e útil, ligado ao produto principal |
| **Conversa que termina com pergunta continua** | Evita o "obrigado" que encerra |
| **Atenção longa educa** | Live/vídeo longo faz o lead entender o produto antes de perguntar o preço |

#### Aplicação na reconstrução de LP
- **O link da bio é o destino:** a LP deve falar a **mesma frase da bio e da isca** (continuidade de mensagem) e abrir com "para quem é". Para o tráfego de "comente X", entregue uma **página de entrega da isca** curta, com formulário mínimo (seção 1) ou botão de WhatsApp com mensagem pré-preenchida
- **Isca como lead magnet:** a skill pode **sugerir o lead magnet** (guia, receitas, checklist, modelo) coerente com a oferta, na linha da seção 1
- **Página de obrigado:** convidar a **entrar na conversa** (Direct/WhatsApp) e fazer uma **pergunta** na 1ª mensagem, aplicando o passo 5 (seção 2 e seção 4: esqueleto de WhatsApp já termina com pergunta)
- **Origem rastreada:** UTM ou código por canal ("bio", "post X", "live") para saber o que gera lead (seção 7)
- Entrega opcional: 3 **CTAs de final de post** (ex.: "comente QUERO") e 1 pergunta de reabertura do Direct, adaptados ao nicho

#### Ressalvas
- **Pedir WhatsApp na caixinha e ligar/mandar mensagem** é tratamento de dado pessoal: informar a finalidade e permitir sair (LGPD), como na 9.2. **Alerta da skill**, não do autor
- Funciona melhor com audiência já existente. Para negócio sem seguidores, combine com 9.1 (prospecção ativa) e 9.2 (lista)
- Regras e recursos do Instagram (live, caixinha, comentários automáticos) mudam; confira antes de depender deles

---

**Fonte**: *"COMO GERAR LEADS NO INSTAGRAM: 5 MELHORES ESTRATÉGIAS PARA AUMENTAR AS CONVERSÕES DO SEU NEGÓCIO!" — cLgkIf_1AR4 (PT)* — 1 transcrição (auto-gerada), ~10KB. Treinado só pela transcrição. Números (60% clicam no perfil, 100–150 em live, < R$ 1 por seguidor, 900 vídeo-aulas) são **declarações do autor, não verificadas**. "Vídeo" na legenda foi lido como "lead". Divulgação de plataforma de cursos cortada. Alerta de LGPD e sugestões de lead magnet, UTM e CTAs são da skill.

---

### 9.6 Geração de Lista com Claude + Apify (evolução da 9.2)
*Fonte: "Como Gerar Leads Ilimitados Para Prospecção Utilizando Claude" — nhR_8D4xP7A (Victor Peixoto, PT, legenda automática, 8m22s)*

> Mesmo autor e mesmo objetivo da **9.2**; troca o "copiar e colar no ChatGPT" por um **assistente de IA conectado a um serviço de extração de dados**. Pouco conteúdo novo: registrado só o que acrescenta. Na legenda, "Cloud" = Claude e "Appify" = Apify. Plataforma própria do autor e links de afiliado foram cortados.

#### O que muda em relação à 9.2
| 9.2 (manual) | 9.6 (automatizado) |
|--------------|--------------------|
| Buscar no Maps/Instagram, copiar a página, colar no chat | O assistente **executa a extração** por um "ator" (extrator pronto) e já devolve os dados |
| Uma fonte por vez | **Cruza fontes** (Google Maps, Instagram, LinkedIn, base por tecnologia, ex.: lojas de uma plataforma de e-commerce) e **enriquece** o contato |
| Lista pronta | **Lista + contexto** para personalizar e-mail e WhatsApp (ex.: histórico do LinkedIn) |

#### Passo a passo (descrito pelo autor)
1. Instalar o **aplicativo desktop** do assistente (ele não tem certeza de que o plano gratuito basta; sugere considerar um plano pago)
2. Criar conta no serviço de extração (ele cita **US$ 5 de crédito grátis**, **declaração dele**) e copiar o **token de API** nas configurações
3. No aplicativo, em **conectores**, adicionar o serviço, colar o token, salvar e **ativar** (erro comum: deixar desativado)
4. Testar perguntando se a API está conectada
5. Na loja de extratores, escolher o ator (ex.: Google Maps, LinkedIn, Instagram), copiar o nome e pedir: "use este ator para buscar [segmento] em [cidade]". O assistente pede os **inputs** do extrator
6. Pedir também, na mesma conversa: **sequência de mensagens**, **cadência ideal** e dados complementares. Se não souber o que perguntar, pergunte ao assistente **o que deveria saber antes de enviar a mensagem**

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Corte etapas manuais** | Extração + tratamento + cadência na mesma conversa |
| **Cruzar fontes dá contexto** | Mais contexto = mensagem personalizada, não genérica |
| **Pergunte à IA o que falta** | Peça o que saber antes de abordar |
| **Teste com crédito pequeno antes de escalar** | Volume alto justifica plano pago |

#### Aplicação na reconstrução de LP
- Igual à 9.2: a LP é o **destino da cadência**. Com dados enriquecidos, a skill pode sugerir **variações de abertura por segmento** e uma **mensagem inicial** que leva à página
- Nenhuma mudança no HTML da LP; muda só o **material de apoio** entregue (lista, cadência, mensagens)

#### Ressalvas
- Cobrança por uso do serviço de extração e termos de uso das plataformas de origem: **conferir antes de usar em volume**
- **LGPD:** enriquecer dados de pessoas (LinkedIn, Instagram) amplia o risco. Informe a origem, ofereça descadastro e colete só o necessário. Alerta da skill (ver 9.2)
- Ressalva operacional: a lista extraída precisa de **conferência** (erros, telefones repetidos ou inválidos). Sugestão da skill
- Interface de conectores e planos muda com frequência

---

**Fonte**: *"Como Gerar Leads Ilimitados Para Prospecção Utilizando Claude" — nhR_8D4xP7A (PT)* — 1 transcrição (auto-gerada), ~5KB. Treinado só pela transcrição (sem ver a tela). Detalhes do vídeo: o URL veio com parâmetro de tempo (`t=342s`), mas a transcrição foi lida inteira. Sem números de resultado. Divulgação de plataforma própria e links de afiliado cortada. Alertas de LGPD e de conferência são da skill.

---

### 9.7 Lista de Perfis por Seguidores/Comentários e Grupos (baixa relevância; usar com cautela)
*Fonte: "COMO GERAR 1000 LEADS GRÁTIS EM 5 MINUTOS" — m2eAkyV3vdk (Athos IA, PT, legenda automática, 5m42s)*

> **Pouco aproveitável pela skill.** Parte da ideia é boa (público de **influenciador do nicho** como filtro de interesse), mas o método é **coleta em massa de perfis de terceiros** seguida de mensagem fria. Registrado para completude; **não incorporar às entregas** sem as ressalvas abaixo. Divulgação de consultoria e de solução de envio automático cortada.

#### O que o vídeo mostra
| # | Passo | Detalhe |
|---|-------|---------|
| 1 | **Achar um influenciador do nicho** | Com 10 mil+ seguidores, cujo público seja o ICP (9.1). Ex.: para quem vende a empreendedores, um perfil de negócios; para fitness, um perfil fitness |
| 2 | **Escolher um post recente** | Coletar quem **comentou** (ou curtiu) |
| 3 | **Extensão gratuita de raspagem de tabela** ("Instant Data Scraper") | Rolagem automática; o plugin identifica a lista; ao parar, copia a coluna com os **links dos perfis** para uma planilha |
| 4 | **Repetir** | Em 10 ou 20 posts, para somar volume. No exemplo: ~**128 perfis em menos de 1 minuto** (declaração dele) |
| 5 | **Facebook: grupos do setor** | Buscar o setor → aba grupos → abrir um grupo → aba pessoas → mesmo processo com **membros** |
| 6 | **Abordar** | Mensagem para cada perfil (ele vende uma automação de envio, cortada) |

- O título promete **1000 leads qualificados em 5 min**; a demonstração mostra **~128 perfis por post**, e a "qualificação" é só **ter comentado num perfil do nicho**. Isso é **sinal de interesse fraco**, não lead qualificado (**avaliação da skill**)

#### O que aproveitar
| Ideia | Uso |
|-------|-----|
| **Público de influenciador/grupo como proxy do ICP** | Escolha de onde **anunciar, comentar e criar conteúdo**; ótima para **pesquisa de público** da LP (linguagem, dores, objeções nos comentários) |
| **Grupos do setor como lugar de presença** | Participar e ajudar, sem spam, para ganhar indicação (ligação com 9.1) |

#### Ressalvas (alertas da skill, não do autor)
- **Termos de uso:** raspagem automática e mensagens em massa costumam violar as regras do Instagram/Facebook e podem levar a **bloqueio de conta**
- **LGPD e privacidade:** perfis e nomes são **dados pessoais**; contato frio sem base legal, sem informar a origem e sem descadastro é **risco jurídico e de reputação**
- **Qualidade:** quem comentou num post de terceiro **não pediu contato**; a taxa de resposta tende a ser baixa e a abordagem pode queimar a marca
- **Alternativa mais segura (e já na skill):** lista de empresas/profissionais (9.2, 9.6), indicação e base própria (9.1), isca e conteúdo (9.5)

#### Aplicação na reconstrução de LP
- **Nenhuma na página.** Usar apenas a **pesquisa de público** (comentários de perfis do nicho) para refinar **headline, dores e objeções** da LP e do anúncio (9.3)
- Se o usuário pedir envio em massa por esse método, **avisar dos riscos** antes de montar cadência

---

**Fonte**: *"COMO GERAR 1000 LEADS GRÁTIS EM 5 MINUTOS" — m2eAkyV3vdk (PT)* — 1 transcrição (auto-gerada), ~4KB. Treinado só pela transcrição. Número citado (~128 perfis) é **declaração do autor**, em uma demonstração. Perfil de pessoa usado como exemplo no vídeo omitido de propósito. Divulgação cortada. Ressalvas de termos de uso, LGPD e qualidade são da skill.

---

### 9.8 Funil como Peneira: Anúncio + Formulário com Perguntas Qualificadoras
*Fonte: "A MELHOR ESTRATÉGIA PARA GERAR LEADS QUALIFICADOS | FACEBOOK ADS" — cBymB95_fiM (Matheus Bressan, PT, legenda automática, 17m41s)*

> **Repete em boa parte** as seções 9.3 (criativo como segmentação) e 9.4 (objetivo da campanha, página no meio). Registrado só o que é novo ou o que muda a prática do formulário. Divulgação de serviço e de parceria cortada. Opiniões do autor, sem dados de resultado.

#### Ideias novas
| Ideia | O que o autor diz |
|-------|-------------------|
| **Funil como peneira** | Anúncio (topo) → clique (meio) → formulário, WhatsApp ou LP (fundo). **Quanto mais etapas e perguntas, mais qualificado o lead e mais caro o custo por lead**, porque muita gente desiste. Funciona pela "resiliência" do lead e pelas perguntas em si |
| **Formulário com perguntas de múltipla escolha** | O próprio lead percebe se aquilo é para ele. Exemplo dele (serviço de gestão de tráfego): nome, WhatsApp, e-mail, Instagram, empresa, **faturamento mensal (faixas)** e **se já investiu em tráfego pago** |
| **Aviso "não garante aprovação"** | O formulário abre dizendo que é uma **aplicação** avaliada, o que aumenta a seriedade e filtra |
| **Filtrar depois do envio** | Com as respostas, contata **só quem tem perfil**; economiza tempo |
| **Anúncio como 1º filtro, formulário como 2º** | O anúncio diz **para quem é** (ex.: "empresário que fatura mais de R$ 30 mil/mês, já investe em tráfego e não tem resultado"); vídeo filtra melhor que imagem (**opinião dele**) |
| **Segmentação aberta + criativo específico** | Sem interesses no conjunto; quem segmenta é o criativo, e o **pixel** aprende com quem converte (explicação simplificada do autor). Campanha "capenga" pode melhorar com o tempo, sem deixá-la dando prejuízo |
| **Citar a cidade** | Nome da cidade no anúncio/imagem chama atenção e pode aumentar a qualificação (negócio local) |
| **Objetivos para testar** | **Tráfego** traz curioso/aleatório; **engajamento por mensagem** traz quem gosta de conversar (nem sempre compra); **cadastro**: "maximizar cadastros" vs "maximizar **cadastros de conversão**" (quem tende a converter depois); **vendas**: lead de WhatsApp mais forte, mas exige pixel e evento de conversão, "mais complicado" |
| **Formulário instantâneo vs. externo** | O da plataforma preenche dados automaticamente (pode vir **errado**; use pergunta própria para telefone); o externo é mais personalizável. **Testar os dois** |
| **Lead caro ≠ lead bom** | Custo alto pode vir de **anúncio ruim** (imagem fraca, fala fraca), não de qualificação |
| **Ressalva do autor** | Para cliente que valoriza **volume**, formulário longo pode não ser adequado; pode ser melhor ir direto ao WhatsApp |

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Cada etapa filtra** | Decida **quanto atrito** o negócio aguenta: volume (poucas perguntas) × qualidade (mais perguntas) |
| **Pergunte o que separa comprador de curioso** | 2–4 perguntas objetivas: faturamento/porte, experiência prévia, urgência, orçamento |
| **Anúncio e formulário filtram juntos** | O texto do anúncio promete o mesmo público que o formulário confirma |
| **Frase de seriedade** | "Avaliamos cada aplicação" muda o perfil de quem preenche |
| **Anúncio ruim encarece o lead** | Qualidade criativa vem antes de culpar o público |

#### Aplicação na reconstrução de LP
- **Formulário em dois níveis (sugestão da skill):** campos de contato primeiro; depois 2–4 **perguntas de múltipla escolha** (faixa de faturamento/porte, já usou solução parecida, prazo). Salvar o contato mesmo se a pessoa abandonar as perguntas
- **Decidir o atrito pelo modelo de venda:** venda consultiva/ticket alto → mais perguntas e texto "aplicação sujeita a avaliação"; low ticket ou volume → formulário mínimo (seção 1)
- **Pontuação simples** (quente/morno/frio, seção 3) calculada pelas respostas, com a ordem de contato definida por ela
- **Continuidade com o anúncio:** repetir o "para quem é" do anúncio na 1ª dobra (9.3)
- Não esconder o preço/escopo para forçar o preenchimento: o filtro funciona por **clareza**, não por cansaço do lead (**sugestão da skill**)

---

**Fonte**: *"A MELHOR ESTRATÉGIA PARA GERAR LEADS QUALIFICADOS | FACEBOOK ADS" — cBymB95_fiM (PT)* — 1 transcrição (auto-gerada), ~12KB. Treinado só pela transcrição (sem ver a tela). Sem números de resultado; o exemplo de formulário e o público de R$ 30 mil/mês são ilustrativos do autor. Comportamento do algoritmo e do pixel é explicação simplificada dele, não verificada. Pontos que se repetem com 9.3 e 9.4 foram resumidos. Divulgação cortada. Os itens da seção "Aplicação na reconstrução de LP" são da skill.

---

### 9.9 Guia de Prospecção B2B: Mapear o Cliente, Cadência, Objeções e Meta pelo Funil Reverso
*Fonte: "O Guia Completo de Prospecção De Clientes [2025] - (PASSO A PASSO + EXERCÍCIO)" — fyTdt7DV5mI (Victor Peixoto, PT, legenda automática, 24m40s)*

> Mesmo autor das 9.2 e 9.6, em formato de **guia de processo comercial** (agência B2B). Complementa a **9.1** (ICP, lista, canal, meta de atividade). Registrado o que é novo. Afirmações como "98% mais fácil" e faturamento recorrente da agência são **declarações do autor, não verificadas**. Nomes de ferramentas aparecem distorcidos na legenda. Divulgação de mentoria cortada.

#### Método
| Etapa | O que fazer |
|-------|-------------|
| **1. Mapear o cliente** | Antes de abordar: modelo (físico, digital ou híbrido), tipo de negócio (rede, franquia, escola, padaria), **jargões do setor**, **dores reais** (a raiz, não o sintoma), o que dizem dele no Google/avaliações, notícias, **eventos recorrentes do setor**, presença no LinkedIn. Objetivo: comunicar-se com **assertividade e empatia** |
| **2. Tomadores de decisão e influenciadores** | Em muitos setores a 1ª conversa é com **secretária ou gerente**, e só depois com o dono. Exemplo do autor (setor de pedras ornamentais): secretária → gerente de marketing/comercial → dono. Saber isso antes reduz ansiedade e melhora o roteiro |
| **3. Canal** | Pela experiência dele, **ligação fria** rende mais; testa também Direct, WhatsApp e **e-mail** (ferramentas de envio em sequência, com plano gratuito de até ~300 e-mails/dia, **dado dele, desatualizado e não verificado**) |
| **4. Regras da ligação** | **Energia e intensidade** (transmite segurança) e **sorriso na voz**; anotar tudo e **gravar/revisar** as ligações |
| **5. Volume e taxas** | Medir quantas ligações geram quantas reuniões para **calibrar a agenda** |
| **6. Objeções e descartes** | Manter um **documento de objeções**: cada objeção vira um contorno; todo lead descartado tem **motivo registrado** (sem orçamento, fechou com concorrente) para ajustar a abordagem e mapear concorrentes |
| **7. Proposta de valor clara** | Dizer o **resultado** (aumentar faturamento, reduzir conta de energia, criar processo comercial) e o **mecanismo** (como). Sem isso o cliente pergunta "o que você quer fazer aqui?" |
| **8. Vários contatos** | Nunca um contato só: pela "curva de consciência" (5 níveis), cada contato aproxima o lead da decisão |
| **9. Origem da lista** | **Google** primeiro (também mostra concorrentes e quem anuncia), mais redes sociais (Instagram, LinkedIn) e ferramentas de dados de contato como complemento. "Melhor feito que perfeito": comece pelo gratuito em vez de adiar |
| **10. Objetivo do contato** | **Agendar a reunião**; só nela se investiga a fundo (cita o método SPIN) e se conduz ao fechamento |
| **11. Script por canal** | E-mail: mais espaço para explicar; WhatsApp/Direct: **chamar a atenção** e levar a uma ação. Não reutilizar a mesma mensagem |

#### Meta por funil reverso (exemplo do autor)
| Nível | Conta |
|-------|-------|
| **Objetivo** | 3 clientes fechados por mês |
| **Taxa dele na época** | 30 reuniões para 3 clientes (≈10%) |
| **Atividade** | 600 ligações/mês para 30 reuniões (≈5%) = **~27 ligações/dia** (≈ 3–4 h) e mais ~27 mensagens/dia no WhatsApp |
| **Rotina** | Meta mensal → semanal → **diária na agenda** |

Taxas são do **caso dele**; cada negócio deve medir as suas. Conselho: seja realista e não se compare com números alheios.

#### Exercício final (proposto pelo autor)
1. Definir **um setor** e pesquisar a fundo (como fala, dores, eventos, decisores) 2. Escrever **um script por canal** 3. **Gravar/anotar** as ligações e melhorar o discurso 4. Definir a meta pelo funil reverso

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Conheça o cliente antes de falar** | Pesquisa de setor/dores guia mensagem **e a LP** |
| **Mapear quem decide** | Mais de uma pessoa pode influenciar a compra |
| **O objetivo do 1º contato é a reunião** | O CTA mede o passo seguinte, não a venda |
| **Registre objeções e motivos de descarte** | Vira base de FAQ e melhorias |
| **Volume calculado de trás para frente** | Meta de venda → reuniões → contatos/dia |
| **Proposta de valor com resultado + mecanismo** | Base da headline e da promessa |

#### Aplicação na reconstrução de LP
- **B2B com ligação/reunião:** a LP deve ter **um único CTA: agendar reunião/diagnóstico** (calendário embutido ou formulário curto), com **expectativa clara** do que acontece na call
- **Mapa de dores e jargões do setor** vira a linguagem da headline, das dores e do FAQ; os **motivos de descarte** viram seção de objeções (SALES.md)
- **Prova específica do setor** (casos do mesmo nicho) e menção a **eventos/entidades do setor**, quando houver
- **Se há mais de um decisor**, incluir seção "para enviar ao seu sócio/gerente" (resumo curto e botão de compartilhar), **sugestão da skill**
- Entrega: o **funil reverso** preenchido (meta → reuniões → contatos/dia) junto com a cadência, ao lado da seção 7

#### Ressalvas
- **LGPD e regras de contato frio** (ligação, WhatsApp, e-mail): ver alertas da 9.2; ligação fria B2B tem **regras de consumo e de telemarketing** que variam por país/setor, **verificar antes de escalar** (alerta da skill)
- O guia assume **equipe e rotina de ligação**; negócios pequenos podem priorizar o que já tem (9.1: base, indicação)

---

**Fonte**: *"O Guia Completo de Prospecção De Clientes [2025] - (PASSO A PASSO + EXERCÍCIO)" — fyTdt7DV5mI (PT)* — 1 transcrição (auto-gerada), ~22KB. Treinado só pela transcrição (a tela e o documento de objeções não foram vistos). Números (98% mais fácil, faturamento recorrente da agência, 300 e-mails/dia grátis, taxas 10% e 5%) são **declarações do autor, não verificadas**; o funil reverso é o caso dele. Divulgação de mentoria cortada. Seção de aplicação na LP e ressalvas jurídicas são da skill.

---

### 9.10 Claude + Apify com Briefing do Negócio e Filtros de Perfil (complemento da 9.6)
*Fonte: "Como conectar Claude + Apify e gerar 100 leads qualificados no automático" — Z0VnVbgciXc (Matheus Santos, PT, legenda automática, 11m35s)*

> **Repete a 9.6** (instalar o app, token de API, conector, ativar, testar). Registrado só o que é novo: o **briefing** que guia a busca, os **filtros** e a **abordagem**. O prompt do autor está num link na descrição e **não aparece na legenda**; o texto foi **fornecido pelo usuário** e está resumido abaixo, em "O prompt". Na legenda, "cloud" = Claude e "APIFI/Payfi" = Apify.

#### O que acrescenta
| Ideia | Detalhe |
|-------|---------|
| **Prompt-briefing antes da busca** | Um prompt faz o assistente **perguntar** ao usuário antes de buscar: o que vende, **diferencial**, nicho, **localização**, **porte**, perfil de renda (ex.: acima de R$ 40 mil/mês), mais informações do público, **filtros de exclusão**, **tempo mínimo de atividade**, **quantidade de leads**. Quem não quiser, não responde |
| **Quanto mais contexto, melhor o lead** | O autor afirma que, sem contexto ("quero leads de fotografia"), a busca é genérica |
| **Filtros por critério verificável** | Exemplo dele: infoprodutores com mais de ~20 mil seguidores no Instagram **sem site ou com link da bio fraco**; outro teste: médicos para venda de automação. Diz ter conferido que **todos** os retornados batiam com o perfil (teste dele, **não verificado**) |
| **Saída em tabela** (Excel) | O assistente devolve a planilha |
| **Custo** | Testou no plano gratuito; estimou **~US$ 0,28 para ~100 leads** (conta aproximada, ele mesmo diz "chute"; na fala também aparece "0,028" por lead, valor inconsistente). **Cobrança por uso e limite mensal** do plano gratuito |
| **Cuidado com WhatsApp** | Se o contato for **pessoal**, não abordar; se for da **empresa**, Instagram ou e-mail, vale abordar. Evite **spam** |
| **Abordagem diferente** | Entregar **uma prévia gratuita** (feita com IA em minutos) que gera valor e **convida para reunião/consultoria**, por e-mail ou Direct |

#### O prompt (fornecido pelo usuário; estrutura resumida)
**Papel:** especialista em prospecção com scraping (Apify), conectado ao conector já instalado. **Regra central:** antes de qualquer busca, **fazer todas as perguntas e aguardar as respostas, sem pular nem assumir nada**.

| Bloco | Perguntas |
|-------|-----------|
| **1. Sobre o prospector** | Com o que trabalha; quais serviços oferece; diferencial ou oferta principal |
| **2. Lead ideal** | Nicho; localização (cidade, estado ou Brasil todo); porte (MEI, pequena, média, autônomo); já tem presença digital ou **justamente quem não tem** |
| **3. Público do lead** | Quem é o cliente do lead (faixa etária, renda, perfil), para filtrar leads com **poder de compra** |
| **4. Filtros de qualidade** | Tempo mínimo de atividade (padrão: 1 ano, com CNPJ, Instagram ou site indexado); quantidade; filtros de exclusão (ex.: sem franquias, sem site bonito, < 500 seguidores) |

**Busca (após as respostas):** extratores do Google Maps (telefone, site, endereço, avaliações), perfis do Instagram (bio, seguidores, e-mail e link da bio), pesquisa do Google (sites e contato), páginas do Facebook (quando fizer sentido) e LinkedIn (B2B/liberais, "respeitando limites").

**Campos por lead:** nome, nicho confirmado, telefone, WhatsApp (se identificável), e-mail, Instagram, site/LP, cidade/estado, **tempo de atividade estimado** (data do perfil, 1ª avaliação, registro do domínio), seguidores, nº e nota de avaliações e **Observação** (ex.: "sem site", "bio fraca", "perfil desatualizado"; vira argumento de venda).

**Regras de qualidade:** só leads com **≥ 1 ano comprovável**; priorizar quem tem **≥ 1 canal direto** (telefone ou e-mail); registrar os **pontos fracos** da presença digital; excluir perfis **inativos** (sem post há 6+ meses, negócio fechado).

**Entrega:** tabela (CSV/planilha), **ordenada por relevância** (mais dados de contato primeiro), pronta para CRM.

**Observações da skill sobre o prompt:**
- É um bom modelo de **briefing**: fecha o ICP (9.1) antes de gastar crédito e cria a coluna **Observação**, que vira a **abertura da mensagem** e da prévia
- O campo "**WhatsApp (se identificável)**" pede só o que for **publicamente disponível**; combine com o cuidado do autor: **não abordar número pessoal** (use contato comercial, e-mail ou Instagram)
- "Tempo de atividade" é **estimativa por proxies** (data do perfil, 1ª avaliação, domínio): confira por amostra
- Pede **LinkedIn** "respeitando limites": cheque os **termos da plataforma** (9.2, 9.7)
- O prompt **não trata de LGPD, origem do contato nem descadastro**: acrescente na cadência (9.2)

#### Princípios Extraídos
| Princípio | Aplicação |
|-----------|-----------|
| **Briefing completo vira filtro** | Oferta, diferencial, ICP, porte, local e exclusões antes da busca |
| **Critério verificável** | Seguidores, ausência de site, tempo de atividade: confirmáveis em segundos |
| **Dor visível = gancho** | "Sem site/LP boa" é um motivo concreto para abordar quem vende LP |
| **Prévia gratuita antes da reunião** | Mostrar algo pronto abre a conversa melhor que um pitch |
| **Contato da empresa, não pessoal** | Canal profissional reduz risco e rejeição |

#### Aplicação na reconstrução de LP
- Para quem **vende a reconstrução de LPs** (agência/freelancer): esta skill faz a **"prévia gratuita"** da abordagem: analisar a LP do prospect e entregar uma versão reconstruída ou um relatório curto como isca. O filtro "sem site ou LP fraca" encontra quem precisa
- **A LP de destino** do contato: foco em **agendar reunião** (9.9) e mostrar a prévia
- Entrega opcional: **prompt-briefing** adaptado ao negócio do cliente (campos acima) e **mensagem inicial** que cita a prévia

#### Ressalvas
- **Custos e limites** do serviço de extração e dos planos do assistente: o autor **não testou** o plano gratuito do assistente; confira antes de depender
- **LGPD, termos das plataformas, contato frio:** ver 9.2, 9.6 e 9.9. Criar e enviar **prévia sobre o negócio de um terceiro** sem pedir é possível, mas **não use marca ou conteúdo dele de forma que sugira vínculo ou autorização** (alerta da skill)
- A interface de conectores muda; o autor relata erro na 1ª instalação resolvido **reiniciando o app**

---

**Fonte**: *"Como conectar Claude + Apify e gerar 100 leads qualificados no automático" — Z0VnVbgciXc (PT)* — 1 transcrição (auto-gerada), ~10KB. Treinado só pela transcrição (sem ver a tela nem o prompt). Resultados (leads conferidos, ~100 leads, custo) são **declarações do autor, não verificadas**. Divulgação e pedidos de inscrição cortados. A aplicação à venda de LPs e os alertas são da skill.
