---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_objects_e3b4c9"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore database objects

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to explore database objects like catalogs, schemas, tables, and views with Catalog Explorer and SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects](https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page details how you can discover and explore catalogs, schemas, tables, and other database objects in Unity Catalog. The instructions in this page focus on returning details for database objects that you have at least the `BROWSE` or `SELECT` privilege on.

For general information on Unity Catalog privileges, see [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>). For information about how to set schema ownership and permissions, see [Manage object ownership](<../../27_Unity_Catalog/manage_privileges/_index.md>) and [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

This page includes instructions for Catalog Explorer and SQL. Select the ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** icon in the workspace side bar to access Catalog Explorer. You can execute SQL commands from a notebook or the query editor attached to compute. To view database objects with Catalog Explorer, you must have at least the `BROWSE` privilege on the objects. To view database objects with SQL, you must have at least the `SELECT` privilege on the object, as well as `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema. You can navigate Unity Catalog-governed database objects in Catalog Explorer without active compute. To explore data in the `hive_metastore` and other catalogs not governed by Unity Catalog, you must attach to compute with appropriate privileges.

## Sections (read in order)

1. [Filtering database objects + Request privileges on an object](<01_Filtering_database_objects_Request.md>)
2. [Explore catalogs](<02_Explore_catalogs.md>)
3. [Explore schemas](<03_Explore_schemas.md>)
4. [Explore tables and views](<04_Explore_tables_and_views.md>)
5. [View table contents and details](<05_View_table_contents_and_details.md>)
