---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/iceberg/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Apache Iceberg in Azure Databricks? - Limitations

[← Partition evolution](<04_Partition_evolution.md>) · [overview ↑](<_index.md>) · section 5/5 of [What is Apache Iceberg in Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Apache Iceberg on Azure Databricks supports managed and foreign Iceberg tables in Unity Catalog with ACID transactions, schema evolution, and time travel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/iceberg/](https://learn.microsoft.com/en-us/azure/databricks/iceberg/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations apply to Iceberg tables in Azure Databricks and are subject to change:

- Iceberg tables support only the Apache Parquet file format.
- For Iceberg v2, position deletes and equality-based deletes aren't supported. Instead, Azure Databricks supports Iceberg v3 deletion vectors for row-level deletions.
- Branching and tagging aren't supported. Only the main branch is accessible when reading foreign Iceberg tables.
- Partitioning:
  - Partition evolution is supported on managed Iceberg tables only when interacting from external Iceberg engines.
  - Foreign Iceberg tables don't support partition evolution.
  - Partitioning by `BINARY` type isn't supported.
- External Iceberg engines can't read [views](<../../06_Data_guides/views.md>). With Unity Catalog, the Iceberg REST Catalog API makes tables available but not views.
- The following data types aren't supported:
  - `UUID`
  - `Fixed(L)`
  - `TIME`
  - Nested `STRUCT` with required fields
- For limitations specific to Iceberg v3, see [Limitations](<../iceberg_v3.md#limitations>).

### Managed Iceberg table limitations

The following limitations apply specifically to managed Iceberg tables:

- AI Search is supported only for managed tables using Iceberg v3 or above. See [Databricks AI Search](<../../13_Develop_agents/ai_search/_index.md>) and [Use Apache Iceberg v3 features](<../iceberg_v3.md>).

- If you use managed Iceberg tables as a source for [synced tables for Lakebase](<../../08_Lakebase_Postgres/sync_tables/_index.md>), incremental processing with [automatic change data feed](<../change_data_feed/_index.md>) isn't supported.

- Managed Iceberg tables can only be created if [predictive optimization](<../predictive_optimization/_index.md>) is enabled for table maintenance.
- The following table properties are managed by Unity Catalog and can't be manually set:
  - `write.location-provider.impl`
  - `write.data.path`
  - `write.metadata.path`
  - `write.format.default`
  - `write.delete.format.default`
- The compression codec to change table compression isn't supported. All tables use Zstd by default.
- Partitioning by expressions (for example, `years()`, `months()`, `days()`, `hours()`, `bucket()`) isn't supported.
- Features not supported in Apache Iceberg also aren't available for managed Iceberg tables. This includes [Delta Lake generated columns](<../generated_columns/_index.md>), [Constraints on Azure Databricks](<../constraints.md>), and [Collation support for Delta Lake](https://learn.microsoft.com/en-us/azure/databricks/tables/features/collation).

### Foreign Iceberg table limitations

The following limitations apply specifically to foreign Iceberg tables:

- Time travel is supported only for Iceberg snapshots that have been previously read in Azure Databricks (that is, snapshots where a `SELECT` statement was executed).
- Using bucket transform functions for Iceberg partitioning can degrade query performance when conditional filters are used.
- Cloud storage tiering products such as Amazon S3 are not integrated with foreign Iceberg tables. Accessing foreign Iceberg tables in Azure Databricks can restore data archived in lower-cost storage tiers.
- On dedicated access mode clusters, reads and `REFRESH FOREIGN TABLE` operations on Iceberg tables require `ALL PRIVILEGES`.
