---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_bring_your_own_providers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-bring-your-own-providers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up model capacity

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-bring-your-own-providers)

<!-- explainer:start -->
> **From Microsoft Learn** - Make models available to coding agents through Unity Gateway: use Azure Databricks models or connect your own external model providers, then grant access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-bring-your-own-providers](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-bring-your-own-providers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Make models available to your team's coding agents through Unity Gateway in two ways: use Azure Databricks-provided models, or connect your organization's own model provider accounts. You can offer both, then grant your team access to the models they need.

## Use Azure Databricks models

Your workspace's Azure Databricks model APIs are available in Unity Gateway, referenced by their Unity Catalog names, such as `system.ai.claude-sonnet-4-6`. These are the foundation models your workspace serves.

To make a model available to your team, grant access to its model API (see [Grant access to models, MCP servers, and skills](#grant-access)), then add the model as a source for an agent in your [coding agent configuration](<coding_agent_configure_govern.md#coding-agent-configurations>).

For the available models and setup details, see [Govern model APIs](<model_services/_index.md>).

## Bring your own model providers

Connect coding agents to your organization's OpenAI, Anthropic, or Amazon Bedrock account through Unity Gateway. Register the external model provider once, then let developers use it with their Azure Databricks identity. Unity Gateway supplies the provider credentials, so developers do not need their own copy of the API key.

### Register a provider

In Unity Gateway, open **Providers** and create a provider. Choose its type, catalog, and schema, then enter its connection details, credentials, and the models to make available. For Amazon Bedrock, you can use a Azure Databricks service credential instead of an access key pair.

The provider has a Unity Catalog name such as `main.default.anthropic_prod`. See [Create and manage external providers](<create_model_provider_services/_index.md>) for setup steps and authentication requirements.

### Use the provider

To distribute the provider to your team, select it as the model source for an agent in your [coding agent configuration](<coding_agent_configure_govern.md#coding-agent-configurations>). Developers apply the configuration with `ug configure` and launch the agent as usual.

To select a provider when launching an agent, pass its Unity Catalog name to `--provider`:

| Agent | Supported provider | Launch command |
| --- | --- | --- |
| Claude Code | Anthropic or Amazon Bedrock (Runtime) | `ug claude --provider main.default.anthropic_prod` |
| Codex | OpenAI | `ug codex --provider main.default.openai_prod` |
| Gemini CLI | Google Gemini Enterprise | `ug gemini --provider main.default.gemini_prod` |

Replace the example names with your registered external model providers. The command opens the agent with requests routed through that provider. Select a model the provider makes available; for Amazon Bedrock (`bedrock-runtime`), use its Runtime model IDs. Amazon Bedrock Mantle is a separate provider with different model IDs.

These are the provider combinations supported by the `ug` launch commands with `--provider`. The Unity Gateway [full provider list](<model_provider_services.md>) includes additional external model providers.

## Grant access to models, MCP servers, and skills

Adding a resource to a coding agent configuration does not grant access to it. Grant developers the required Unity Catalog privileges before distributing the configuration.

| Resource | Required privilege | Details |
| --- | --- | --- |
| Models | `EXECUTE` on the model API. | [Govern model access](<govern_model_services.md>) |
| External model providers | `EXECUTE` on the provider. | [Govern external provider access](<govern_model_provider_services.md>) |
| MCP servers | `EXECUTE` on the registered MCP server. Users also need any permissions required by its underlying tools and data. | [Govern MCP access](<govern_mcp_service/_index.md>) |
| Skills | `READ VOLUME` to read and download the skill. | [Govern skills](<govern_skills.md>) |

Users also need `USE CATALOG` and `USE SCHEMA` on each resource's parent catalog and schema. Manage these grants for your team's group in Catalog Explorer.

Use Unity Catalog permissions to restrict access. Removing a resource from the configuration changes the shared setup; it does not revoke an existing grant.

## Next steps

- [Configure coding agents centrally](<coding_agent_configure_govern.md>)
- [Unity Gateway CLI reference](<coding_agent_ug_cli.md>)
