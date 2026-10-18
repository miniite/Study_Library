---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/create_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/views/create-views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage views

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/views/create-views)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and manage views on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/views/create-views](https://learn.microsoft.com/en-us/azure/databricks/views/create-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows how to create views in Unity Catalog. See [What is a view?](<views.md>).

## Required permissions

To create a view:

- You must have the `USE CATALOG` permission on the parent catalog and the `USE SCHEMA` and `CREATE TABLE` permissions on the parent schema. A metastore administrator or the catalog owner can grant you all of these privileges. A schema owner, or a user with the `MANAGE` privilege, can grant you the `USE SCHEMA` and `CREATE TABLE` privileges on the schema.
- You must be able to read the tables and views referenced in the view (`SELECT` on the table or view, and `USE CATALOG` on the catalog and `USE SCHEMA` on the schema).
- If a view references tables in the workspace-local Hive metastore, you can access the view only from the workspace that contains the workspace-local tables. For this reason, Databricks recommends creating views only from tables or views that are in the Unity Catalog metastore.

To read a view, the permissions required depend on the compute type, Databricks Runtime version, and access mode. See [Requirements for querying views](<views.md#requirements>).

To update a view definition or description, you must be the owner of the view. Having the `MANAGE` privilege is insufficient. For details, see the [ALTER VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-view) and [COMMENT ON](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-comment) reference pages.

## Create a view

To create a view, run the following SQL command in the [SQL editor](<../09_Data_warehousing/sql_editor.md>) or in a [notebook](<../20_Notebooks/notebook_compute.md>) attached to compute. Items in square brackets are optional. Replace the placeholder values:

- `<catalog-name>`: The name of the catalog.
- `<schema-name>`: The name of the schema.
- `<view-name>`: A name for the view.
- `<query>`: The query, columns, and tables and views used to compose the view.

```sql
CREATE VIEW <catalog-name>.<schema-name>.<view-name> AS
SELECT <query>;
```

For example, to create a view named `sales_redacted` from columns in the `sales_raw` table:

```sql
CREATE VIEW sales_metastore.sales.sales_redacted AS
SELECT
  user_id,
  email,
  country,
  product,
  total
FROM sales_metastore.sales.sales_raw;
```

You can also create a view by using the [Databricks Terraform provider](<../23_Developers/terraform/_index.md>) and [databricks\_table](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/table). You can retrieve a list of view full names by using [databricks\_views](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/views).

## Drop a view

You must be the view's owner or have the `MANAGE` privilege on the view to drop a view. To drop a view, run the following SQL command:

```sql
DROP VIEW IF EXISTS catalog_name.schema_name.view_name;
```
