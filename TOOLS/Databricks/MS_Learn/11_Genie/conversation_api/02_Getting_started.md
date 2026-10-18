---
id: "TOOLS/Databricks/MS_Learn/11_Genie/conversation_api/02_Getting_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the Genie Agents API - Getting started

[← Overview](<01_Overview.md>) · [Create or select a Genie Agent →](<03_Create_or_select_a_Genie_Agent.md>) · section 2/9 of [Use the Genie Agents API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Use the Genie API to integrate Genie Agents into apps and deploy agents across workspaces, with links to the Agent mode and Conversation API references.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Configure Azure Databricks authentication

For production use cases where a user with access to a browser is present, use [OAuth for users (OAuth U2M)](<../../23_Developers/oauth_u2m/_index.md>). In situations where browser-based authentication is not possible, use a service principal to authenticate with the API. See [OAuth for service principals (OAuth M2M)](<../../23_Developers/oauth_m2m/_index.md>). Service principals must have permissions to access the required data and SQL warehouses.

### Gather details

- **Workspace instance name**: Find and copy your workspace instance name from your Databricks workspace URL. For details about the workspace identifiers in your URL, see [Get identifiers for workspace objects](<../../05_Workspace_UI/workspace_details.md>).

  Example: `https://cust-success.cloud.databricks.com/`
- **Warehouse ID**: You need the ID of a SQL warehouse that you have at least CAN USE privileges on. To find your warehouse ID:

  1. Go to **SQL Warehouses** in your workspace.
  2. Select the warehouse you want to use.
  3. Copy the warehouse ID from the URL or the warehouse details page.

  Alternatively, use the [List warehouses endpoint](https://docs.databricks.com/api/workspace/warehouses/list) `GET /api/2.0/sql/warehouses` to programmatically retrieve a list of all SQL warehouses that you have permissions to access. The response includes the warehouse ID.
