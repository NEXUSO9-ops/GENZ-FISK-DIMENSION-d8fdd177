# Amazon Q Developer configuration

This directory configures Amazon Q Developer for this repository.

- `project-rules.md` — rules Amazon Q applies to every chat, inline suggestion, and
  code review in this repo. Edit freely; keep the Security section intact.
- `mcp.json` — project-level MCP server configuration, currently empty. Add servers
  under `mcpServers` as shown below.

## Adding an MCP server

Reference secrets through environment variables — never put key values in this file:

```json
{
  "mcpServers": {
    "fisk-dimension": {
      "command": "node",
      "args": ["./mcp-server/fisk-mcp.js"],
      "env": {
        "ELEVENLABS_API_KEY": "${ELEVENLABS_API_KEY}",
        "ENS_RPC_URL": "${ENS_RPC_URL}",
        "OMEGA9_ENDPOINT": "${OMEGA9_ENDPOINT}"
      }
    }
  }
}
```

The example above follows the FISK DIMENSION integration guide: it would only work
once `mcp-server/fisk-mcp.js` exists in the repo and the listed environment variables
are set. Amazon Q requires an explicit permission grant for each MCP tool, and the
server is only started when you opt in.
