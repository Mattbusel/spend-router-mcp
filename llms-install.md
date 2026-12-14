# Installing the Tensorust Spend Router MCP server (for Cline and other AI agents)

This is a hosted (remote) MCP server. There is nothing to clone, build or run locally. Setup is one entry in the MCP settings file.

- Endpoint: `https://router.tensorust.com/api/mcp`
- Transport: Streamable HTTP
- Auth: none for demo mode (rate-limited). A `trk_live_` key lifts the limits; only add it if the user gives you one.

## Steps for Cline

1. Open Cline's MCP settings file (`cline_mcp_settings.json`; in VS Code: MCP Servers, Configure, "Configure MCP Servers").
2. Add this entry under `mcpServers`, keeping any servers already there:

```json
{
  "mcpServers": {
    "spend-router": {
      "type": "streamableHttp",
      "url": "https://router.tensorust.com/api/mcp",
      "timeout": 60,
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Save the file. Cline connects on its own; no restart is needed.

Notes:

- Keep `"type": "streamableHttp"`. Cline treats an entry with a `url` and no `type` as a legacy SSE server, and this endpoint does not serve SSE.
- Do not add an `Authorization` header unless the user gives you a key. With a key, add `"headers": { "Authorization": "Bearer trk_live_..." }` to the same entry.

## Check that it works

After saving, the server should show as connected. Ask Cline to call `route_model` with `{"prompt": "Summarize this paragraph in one line"}`. It returns the chosen model, its gateway ids and the estimated cost against the baseline.

From a shell:

```bash
curl -s -X POST https://router.tensorust.com/api/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
```

## Other clients

Claude Code: `claude mcp add --transport http spend-router https://router.tensorust.com/api/mcp`

Cursor, Windsurf and most other clients take the same URL. One-click buttons: https://tools.tensorust.com/mcp#spend-router
