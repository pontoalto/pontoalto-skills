# pontoalto

Plugin do assistente financeiro PontoAlto para uso com Claude Code.

## Estrutura

```
pontoalto-skills/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   ├── manager.md         # /pontoalto:manager — fluxo completo
│   ├── categorize.md      # /pontoalto:categorize — só categorização
│   ├── reconcile.md       # /pontoalto:reconcile — liquidações + conciliação
│   ├── providers.md       # /pontoalto:providers — fornecedores + competência
│   ├── bills.md           # /pontoalto:bills — Contas a Pagar/Receber (agenda, marcar pago, cancelar)
│   ├── obras.md           # /pontoalto:obras — obras de incorporadora (cadastro, atribuição, resultado)
│   ├── costs.md           # /pontoalto:costs — custos e margem por item (+ set_item_cost)
│   ├── notas.md           # /pontoalto:notas — notas fiscais do DRE Contábil (classificar + vincular pagamento)
│   ├── ltv.md             # /pontoalto:ltv — LTV e margem por médico, especialidade ou cliente (só consulta)
│   ├── report.md          # /pontoalto:report — relatório mensal
│   └── sale-source.md     # /pontoalto:sale-source — fonte de venda customizada (DSL + preview loop)
├── skills/
│   ├── financial-domain/
│   │   └── SKILL.md       # Confidence scale, contexto financeiro brasileiro, DRE Contábil e impostos por regime, taxas de cartão, exceções
│   ├── categorization/
│   │   └── SKILL.md       # Fluxo automático, consulta e manual de categorização + split
│   ├── reconciliation/
│   │   └── SKILL.md       # Liquidações e conciliação de vendas
│   ├── cost-analysis/
│   │   └── SKILL.md       # Custo do item vendido, margem, markup, base venda vs produção, set_item_cost
│   ├── fiscal-classification/
│   │   └── SKILL.md       # Notas fiscais: classify_fiscal_items, link_fiscal_payment, conciliação automática, LGPD
│   ├── ltv-analysis/
│   │   └── SKILL.md       # LTV e margem por médico/especialidade/cliente, atribuição, identidade, lifetime vs período, recompra
│   ├── provider-management/
│   │   └── SKILL.md       # Competência e vinculação de fornecedores
│   ├── bills-management/
│   │   └── SKILL.md       # Bills: agendamento, marcação como pago, cancelamento (via sugestões)
│   ├── project-management/
│   │   └── SKILL.md       # Obras: cadastro (escrita direta) + atribuição via link_project
│   └── sale-sources/
│       └── SKILL.md       # DSL de fontes customizadas, preview iterativo, exceção à inbox
├── README.md              # Orientado ao gestor final
└── CLAUDE.md              # Este arquivo — orientado ao desenvolvedor
```

## Commands

Namespaceados automaticamente pelo `name` do plugin (`pontoalto`):

- `/pontoalto:manager [--local]` — fluxo completo do mês com checklist de status
- `/pontoalto:categorize [--local]` — só categorização (automático, consulta WhatsApp ou manual)
- `/pontoalto:reconcile [--local]` — liquidações (cartão/dinheiro) + conciliação de vendas
- `/pontoalto:providers [--local]` — vinculação de fornecedores + ajuste de competência
- `/pontoalto:bills [--local]` — Contas a Pagar/Receber (agenda, marcar como pago, cancelar série)
- `/pontoalto:obras [--local] [obra]` — obras de incorporadora: cadastro, atribuição de lançamentos, resultado por empreendimento
- `/pontoalto:costs [--local] [YYYY-MM]` — análise de custos: itens sem custo cadastrado (e a sugestão que fecha a lacuna), margem por tipo e por fornecedor, itens com pior margem
- `/pontoalto:notas [--local] [YYYY-MM] [classificar|pagamentos]` — notas fiscais do DRE Contábil: itens sem classificação (com pistas do histórico) e notas recebidas sem pagamento vinculado, via sugestões `classify_fiscal_items` e `link_fiscal_payment`
- `/pontoalto:ltv [--local] [medico|especialidade|cliente] [primeiro|separado] [YYYY|YYYY-MM]` — LTV e margem por médico, por médico × especialidade (clínica) ou por cliente (produto), nas visões maior gasto, primeiro médico ou separado: onde investir em marketing (margem de contribuição por paciente), recompra, clientes recorrentes que pararam de comprar. Só consulta; padrão é o histórico completo
- `/pontoalto:report [--local] [YYYY-MM]` — relatório mensal (DRE, orçado vs realizado, custos)
- `/pontoalto:sale-source [--local] [nome|key]` — monta/ajusta fonte de venda customizada via DSL + preview iterativo (admin-only)

> **Naming**: os arquivos em `commands/` **não** devem ser prefixados com o nome do plugin. O Claude Code faz o namespacing automaticamente via `{plugin-name}:{command-name}`. Prefixar o arquivo causa redundância (ex: `/pontoalto:pontoalto-manager`).

## MCP Servers

Os commands dependem dos MCP servers do PontoAlto:

