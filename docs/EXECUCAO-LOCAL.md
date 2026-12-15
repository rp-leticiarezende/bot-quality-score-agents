# Execução LOCAL dos agentes do BQS (desde 15/12/2026)

Motivo: as rotinas em nuvem (e o AWS AgentCore MCP Gateway, commit `12ec141`) deixaram de funcionar. Os mesmos agentes e prompts agora rodam no **Claude Code do computador da Letícia**, abrindo este repositório (`C:\Users\leticia.rezende\bqs_repo`) como pasta de trabalho.

## O que mudou (e o que não mudou)
- **Prompts, SQL, regras e saídas: iguais.** Mesmos arquivos `data/<chave>/latest.json`, `history.json`, `dia/AAAA-MM-DD.json`, mesma cópia no Drive e mesmas mensagens.
- **`tools:` removido** do cabeçalho de todos os agentes: eles herdam os conectores da sessão (os nomes mudam por máquina; o prefixo `mcp__AWS_AgentCore_MCP_Gateway__` não existe mais). Cada agente acha a ferramenta pelo sufixo (`databricks_run_query`, `slack_send_message`...). Como a trava da lista não existe mais, as regras "somente leitura" valem pelo prompt.
- **Ferramenta `Artifact` (só da rotina em nuvem)** → conector Artifacts local: ler = `read_file`; publicar = `publish_files` (modo patch, só os arquivos citados). Está descrito no bloco "EXECUÇÃO LOCAL" (`templates/bloco-local.md`, injetado em cada agente).
- `build.ps1` continua gerando os `orch-*`; o template já não tem `tools:`.
- Slash commands novos em `.claude/commands/` (abaixo). **Padrão = MODO TESTE.**

## Como rodar cada agente
Abra o Claude Code na pasta do repositório e digite o comando. `teste` (padrão) não envia Slack, não grava no Drive e não publica no painel; `oficial` faz tudo.

| Comando | Agente | Agenda sugerida (hora local = BRT) | Chave do painel |
|---|---|---|---|
| `/bqs-cartao-hp [teste\|oficial] [data]` | orch-cartao-hp (Agente CC RP) | seg a sáb 10:00 | `cartao-hp` |
| `/bqs-aleatorio ...` | orch-aleatorio | seg a sáb 14:00 | `aleatorio` |
| `/bqs-criticos ...` | orch-criticos-semanal | seg a sáb 15:00 | `criticos-semanal` |
| `/bqs-alertas ...` | bqs-alertas | seg a sáb 11:00 | artefato "Alertas do BQS" |
| `/bqs-abandono ...` | bqs-abandono | segunda | `abandono` |
| `/bqs-ai-search ...` | ai-search-quality-score | terça 10:00 | — (só Slack) |

Reexecutar um dia: `/bqs-aleatorio oficial 2026-12-12` (o arquivo do dia é substituído; no Drive entra com `_r2`). Os demais agentes (`bqs-contencao`, `bqs-auditor`, `chatbot-*`, `zendesk-guide-expert`) são subagentes chamados pelos orquestradores, ou usados à mão.

## Inventário: o que cada agente lê e escreve
| Agente | Lê | Escreve |
|---|---|---|
| orch-cartao-hp / orch-aleatorio / orch-criticos-semanal | Databricks (`fat_botmaker_conversations_quality`, `fat_botmaker_metrics`); painel (Artifact) para ver dias já feitos | `painel-data/<chave>/dia/AAAA-MM-DD.json` → painel; cópia no Drive (pasta Base BQS `1Js-3EEo...`); na segunda, relatório via chatbot-relatorio-cx |
| chatbot-relatorio-cx | saídas dos orquestradores; Confluence; Zendesk; Amplitude; histórico do painel | `latest.json`, `history.json`, `backlog` no painel; **Slack #lideres-cx-e-cxm** (segunda) e alertas de erro em #team_product_cx |
| bqs-contencao | Databricks (lote de conversas) | saída ao orquestrador |
| bqs-auditor | Databricks (`fat_tickets_transcription`); Zendesk (se faltar transcrição) | saída ao orquestrador |
| bqs-alertas | Databricks (transcrição, 7 dias); controle `data/enviados.json` do artefato "Alertas do BQS" | Slack #team_product_cx (só se houver ticket novo); atualiza o controle |
| bqs-abandono | Databricks (`sql/abandono.sql`) | `data/abandono/latest.json` e `history.json` (painel); erro em #team_product_cx |
| ai-search-quality-score | Databricks (`fat_help_center_ai_search_results`) | Slack #team_product_cx |
| chatbot-cx-botmaker, chatbot-hp-variaveis, chatbot-oportunidades, chatbot-proposta-ajustes, zendesk-guide-expert | Confluence, Zendesk, Amplitude, Databricks (conforme o agente) | só resposta/saída (subagentes de apoio) |

Dependência da nuvem que sai: o **AgentCore Gateway** (todos os prefixos `mcp__AWS_AgentCore_MCP_Gateway__`), o clone do repositório em cada rotina e a ferramenta `Artifact`. Amplitude já era conector direto.

## Limites do modo local e mitigação
- **O computador precisa estar ligado, o app aberto, acordado e online** na hora. Tarefa perdida roda ao abrir o app (a de mais de 7 dias é pulada). Mitigação: manter o computador ligado nos horários e, no dia seguinte, reexecutar o dia perdido (`/bqs-... oficial AAAA-MM-DD`). O modo semana já detecta dias sem arquivo diário e os refaz.
- **Conectores**: precisam estar logados no app (Databricks, Slack, Drive, Atlassian, Zendesk, Artifacts). Credencial expirada = falha → aviso em #team_product_cx.
- **Permissões**: tarefa agendada que pede aprovação fica parada. Para rodar sem ninguém, o modo de permissões da tarefa precisa liberar as ferramentas do BQS.
- **Sem execução paralela garantida**: horários próximos (10, 11, 14, 15) podem se sobrepor; manter espaçamento.

## Regra de agenda pendente (NÃO implementada)
O template já tem "segunda: MODO DIA para sábado e domingo e depois MODO SEMANA" (regra de 22/10/2026). Antes de mudar qualquer coisa, confirmar com a Letícia o que a regra nova acrescenta além disso.

## Garantia: atendimentos do fim de semana entram na segunda
- Sábado e domingo **têm dados** na tabela e entram na análise. A tarefa de **segunda** faz, numa execução só, o MODO DIA para sábado e domingo (`dia_ini` = sábado, `n_dias` = 2, arquivo `dia/<domingo>.json`) e **depois** o MODO SEMANA da semana anterior. Os limites diários dobram (× n_dias).
- **Rede de proteção:** o MODO SEMANA confere os 7 dias da semana e analisa qualquer dia com dados e sem arquivo diário. Se um dia da semana (inclusive sábado ou domingo) ficou sem análise, ele é feito na consolidação.
- **Se o computador estiver desligado na segunda:** a tarefa roda ao abrir o app (até 7 dias). Se perdeu o dia por completo, rode à mão na terça: `/bqs-cartao-hp oficial`, `/bqs-aleatorio oficial` e `/bqs-criticos oficial` (o modo semana refaz os dias sem arquivo e envia o relatório). Terça a sábado a tarefa só analisa o dia anterior e **não** recupera o fim de semana sozinha.
- Teste de 15/12/2026 (modo teste): MODO DIA de 11/12 (1 dia) e de 12 e 13/12 (fim de semana em uma execução).
