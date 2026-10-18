---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/search/05_Search_tables_and_models_in_Unity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/search/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Search for workspace objects - Search tables and models in Unity Catalog-enabled workspaces

[← Limit search to a specific object type](<04_Limit_search_to_a_specific_object.md>) · [overview ↑](<_index.md>) · section 5/5 of [Search for workspace objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to search for Azure Databricks workspace objects, including notebooks, queries, dashboards, alerts, files, folders, libraries, tables, jobs, repos, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/search/](https://learn.microsoft.com/en-us/azure/databricks/search/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In workspaces [enabled for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>), you can search for tables and models registered in Unity Catalog. You can search on any of the following:

- Table, view, or model names.
- Table, view, or model comments.
- Table or view column names.
- Table or view column comments.
- Table or view [tag keys](#tags).

To filter search results by parent catalog, parent schema, owner, or tag on the **Search results** page, click the **Type** drop-down menu and select **Tables**. The filter drop-down menus appear at the top of the page.

You can also sort the results by the table's popularity.

Search results don't include:

- Tables, views, and models that you don't have permission to see.

  In other words, for a table or model to appear in your search results, you must have at least the `SELECT` privilege on that table or `EXECUTE` privilege on the model, the `USE SCHEMA` privilege on its parent schema, and the `USE CATALOG` privilege on its parent catalog. Metastore admins have those privileges by default. All other users must be granted those privileges. See [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).
- Tables and views in the legacy Hive metastore (that is, in the `hive_metastore` catalog).

  To upgrade these tables to Unity Catalog and make them available for search, follow the instructions in [Upgrade Hive tables and views to Unity Catalog](<../../27_Unity_Catalog/migrate/_index.md>).
- Models in the workspace model registry.

  To upgrade ML workflows to create models in Unity Catalog, see [Upgrade ML workflows to target models in Unity Catalog](<../../15_Machine_learning/upgrade_workflows.md>).

### Use tags to search

You can use the Azure Databricks workspace search bar to search for objects using tag keys and tag values. You can also use tag keys to filter objects using workspace search.

Tag search supports:

- Tables
- Views
- Models
- Volumes
- Functions
- Dashboards
- Genie Agents
- Notebooks

You cannot search for other objects, like catalogs, schemas, or columns, using tags.

Only objects that you have permission to see appear in search results. This means that you must have at least the `BROWSE` privilege on Unity Catalog objects (or on the object's parent catalog and schema) to return the object in search results.

To search for objects using tags:

1. Click the **Search** field in the top bar of the Azure Databricks workspace or use the keyboard shortcut Command-P.

   You cannot use the filter field in Catalog Explorer to search by tag.
2. Enter your search criteria. Search for tagged tables by entering the table tag key or value. You must use the exact tag key or value term.

   If you want to search by tag key alone, use the syntax: `tag:<tag_key>`. To search by both tag key and tag value, use the syntax `tag:<tag_key>:<tag_value>`.

   ![Search for tables by tag key](<../../_media/tag_search_ba4a5b_25f06e.png>)

To filter table search results using tag keys:

1. Click the **Search** field in the top bar of the Azure Databricks workspace or use the keyboard shortcut Command-P.
2. Enter a search term or leave the search field blank.
3. On the **Search results** page, click the **Type** drop-down menu and select **Tables**.
4. Use the **Tag** filter drop-down menu to select the tag key.
