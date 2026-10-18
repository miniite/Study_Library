---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/tutorials"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard tutorials

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to build and manage AI/BI dashboards using the Azure Databricks UI and REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow along with tutorials designed to teach you build and manage AI/BI dashboards.

## Get started

If you're new to working with dashboards on Azure Databricks, use the following tutorials to familiarize yourself with some of the available tools and features.

| Tutorial | Description |
| --- | --- |
| [Create a dashboard](<create_dashboard/_index.md>) | Create your first dashboard using a sample dataset. |
| [Use Genie Code for dashboard authoring](<../11_Genie/dashboard_agent.md>) | Use natural language prompts to generate visualizations on the dashboard canvas. |
| [Tutorial: What If analysis with Genie Code](<genie_code_tutorial.md>) | Use Genie Code for dashboard authoring to build a What If analysis dashboard using avocado sales data. |

## Apply filters

Filters allow viewers to interact with your dashboards and explore data. You can set up filters to restrict dataset results based on field values or to insert parameter values into a dataset query at runtime.

| Tutorial | Description |
| --- | --- |
| [Use query-based parameters](<query_based_params.md>) | Set up query-based parameters. |

## Use Azure Databricks APIs to manage dashboards

Dashboards are data objects that you can manage using Azure Databricks REST APIs. You can use the Workspace API to work with them as generic workspace objects or use Lakeview API tools, which are specifically designed for dashboard management.

The tutorials listed in this section are designed to help you manage dashboards throughout their lifecycle and move dashboards across different workspaces.

| Tutorial | Description |
| --- | --- |
| [Use dashboard APIs to create and manage dashboards](<dashboard_crud_api/_index.md>) | Recommended for migrating dashboards. The [Lakeview](https://docs.databricks.com/api/workspace/lakeview) API is designed to work with dashboard objects. Certain functionality in the Lakeview API mirrors available tools in the Workspace API but includes additional functionality specifically for dashboard management. This tutorial includes examples that demonstrate how to use Lakeview APIs to manage dashboards. |
| [Manage dashboard permissions using the Workspace API](<manage_permissions.md>) | Manage dashboard permissions using the [Workspace](https://docs.databricks.com/api/workspace/workspace) API. |
| [Manage dashboards with Workspace APIs](<workspace_dashboard_api/_index.md>) | If you're already using the [Workspace](https://docs.databricks.com/api/workspace/workspace) API to manage workspace objects like notebooks, you can continue to use it for many dashboard management operations. This tutorial includes examples that demonstrate how to use the Workspace and Lakeview APIs to manage dashboards. |
