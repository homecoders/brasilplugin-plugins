# BrasilPlugin

Dados que órgãos públicos do Brasil publicam, para o seu agente de IA consultar com a fonte e a data
em cada resposta: CNPJ, CEP, marcas no INPI, processos, leis, diários oficiais, tabela FIPE, câmbio,
indicadores e mais. A BrasilPlugin é da Homecode e não tem vínculo com os órgãos.

O plugin traz duas coisas:

- o servidor MCP remoto `https://mcp.brasilplugin.com.br`, que pede login na primeira chamada: a tela
  da BrasilPlugin abre, você entra e escolhe os módulos;
- a skill `brasilplugin`, que diz ao agente quando consultar e como citar a fonte.

## Instalar

| Onde | Como |
|---|---|
| Claude Code | `/plugin marketplace add homecoders/brasilplugin-plugins` e depois `/plugin install brasilplugin@brasilplugin` |
| Agentes que leem Agent Plugins | Aponte para esta pasta: o `plugin.json` e o `mcp.json` seguem o padrão 1.0.0 de agent-plugins.org |
| OpenClaw | `openclaw mcp add brasilplugin --url https://mcp.brasilplugin.com.br --transport streamable-http --auth oauth` e `openclaw mcp login brasilplugin`. A skill está no ClawHub: `openclaw skills search brasilplugin` |

O passo a passo de cada assistente está em https://brasilplugin.com.br/conectar.

## Privacidade

https://brasilplugin.com.br/privacidade. O plugin não guarda nada no seu computador além do que o
próprio agente guarda do login.
