---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_cursor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-cursor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Cursor

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-cursor)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect Cursor to Unity Gateway to route model requests through governed Azure Databricks models, and add MCP tools and skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-cursor](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-cursor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Cursor with models, MCP tools, and skills through Unity Gateway. Configure model access in Cursor IDE's settings. Use the Unity Gateway CLI (`ug`) to add MCP tools and skills, or configure them manually.

## Prerequisites

You need your Azure Databricks workspace URL and access to the models, MCPs, and skills you want to use. Install [Cursor](https://cursor.com/downloads). To use the `ug` MCP integration, also install [Cursor Agent](https://cursor.com/docs/cli/installation), which provides the `cursor-agent` command.

If your admin has already configured your device, follow your organization's setup instructions.

## Cursor IDE

### 1. Configure the base URL and API key

Open **Cursor > Settings > Cursor Settings > Models > API Keys**.

Enable **Override OpenAI Base URL** and enter:

```text
https://<workspace-hostname>/ai-gateway/cursor/v1
```

Replace `<workspace-hostname>` with your Azure Databricks workspace hostname. Paste your Azure Databricks personal access token into **OpenAI API Key**.

### 2. Add custom models

Click **+ Add Custom Model** in Cursor Settings. Enter the full name of a foundation model available in your workspace, then enable its toggle. Repeat for each model you want to use.

Example model names:

| Provider | Model name |
| --- | --- |
| OpenAI | `system.ai.gpt-5-5` |
| Gemini | `system.ai.gemini-3-5-flash` |
| Claude | `system.ai.claude-opus-4-6` |

Available models depend on your workspace and permissions. This connection uses Azure Databricks-provided models.

### 3. Test the connection

Open **Ask** mode with `Cmd+L` on macOS or `Ctrl+L` on Windows/Linux. Select your model and send a message. Requests using that custom model route through Unity Gateway.

## Cursor Agent in the terminal

### Use the Unity Gateway CLI

[Install `ug`](<coding_agent_quickstart.md>), then run this command from your project directory:

```bash
ug cursor
```

This opens Cursor Agent in your terminal. Start working with the same prompts and commands you already use. Models run through your Cursor account; `ug` does not configure model routing for Cursor Agent.

## Add MCP tools

To use `system.ai.dbsql`, `system.ai.sandbox`, or `system.ai.web_search`, an account admin must enable the **Unity Gateway** beta from the account console **Previews** page. See [Manage account previews](<../25_Administration/manage_previews.md#account>).

### Use the Unity Gateway CLI

With Cursor Agent installed, run:

```bash
ug mcp add --agents cursor
```

Select the MCPs you want to add. `ug` registers them in `~/.cursor/mcp.json`, which the IDE and terminal agent use. Restart Cursor or your agent session, then ask it to use a connected tool.

### Configure MCPs manually

Use OAuth for a connection with automatic token refresh, or a personal access token for local testing.

Use OAuth

This configuration uses [mcp-remote](https://github.com/geelen/mcp-remote) and requires Node.js with `npx`.

1. Have an account admin [create a public OAuth client](<authentication_networking.md#connect-oauth>) with redirect URL `http://localhost:3334/oauth/callback` and scope `ai-gateway`.
2. Merge this entry into `~/.cursor/mcp.json`, keeping existing servers:

   ```json
   {
     "mcpServers": {
       "databricks-tools": {
         "command": "npx",
         "args": [
           "-y",
           "mcp-remote",
           "https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>",
           "3334",
           "--static-oauth-client-info",
           "{\"client_id\":\"<client-id>\"}",
           "--static-oauth-client-metadata",
           "{\"scope\":\"ai-gateway offline_access\"}"
         ]
       }
     }
   }
   ```
3. Replace the hostname, MCP name, and client ID. Restart Cursor and complete sign-in in your browser.

For additional simultaneous connections, use a different callback port for each and register its matching redirect URL. If your organization requires a confidential client, see [mcp-remote's static OAuth credentials](https://github.com/geelen/mcp-remote#static-oauth-client-information).

Use a personal access token

Create a [personal access token](<../23_Developers/pat/_index.md>) and merge this entry into `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dbsql": {
      "url": "https://<workspace-hostname>/ai-gateway/mcp-services/system.ai.dbsql",
      "headers": {
        "Authorization": "Bearer <databricks-pat>"
      }
    }
  }
}
```

Replace the hostname and token. For another service, use a unique server name and replace `system.ai.dbsql` with its three-part Unity Catalog name. Keep unrelated server entries and keep tokens out of source control.

Restart Cursor, check the server in its MCP settings, and ask the agent to call a read-only tool. For `system.ai.dbsql`, try `SELECT 1 AS result`. Confirm that the agent makes a tool call and returns its result. If the MCP asks for provider consent, open its login link, complete sign-in, then retry the call. See [MCP authentication and networking](<authentication_networking.md>) for permissions and connection errors.

## Add skills

### Use the Unity Gateway CLI

Run the picker to download published skills:

```bash
ug skills add
```

Cursor reads the downloaded skills from `~/.agents/skills/`. Start a new session to use them. Downloads are local snapshots; re-run the command to get updates.

### Connect the skill registry manually

To load published skills through MCP, merge this entry into `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "databricks-skill-registry": {
      "url": "https://<workspace-hostname>/ai-gateway/skills/",
      "headers": {
        "Authorization": "Bearer <databricks-pat>"
      }
    }
  }
}
```

Replace the hostname and token, keeping the trailing slash in the URL. Restart Cursor and ask it to use a skill, such as `Use <catalog>.<schema>.<skill-name> to review this query.`

The registry exposes skills through MCP. To install skill files you already have, place the complete folder, including `SKILL.md` and bundled files, in `~/.agents/skills/` or your project's `.cursor/skills/`. See [Cursor's skills documentation](https://cursor.com/docs/skills).

Unity Gateway skills are in Beta. See [Govern skills](<govern_skills.md>) for enablement and permissions.

## Troubleshooting

**`ug cursor` cannot find Cursor Agent:** Install Cursor Agent and check that `cursor-agent` is available in your terminal.

**A custom model fails in the IDE:** Check the gateway URL, token expiration, model name, and your model permissions. Select the custom model in the conversation.

**An MCP or skill connection fails:** Check the URL, MCP permissions, and connector error. For manual connections, also check token expiration. For `ug` setup problems, run `ug doctor`.

**A downloaded skill is missing:** Check that its folder contains `SKILL.md` and is in a supported skill directory. User-level downloads apply to your local machine; they are not automatically available to Cloud Agents.

## Next steps

- [ug CLI reference](<coding_agent_ug_cli.md>)
- [Add tools and skills](<coding_agent_mcp_skills/_index.md>)
