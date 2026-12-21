---
name: provider-management
description: "Ajuste de datas de competência (de lançamentos e de contas agendadas), vinculação de fornecedores a transações e identificação de quem pagou ou recebeu no PontoAlto: analyze_provider_payments, link_provider, create_provider, set_competence_date, set_label."
version: 0.6.0
---

# Competência e Fornecedores

## Ajustar Datas de Competência

A data de competência determina em qual mês o lançamento aparece no DRE. Muitas transações têm competência diferente da data do extrato (ex: aluguel pago dia 5 refere ao mês anterior).

**Como verificar:** `list_transactions` com filtros de período — procurar transações onde `competence_date` está ausente ou parece incorreta. Para contas ainda não efetivadas, `list_bills(status=scheduled)` devolve `due_date` e `competence_date` lado a lado.

**Como agir:**
1. Identificar transações que precisam de ajuste (recorrentes como aluguel, seguros, parcelas)
2. Criar sugestões via `create_suggestion` (type=set_competence_date)
3. Se há padrões recorrentes: sugerir `create_competence_rule`

**Dois alvos possíveis — o suggestable manda:**

| Alvo | `suggestable_type` | `action_params` |
|---|---|---|
| Lançamento do extrato | `transaction` | `transaction_ids: [...]` |
| Conta agendada (Bill) | `bill` | `bill_ids: [...]` |

Pode mandar as duas listas na mesma action, mas o suggestable tem que casar com a lista correspondente — o servidor rejeita `suggestable_type=bill` com `transaction_ids` (e vice-versa) já na criação da sugestão, com a mensagem dizendo qual lista falta.

Só bill `scheduled` aceita ajuste. Conta já paga virou `Transaction`, e a competência que o DRE lê é a do lançamento — o servidor ignora bills pagas/canceladas e devolve quantas pulou.

**Volume:** quando são dezenas ou centenas de contas agendadas com competência errada (típico de série antiga em que a competência ficou congelada na data de criação), não abra sugestão uma a uma. A tela Contas a Pagar/Receber tem a ação em lote **Ajustar Competência**, com modo "aplicar regras de competência" que recalcula tudo a partir do vencimento de cada conta usando as `CompetenceDateRule` já cadastradas. Reporte o diagnóstico e aponte esse caminho.

## Vincular Fornecedores

Transações de despesa precisam estar vinculadas ao fornecedor correto para análise de custos.

**Como verificar:** `analyze_provider_payments` → mostra pagamentos agrupados por empresa/pessoa, com matches a fornecedores conhecidos.

**Drill-down raw:** quando o agrupamento do `analyze_provider_payments` não bate com o esperado (grupos grandes demais, pattern fragmentado) ou quando precisa focar em valores altos: `list_transactions(type=debit, has_provider=false, amount_min=<valor>, date_from=..., date_to=...)` lista as despesas órfãs sem agrupar.

**Como agir:**
1. Para matches com fornecedor existente: uma `create_suggestion_chain` por fornecedor, com `create_provider_linking_rule` → `link_provider` — o par aparece na inbox como card único e é aceito/rejeitado atomicamente. Se a regra já existe em `list_rules(type=provider)`, basta `link_provider`, com `create_suggestion` em modo batch.
2. Para empresas sem fornecedor cadastrado: usar `create_suggestion_chain` encadeando `create_provider` → `create_provider_linking_rule` → `link_provider` (ver § Criar Fornecedor Novo em Cadeia abaixo).
3. `bulk_create_suggestions` com `provider_groups=[...]` **não vincula fornecedor**: o nome do grupo só serve para achar os débitos sem categoria, e o que ele cria é regra de categoria + categorização. Use quando o que falta é a categoria.

## Identificar Quem Pagou ou Recebeu (`set_label`)

Todo lançamento tem a **Identificação** (`label`): o nome de quem pagou ou recebeu, que aparece no lugar da descrição nas telas e relatórios. O sistema preenche sozinho com o fornecedor vinculado, o pagador do PIX ou o beneficiário do boleto — mas só quando ela está vazia. Quando o extrato traz só o CPF mascarado (devolução PIX a paciente, PIX para pessoa física), o nome tem que vir do gestor.

**Action:** `set_label` via `create_suggestion`.

```json
{
  "type": "set_label",
  "suggestable_type": "transaction",
  "suggestable_id": <um dos ids de transaction_ids>,
  "action": "set_label",
  "action_params": {"transaction_ids": [<ids>], "label": "Nome informado pelo gestor"},
  "confidence": 95,
  "reasoning": "Gestor informou que a devolução de 20/10 é da paciente X"
}
```

