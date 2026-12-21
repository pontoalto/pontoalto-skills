---
name: categorization
description: "Fluxo completo de categorização de transações no PontoAlto: automático (analyze_uncategorized + suggest_category + bulk_create_suggestions), consulta (listar para WhatsApp), manual (gestor informa categoria) e divisão de lançamentos (split_transaction)."
version: 0.6.0
---

# Categorização de Lançamentos

Transações importadas chegam sem categoria. O gestor precisa categorizar todas.

**Como verificar:** `transaction_stats` → `count_uncategorized`. Se > 0, há trabalho.

**OBRIGATÓRIO — Formato WhatsApp:** quando listar transações para o gestor consultar a equipe, siga o modelo de § Fluxo consulta: lista numerada, nome entre asteriscos simples (negrito do WhatsApp), sem tabelas markdown, pipes (`|`) ou `**`.

**OBRIGATÓRIO — Regras de categorização:** ao criar sugestões via `bulk_create_suggestions`, SEMPRE incluir `create_rule: true` e `rule_type: "contains"` em cada grupo/provider_group. Exceções (ver Princípio 2 abaixo): pattern já existe como regra (`list_rules`) ou pattern é ambíguo (usado em categorias diferentes).

**Se o gestor não responder:** marcar etapa como "aguardando resposta" e avançar para a próxima etapa. Retomar quando o gestor fornecer as respostas.

## Princípios

1. **Uma sugestão por grupo** — transações do mesmo destinatário/pattern vão em UMA sugestão com `transaction_ids: [id1, id2, ...]`
2. **Sempre criar regra junto** — ao categorizar, incluir `create_rule` (`rule_type: "contains"`). O par (regra + categorização) é criado automaticamente como **cadeia** pelo `bulk_create_suggestions`, aparecendo na inbox como um único card agrupado que é aceito ou rejeitado atomicamente. Exceções:
   - **Duplicata exata**: `list_rules` já contém regra com mesmo pattern **e** mesma categoria — não cria.
   - **Conflito resolvível**: pattern já existe em regra de OUTRA categoria, **mas o histórico recente mostra que a categoria correta agora é a nova**. Propor `update_rule` na regra antiga (mudando `category_id`) ou `delete_rule` (soft-delete, marca `is_active=false`) via `create_suggestion` — o gestor aprova pela inbox. Ver § Atualizar/Desativar Regras abaixo.
   - **Ambíguo não resolvível**: pattern casa múltiplas categorias no histórico sem padrão claro. Categorizar sem regra e avisar o gestor.
3. **Verificar duplicatas** — `list_suggestions(status=pending)` antes de criar, para não duplicar
4. **OBRIGATÓRIO — Encadear sempre que possível** — se a operação envolve **dois ou mais passos logicamente ligados** (categorize + create_rule, categorize + create_rule + update_rule, criar categoria + criar regra + categorizar, etc.), use `create_suggestion_chain`. Isso garante aprovação atômica: o gestor aceita ou rejeita o conjunto inteiro, não passos soltos que podem deixar estado inconsistente. **Nunca crie esses passos como sugestões independentes** via `create_suggestion` modo batch quando há dependência lógica. Ver § Quando usar `create_suggestion_chain` abaixo.

## Fluxo automático (analyze_uncategorized)

1. `transaction_stats` → dimensionar o problema (quantas sem categoria)
2. `list_rules` → guardar regras existentes
3. `list_suggestions(status=pending)` → guardar IDs com sugestão pendente
4. `analyze_uncategorized(min_group_size=1)` → grupos por padrão de descrição
5. Para grupos sem `suggested_category` ou confiança baixa: `suggest_category`
6. Sempre criar regra junto com a categorização (ver Princípio 2 para exceções)
7. `bulk_create_suggestions` uma única vez com todos os grupos no array `groups`
8. Reportar: total por categoria + patterns ambíguos onde regra NÃO foi criada

> **Tool choice:** `bulk_create_suggestions` aceita `groups` (output de `analyze_uncategorized`) — usar no fluxo automático. Cria automaticamente uma **cadeia** (regra + categorização) para cada grupo com `create_rule: true`. `create_suggestion_chain` — usar **sempre que houver passos logicamente ligados** (ver § Quando usar `create_suggestion_chain`). `create_suggestion` modo batch (param `suggestions`) — apenas para sugestões realmente independentes entre si.

## Quando usar `create_suggestion_chain`

**Regra geral:** se as ações precisam acontecer **juntas ou nenhuma**, use chain. Aprovação parcial deixa o estado inconsistente (ex: categorizou mas não criou regra → próxima fatura cai sem categoria; criou regra nova mas não atualizou a antiga → conflito).

