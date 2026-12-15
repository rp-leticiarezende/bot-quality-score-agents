---
description: BQS Abandono: semana (seg a dom) -> data/abandono
argument-hint: "[teste | oficial] [AAAA-MM-DD opcional]"
---
Rode o agente `bqs-abandono` deste repositório (Claude Code local). Argumentos: `$ARGUMENTS`.

- **Sem argumento ou com `teste` (padrão): MODO TESTE.** Não envie nada ao Slack, não grave no Drive, não publique no painel/artefato oficial. Grave só em `./painel-data/` e mostre o texto que seria enviado.
- **Só com `oficial`** (a Letícia pediu de forma explícita): execução normal, com publicação e envio, conforme o agente.
- Uma data `AAAA-MM-DD` indica o dia a processar; sem data, vale a regra do agente (dia anterior).
- Erros de rotina vão para `#team_product_cx`, nunca para `#lideres-cx-e-cxm`.

Use o subagente `bqs-abandono` (Agent tool, `subagent_type: bqs-abandono`) e repasse estes argumentos e as regras acima no prompt. Leia `docs/EXECUCAO-LOCAL.md` se precisar do mapeamento de ferramentas.
