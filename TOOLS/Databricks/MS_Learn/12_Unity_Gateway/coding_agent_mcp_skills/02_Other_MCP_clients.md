---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_mcp_skills/02_Other_MCP_clients"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add tools and skills - Other MCP clients

[← Prerequisites + Add MCP tools](<01_Prerequisites_Add_MCP_tools.md>) · [Add skills →](<03_Add_skills.md>) · section 2/3 of [Add tools and skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Add governed MCP servers and Unity Gateway skills to your coding agent with the Unity Gateway CLI, or configure them manually.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For `system.ai.dbsql`, first enable the [Unity Gateway beta](<../databricks_sql.md>).

For Claude Code, Codex, or Cursor, use your [agent's guide](<../coding_agent_supported_agents.md#connect-your-agent>). For Claude on the web or desktop, follow [Claude connectors](<../coding_agent_claude/03_Claude_connectors.md#claude-connectors>).

For the clients below, choose an MCP under **Unity Gateway > MCPs** and use this URL:

```text
https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>
```

Replace the hostname and MCP name. For example, use `system.ai.genie_one_mcp` for Genie One or `system.ai.dbsql` for Databricks SQL. You need [MCP permissions and provider sign-in](<../authentication_networking.md#authentication-and-security>).

### ChatGPT

1. Enable [Developer Mode](https://developers.openai.com/apps-sdk/deploy/connect-chatgpt/) in ChatGPT. Availability depends on your account and workspace policy.
2. Follow the linked ChatGPT instructions to add an MCP connection with your MCP URL and choose **OAuth**.
3. Copy the exact OAuth redirect URL shown by ChatGPT. Have an account admin [create a Azure Databricks OAuth client](<../authentication_networking.md#connect-oauth>) with that URL and the `ai-gateway` scope. See [ChatGPT OAuth redirect URLs](https://developers.openai.com/apps-sdk/build/auth/) for callback details.
4. Enter the client ID and secret, if applicable, in ChatGPT. Save the connection and complete sign-in.
5. Select the MCP connection in a conversation and ask it to use a read-only tool.

If IP access lists are enabled, allow [ChatGPT's outbound IPs](https://openai.com/chatgpt-actions.json).

### Windsurf

Use the [manual OAuth configuration for Cursor](<../coding_agent_cursor.md#mcp-oauth>), saving the JSON in `~/.codeium/windsurf/mcp_config.json`. This uses `mcp-remote` with your registered OAuth client ID.

Restart Windsurf, complete browser sign-in, and ask the agent to call a read-only tool. See [Windsurf MCP configuration](https://docs.windsurf.com/windsurf/cascade/mcp).

### Replit

For local testing with a [personal access token](<../../23_Developers/pat/_index.md>):

1. In your Replit workspace, click **Add MCP Server** and enter the MCP URL.
2. Add the custom header `Authorization` with value `Bearer <databricks-pat>`.
3. Save and ask the agent to call a read-only tool.

Keep the token out of source control. For current authentication options, see [Replit MCP documentation](https://docs.replit.com/replitai/mcp/overview).

Confirm that the client makes a tool call and returns its result. For `system.ai.dbsql`, try `SELECT 1 AS result`. If the connection fails, see [MCP authentication and networking](<../authentication_networking.md>).
