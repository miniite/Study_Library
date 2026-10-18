---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_claude/01_Prerequisites_Claude_Code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Claude Code - Prerequisites + Claude Code

[← overview](<_index.md>) · [Claude desktop app →](<02_Claude_desktop_app.md>) · section 1/4 of [Connect Claude Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Connect Claude Code (CLI) and the Claude desktop app to Unity Gateway to route requests through governed Azure Databricks models and external providers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

You need your Azure Databricks workspace URL and access to the models you want to use. For desktop setup, install the latest [Claude desktop app](https://claude.com/download) and ask your account admin for an OAuth client ID, as described below.

If your admin has already configured your device, follow your organization's sign-in and launch instructions.

### Use the Unity Gateway CLI (recommended)

[Install `ug`](<../coding_agent_quickstart.md>), then run this command from your project directory:

```bash
ug claude
```

Follow the prompts to select your workspace and sign in. `ug` configures the connection and opens Claude Code in your terminal. Start working with the same prompts and commands you already use. To change models, enter `/model`.

Continue to [Add MCP tools](#add-mcp-tools) to connect data and services. To download shared skills, run `ug skills add` and select the skills you want. See [Add tools and skills](<../coding_agent_mcp_skills/_index.md>) for more options.

### Configure Claude Code manually

Merge the following settings into `~/.claude/settings.json`:

```json
{
  "env": {
    "ANTHROPIC_MODEL": "<model-api-name>",
    "ANTHROPIC_BASE_URL": "https://<workspace-hostname>/ai-gateway/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "<databricks-personal-access-token>",
    "ANTHROPIC_CUSTOM_HEADERS": "x-databricks-use-coding-agent-mode: true",
    "CLAUDE_CODE_USE_GATEWAY": "1",
    "ENABLE_PROMPT_CACHING_1H": "1",
    "ENABLE_TOOL_SEARCH": "true"
  }
}
```

Replace `<workspace-hostname>` with your workspace hostname, without `https://`. Set `<model-api-name>` to the full Unity Catalog name of a Claude model API you can access, and supply your Azure Databricks personal access token.

Run `claude` from your project directory. For other settings, see [Claude Code settings](https://code.claude.com/docs/en/settings).

### Add MCP tools

To use `system.ai.dbsql`, `system.ai.sandbox`, or `system.ai.web_search`, an account admin must enable the **Unity Gateway** beta from the account console **Previews** page. See [Manage account previews](<../../25_Administration/manage_previews.md#account>).

1. Open **Unity Gateway > MCPs** in your workspace. Choose a [built-in MCP](<../built_in_mcp_services/_index.md>) or [register your external MCP server](<../register_mcp_service.md>).
2. Copy the MCP's full name, such as `system.ai.github` or `<catalog>.<schema>.<service>`.
3. Confirm that you have [access to the MCP](<../govern_mcp_service/_index.md>).
4. After [installing `ug`](<../coding_agent_quickstart.md>), add the MCP to Claude Code:

   ```bash
   ug mcp add --agents claude --names <catalog>.<schema>.<service>
   ```

   Replace the placeholder with the name you copied. For example, use `--names system.ai.github` for GitHub. To choose services interactively, omit `--names`.

On first setup, follow the prompts to select your workspace, sign in, and choose a model. `ug` configures both model and MCP access and refreshes credentials. Restart Claude Code with `ug claude`, then [test a tool](#test-an-mcp-tool).

### Add MCP tools manually

Use the built-in OAuth client below, or [configure your own OAuth app](#custom-mcp-oauth). To add an MCP with the built-in client, run:

```bash
claude mcp add --transport http --scope user \
  --client-id claude-code --callback-port 3118 \
  databricks-tools \
  "https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service-name>"
```

Replace the hostname and MCP name. This uses the built-in `claude-code` OAuth client. Open Claude Code, enter `/mcp`, and sign in to the server with your Azure Databricks account. Repeat with a different server name for each MCP you want to add, then [test a tool](#test-an-mcp-tool).

Use your own OAuth app

1. Have an account admin open **Settings > App connections > Add connection** in the [account console](https://accounts.azuredatabricks.net).
2. Enter a name such as `claude-code-mcp`, clear **Generate a client secret** for a public client, set the redirect URL to `http://localhost:8080/callback`, and select the `ai-gateway` scope. Save and copy the **Client ID**. See [Create an OAuth app](<../../24_Technology_partners/enable_disable_oauth.md#enable-custom-app-ui>).
3. Register the MCP using that client ID and the matching callback port:

   ```bash
   claude mcp add --transport http --scope user \
     --client-id <client-id> --callback-port 8080 \
     databricks-tools \
     "https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>"
   ```
4. Open Claude Code, enter `/mcp`, and sign in. If your organization requires a confidential client, add `--client-secret` to the command and enter the secret when prompted.

### Test an MCP tool

1. In Claude Code, enter `/mcp` and check that the server is connected.
2. Ask Claude to list that server's tools, then request a read operation. For GitHub, ask it to find an issue in a repository you can access. For a custom server, use a tool and inputs you tested during registration.
3. If a tool call prompts you to sign in, open the login link returned by the MCP, complete provider consent, then retry the call.
4. Check that Claude makes a tool call and returns its result. A text answer alone doesn't verify the connection.

To use Azure Databricks data, connect `system.ai.genie_one_mcp` for business questions or `system.ai.dbsql` for SQL. For example, ask the SQL MCP to run `SELECT 1 AS result`.

For permissions, policies, and usage, see [Govern an MCP](<../govern_mcp_service/_index.md>).

### Connect skills manually

To expose published Unity Gateway skills as tools, register the skill registry as an HTTP MCP server:

```bash
claude mcp add --transport http --scope user \
  --header "Authorization: Bearer <databricks-personal-access-token>" \
  databricks-skill-registry \
  "https://<workspace-hostname>/ai-gateway/skills/?schema=<catalog>.<schema>"
```

Replace the placeholders with your workspace, token, and skill schema. Keep the trailing slash before `?schema`. To include multiple schemas, repeat the parameter: `?schema=main.default&schema=ml.prod`.

Restart Claude Code and check the connection with `/mcp`. Ask Claude to use a skill by its full name, such as `Use <catalog>.<schema>.<skill-name> to review this query.` This connection exposes skills as MCP tools; `ug skills add` downloads skills for native discovery instead.
