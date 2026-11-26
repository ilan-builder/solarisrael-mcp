# Installing the Solar Israel MCP server (for Cline and other agents)

Solar Israel is a hosted remote MCP server. There is nothing to clone, build or run, and no API key.

Add this to `cline_mcp_settings.json` (or your client MCP config):

```json
{
  "mcpServers": {
    "solarisrael": {
      "type": "streamableHttp",
      "url": "https://www.solarisrael.co/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

If your client only runs stdio servers, use the bridge instead:

```json
{
  "mcpServers": {
    "solarisrael": { "command": "npx", "args": ["-y", "mcp-remote", "https://www.solarisrael.co/mcp"] }
  }
}
```

Check the setup: call the `get_solar_facts` tool. It returns verified 2026 Israeli solar price ranges, feed-in tariff text, and calculator assumptions.

Limits: read-only, no API key, 30 requests per minute and 500 requests per day per IP.
