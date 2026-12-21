# pontoalto

Plugin do assistente financeiro PontoAlto para uso com Claude Code. O `README.md` é orientado ao gestor final; este arquivo, ao desenvolvedor.

## Commands

> **Naming**: os arquivos em `commands/` **não** devem ser prefixados com o nome do plugin. O Claude Code faz o namespacing automaticamente via `{plugin-name}:{command-name}`. Prefixar o arquivo causa redundância (ex: `/pontoalto:pontoalto-manager`).

## MCP Servers

Os commands dependem dos MCP servers do PontoAlto:

| Flag        | MCP Server               | Ambiente              |
|-------------|--------------------------|-----------------------|
| `--local`   | `pontoalto-local`        | Desenvolvimento local |
| _(sem flag)_| `claude_ai_Ponto_Alto`   | Produção (pontoalto.app) |

As instruções dos MCP servers (convenções de R$, datas, modelo de escrita via sugestões, actions disponíveis) vêm diretamente do próprio servidor. As skills do plugin complementam com o que o MCP não fornece; o escopo de cada uma está no `description` do seu `SKILL.md`, e o de cada command no `description`/`argument-hint` do seu arquivo em `commands/`.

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

> A flag `--plugin-dir .` é necessária para o Claude Code carregar este diretório como plugin durante desenvolvimento. Sem ela, os commands `/pontoalto:*` não aparecem ou, se o plugin estiver instalado pelo marketplace, rodam a cópia instalada, e não este diretório.

## Convenções

- Valores em R$ formato brasileiro (R$ 1.234,56)
- Datas DD/MM/YYYY, períodos YYYY-MM-DD nos parâmetros das tools
- Respostas sempre em português
- Priorizar por impacto monetário (maiores valores primeiro)
