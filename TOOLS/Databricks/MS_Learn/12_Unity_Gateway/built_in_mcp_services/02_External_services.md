---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/built_in_mcp_services/02_External_services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks-provided MCPs - External services

[← MCP server URL + Databricks data and tools](<01_MCP_server_URL_Databricks_data_and.md>) · [Legacy workspace endpoints →](<03_Legacy_workspace_endpoints.md>) · section 2/3 of [Databricks-provided MCPs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Choose a Databricks-provided MCP for data or external services, connect your agent, and find legacy workspace endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/built-in-mcp-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a tool asks you to sign in, open the login link returned by the MCP, authorize access to your provider account, and retry the call. If your organization requires approval, share the app name from the consent screen with your administrator.

| MCP | Connects to |
| --- | --- |
| `system.ai.slack` | [Slack MCP server](https://docs.slack.dev/ai/slack-mcp-server/) |
| `system.ai.github` | [GitHub MCP server](https://github.com/github/github-mcp-server) |
| `system.ai.atlassian` | Jira and Confluence through the [Atlassian Rovo MCP server](https://www.atlassian.com/platform/rovo-mcp) |
| `system.ai.google_drive` | Google [Drive](https://developers.google.com/workspace/drive/api/guides/about-sdk), [Docs](https://developers.google.com/workspace/docs/api/concepts/document), [Sheets](https://developers.google.com/workspace/sheets/api/reference/rest), and [Slides](https://developers.google.com/workspace/slides/api/guides/overview) APIs |
| `system.ai.google_calendar` | [Google Calendar API](https://developers.google.com/workspace/calendar/api/guides/overview) |
| `system.ai.gmail` | [Gmail API](https://developers.google.com/workspace/gmail/api/guides) |
| `system.ai.microsoft_365` | SharePoint, Outlook, and Teams through [Microsoft Graph](https://learn.microsoft.com/en-us/graph/overview) |

For the permissions each MCP requests, see [Managed OAuth providers](<../managed_oauth.md>). Verify that the provider and your intended use meet your organization's compliance requirements.

### GitHub private repositories

By default, `system.ai.github` can access only public repositories. A GitHub organization administrator must:

1. Install the [Databricks GitHub connector app](https://github.com/apps/databricks-github-connector) and grant it access to the required repositories.
2. If the organization uses an [IP allowlist](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization#about-allowed-ip-addresses), add the Azure Databricks [serverless outbound IPs](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) for your workspace's cloud and region.

## Connect your agent

Open **Unity Gateway** in your workspace and select **MCPs**. Copy the MCP name, such as `system.ai.github`, and follow your setup guide:

- [Claude Code, Codex, Cursor, and other coding agents](<../coding_agent_supported_agents.md#connect-your-agent>)
- [Python agents](<../../13_Develop_agents/use_mcp_tools/_index.md>)

For clients that require a server URL, use the [URL pattern above](#server-url).

For sign-in, permissions, and connection errors, see [MCP authentication and networking](<../authentication_networking.md>).

## Limitations

- `system.ai.sandbox` does not have network egress.
- `system.ai.web_search` and `system.ai.sandbox` aren't available to users with only the [consumer access](<../../11_Genie/consumers.md>) entitlement.
