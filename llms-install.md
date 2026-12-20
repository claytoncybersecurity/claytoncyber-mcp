# Installing Clayton Cybersecurity Public MCP (`https://claytoncyber.com/mcp`)

This is a hosted, zero-authentication **Streamable HTTP** MCP server. No local packages, Docker containers, or API keys are required.

## Configuration

Add the following server entry to your MCP client configuration (Claude Code, Cursor `.cursor/mcp.json`, VS Code, Cline Remote Servers, Windsurf, Codex, or Antigravity):

```json
{
  "mcpServers": {
    "claytoncyber": {
      "type": "streamable-http",
      "url": "https://claytoncyber.com/mcp"
    }
  }
}
```

## Verify Connection

```bash
curl -sS -X POST https://claytoncyber.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```
