---
id: "TOOLS/Databricks/MS_Learn/18_Compute/create/03_Set_a_user_level_default_warehouse"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a SQL warehouse - Set a user-level default warehouse

[← Configure SQL warehouse settings](<02_Configure_SQL_warehouse_settings.md>) · [Manage a SQL warehouse →](<04_Manage_a_SQL_warehouse.md>) · section 3/4 of [Create a SQL warehouse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about SQL warehouse requirements, how to configure and manage SQL warehouses using the Azure Databricks UI, and advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can set a default SQL warehouse to automatically use when running queries. This setting overrides the workspace-level default warehouse, if one exists. See [Set a default SQL warehouse for the workspace](<../../25_Administration/sql.md#default-warehouse>).

Use the drop-down menu to set a new default from any Databricks SQL authoring surface, including the SQL editor, AI/BI dashboards, Genie, Alerts, and Catalog Explorer.

To set a user-level default warehouse:

1. Click the drop-down menu to select SQL warehouse compute.
2. Click **Customize your default warehouse**.

   ![SQL warehouse drop-down menu showing an option to customize your default warehouse at the bottom of the list.](<../../_media/user_warehouse_default_63c855_6efa47.png>)
3. Choose one of the following:

- **Workspace default:** Keep this setting to use the default warehouse set for the workspace.
- **Last selected:** Default selection shows the last warehouse that you selected as compute.
- **Custom default:** Choose a new SQL warehouse as your default warehouse. This overrides a workspace-level default setting. After setting, the selected warehouse is automatically selected as compute. You can manually override this setting by choosing a different SQL warehouse in the drop-down menu.
