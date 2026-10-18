---
id: "TOOLS/Databricks/MS_Learn/21_Tables/table_properties/01_Modify_table_properties_Table_prop"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/table-properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table properties reference - Modify table properties + Table properties and `SparkSession` properties

[← overview](<_index.md>) · [Table properties →](<02_Table_properties.md>) · section 1/2 of [Table properties reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Reference for Delta Lake and Apache Iceberg table properties on Azure Databricks. Covers data skipping, file size tuning, deletion vectors, compaction, change data feed, and isolation levels.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/table-properties](https://learn.microsoft.com/en-us/azure/databricks/tables/table-properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Modify table properties

To modify table properties of existing tables, use [SET TBLPROPERTIES](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-tblproperties).

## Delta and Iceberg property prefixes

Delta Lake and Apache Iceberg tables share the same table property names, but require different prefixes:

- **Delta Lake tables**: Use the `delta.` prefix
- **Iceberg tables**: Use the `iceberg.` prefix

For example, to enable deletion vectors on a table:

### Delta Lake

```sql
ALTER TABLE <table-name> SET TBLPROPERTIES ('delta.enableDeletionVectors' = true);
```

### Iceberg

```sql
ALTER TABLE <table-name> SET TBLPROPERTIES ('iceberg.enableDeletionVectors' = true);
```

Each table has its own table properties that control its behavior. Some `SparkSession` configurations always override table properties. For example, `autoCompact.enabled` and `optimizeWrite.enabled` enable auto compaction and optimized writes at the `SparkSession` level. Databricks recommends using table-scoped configurations for most workloads.

You can set default values for new tables using `SparkSession` configurations. These defaults only apply to new tables and don't affect existing table properties. `SparkSession` configurations use a different prefix than table properties, as shown in the following table:

| Table property | `SparkSession` configuration |
| --- | --- |
| `delta.<conf>` `iceberg.<conf>` | `spark.databricks.delta.properties.defaults.<conf>` `spark.databricks.iceberg.properties.defaults.<conf>` |

For example, to set the `appendOnly = true` property for all new tables created in a session, set the following:

### Delta Lake

```sql
SET spark.databricks.delta.properties.defaults.appendOnly = true
```

### Iceberg

```sql
SET spark.databricks.iceberg.properties.defaults.appendOnly = true
```
