<p align="center"><img src="assets/icon.png" width="96" alt="LLCDrop"></p>

# LLCDrop MCP server

Florida business filings, property records and your LLCDrop leads and lists.

This is a hosted remote server. There is nothing to install or run.

| | |
|---|---|
| Server URL | `https://api.llcdrop.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth, in your browser |
| Registry name | `com.llcdrop/mcp` |

## Connect

**Claude Code**

```bash
claude mcp add --transport http llcdrop https://api.llcdrop.com/mcp
```

Then run `/mcp` and finish the sign-in in your browser.

**Cursor and other clients**

```json
{
  "mcpServers": {
    "llcdrop": {
      "url": "https://api.llcdrop.com/mcp"
    }
  }
}
```

**Claude and ChatGPT:** add a custom connector, paste the server URL, choose OAuth and sign in.

## Try it

- Find Florida businesses whose name starts with Harborline.
- How many businesses filed in Broward County in the last 30 days?
- Show me the newest leads in my account.

## Access

You need an LLCDrop account. Access follows your LLCDrop plan and role, and you can remove the app at any time in Settings, Developers, Connected apps.

[Docs](https://llcdrop.com/developers/connect-ai) · [Privacy](https://llcdrop.com/legal/privacy) · [Terms](https://llcdrop.com/legal/terms) · [Support](https://llcdrop.com/contact)

This repository holds the listing for the hosted server. The server's source is not public.

## Network and credentials

The plugin calls one address, `https://api.llcdrop.com/mcp`. It ships no scripts or hooks and needs no API key or environment variable. Sign-in is OAuth in your browser.

## License

The files in this repository are under the [MIT License](LICENSE). The hosted LLCDrop service, its name and its logo are not; use of the service is governed by the [LLCDrop terms](https://llcdrop.com/legal/terms).

Published by Cuanto Labs LLC.
