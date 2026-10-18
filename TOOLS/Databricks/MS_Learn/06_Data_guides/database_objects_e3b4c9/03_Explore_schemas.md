---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_objects_e3b4c9/03_Explore_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore database objects - Explore schemas

[← Explore catalogs](<02_Explore_catalogs.md>) · [Explore tables and views →](<04_Explore_tables_and_views.md>) · section 3/5 of [Explore database objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to explore database objects like catalogs, schemas, tables, and views with Catalog Explorer and SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects](https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Schemas are collections of tables, views, volumes, functions, and models in Unity Catalog. Schemas are contained in catalogs.

### SQL

Run the following command to see a list of schemas available to you.

```sql
SHOW SCHEMAS IN catalog_name
```

See [SHOW SCHEMAS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-schemas).

### Catalog Explorer

When you select a catalog in Catalog Explorer, you see a list of available schemas.

### Select a schema

#### SQL

Run the following command to set your currently active schema.

```sql
USE schema catalog_name.schema_name
```

See [USE SCHEMA](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-use-schema).

#### Catalog Explorer

Click on a schema name to select it.

### See schema details

#### SQL

Run the following command to describe a schema.

```sql
DESCRIBE SCHEMA schema_name
```

See [DESCRIBE SCHEMA](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-schema).

#### Catalog Explorer

Select the **Details** tab to review schema details.
