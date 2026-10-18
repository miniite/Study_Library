---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg/04_Partition_evolution"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/iceberg/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Apache Iceberg in Azure Databricks? - Partition evolution

[← Create a materialized view compatible with external Iceberg readers](<03_Create_a_materialized_view_compati.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [What is Apache Iceberg in Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Apache Iceberg on Azure Databricks supports managed and foreign Iceberg tables in Unity Catalog with ACID transactions, schema evolution, and time travel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/iceberg/](https://learn.microsoft.com/en-us/azure/databricks/iceberg/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With partition evolution, you can change the partitioning scheme of an existing Apache Iceberg table without rewriting data. New data is written with the updated partition layout and existing data retains its original partition layout. Apache Iceberg tracks the partition specs and applies the correct filter at query time. See [partition evolution for Apache Iceberg](https://iceberg.apache.org/docs/nightly/evolution/#partition-evolution).

Note

Partition evolution is supported on managed Iceberg tables through external Iceberg engines using the Iceberg REST Catalog, but not through Databricks SQL. Expression-based partition transforms such as `years()` and `bucket()` are not supported for managed Iceberg tables. See [Limitations](#iceberg-limitations).

To configure external access, see [Access Azure Databricks tables from Apache Iceberg clients](<../../06_Data_guides/iceberg/_index.md>).

The following examples show how to use partition evolution with Spark SQL and the Iceberg extension. For Apache Iceberg partition evolution syntax and supported transforms, see [Apache Iceberg Spark DDL](https://iceberg.apache.org/docs/latest/spark-ddl/#alter-table--add-partition-field).

### Add a partition field

To add a new partition field to an existing table:

```sql
ALTER TABLE catalog.schema.table ADD PARTITION FIELD column_name;
```

### Drop a partition field

To remove an existing partition field from a table:

```sql
ALTER TABLE catalog.schema.table DROP PARTITION FIELD column_name;
```

### Replace a partition field

To swap one partition field for another without an intermediate repartition:

```sql
ALTER TABLE catalog.schema.table REPLACE PARTITION FIELD old_column WITH new_column;
```
