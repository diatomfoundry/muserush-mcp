# Installing MuseRush MCP Server

MuseRush is a hosted remote **Streamable HTTP** MCP server (`https://www.muserush.net/mcp`) with 21 read-only tools. No local packages, Node.js, Python, or Docker runtime is required.

## Setup Steps for AI Coding Assistants (Cline, Cursor, Windsurf, VS Code)

1. **Obtain credentials** (account required; Free tier gives 60 MCP calls/month at `$0/mo`, no credit card required):
   - If the client supports **OAuth 2.1 + PKCE (`S256`)** auto-discovery, connect directly to `https://www.muserush.net/mcp` and authorize scope `mcp:read`.
   - Otherwise, ask the user for their MuseRush Bearer API key from `https://www.muserush.net/account/`.

2. **Add the server entry to MCP settings** (for example `cline_mcp_settings.json` or `.mcp.json`):

```json
{
  "mcpServers": {
    "muserush": {
      "url": "https://www.muserush.net/mcp",
      "type": "streamableHttp",
      "headers": {
        "Authorization": "Bearer YOUR_MUSERUSH_API_KEY"
      }
    }
  }
}
```

*(If your client uses OAuth 2.1 auto-discovery, omit the `headers` block.)*

3. **Verify connectivity (zero quota used)**:
   Call the zero-quota `muserush_playbook` tool with arguments:

```json
{
  "topic": "overview"
}
```

4. **Confirm**:
   A successful response returns the MuseRush workflow playbook without consuming monthly call quota.
