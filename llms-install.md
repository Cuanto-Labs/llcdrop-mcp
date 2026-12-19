# Installing the LLCDrop MCP server

LLCDrop is a hosted remote MCP server. Do not clone, build or run anything.

1. Add a remote server named `llcdrop` with URL `https://api.llcdrop.com/mcp` and Streamable HTTP transport.
2. Leave authentication on OAuth and finish the sign-in in the browser.

```json
{
  "mcpServers": {
    "llcdrop": {
      "url": "https://api.llcdrop.com/mcp"
    }
  }
}
```
