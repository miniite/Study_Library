---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_claude/02_Claude_desktop_app"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Claude Code - Claude desktop app

[← Prerequisites + Claude Code](<01_Prerequisites_Claude_Code.md>) · [Claude connectors →](<03_Claude_connectors.md>) · section 2/4 of [Connect Claude Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Connect Claude Code (CLI) and the Claude desktop app to Unity Gateway to route requests through governed Azure Databricks models and external providers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### 1. Get an OAuth client ID

Ask your account admin to [create an OAuth application connection](<../../24_Technology_partners/enable_disable_oauth.md#enable-custom-app-ui>). In the Azure Databricks account console, open **Settings > App connections > Add connection** and use:

| Setting | Value |
| --- | --- |
| Identity type | Standard application |
| Application name | `claude-desktop` |
| Generate a client secret | Unchecked (public client) |
| Redirect URL | `http://127.0.0.1:53180/callback` |
| Access scopes | `ai-gateway` |

Save the connection and copy the **Client ID**. If you plan to connect skills, also register `http://127.0.0.1:53280/callback`.

### 2. Connect to Unity Gateway

From the desktop app's sign-in screen, select **Help > Troubleshooting > Enable Developer Mode**, then **Developer > Configure Third-Party Inference**.

On the **Connection** page, select **Gateway** and enter:

| Setting | Value |
| --- | --- |
| Credential kind | Interactive sign-in |
| Gateway base URL | `https://<workspace-hostname>/ai-gateway/anthropic` |
| Client ID | Your OAuth client ID |
| Issuer URL | `https://<workspace-hostname>/oidc` |
| Bearer token | Access token |
| Scopes | `ai-gateway` |
| Append `offline_access` | Enabled |
| Redirect port | `53180` |

Replace `<workspace-hostname>` with your Azure Databricks workspace hostname. Leave other settings at their defaults. See [Anthropic's gateway configuration](https://claude.com/docs/third-party/claude-desktop/gateway) for field details.

Click **Test connection** and sign in to Azure Databricks. Select **Apply Changes**, then **Save & Restart**. On the sign-in screen, choose the third-party configuration and start a conversation in **Code** or **Cowork**.

### 3. Add MCP tools and skills

Open **Developer > Configure Third-Party Inference > Connectors**. Under **Managed MCP servers**, add an entry for each MCP or skill registry you want to use.

Use these settings for both types of connector:

| Setting | Value |
| --- | --- |
| Transport | Streamable HTTP |
| OAuth | Bring your own client |
| Client ID | Your OAuth client ID |
| Client secret | Leave blank |
| Authorization server | `["https://<workspace-hostname>/oidc"]` |
| Scope | `ai-gateway` |
| Request `offline_access` | Enabled |
| Callback host | `127.0.0.1` |

**For an MCP**, find its three-part name under **Unity Gateway > MCPs** in your workspace. Give the connector a descriptive name, set **Callback port** to `53180`, and use this URL:

```text
https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service-name>
```

**For skills**, name the connector `databricks-skill-registry`, set **Callback port** to `53280`, and use:

```text
https://<workspace-hostname>/ai-gateway/skills/?schema=<catalog>.<schema>
```

Keep the trailing slash before `?schema`. To include multiple schemas, repeat the parameter: `?schema=main.default&schema=ml.prod`. These skills are exposed to Claude as tools through the connector.

For each connector, click **Sign in & test** and complete sign-in. Select **Apply Changes**, then **Save & Restart**. Ask Claude to use a connected tool or a skill by its full name. See [Add tools and skills](<../coding_agent_mcp_skills/_index.md>) for access requirements and more options.
