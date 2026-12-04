# Passagem de contexto: skill landing-page-rebuilder

Branch de trabalho: `claude/serene-maxwell-1p5f2e` (commitar e dar push direto nela; o usuário autorizou). Status: **fechada**.
Arquivos: `.claude/skills/landing-page-rebuilder/` (SKILL.md, SALES.md, DESIGN.md, FUNIL.md, LEAD.md). Responder sempre em português.

## Estado atual

Skill concluída e fechada. Todos os treinamentos foram incorporados e a revisão de consistência foi feita.

| Arquivo | Estado |
|---------|--------|
| `SKILL.md` | **Atualizado.** Índice do treinamento, tabela "quem é dono de cada assunto", checklist com alertas de LGPD e de declarações de autor |
| `SALES.md` | Vendas + low ticket, 7 princípios de percepção. Sem mudanças nesta rodada |
| `DESIGN.md` | **Treinamento concluído.** Seção 2 com ponteiro para a seção 3. Seção 3: 3.1 a 3.15 e 3.15-B |
| `FUNIL.md` | **Treinamento concluído.** Seção 8: 8.1 a 8.8. Nota de divisão com LEAD.md |
| `LEAD.md` | **Treinamento concluído.** Seção 9: 9.1 a 9.10. Nota de agrupamento no topo da seção |

### Índice resumido
- DESIGN 3.1 a 3.15 (3.15-B = expressões do After Effects reconstruídas, não testadas no AE)
- FUNIL 8.1 a 8.8
- LEAD 9.1 a 9.10 (9.7 tem baixa relevância e não entra nas entregas)

## Pendências

Nenhuma. Decisões tomadas:
- Títulos do DESIGN.md padronizados: 3.1 a 3.15 são todos `##`, e os subtítulos são `###`
- Pedidos de raspagem ou envio em massa (9.2, 9.6, 9.7, 9.10): a skill não bloqueia nem proíbe. Apenas informa os riscos (termos de uso, LGPD)
- Vídeo `Ud_hP2raTmk` (playlist PLR8vwzPMSh98): sem legenda, descartado

## Como testar a skill (próxima sessão)

1. Abrir uma nova seção e pedir: "analisa essa landing: <URL>" (use uma LP real de baixa complexidade)
2. Conferir a Fase 1: a análise cita copy, estrutura, funil, captura, oferta e identidade visual?
3. Conferir a Fase 2: a reconstrução usa as 6 camadas da SKILL.md e aponta as seções certas (FUNIL 8.x, LEAD 9.x, DESIGN 3.x)?
4. Conferir a Fase 3 e o checklist da SKILL.md item por item
5. Anotar o que faltou ou ficou genérico e, se for o caso, registrar aqui como nova pendência

## Método de trabalho (como cada vídeo foi treinado)

1. Pegar a legenda pelo **Apify**, ator `johnvc/YoutubeTranscripts`, com a ferramenta `mcp__General_agent__call-actor` (precisa carregar o schema com ToolSearch: `select:mcp__General_agent__fetch-actor-details,mcp__General_agent__call-actor,mcp__General_agent__get-dataset-items`). Entrada: `{"youtube_url": "<URL>", "languages": ["pt","en"], "include_metadata": true}`, `waitSecs: 45`. Depois `get-dataset-items` com `fields=title,language_code,is_generated,duration_human,channel_name,non_timestamped`
2. O YouTube bloqueia o IP do container; **não** usar yt-dlp. Se não houver legenda em en/pt, olhar `available_transcripts` (alguns só têm híndi)
3. Vídeos longos (>100KB de legenda): o resultado é salvo em arquivo; salvar o texto no scratchpad e ler em blocos com Read
4. Treinar **só pela transcrição** (sem ver frames). Para ver o visual seria preciso uma chave gratuita do Gemini (aistudio.google.com/apikey); o usuário ainda não forneceu
5. Escrever a subseção no arquivo certo, em português, no formato: título + `*Fonte: "<título>" — <id> (<canal>, <idioma>, legenda automática, <duração>)*` + conteúdo + **Princípios Extraídos** (tabela) + **Aplicação na reconstrução de LP** + rodapé `**Fonte**` com limitações
6. **Honestidade nas fontes:** marcar como "declaração do autor, não verificada" qualquer número de faturamento, conversão ou estatística; marcar o que é sugestão da skill e o que é reconstruído (prompts, expressões, nomes de ferramentas distorcidos pela legenda); neutralizar linguagem de palco e cortar divulgação de curso
7. Commitar e dar push a cada vídeo, com o rodapé de atribuição:
   ```
   Claude-Session: https://claude.ai/code/session_01Hgip5XMWLLhqNWbvT2s2ct
   ```
   (Sem identificador de modelo na mensagem de commit, conforme as regras da sessão.)
8. **Preferência do usuário:** economizar tokens. Ele manda um link por vez; responder em poucas linhas (o que foi treinado, onde, ressalvas) e esperar o próximo. Avisar quando um vídeo for de pouca relevância ou repetir o conteúdo (registrar só o novo e apontar para a seção existente)

## Segurança

O usuário anexou nesta sessão um arquivo de **cookies do YouTube** (sessão logada). **Não foi usado** e não deve ser usado nem copiado. Recomendar que ele saia da conta no navegador de origem para invalidar os cookies.