| Flag        | MCP Server               | Ambiente              |
|-------------|--------------------------|-----------------------|
| `--local`   | `pontoalto-local`        | Desenvolvimento local |
| _(sem flag)_| `claude_ai_Ponto_Alto`   | Produção (pontoalto.app) |

As instruções dos MCP servers (convenções de R$, datas, modelo de escrita via sugestões, actions disponíveis) vêm diretamente do próprio servidor. As skills do plugin complementam com o que o MCP não fornece:

- `financial-domain` — escala de confidence, contexto financeiro brasileiro (regimes, DRE, RET da incorporação, adquirente de cartão), marcações fiscais da categoria pela inbox (`set_category_accounting`), budget por linha do DRE (`set_category_budget`: % da receita nas linhas que andam com a venda, R$ por mês nas fixas e nas receitas; `get_reports(dre).lines` e `get_budget_comparison` por linha), exceções ao modelo de sugestões
- `categorization` — fluxos específicos de categorização (automático, consulta WhatsApp, manual) e divisão de lançamentos (`split_transaction`) quando um pagamento cobre naturezas diferentes
- `reconciliation` — liquidações e conciliação detalhada: sugestões `reconcile_sale` via `create_suggestion` em lote (nunca `bulk_create_suggestions`, que só categoriza) e o status da venda depois de aprovar (Totalmente × Parcialmente Reconciliado)
- `cost-analysis` — custo do item vendido (`SaleItem` × `CostItem`, casamento por nome), as sete views do `get_cost_analysis`, base de data venda vs produção, margem bruta vs de contribuição, markup como multiplicador, a action `set_item_cost` (cadastra item + vigência pela inbox, com âncora `cost_item` ou `sale_item` conforme o item já exista) e a `set_cost_premises` (recalibra as premissas da margem de contribuição pelo extrato; lista completa, âncora `setting` com id 0)
- `ltv-analysis` — `get_ltv_analysis`: três visões de atribuição ao médico (`attribution`: paciente inteiro no médico com quem mais gastou, paciente inteiro no médico da primeira consulta, ou cada item em quem o atendeu), especialidade por paciente dentro do médico em `medico_especialidade`, identidade do cliente (CPF → nome → referência), margem da cesta inteira do paciente (mesmo custo da `get_cost_analysis` base venda — nunca LTV × margem do `by_provider`), filtros `min_patients`/`active_since`, lifetime vs período, métricas de recompra, leitura crítica (amostra pequena, receita sem custo, médico que saiu, prontuário faltando) e o aviso de que a tool é pesada e sem cache. Só leitura
- `fiscal-classification` — notas fiscais do DRE Contábil: o que o sistema já faz sozinho (regras na importação e conciliação nota × pagamento com certeza pelo CNPJ no PIX ou pelo fornecedor), `analyze_fiscal_classification` (grupos pendentes com `suggested_categories` por contraparte, pagamentos do fornecedor e serviço), `list_fiscal_documents` (candidatos com `confirmed_by`), as actions `classify_fiscal_items` (com `create_rule`) e `link_fiscal_payment` com `suggestable_type="fiscal_document"`, notas por estabelecimento (cada tenant só com o CNPJ completo do perfil, `by_establishment`) e a regra de LGPD (paciente é só "Pessoa física")
- `provider-management` — fornecedores, competência e identificação de quem pagou/recebeu (`set_label`, grava a Identificação sem mexer na descrição do extrato)
- `bills-management` — Contas a Pagar/Receber: agendamento (single/recorrente), marcação como pago (via extrato ou Caixa) e cancelamento de séries — sempre via sugestões na inbox
- `project-management` — obras de incorporadora. Obra→Etapa é hierarquia; Tipo de Custo é dimensão global (não é nível da árvore). Cadastro (inclusive a opção da obra pelo RET) é escrita direta admin-only (`save_project`, `save_cost_type`, `delete_project`), mas **atribuir** obra a lançamento passa pela inbox via action `link_project`
- `sale-sources` — DSL de fontes customizadas, loop de preview, exceção à inbox (escrita direta em `save_sale_source_definition` / `delete_sale_source_definition`)

## Desenvolvimento local

Para iterar no plugin com MCP real, crie um `.mcp.json` no root do repo (gitignored) apontando para o repo Laravel do PontoAlto:

```json
{
  "mcpServers": {
    "pontoalto-local": {
      "command": "php",
      "args": ["artisan", "mcp:start", "financial"],
      "cwd": "/caminho/absoluto/para/cdc-dashboard",
      "env": { "MCP_USER": "1" }
    }
  }
}
```

Dev loop: `cd pontoalto-skills && claude --plugin-dir .` → edita SKILL.md ou command → `/reload-plugins` → testa `/pontoalto:manager --local`.

> A flag `--plugin-dir .` é necessária para o Claude Code carregar este diretório como plugin durante desenvolvimento. Sem ela, os commands `/pontoalto:*` não ficam disponíveis.

## Convenções

- Valores em R$ formato brasileiro (R$ 1.234,56)
- Datas DD/MM/YYYY, períodos YYYY-MM-DD nos parâmetros das tools
- Respostas sempre em português
- Priorizar por impacto monetário (maiores valores primeiro)