**Casos que SEMPRE devem ser chain:**

| Cenário | Steps na cadeia |
|---|---|
| Categorizar grupo + criar regra | `create_categorization_rule` → `categorize_transaction` |
| Corrigir regra antiga com categoria errada (ex: ELAINE → Loja 2 mas regra #79 aponta pra Publicidade) | `update_rule` (na regra antiga) → `create_categorization_rule` (regra nova mais específica/curta) → `categorize_transaction` |
| Criar categoria nova + regra + categorização | `create_category` → `create_categorization_rule` → `categorize_transaction` |
| Vincular fornecedor + categorizar transações dele | `link_provider` → `categorize_transaction` |
| Reconciliar venda + ajustar competência | `reconcile_sale` → `set_competence_date` |

**Quando NÃO usar chain (sugestões independentes):**
- Categorizações de grupos diferentes que só compartilham contexto (gestor responde 5 patterns diferentes via WhatsApp) → `create_suggestion` modo batch
- Sugestões cujo sucesso/falha de uma não impacta as outras

**Estrutura de uma cadeia:**

```
create_suggestion_chain({
  tenant_id,
  steps: [
    {
      type: "general",
      suggestable_type: "rule_categorization",  // ou "transaction" para steps de categorize
      suggestable_id: <id da regra ou transação âncora>,
      action: "update_rule",
      action_params: { rule_type: "categorization", rule_id: 79, category_id: 128 },
      confidence: 90,
      reasoning: "..."
    },
    {
      type: "create_rule",
      suggestable_type: "transaction",
      suggestable_id: <id da tx âncora>,
      action: "create_categorization_rule",
      action_params: { pattern: "...", rule_type: "contains", category_id: 128 },
      confidence: 90,
      reasoning: "..."
    },
    {
      type: "categorize",
      suggestable_type: "transaction",
      suggestable_id: <primeiro id do grupo>,
      action: "categorize_transaction",
      action_params: { transaction_ids: [...], category_id: 128 },
      confidence: 95,
      reasoning: "..."
    }
  ]
})
```

**Referências entre steps:** quando um step depende de um ID criado por outro step da mesma cadeia (ex: `create_category` precede `create_categorization_rule` e a regra usa o `category_id` recém-criado), use `"$chain.<index>.created_id"` como valor. Index é base 0.

**suggestable âncora:** para steps cujo target é uma transação (`categorize_transaction`, `create_categorization_rule`), use a primeira tx do grupo como âncora — não precisa ser alvo da ação, é só identificador. Para `update_rule`/`delete_rule`, o suggestable É a própria regra (`rule_categorization`/`rule_provider`/`rule_competence` + `rule_id`).

**Exemplo completo:** ver skill `financial-domain` § Encadeamento de Actions.

## Fluxo consulta (listar para perguntar ao responsável)

Quando há transações sem categoria que não têm sugestão automática (ex: PIX para pessoas físicas com nomes variados), o gestor precisa perguntar ao pagador/responsável o que é cada uma.

1. `analyze_uncategorized(min_group_size=1)` → coletar todos os IDs
2. `list_transactions` com os IDs → buscar detalhes completos (até 30 transações por vez)
3. Apresentar em **texto simples** (sem tabela markdown) — pronto para copiar e colar no WhatsApp:

```
*[Tenant] — Pix sem categoria (lista N)*
Faltam estes pra fechar [mês]. Me diga a que se refere:

1. *JOAO DA SILVA* — R$ 49,90 (25/03)

2. *Pedro Alves* — R$ 814,00 total
   • R$ 148,00 (24/03) + R$ 666,00 (28/03)

3. *MARIA SOUZA / MARIA DE SOUZA* — R$ 3.150,00 total
   • R$ 1.500,00 (15/03) + R$ 1.650,00 (27/03)
```

**Formatação WhatsApp (asterisco = negrito nativo do WhatsApp, não markdown):**
- Cabeçalho: `*[Tenant] — Pix sem categoria (lista N)*`
- Linha de contexto: `Faltam estes pra fechar [mês]. Me diga a que se refere:`
- Transação única: `N. *NOME* — R$ Valor (DD/MM)`
- Múltiplas tx do mesmo destinatário: `N. *NOME* — R$ total total` + sub-item `   • R$ X (DD/MM) + R$ Y (DD/MM)`
- Variação de nome: separar com `/` dentro do mesmo item — ex: `*MARIA SOUZA / MARIA DE SOUZA*`
- NÃO usar: tabelas markdown, pipes (`|`), negrito markdown (`**`), links

4. **Sempre buscar detalhes de TODAS as transações** — não listar IDs sem nome/valor
5. Ordenar por data (mais recente primeiro) ou valor (maior primeiro, conforme contexto)
6. Após resposta do gestor, seguir o **Fluxo manual** abaixo. Se a resposta disser também **de quem** é o lançamento (ex.: "devolução da paciente Fulana"), proponha junto um `set_label` com o nome — ver skill `provider-management` § Identificar Quem Pagou ou Recebeu
7. **Se o gestor não responder:** não bloquear o workflow — avançar para a próxima etapa e retomar a categorização quando houver resposta

## Fluxo manual (gestor informa a categoria)

Quando o gestor responde com a categoria (ex: via WhatsApp):

1. `list_rules` + `list_suggestions(status=pending)` → preparar contexto
2. `list_categories` → **obter `category_id` a partir do nome** que o gestor forneceu. O gestor fala por nome ("Marketing", "Aluguel"), mas a action exige ID. Faça match case-insensitive e, se ambíguo (ex: "Aluguel" vs "Aluguel Equipamentos"), confirme via `AskUserQuestion` antes de criar a sugestão
3. Agrupar por destinatário/pattern
4. **Para cada destinatário com regra+categorize (e eventual update_rule de regra antiga conflitante): use `create_suggestion_chain`** — todos os passos do mesmo destinatário viram uma cadeia. **Não** crie esses passos como sugestões separadas via `create_suggestion` batch.
5. Para destinatários sem necessidade de regra (pattern ambíguo): `create_suggestion` singular ou batch — apenas `categorize_transaction`.
6. Reportar: total por categoria + patterns ambíguos onde regra NÃO foi criada

## Dividir um lançamento (`split_transaction`)

Um único pagamento às vezes cobre naturezas diferentes: nota com material + serviço, fatura de cartão com despesas de categorias distintas, boleto consolidado de vários fornecedores. Forçar uma categoria só distorce o DRE. Nesses casos, proponha a **divisão** em vez de categorizar o lançamento inteiro.

**Quando dividir:**
- O gestor informa que parte do valor é de outra natureza (ex: "desses R$ 8.000, R$ 5.000 é material e R$ 3.000 é mão de obra")
- A descrição/`raw_description` mostra composição (ex: nota com itens de tipos diferentes) — confirme os valores com o gestor antes de propor
- Incorporadora: um pagamento único rateado entre obras

**Quando NÃO dividir:**
- Só para separar competências → use `set_competence_date`
- Transferência entre contas próprias, lançamento cancelado, ou lançamento que já é parte de outra divisão → o servidor rejeita

```
create_suggestion({
  type: "general",
  suggestable_type: "transaction",
  suggestable_id: <id da transação a dividir>,
  action: "split_transaction",
  action_params: {
    transaction_id: <id da transação>,   // ATENÇÃO: singular. Split é a única action
                                          // de transação que NÃO usa transaction_ids
    splits: [
      { amount: 5000.00, description: "Material", category_id: 28 },
      { amount: 3000.00, description: "Mão de obra", category_id: 31 }
    ]
  },
  confidence: 90,
  reasoning: "Gestor confirmou: nota 4471 tem R$ 5.000 de material e R$ 3.000 de mão de obra."
})
```

**Campos por parte** (`splits[]`): `amount` (obrigatório), `description`, `category_id`, `competence_date`, `provider_id`, `project_id`, `project_phase_id`, `cost_type_id`.

**Regras que o servidor valida na criação** — se falhar, a sugestão nem chega na inbox e o erro volta pra você corrigir:
- Mínimo 2 partes
- Soma das partes **exatamente** igual ao valor do lançamento (sem centavo de diferença)
- Lançamento existe e é divisível

**Depois da divisão:**
- As partes viram lançamentos filhos; o pai **para de contar** no DRE (só as folhas entram) e as partes somem do fluxo de caixa (só a raiz entra). Não há dupla contagem.
- **Não crie também um `categorize_transaction` para o lançamento pai** — a categoria de cada parte vai dentro do próprio `splits[]`. Categorizar o pai não tem efeito no relatório.
- As partes herdam fornecedor e obra do pai, salvo quando declaram os seus. Parte com `project_id` próprio não herda a etapa (a do pai é de outra obra): informe `project_phase_id` ou ela fica sem etapa.
- Dividir de novo um lançamento já dividido substitui as partes anteriores.
- O gestor pode desfazer pela inbox: as partes são removidas e o lançamento volta inteiro.

## Drill-down em transação individual (`get_transaction`)

Quando uma transação está difícil de categorizar mesmo depois de `suggest_category` e `analyze_uncategorized`, use `get_transaction(id)` para inspecionar o payload completo: `raw_description` (muitas vezes mais informativo que `description`), metadata do OFX, histórico de enriquecimento PIX (nome completo + CPF mascarado do pagador), tentativas anteriores de regra e `label` atual. É a tool certa para casos isolados — não use para listar em massa (use `list_transactions`).

## Atualizar/Desativar Regras (update_rule / delete_rule)

Quando `list_rules` mostrar uma regra que **não deveria mais estar criando efeito** — categoria errada detectada pelo histórico recente, fornecedor encerrado, pattern obsoleto — propor a correção via sugestão. Não ignora nem cria regra nova por cima.

**Quando propor `update_rule`:**
- Regra existente com **categoria errada** e o histórico de transações dos últimos 60 dias aponta consistentemente para outra categoria — propor mudança de `category_id`.
- Regra com prioridade baixa demais sendo suplantada por outra — propor `priority` maior.
- Regra regex quebrada — propor `pattern` corrigido.

**Quando propor `delete_rule`:**
- Regra ativa que **não casou nenhuma transação** no período analisado E o fornecedor/pattern deixou de aparecer nos extratos (fornecedor encerrado, conta trocada).
- Regra duplicada por acidente (mesmo pattern em categorias diferentes) — desativar a errada, manter a certa.

**Como propor (via inbox, como qualquer outra ação):**

```
create_suggestion({
  type: "general",
  // A sugestão aponta para a PRÓPRIA REGRA como suggestable — não uma transação "âncora".
  // Isso garante dedup natural (uma update_rule pendente por regra) e descrição correta no inbox.
  suggestable_type: "rule_categorization",  // rule_categorization | rule_provider | rule_competence
  suggestable_id: <id_da_regra>,            // DEVE ser igual a action_params.rule_id
  action: "update_rule",             // ou "delete_rule"
  action_params: {
    rule_type: "categorization",     // discriminador: categorization | competence | provider
                                      // DEVE casar com suggestable_type (rule_<rule_type>)
    rule_id: <id_da_regra>,           // DEVE ser igual a suggestable_id
    // Apenas os campos a alterar:
    category_id: 42,                  // opcional
    rule_match_type: "starts_with",   // opcional — nova match style (exact/starts_with/contains/regex)
    priority: 100,                    // opcional
    is_active: true                   // opcional — para reativar uma regra desativada
  },
  confidence: 85,
  reasoning: "Regra atual aponta para 'Transporte' mas histórico de 2026-02/03 mostra 8 transações categorizadas como 'Marketing'. Corrigindo."
})
```

**Mapeamento rule_type → suggestable_type:**
- `rule_type: "categorization"` → `suggestable_type: "rule_categorization"` (regras de `CategoryLearningRule`)
- `rule_type: "provider"` → `suggestable_type: "rule_provider"` (regras de `ProviderLinkingRule`)
- `rule_type: "competence"` → `suggestable_type: "rule_competence"` (regras de `CompetenceDateRule`)

O servidor rejeita a sugestão se `suggestable_type`/`suggestable_id` não casarem com `action_params.rule_type`/`rule_id`. Para `create_categorization_rule` / `create_provider_linking_rule` / `create_competence_rule` (criação de regra nova), continua usando `suggestable_type: "transaction"` apontando para uma transação representativa do padrão — a restrição de morph só vale para `update_rule`/`delete_rule`.

**Atenção — semântica de `delete_rule`:** é **soft-delete** (marca `is_active=false`, mantém histórico). Para reativar, chame `update_rule` passando `is_active: true`. O gestor nunca perde a regra — só para de aplicá-la.

**Antes de propor:** rode `list_rules(search=<pattern>)` para inspecionar a regra atual e confirmar que você não está pedindo ao gestor uma mudança sem base. O reasoning deve citar **dados concretos** (ex: "8 transações em 2026-03 / pattern parou de casar desde 2026-01").

**Encadear update_rule com a categorização nova:** se o `update_rule` aparece junto com uma nova categorização (ou com uma `create_categorization_rule` de pattern alternativo), encadeie tudo via `create_suggestion_chain` — corrigir a regra antiga e categorizar a nova transação são partes da mesma decisão. Aprovar uma sem a outra deixa estado inconsistente. Ver § Quando usar `create_suggestion_chain`.
