---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_claude/03_Claude_connectors"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Claude Code - Claude connectors

[← Claude desktop app](<02_Claude_desktop_app.md>) · [Troubleshooting →](<04_Troubleshooting.md>) · section 3/4 of [Connect Claude Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Connect Claude Code (CLI) and the Claude desktop app to Unity Gateway to route requests through governed Azure Databricks models and external providers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For `system.ai.dbsql`, first enable the [Unity Gateway beta](<../databricks_sql.md>).

Use a [custom connector](https://support.anthropic.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp) to add Azure Databricks MCP tools to Claude on the web or desktop using your Claude account.

1. Have an account admin [create an OAuth client](<../authentication_networking.md#connect-oauth>). For an MCP, select the `ai-gateway` scope and register both redirect URLs:

   - `https://claude.ai/api/mcp/auth_callback`
   - `https://claude.com/api/mcp/auth_callback`
2. In Claude, open **Settings > Connectors > Add custom connector**.
3. Enter the MCP URL:

   ```text
   https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>
   ```
4. Enter the OAuth client ID and, for a confidential client, its secret. Click **Add** and complete sign-in.
5. In a conversation, enable the connector and ask Claude to call one of its tools. For `system.ai.dbsql`, try `SELECT 1 AS result`.

If your workspace restricts incoming IPs, allow [Claude's outbound IPs](https://docs.anthropic.com/en/api/ip-addresses). See [MCP authentication and networking](<../authentication_networking.md>) for permissions, provider login, and troubleshooting.

Use a personal access token in Claude desktop for local testing

This option requires Node.js with `npx` and a [personal access token](<../../23_Developers/pat/_index.md>). It works for Databricks-provided and registered MCPs, and legacy workspace endpoints. Servers hosted on Databricks Apps require OAuth.

Merge this entry into `claude_desktop_config.json` at `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS or `%APPDATA%\Claude\claude_desktop_config.json` on Windows:

```json
{
  "mcpServers": {
    "databricks-tools": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>",
        "--header",
        "Authorization: Bearer <databricks-pat>"
      ]
    }
  }
}
```

Replace the placeholders, keep tokens out of source control, and restart Claude desktop. Ask Claude to call a read-only tool to verify the connection.
