# TurnKite

TurnKite is a Go framework for building AI agents that run in your terminal
and on Telegram. The goal is to get your first useful reply in under five
minutes with a model and credentials ready.

**Status: v0.1 is in design.** The [MVP specification](specs/agent-framework-mvp/spec.md)
defines the planned behavior. The CLI isn't available yet.

## Planned workflow

Give your agent a name, write its instructions in Markdown, and choose
OpenAI or a local Ollama model. Test the agent in your terminal before
connecting it to Telegram.

```sh
turnkite init sophia
turnkite chat sophia
turnkite eval sophia
turnkite run sophia
```

For example, a coffee shop assistant can answer questions about opening
hours from its prompt. For current prices, connect a local Model Context
Protocol (MCP) server or generate one in Go. An evaluation can check that
the assistant called `get_menu` and quoted the price the tool returned.
