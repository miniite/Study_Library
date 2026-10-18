---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_codex/03_Add_MCP_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Codex - Add MCP tools

[← Configure models manually](<02_Configure_models_manually.md>) · [Add skills →](<04_Add_skills.md>) · section 3/5 of [Connect Codex](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Connect the Codex CLI and the ChatGPT desktop app to Unity Gateway to route requests through governed Azure Databricks models, MCP tools, and skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use `system.ai.dbsql`, `system.ai.sandbox`, or `system.ai.web_search`, an account admin must enable the **Unity Gateway** beta from the account console **Previews** page. See [Manage account previews](<../../25_Administration/manage_previews.md#account>).

1. Open **Unity Gateway > MCPs** in your workspace. Choose a [built-in MCP](<../built_in_mcp_services/_index.md>) or [register your external MCP server](<../register_mcp_service.md>).
2. Copy the MCP's full name, such as `system.ai.github` or `<catalog>.<schema>.<service>`.
3. Confirm that you have [access to the MCP](<../govern_mcp_service/_index.md>).

### Use the Unity Gateway CLI

[Install `ug`](<../coding_agent_quickstart.md>), then add the MCP to Codex:

```bash
ug mcp add --agents codex --names <catalog>.<schema>.<service>
```

Replace the placeholder with the name you copied. For example, use `--names system.ai.github` for GitHub. To choose services interactively, omit `--names`.

On first setup, follow the prompts to select your workspace, sign in, and choose a model. `ug` configures both model and MCP access and refreshes credentials. For MCP access with your own OAuth app, use the manual setup below.

Restart Codex with `ug codex`, or reopen the desktop app, then [test a tool](#test-an-mcp-tool).

### Configure MCPs manually

Use a public Azure Databricks OAuth app to sign in and refresh credentials. These settings apply to the terminal agent and desktop app.

Set up an OAuth app

1. Close Codex. In `~/.codex/config.toml`, add these settings at the top level, before any table headers. They give the local OAuth callback a fixed port:

   ```toml
   mcp_oauth_callback_port = 8080
   mcp_oauth_callback_url = "http://127.0.0.1:8080/callback"
   ```
2. Have an account admin open **Settings > App connections > Add connection** in the [account console](https://accounts.azuredatabricks.net). Use a name such as `codex-mcp`, clear **Generate a client secret**, set the redirect URL to `http://127.0.0.1:8080/callback`, and select the `ai-gateway` scope. Save and copy the **Client ID**. See [Create an OAuth app](<../../24_Technology_partners/enable_disable_oauth.md#enable-custom-app-ui>).
3. Register the MCP in Codex, replacing the placeholders:

   ```bash
   codex mcp add databricks-tools \
     --url "https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>" \
     --oauth-client-id <client-id>
   ```
4. Check the callback URL printed by Codex. It can include a server-specific suffix. Have the admin add that exact URL to the OAuth app's redirect URLs before signing in. Repeat this check when adding another server.
5. Sign in, then reopen Codex:

   ```bash
   codex mcp login databricks-tools --scopes ai-gateway,offline_access
   ```

For callback settings, see [OpenAI's MCP authentication instructions](https://developers.openai.com/codex/mcp). Then [test a tool](#test-an-mcp-tool).

Use a personal access token for local testing

Add the following to `~/.codex/config.toml`, replacing the hostname and token:

```toml
[mcp_servers.dbsql]
url = "https://<workspace-hostname>/ai-gateway/mcp-services/system.ai.dbsql"
http_headers = { Authorization = "Bearer <databricks-pat>" }
```

For another MCP, use a unique name under `mcp_servers` and replace `system.ai.dbsql` with its full name. Keep the file private, then restart Codex and test a tool.

### Test an MCP tool

1. In Codex, enter `/mcp` and check that the server is connected.
2. Ask Codex to list that server's tools, then request a read operation. For GitHub, ask it to find an issue in a repository you can access. For a custom server, use a tool and inputs you tested during registration.
3. If a tool call prompts you to sign in, open the login link returned by the MCP, complete provider consent, then retry the call. This sign-in gives the MCP access to your external account.
4. Check that Codex makes a tool call and returns its result. A text answer alone doesn't verify the connection.

To use Azure Databricks data, connect `system.ai.genie_one_mcp` for business questions or `system.ai.dbsql` for SQL. For example, ask the SQL MCP to run `SELECT 1 AS result`.

For permissions, policies, and usage, see [Govern an MCP](<../govern_mcp_service/_index.md>).
