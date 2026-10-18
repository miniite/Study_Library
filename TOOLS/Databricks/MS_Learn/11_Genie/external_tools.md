---
id: "TOOLS/Databricks/MS_Learn/11_Genie/external_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/external-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect a Genie Agent to external tools and sources

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/external-tools)

<!-- explainer:start -->
> **From Microsoft Learn** - A Genie Agent can search and take actions in Google Drive, Gmail, Microsoft 365, Slack, GitHub, and other apps through Databricks-provided MCP connectors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/external-tools](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/external-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Genie Agent can use Databricks-provided MCP (Model Context Protocol) connectors to pull context from and take actions in external tools and sources during an [Agent mode](<concepts/06_Agent_mode.md#agent-mode>) conversation. An agent author attaches the connectors, and each user authenticates to them individually. Every tool call runs with the permissions of the user who asks the question.

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **MCP tools in Genie Agents** from the **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

Note

Genie Agents were formerly known as Genie Spaces.

## How MCP connectors work in a Genie Agent

MCP connectors let a Genie Agent combine its SQL and file analysis with the external applications your organization already uses. For example, a single conversation can analyze a sales table, pull related context from Google Drive, and draft a summary email. Azure Databricks governs every tool call through Unity Catalog and Unity Gateway. See [Govern an MCP](<../12_Unity_Gateway/govern_mcp_service/_index.md>).

MCP tools fall into two categories:

- **Read-only tools** (search, fetch, and list) run automatically.
- **Write tools** (for example, sending a message or drafting an email) pause and ask the user to approve the action before it runs.

Genie Agents support the following Databricks-provided MCP connectors:

- **Google Drive**: Search and create Google Docs, Sheets, and Slides; edit Docs it created.
- **Gmail**: Search, read, and draft email.
- **Google Calendar**: Search and create calendar events.
- **Microsoft 365**: Search SharePoint, Teams, Outlook, and Calendar; draft Outlook email.
- **Atlassian**: Search and update Jira and Confluence.
- **Glean** (Beta): Search across your organization's connected apps using Glean.
- **Slack**: Search Slack messages and channels, and send messages.
- **GitHub**: Search and update repositories, issues, and pull requests.

## Requirements

The following requirements apply to the agent and its users:

- [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>) enabled in your workspace.
- Agent mode available in your region. See [Databricks Designated Services](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services).

- Unity Gateway available in your region. See [supported regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).

- Both the **Workspace access** and **Databricks SQL access** entitlements for every user of the agent. Consumer-only, Databricks SQL-only, and account-only users can't use MCP tools. See  [Access entitlements](<../26_Security_compliance/entitlements.md#access-entitlements>).
- An account in each connected external system for every user of the agent.

## Add connectors to a Genie Agent

To attach connectors to a Genie Agent:

1. Open your Genie Agent.
2. Open the **Sources** tab, then click **Add**.
3. Select one or more MCP Services.

To attach a connector, you need `EXECUTE` on the connector's MCP Service in Unity Catalog, plus `USE CATALOG` and `USE SCHEMA` on its parent catalog and schema. Connectors you don't have permission to run are unavailable. See [Databricks-provided MCPs](<../12_Unity_Gateway/built_in_mcp_services/_index.md>).

### Configure tools

After you attach a connector, configure how the agent uses it:

- Add a clear **Description** that explains how and when the agent should use the connector's tools. For example, you can instruct the agent on a required ticket-title format or tell it to look up a user's profile at the start of each conversation.
- Enable or disable individual tools within a connector to scope which actions the agent can take.

## Use MCP tools in a conversation

To use MCP tools in a Genie Agent:

1. Open a Genie Agent that has MCP connectors attached.
2. Turn on Agent mode in the chat box.
3. Authenticate to the connector from the **Configure** panel. If the agent needs a connector you haven't authorized, or your authentication has expired, the agent prompts you to sign in.
4. Send a prompt that uses the connector. When the agent calls a write tool, choose **Allow once** to approve the single action, **Always allow in this chat** to approve that tool for the rest of the conversation, or **Reject** to decline it.

To confirm a connector works, ask a question that requires it, for example "Search my Google Drive for the Q3 sales plan." The agent cites the external resource it used in its response.

## Limitations

The following limitations apply:

- MCP tools run only in Agent mode. They don't run in Chat mode.
- Through the [Agent mode APIs](https://docs.databricks.com/api/genie/v1/agent-mode-create-response), only read tools work, and users can't authenticate to a connector. Complete authentication and write-tool approval in the UI.
- For compliance guidance for connected applications, see [External provider requirements](<../12_Unity_Gateway/built_in_mcp_services/_index.md>).

The following sections describe limitations for specific connectors.

### Google Drive

- When authorizing Google Drive, you might see an **Unverified app** screen. Click **Advanced** and continue the authorization process.
- Maximum file size is 25 MB.
- Only native Google Workspace files (Docs, Sheets, Slides) are supported. PDFs, images, and other binary formats are not supported.
- The connector can create Google Docs, Sheets, and Slides, and edit Google Docs it created. It can't edit Docs created outside the connector, or edit existing Sheets or Slides.
- Reading a very large document can be slow.

Note

The use and transfer of raw or derived user data received from Google Workspace APIs will adhere to the [Google API services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

### Gmail

- The connector can search, read, and draft email, but it can't send email or edit existing messages.
- The connector can't add Drive files as native Gmail attachments. As a workaround, include links to the files in the email body.

### Microsoft 365

- Includes SharePoint, Teams, Outlook, and Calendar.
- The connector can draft Outlook email but can't send it.
- Maximum file size is 25 MB for SharePoint files.
- Supported SharePoint file types include built-in SharePoint documents, spreadsheets, and presentations, as well as common text-based formats such as `.txt`, `.csv`, `.json`, `.md`, and others. PDFs, images, and other binary formats are not supported.

### Glean (Beta)

- Glean is search-only. It can't read a document from a direct link.
- A metastore admin must first configure the Glean tenant ID before non-admin users can use the connection. The admin can enter the tenant ID when first connecting to Glean.
- To connect to a specific [Glean MCP server](https://docs.glean.com/administration/platform/mcp/create-mcp-servers), a metastore admin can optionally set the MCP server path (for example, `/mcp/eng`) when setting up the connection. Leave this field blank to use the default path (`/mcp/default`). Non-admin users cannot specify or change the Glean MCP server path.

### Slack

- The connector can't edit or delete a message after sending it.

### GitHub

- Writes are limited to file contents, issues, and pull requests.
- By default, the Databricks GitHub MCP connector can access only public repositories. To give the connector read access to your private enterprise repositories, a GitHub organization admin must complete additional setup. See [GitHub private repositories](<../12_Unity_Gateway/built_in_mcp_services/_index.md>).
- GitHub Enterprise Server (the self-hosted version of GitHub) is not supported.

## Additional resources

See the following resources for related information:

- [Connect Genie One to external tools and sources](<external_sources.md>)
- [Databricks-provided MCPs](<../12_Unity_Gateway/built_in_mcp_services/_index.md>)
- [Managed OAuth providers](<../12_Unity_Gateway/managed_oauth.md>)
- [External MCP servers](<../12_Unity_Gateway/register_mcp_service.md>)
- [AI governance with Unity Gateway](<../28_AI_governance/ai_gateway.md>)
