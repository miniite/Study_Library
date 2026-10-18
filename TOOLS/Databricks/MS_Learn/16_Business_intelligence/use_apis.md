---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/use_apis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/use-apis"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage AI/BI assets using APIs

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/use-apis)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage AI/BI assets using the Databricks REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/use-apis](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/use-apis); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Use Azure Databricks APIs to manage dashboards

Dashboards are data objects that you can manage using Azure Databricks REST APIs. You can use the Workspace API to work with them as generic workspace objects or use Lakeview API tools designed explicitly for dashboard management.

The tutorials in this section are designed to help you manage dashboards throughout their lifecycle and move them across different workspaces.

| Tutorial | Description |
| --- | --- |
| [Use dashboard APIs to create and manage dashboards](<dashboard_crud_api/_index.md>) | Recommended for migrating dashboards. The [Lakeview](https://docs.databricks.com/api/workspace/lakeview) API is designed to work with dashboard objects. Certain functionality in the Lakeview API mirrors available tools in the Workspace API but includes additional functionality specifically for dashboard management. This tutorial contains examples demonstrating how to use Lakeview APIs to manage dashboards. |
| [Manage dashboard permissions using the Workspace API](<manage_permissions.md>) | Manage dashboard permissions using the [Workspace](https://docs.databricks.com/api/workspace/workspace) API. |
| [Manage dashboards with Workspace APIs](<workspace_dashboard_api/_index.md>) | If you're already using the [Workspace](https://docs.databricks.com/api/workspace/workspace) API to manage workspace objects like notebooks, you can continue to use it for many dashboard management operations. This tutorial demonstrates how to use the Workspace and Lakeview APIs to manage dashboards. |

## Use the Genie Agents API

The [Genie API](https://docs.databricks.com/api/genie/v1/genie-list-spaces) provides two types of capabilities:

- **Conversation APIs**: Enable natural language data querying in applications, chatbots, and agent frameworks. Users can ask questions, retrieve generated SQL and query results, and continue stateful conversations.
- **Management APIs**: Enable programmatic creation, configuration, and deployment of Genie Agents across workspaces for use in CI/CD pipelines, version control, and automated space management.

For more information, see [Use the Genie Agents API](<../11_Genie/conversation_api/_index.md>)
