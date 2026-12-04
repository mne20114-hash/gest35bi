# Passagem de contexto: skill landing-page-rebuilder

Branch de trabalho: `claude/serene-maxwell-1p5f2e` (commitar e dar push direto nela; o usuário autorizou).
Arquivos: `.claude/skills/landing-page-rebuilder/` (SKILL.md, SALES.md, DESIGN.md, FUNIL.md, LEAD.md). Responder sempre em português.

## Estado atual

| Arquivo | Estado |
|---------|--------|
| `SKILL.md` | Fluxo em 3 fases, checklist e referências. **Ainda não atualizado** com o treinamento novo |
| `SALES.md` | Vendas + low ticket, 7 princípios de percepção. Sem mudanças nesta rodada |
| `DESIGN.md` | **Treinamento de Web Designer 3D concluído.** Seções 3.1 a 3.7 (anteriores) + 3.8 a 3.15 e 3.15-B (novas). O usuário disse que terminou o Web Designer 3D |
| `FUNIL.md` | **Treinamento concluído.** Seção 8, subseções 8.1 a 8.8. O usuário disse que terminou o funil |
| `LEAD.md` | **Treinamento em andamento.** Seção 9, só a 9.1 feita (prospecção, lead time, indicação, base inativa, passo a passo B2B) |

### Índice das subseções novas
- DESIGN: 3.8 exploded view por frames · 3.9 GLB + Three.js · 3.10 clone MacBook (React/R3F/GSAP) · 3.11 hero cinematográfico + MCP + som + QA · 3.12 método ScrollCraft · 3.13 UI em vidro (After Effects) · 3.14 plataforma de IA no Antigravity · 3.15 UI "smooth" (After Effects) · 3.15-B expressões do AE reconstruídas (não são do autor, não testadas no AE)
- FUNIL: 8.1 direto + remarketing · 8.2 processo comercial · 8.3 3 camadas (promessa/mecanismo/oferta) · 8.4 critérios de passagem · 8.5 low ticket (Ladeira) · 8.6 conteúdo por etapa · 8.7 funil de infoproduto com cadências de 12 dias · 8.8 nutrição de leads
- LEAD: 9.1 prospecção

## Pendente

1. **LEAD.md:** o usuário vai mandar mais links (captação de leads). Cada vídeo vira 9.2, 9.3...
2. **Fechamento da skill** (quando o usuário avisar que terminou o LEAD):
   - Atualizar `SKILL.md`: referências e checklist, para refletir o treinamento (DESIGN 3.8–3.15, FUNIL 8.1–8.8, LEAD 9.x). Remover/atualizar frases como "base inicial" e "a preencher"
   - Em `DESIGN.md`, seção 2 ("Web Designer 3D, só base"): considerar um ponteiro para 3.8–3.15
   - Revisão final de consistência entre os 6 expertises (sobreposição entre FUNIL 8.2/8.4/8.7/8.8 e LEAD)
3. Vídeo `Ud_hP2raTmk` (playlist PLR8vwzPMSh98): **sem legenda, descartado**.

## Método de trabalho (como cada vídeo foi treinado)

1. Pegar a legenda pelo **Apify**, ator `johnvc/YoutubeTranscripts`, com a ferramenta `mcp__General_agent__call-actor` (precisa carregar o schema com ToolSearch: `select:mcp__General_agent__fetch-actor-details,mcp__General_agent__call-actor,mcp__General_agent__get-dataset-items`). Entrada: `{"youtube_url": "<URL>", "languages": ["pt","en"], "include_metadata": true}`, `waitSecs: 45`. Depois `get-dataset-items` com `fields=title,language_code,is_generated,duration_human,channel_name,non_timestamped`
2. O YouTube bloqueia o IP do container; **não** usar yt-dlp. Se não houver legenda em en/pt, olhar `available_transcripts` (alguns só têm híndi)
3. Vídeos longos (>100KB de legenda): o resultado é salvo em arquivo; salvar o texto no scratchpad e ler em blocos com Read
4. Treinar **só pela transcrição** (sem ver frames). Para ver o visual seria preciso uma chave gratuita do Gemini (aistudio.google.com/apikey); o usuário ainda não forneceu
5. Escrever a subseção no arquivo certo, em português, no formato: título + `*Fonte: "<título>" — <id> (<canal>, <idioma>, legenda automática, <duração>)*` + conteúdo + **Princípios Extraídos** (tabela) + **Aplicação na reconstrução de LP** + rodapé `**Fonte**` com limitações
6. **Honestidade nas fontes:** marcar como "declaração do autor, não verificada" qualquer número de faturamento, conversão ou estatística; marcar o que é sugestão da skill e o que é reconstruído (prompts, expressões, nomes de ferramentas distorcidos pela legenda); neutralizar linguagem de palco e cortar divulgação de curso
7. Commitar e dar push a cada vídeo, com o rodapé de atribuição:
   ```
   Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
   Claude-Session: https://claude.ai/code/session_01Hgip5VaCWUk3dp25YPTFuW
   ```
8. **Preferência do usuário:** economizar tokens. Ele manda um link por vez; responder em poucas linhas (o que foi treinado, onde, ressalvas) e esperar o próximo. Avisar quando um vídeo for de pouca relevância ou repetir o conteúdo (registrar só o novo e apontar para a seção existente)

## Segurança

O usuário anexou nesta sessão um arquivo de **cookies do YouTube** (sessão logada). **Não foi usado** e não deve ser usado nem copiado. Recomendar que ele saia da conta no navegador de origem para invalidar os cookies.
