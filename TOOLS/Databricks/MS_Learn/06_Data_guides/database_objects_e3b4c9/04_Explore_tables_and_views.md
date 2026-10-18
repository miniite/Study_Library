---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_objects_e3b4c9/04_Explore_tables_and_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore database objects - Explore tables and views

[← Explore schemas](<03_Explore_schemas.md>) · [View table contents and details →](<05_View_table_contents_and_details.md>) · section 4/5 of [Explore database objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to explore database objects like catalogs, schemas, tables, and views with Catalog Explorer and SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects](https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tables and views are contained in schemas. Most tables in Unity Catalog are backed by Delta Lake, but you might also have access to tables registered against external data. See [What data can you query with Azure Databricks?](<../query/_index.md>).

Views in Unity Catalog always reference data in another table.

### SQL

Run the following command to see a list of tables available to you.

```sql
SHOW TABLES IN catalog_name.schema_name
```

Run the following command to see a list of tables available to you.

```sql
SHOW VIEWS IN catalog_name.schema_name
```

See [SHOW TABLES](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-tables) and [SHOW VIEWS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-views).

### Catalog Explorer

When you select a schema in Catalog Explorer, you see a list of available tables and views.

Note

If the schema has other database objects like volumes present, you might need to click **Tables** to expand the list of tables and views.
