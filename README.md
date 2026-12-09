# Plugins da BrasilPlugin

Dados que órgãos públicos do Brasil publicam, para agentes de IA, com a fonte e a data em cada
resposta. A BrasilPlugin é da Homecode e não tem vínculo com os órgãos.

Esta pasta é um marketplace do Claude Code e guarda um plugin, [`brasilplugin`](brasilplugin), que
também segue o padrão [Agent Plugins](https://agent-plugins.org) 1.0.0. O plugin liga o servidor MCP
`https://mcp.brasilplugin.com.br` e traz uma skill que diz ao agente quando consultar e como citar a
fonte.

No Claude Code:

```
/plugin marketplace add homecoders/brasilplugin-plugins
/plugin install brasilplugin@brasilplugin
```

Na primeira consulta, rode `/mcp` e escolha autenticar: a tela da BrasilPlugin abre, você entra e
escolhe os módulos. O passo a passo dos outros assistentes, OpenClaw, Codex e Gemini CLI incluídos, está em
https://brasilplugin.com.br/conectar.
