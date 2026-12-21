---
description: "Atalho para vincular fornecedores a transações e ajustar datas de competência (DRE) no PontoAlto."
argument-hint: "[--local] [contexto livre]"
---

# PontoAlto — Fornecedores e Competência

Atalho para as etapas de fornecedores e competência. Use quando há despesas sem fornecedor vinculado ou lançamentos com competência incorreta afetando o DRE.

Responda em português. Use a skill `provider-management` para o fluxo detalhado e `financial-domain` para o contexto de domínio.

## MCP Server

Argumento recebido: `$ARGUMENTS`

- Sem `--local`: tools com prefixo `mcp__claude_ai_Ponto_Alto__` (produção)
- Com `--local`: tools com prefixo `mcp__pontoalto-local__` (desenvolvimento)

## Inicialização

1. `list_tenants` — escolher via `AskUserQuestion` se 2+, automático se 1
2. Confirmar conexão: nome do tenant + organização
3. Ir direto ao diagnóstico

## Diagnóstico

```
analyze_provider_payments(mês atual) → pagamentos agrupados por empresa/pessoa
list_providers                       → fornecedores já cadastrados
list_suggestions(status=pending)     → sugestões pendentes (não duplicar)
list_rules                           → regras de vinculação e competência existentes
```

Resumir: grupos sem fornecedor + grupos com match sugerido + transações com competência suspeita.

## Escolha do subfluxo

Apresentar via `AskUserQuestion`:

1. **Vincular fornecedores (Recomendado)** — ação rápida, matches de `analyze_provider_payments`
2. **Ajustar competência** — focar em lançamentos recorrentes (aluguel, seguros, parcelas)
3. **Ambos em sequência** — fornecedores primeiro, depois competência

## Vincular Fornecedores — Detalhe

1. `analyze_provider_payments` → grupos com/sem match
2. **Match com fornecedor existente (confidence ≥ 85)** — uma cadeia por fornecedor via `create_suggestion_chain`: `create_provider_linking_rule` (`contains`) → `link_provider`. Se `list_rules` já tiver a regra, só `link_provider`, com `create_suggestion` em modo batch. `bulk_create_suggestions` **não** vincula fornecedor — ele só cria categorização
3. **Empresa sem fornecedor cadastrado** — cadeia `create_provider` → `create_provider_linking_rule` → `link_provider` (skill `provider-management` § Criar Fornecedor Novo em Cadeia)
4. **Já vinculado à mão, sem regra** — `create_provider_linking_rule` isolada para automatizar os próximos meses

## Ajustar Competência — Detalhe

1. `list_transactions` filtrando por padrões recorrentes (aluguel, condomínio, seguros, parcelas de empréstimo). Use `amount_min` para focar em lançamentos de maior impacto e `exclude_internal_transfers=true` para remover ruído de transferências entre contas.
2. Identificar transações onde `competence_date` está ausente ou diferente do mês de competência real
3. Criar sugestões `set_competence_date` agrupadas por pattern (`transaction_ids: [...]`, `suggestable_type=transaction`)
4. Para recorrências confirmadas, sugerir `create_competence_rule`
5. Contas ainda não efetivadas entram pelo mesmo caminho: `list_bills(status=scheduled)` para achar competência errada e `set_competence_date` com `bill_ids: [...]` e `suggestable_type=bill`. Volume alto (série antiga com competência congelada) é caso para a ação em lote **Ajustar Competência** na tela Contas a Pagar/Receber, não para dezenas de sugestões.

## Identificar Lançamento — Detalhe

Quando o gestor diz de quem é um lançamento que o extrato traz só com CPF mascarado (devolução a paciente, PIX para pessoa física): sugestão `set_label` com `transaction_ids` e o nome informado — ver skill `provider-management` § Identificar Quem Pagou ou Recebeu. A descrição do extrato não muda.

## Relatório Final

Reportar:
- Fornecedores vinculados (quantos e quais categorias)
- Fornecedores novos propostos (aguardando criação)
- Transações e contas agendadas com competência ajustada
- Regras criadas (linking + competência)
- Sugestões pendentes restantes

## Regras de Ouro

- Sempre `list_rules` antes de criar sugestões de vinculação — evitar duplicata de pattern
- Priorizar por impacto monetário
- Competência é crítica para DRE — erros aqui distorcem o resultado do mês
