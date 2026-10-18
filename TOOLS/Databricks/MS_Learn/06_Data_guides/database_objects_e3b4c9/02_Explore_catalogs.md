---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_objects_e3b4c9/02_Explore_catalogs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore database objects - Explore catalogs

[← Filtering database objects + Request privileges on an object](<01_Filtering_database_objects_Request.md>) · [Explore schemas →](<03_Explore_schemas.md>) · section 2/5 of [Explore database objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to explore database objects like catalogs, schemas, tables, and views with Catalog Explorer and SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects](https://learn.microsoft.com/en-us/azure/databricks/discover/database-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Catalogs represent the top level of data governance in each Unity Catalog metastore.

### SQL

Run the following command to see a list of catalogs available to you.

```sql
SHOW CATALOGS
```

See [SHOW CATALOGS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-catalogs).

### Catalog Explorer

When you access Catalog Explorer, you see a list of catalogs available to you.

### Select a catalog

#### SQL

Run the following command to set your currently active catalog.

```sql
USE CATALOG catalog_name
```

See [USE CATALOG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-use-catalog).

#### Catalog Explorer

Click on a catalog name to select it.

### See catalog details

#### SQL

Run the following command to describe a catalog.

```sql
DESCRIBE CATALOG catalog_name
```

See [DESCRIBE CATALOG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-catalog).

#### Catalog Explorer

Select the **Details** tab to review catalog details.
