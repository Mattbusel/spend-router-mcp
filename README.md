# Tensorust Spend Router MCP server

Per-prompt LLM routing for your AI assistant and agents: for each request, the model that keeps answer quality at the lowest cost, with its id on OpenRouter, Vercel AI Gateway and LiteLLM, plus a hallucination check against your source documents.

Hosted MCP server (Streamable HTTP) from Tensorust LLC. Nothing to install: point any MCP client at the URL. Without a key the tools run in a rate-limited demo mode; a key lifts the limits and tracks measured savings.

**Endpoint:** `https://router.tensorust.com/api/mcp`
**One-click install (Claude, Cursor, VS Code, Windsurf):** https://tools.tensorust.com/mcp#spend-router
**Official MCP Registry:** `com.tensorust/spend-router`
**Plans and keys:** https://router.tensorust.com/#pricing

## Install

Claude Code:

```
claude mcp add --transport http spend-router https://router.tensorust.com/api/mcp
```

Claude (claude.ai / Desktop): Settings, Connectors, Add custom connector, paste the URL.

Cursor (`~/.cursor/mcp.json`), Windsurf (`serverUrl`), VS Code (`"type": "http"`) and most other clients:

```json
{ "mcpServers": { "spend-router": { "url": "https://router.tensorust.com/api/mcp" } } }
```

Cline: see [llms-install.md](llms-install.md).

With a key, add the header `Authorization: Bearer trk_live_...`.

## Tools

| tool | what it does |
|---|---|
| `route_model` | Pick the LLM for one request: the model that keeps answer quality at the lowest cost, from an optional allow-list. Returns the model, its id on OpenRouter, Vercel AI Gateway, LiteLLM and other gateways, the estimated cost against the baseline, and a decision_id for report_usage. |
| `check_grounding` | Hallucination check: flags numbers, names and claims in an LLM answer that its source (RAG context, documents, tool output) does not contain. Returns hallucination_probability, flagged and the unsupported items. |
| `report_usage` | Report the tokens a routed request actually used; returns the measured savings against the baseline model at list prices. |
| `list_models` | Models the router chooses among, with list prices, gateway aliases and quality source. |
| `account_status` | Plan, status, monthly quota and usage, and month-to-date measured savings for the API key. |

## License

The configuration in this repository is MIT. The hosted service is operated by Tensorust LLC; see https://router.tensorust.com/#pricing for terms.
