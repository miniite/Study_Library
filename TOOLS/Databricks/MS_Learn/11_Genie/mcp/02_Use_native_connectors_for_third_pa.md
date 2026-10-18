---
id: "TOOLS/Databricks/MS_Learn/11_Genie/mcp/02_Use_native_connectors_for_third_pa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/mcp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Genie Code to MCP servers - Use native connectors for third-party data sources

[← What is MCP?](<01_What_is_MCP.md>) · [Add MCP servers to Genie Code manually →](<03_Add_MCP_servers_to_Genie_Code_manu.md>) · section 2/3 of [Connect Genie Code to MCP servers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Connect Genie Code to MCP servers and native connectors for Google Workspace, Microsoft 365, Atlassian, Glean, Slack, and GitHub.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/mcp](https://learn.microsoft.com/en-us/azure/databricks/genie-code/mcp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code provides built-in connectors for common enterprise data sources:

- **Google Drive**: Search and create Google Docs, Sheets, and Slides; edit Docs it created.
- **Gmail**: Search, read, and draft email.
- **Google Calendar**: Search and create calendar events.
- **Microsoft 365**: Search SharePoint, Teams, Outlook, and Calendar; draft Outlook email.
- **Atlassian**: Search and update Jira and Confluence.
- **Glean** (Beta): Search across your organization's connected apps using Glean.
- **Slack**: Search Slack messages and channels, and send messages.
- **GitHub**: Search and update repositories, issues, and pull requests.

Connecting to these data sources allows Genie Code to search your documents and take actions in connected tools when answering questions. Each user authenticates individually, and OAuth tokens are not shared between users.

These connections use Databricks-provided MCP connectors, so there's no server to host and no OAuth app to register. Azure Databricks governs every connection through Unity Catalog and [Unity Gateway](<../../28_AI_governance/ai_gateway.md>). The gateway authorizes each tool call against your Unity Catalog permissions, applies built-in policies and approval requirements, and records usage and audit logs in system tables. See [External MCP servers](<../../12_Unity_Gateway/register_mcp_service.md>).

To connect a third-party data source:

1. In your workspace, click ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) Genie Code in the upper-right corner to open a chat.
2. In the prompt bar, click ![New icon.](<../../_media/plusicon_83f045_936c65.svg>) the plus icon.
3. Next to the data source you want to connect to, click **Connect**.
4. Complete the steps to sign in.

After you authenticate, Genie Code can search your documents when answering questions. Metastore administrators and connection owners can manage or revoke user permissions on the connection. See [Grant and revoke permissions on connections](<../../06_Data_guides/connections.md#grant-and-revoke-permissions-on-connections>).

Note

Data source tools don't always trigger automatically. If document search doesn't start, try explicitly prompting Genie Code to use the tool, for example "use Google Docs" or "use SharePoint."

To connect other data sources, manually add them to Genie Code. See [Add MCP servers to Genie Code manually](#add-mcp).

### Scheduled tasks and authentication

- Genie Code doesn't warn you when a connection's authentication expires. You might only find out when a tool call fails or when you open the connections list. Re-authenticate to resolve.
- Changing a connection's permissions requires each user to re-authenticate. Scheduled tasks that use the connection fail until the user re-authenticates.

### Google Drive limitations

- When authorizing Google Drive, you might see an "unverified app" screen. Click **Advanced** and continue the authorization process.
- Maximum file size is 25 MB.
- Only native Google Workspace files (Docs, Sheets, Slides) are supported. PDFs, images, and other binary formats are not supported.
- Genie Code can create Google Docs, Sheets, and Slides, and edit Google Docs it created through the connector. It can't edit Docs created outside the connector, or edit existing Sheets or Slides.
- Reading a very large document can be slow.

Note

The use and transfer of raw or derived user data received from Google Workspace APIs will adhere to the [Google API services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

### Gmail limitations

- Genie Code can search, read, and draft email, but it can't send email or edit existing messages.
- Genie Code can't add Drive files as native Gmail attachments. As a workaround, include links to the files in the email body.

### Microsoft 365 limitations

- Includes SharePoint, Teams, Outlook, and Calendar.
- Genie Code can draft Outlook email but can't send it.
- Maximum file size is 25 MB for SharePoint files.
- Supported SharePoint file types include Office documents (.docx, .xlsx, .pptx), as well as common text-based formats such as `.txt`, `.csv`, `.json`, `.md`, and others. PDFs, images, and other binary formats are not supported.

### Glean (Beta) limitations

- Glean is search-only. It can't read a document from a direct link.
- A metastore administrator must first configure the Glean tenant ID before non-administrator users can use the connection. The administrator can enter the tenant ID when first connecting to Glean.
- To connect to a specific [Glean MCP server](https://docs.glean.com/administration/platform/mcp/create-mcp-servers), a metastore administrator can optionally set the MCP server path (for example, `/mcp/eng`) when setting up the connection. Leave this field blank to use the default path (`/mcp/default`). Non-administrator users cannot specify or change the Glean MCP server path.

### Slack limitations

- Genie Code can't edit or delete a message after sending it.

### GitHub limitations

- Writes are limited to file contents, issues, and pull requests.
- By default, the Databricks GitHub MCP connector can access only public repositories. To give the connector read access to your private enterprise repositories, a GitHub organization administrator must complete additional setup. See [GitHub private repositories](<../../12_Unity_Gateway/built_in_mcp_services/_index.md>).
- GitHub Enterprise Server (the self-hosted version of GitHub) is not supported.
