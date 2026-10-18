---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/managed_oauth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/managed-oauth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed OAuth providers

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/managed-oauth)

<!-- explainer:start -->
> **From Microsoft Learn** - Supported providers, configuration notes, and scopes for HTTP connections that use Databricks managed OAuth.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/managed-oauth](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/managed-oauth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this reference to check provider settings and scopes when you [register an external MCP server](<register_mcp_service.md>) or [create an HTTP connection](<../06_Data_guides/http/_index.md>).

Azure Databricks offers managed OAuth flows for select API tool providers. You don't need to register your own OAuth app or manage credentials. Azure Databricks recommends Managed OAuth for development and testing. If production use cases require generating custom OAuth credentials, see the providers' documentation for more information.

## Requirements

Create a Unity Catalog [HTTP connection](<../06_Data_guides/http/_index.md>) with the **OAuth User to Machine Per User** auth type, and select your provider from the **OAuth Provider** drop-down menu. For detailed steps, see [Create a connection to the external service](<../06_Data_guides/http/_index.md>).

## Services with managed OAuth support

The following integrations use OAuth credentials that Azure Databricks manages and stores securely in the backend. The provider prompts each user to authorize on first use.

| Provider | Configuration notes | Supported scopes | Description |
| --- | --- | --- | --- |
| **Google Drive API** | None | `https://www.googleapis.com/auth/drive https://www.googleapis.com/auth/documents.readonly https://www.googleapis.com/auth/spreadsheets.readonly offline_access` | Read and write access to the Google Drive files the user can access, including Google Docs and Google Sheets, plus sharing, comments, and file management. |
| **Gmail API** | None | `https://www.googleapis.com/auth/gmail.modify offline_access` | Read and write access to Gmail messages, threads, drafts, and labels. |
| **Google Calendar API** | None | `https://www.googleapis.com/auth/calendar.readonly https://www.googleapis.com/auth/calendar.events offline_access` | Read access to Google Calendar calendars and free/busy information, plus read and write access to events. |
| **Microsoft 365 API** | None | See [Microsoft 365 scopes](#microsoft). | Read and write access via Microsoft Graph to SharePoint and OneDrive files, Outlook mail and calendar, and Microsoft Teams chats, channels, and meetings. |
| **Glean** | Requires Host. Base path is configurable (defaults to `/mcp/default`). | `mcp` | Access Glean enterprise search, chat, documents, and agent tools. |
| **GitHub** | Uses GitHub App permissions rather than OAuth scopes. The **OAuth scope** field is not used. | Contents: Read and write; Issues: Read and write; Pull requests: Read and write; Metadata: Read; Members: Read; Projects: Read | Read and write access to GitHub repository contents, issues, and pull requests; read access to organization members and project data. |
| **Atlassian** | None | `read:jira-work read:page:confluence read:space:confluence read:comment:confluence read:hierarchical-content:confluence search:jira-work search:confluence read:me read:account write:jira-work write:page:confluence offline_access` | Read and write access to Jira issues and Confluence pages; search Jira and Confluence content. |
| **Slack** | None | `search:read.public search:read.private search:read.mpim search:read.im search:read.files search:read.users channels:history groups:history mpim:history im:history canvases:read users:read users:read.email chat:write canvases:write channels:read groups:read im:read mpim:read channels:write groups:write im:write mpim:write reactions:read reactions:write` | Search Slack messages, files, channels, canvases, and users; read channel, group, MPIM, and DM history and details; post messages and write canvases; create and manage conversations; read and add reactions. |

If Azure Databricks adds a scope to a provider after a user authorized the connection, that user's connection doesn't get the new scope automatically. The user must reconnect before they can use features that need the new scope.

## Microsoft 365 scopes

The **Microsoft 365 API** provider connects through the [Microsoft Graph API](https://learn.microsoft.com/en-us/graph/permissions-reference). The tables below describe the purpose of each [Microsoft Graph permission (scope)](https://learn.microsoft.com/en-us/graph/permissions-reference) that Azure Databricks requests, grouped by the Microsoft 365 content the scope supports.

The scopes define the maximum set of actions the connection can attempt on a user's behalf. The content a connection can access still depends on how your organization configures the connection and on the accessing user's own Microsoft 365 permissions. Scopes ending in `.All` are organization-wide permissions that typically require a Microsoft 365 administrator to consent on behalf of the organization; effective access still depends on the connection's permission model and the accessing user's permissions.

The scopes listed here are representative and can change. The exact set of scopes requested for a connection appears on the Microsoft consent screen when a user connects.

The following table lists the scopes for SharePoint and OneDrive files:

| Scope | Purpose |
| --- | --- |
| `Sites.Read.All` | Read items in all site collections so a connection can search SharePoint sites. |
| `Sites.ReadWrite.All` | Read and write items in all site collections. |
| `Files.Read.All` | Read all files the signed-in user can access. |

The following table lists the scopes for Microsoft Teams:

| Scope | Purpose |
| --- | --- |
| `Chat.Read` | Read the signed-in user's chat messages. |
| `Channel.ReadBasic.All` | Read channel names and descriptions the signed-in user can access. |
| `ChannelMessage.Read.All` | Read messages in channels the signed-in user can access. |
| `ChatMessage.Send` | Send chat messages on behalf of the signed-in user. |
| `ChannelMessage.Send` | Send channel messages on behalf of the signed-in user. |
| `Team.ReadBasic.All` | Read the names and descriptions of teams the signed-in user can access. |

The following table lists the scopes for Outlook mail:

| Scope | Purpose |
| --- | --- |
| `Mail.Read` | Read the signed-in user's mail. |
| `Mail.Read.Shared` | Read mail the signed-in user can access, including shared and delegated mailboxes. |
| `Mail.ReadWrite` | Read and write the signed-in user's mail. |
| `Mail.Send` | Send mail as the signed-in user. |

The following table lists the scopes for Calendar:

| Scope | Purpose |
| --- | --- |
| `Calendars.Read` | Read events in the signed-in user's calendars. |
| `Calendars.Read.Shared` | Read events in calendars the signed-in user can access, including shared calendars. |
| `Calendars.ReadWrite` | Read and write events in the signed-in user's calendars. |

The following table lists the scopes for online meetings:

| Scope | Purpose |
| --- | --- |
| `OnlineMeetingTranscript.Read.All` | Read transcripts of the signed-in user's online meetings. |
| `OnlineMeetingAiInsight.Read.All` | Read AI-generated insights, such as meeting notes, from the signed-in user's online meetings. |
| `OnlineMeetingArtifact.Read.All` | Read artifacts, such as attendance reports, from the signed-in user's online meetings. |
| `OnlineMeetingRecording.Read.All` | Read recordings of the signed-in user's online meetings. |

The following table lists the scopes for identity and authentication:

| Scope | Purpose |
| --- | --- |
| `User.Read` | Read the signed-in user's profile to identify them. |
| `User.ReadBasic.All` | Read basic profiles of other users to resolve people referenced in content. |
| `offline_access` | Maintain the connection with a refresh token so the user doesn't reauthenticate on every request. |
| `openid` | Sign the user in with OpenID Connect. |
| `profile` | Read the user's basic profile during sign-in. |
| `email` | Read the user's email address during sign-in. |

If needed, allowlist the following redirect URIs that managed OAuth uses:

| Cloud | Redirect URI |
| --- | --- |
| AWS | `https://oregon.cloud.databricks.com/api/2.0/http/oauth/redirect` |
| Azure | `https://westus.azuredatabricks.net/api/2.0/http/oauth/redirect` |
| GCP | `https://us-central1.gcp.databricks.com/api/2.0/http/oauth/redirect` |

For managed OAuth providers with a published Model Context Protocol (MCP) server, such as Glean, GitHub, Atlassian, and Slack, Azure Databricks can manage the OAuth credentials when you register the server as an MCP Service. See [External MCP servers](<register_mcp_service.md>).
