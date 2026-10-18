---
id: "TOOLS/Databricks/MS_Learn/18_Compute/create"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a SQL warehouse

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about SQL warehouse requirements, how to configure and manage SQL warehouses using the Azure Databricks UI, and advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace admins and sufficiently privileged users can configure and manage SQL warehouses. This article outlines how to create, edit, and monitor existing SQL warehouses.

You can also create SQL warehouses using the [SQL warehouse API](https://docs.databricks.com/api/workspace/warehouses/create), or [Terraform](<../../23_Developers/terraform/_index.md>).

Databricks recommends using serverless SQL warehouses when available.

Note

Most users cannot create SQL warehouses, but can restart any SQL warehouse they can connect to. See [Connect to a SQL warehouse](<../sql_warehouse.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Configure SQL warehouse settings](<02_Configure_SQL_warehouse_settings.md>)
3. [Set a user-level default warehouse](<03_Set_a_user_level_default_warehouse.md>)
4. [Manage a SQL warehouse](<04_Manage_a_SQL_warehouse.md>)