- Vários lançamentos da mesma pessoa vão numa sugestão só (`transaction_ids` com todos); pessoas diferentes, uma sugestão para cada — em lote com `create_suggestion` modo batch
- Substitui a Identificação atual. A **descrição** original do extrato nunca muda — é nela que as regras de categoria e de fornecedor batem
- O nome aprovado não é sobrescrito pelos preenchimentos automáticos
- Máximo de 255 caracteres; nome vazio é recusado na criação
- O nome vem do gestor. Não deduza por valor ou data de venda: `list_sales` mascara o nome do cliente, e `analyze_unreconciled_sales` só traz o nome de venda ainda não conciliada — casar uma devolução com uma venda pelo valor é palpite. Nunca complete nem corrija um nome por conta própria
- Lançamento de fornecedor PJ: prefira `link_provider`, que preenche a Identificação com o nome do fornecedor e ainda alimenta a análise de custos

## Criar Fornecedor Novo em Cadeia

Quando `analyze_provider_payments` mostra um grupo de pagamentos sem fornecedor cadastrado, e você quer cadastrar + vincular + criar regra em uma operação atômica: use `create_suggestion_chain`.

**Fluxo:**
1. `list_providers` → confirmar que o fornecedor não existe (case-insensitive)
2. Montar cadeia de 3 steps:
   - `create_provider` (step 0) — `name` (nome da empresa como aparece no extrato) e `document` (CNPJ completo, em texto) quando souber: é por ele que a nota fiscal encontra o fornecedor. CPF e documento mascarado são recusados: omita o campo. Se o CNPJ já for de outro fornecedor, o erro traz o ID: vincule a ele em vez de criar
   - `create_provider_linking_rule` (step 1) — pattern do grupo, `rule_type: "contains"`, `provider_id: "$chain.0.created_id"`
   - `link_provider` (step 2) — `transaction_ids: [...]` do grupo, `provider_id: "$chain.0.created_id"`
3. Chamar `create_suggestion_chain(steps=[...])`
4. Reportar: "Cadeia criada — gestor aprova no inbox e os 3 passos executam atomicamente (cadastro + regra + vinculação)."

**suggestable âncora:** use a primeira transação do grupo como `suggestable_id` nos 3 steps (convenção do `bulk_create_suggestions`).

**Exemplo completo:** ver skill `financial-domain` § Encadeamento de Actions.

## Criar Regra Isolada (Fornecedor Já Existe e Já Vinculado)

Caso específico: o fornecedor já está cadastrado, transações anteriores já estão vinculadas manualmente, mas **não há regra** que automatize vínculos futuros. Aqui não cabe cadeia: não há transação pendente para vincular nem cadastro a criar antes. Use `create_suggestion` singular com `action: "create_provider_linking_rule"`.

**Quando aplicar:**
- `list_rules(type=provider)` mostra que não existe regra para o provider
- `list_transactions` mostra vínculos manuais recorrentes com o mesmo provider (pattern estável na description)
- Próxima importação tende a trazer o mesmo padrão e você quer automatizar

**Payload:**
```json
{
  "type": "create_rule",
  "suggestable_type": "transaction",
  "suggestable_id": <tx_id_âncora representativa do padrão>,
  "action": "create_provider_linking_rule",
  "action_params": {
    "pattern": "NOME DO FORNECEDOR",
    "rule_type": "contains",
    "provider_id": <id>,
    "category_id": <id opcional — preenche label + categoria>,
    "priority": 0
  },
  "confidence": 85,
  "reasoning": "3 pagamentos manuais nos últimos 2 meses com mesmo pattern — automatizar próximos."
}
```

**Dedup do servidor:** rejeita se já existe regra com mesmo `(pattern, rule_type, provider_id)` — checar `list_rules(type=provider)` antes para não gerar sugestão que vai falhar na execução.

## Atualizar/Desativar Regras

Mesmo princípio da skill `categorization` § Atualizar/Desativar Regras: quando `list_rules(type=provider)` ou `list_rules(type=competence)` mostrar uma regra obsoleta ou errada, propor `update_rule`/`delete_rule` via `create_suggestion` em vez de ignorar.

**Casos típicos:**
- Fornecedor renomeado ou fundido com outro → `update_rule` mudando `provider_id`
- Regra de vinculação casando com transações de outro fornecedor → `update_rule` (pattern/rule_match_type) ou `delete_rule`
- Regra de competência de contrato encerrado → `delete_rule`

**action_params** usam os mesmos campos que `categorization`, trocando apenas o discriminador: `rule_type: "provider"` ou `rule_type: "competence"`. Ver exemplo completo na skill `categorization`.

**Suggestable** deve apontar para a **própria regra**: use `suggestable_type: "rule_provider"` (para `rule_type: "provider"`) ou `suggestable_type: "rule_competence"` (para `rule_type: "competence"`), com `suggestable_id` igual ao `rule_id`. O servidor rejeita mismatch entre morph e `action_params`.

**`delete_rule` é soft-delete** (marca `is_active=false`). Para reativar, `update_rule` com `is_active: true`.
