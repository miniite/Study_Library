---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed/08_Advanced_topics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables - Advanced topics

[← Roll back a managed table conversion](<07_Roll_back_a_managed_table_conversi.md>) · [Limitations →](<09_Limitations.md>) · section 8/9 of [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains advanced topics for converting foreign and external tables to managed tables.

### Convert at the schema or catalog level

You have the following two options to automate converting tables at the schema or catalog level:

- Iterate through your tables in your schemas to convert each table individually.
- Use the discoverx labs project to convert entire schemas or catalogs at once:

  ```python
  df = (dx.from_tables("prod.*.*")
  .with_sql("ALTER TABLE {full_table_name} SET MANAGED;")
  .apply())
  ```

See [Databricks Labs](https://www.databricks.com/learn/labs) and [discoverx](https://github.com/databrickslabs/discoverx).

### Create tables in a foreign catalog

You can create external or managed tables in a foreign catalog. The behavior depends on the schema configuration:

- **For Glue or eHMS schemas**, or **for schemas with a managed location set in Unity Catalog**: If you run `CREATE TABLE foreign_catalog.schema.table`, this creates a Unity Catalog managed or external table. Databricks doesn't push or sync the table to the external catalog.
- **For schemas from internal Hive metastore connections**: If you try to create a table in a foreign schema, it still creates a foreign table and also creates a table in `hive_metastore`.
- **For legacy workspace Hive metastore**: Because this has read and write federation, if you create a table in the foreign catalog, it also creates a table in the internal Hive metastore.

### DBFS-backed foreign tables

When converting a DBFS-backed table, Databricks stores the current mapping of the DBFS path as the external table's cloud path location.
