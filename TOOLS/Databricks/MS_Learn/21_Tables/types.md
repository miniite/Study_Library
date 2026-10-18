---
id: "TOOLS/Databricks/MS_Learn/21_Tables/types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Unity Catalog table types

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/types)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for Unity Catalog table types: managed, external, and foreign. Covers how each type stores data, who manages the lifecycle, and which use cases each supports.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/types](https://learn.microsoft.com/en-us/azure/databricks/tables/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog supports three primary table types: managed, external, and foreign tables. Each type differs in how data is stored, managed, and governed.

## Managed tables

Managed tables are the default and recommended table type. Unity Catalog manages the data lifecycle, storage location, and optimizations. When you drop a managed table, both the metadata and underlying data files are deleted.

Managed tables are backed by Delta Lake or Apache Iceberg and provide:

- Automatic optimization for reduced storage and compute costs
- Faster query performance across all client types
- Automatic table maintenance
- Secure access for non-Databricks clients via open APIs
- Automatic upgrades to the latest platform features

Data files are stored in the schema or catalog containing the table. See [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<managed/_index.md>).

## External tables

External tables reference data stored in cloud object storage that you manage. Unity Catalog governs data access but doesn't manage data lifecycle, optimizations, or storage layout. When you drop an external table, only the catalog metadata is removed and the underlying data files remain.

Unity Catalog external tables support the Delta Lake, CSV, JSON, AVRO, PARQUET, ORC, and TEXT formats. Databricks recommends that you use the Delta Lake format because it has transactional guarantees and performance optimizations that the other formats don't.

Use external tables when you need to:

- Register existing data that isn't compatible with Unity Catalog managed tables
- Provide direct data access from non-Databricks clients that don't support other external access patterns

See [Work with external tables](<external.md>).

## Foreign tables

Foreign tables (also called federated tables) are read-only tables managed by a foreign catalog registered in Unity Catalog. External systems manage the data and metadata, while Unity Catalog adds data governance for querying.

Azure Databricks supports two methods for registering foreign tables:

- **Query federation**: Uses secure JDBC connections to external data systems like PostgreSQL and MySQL
- **Catalog federation**: Connects external catalogs to query data directly in file storage

Foreign tables using the Delta Lake format lack many optimizations available in Unity Catalog managed tables. For production workloads or frequently queried datasets, migrate to Unity Catalog managed tables for better performance. See [Work with foreign tables](<foreign.md>).

## Comparison of table types

The following table compares the three table types:

| Feature | Managed tables | External tables | Foreign tables |
| --- | --- | --- | --- |
| Data lifecycle management | Unity Catalog manages | You manage | External system manages |
| Storage location | Unity Catalog manages | You specify | External system manages |
| Automatic optimizations | Yes | Limited | No |
| Formats supported | Delta Lake, Apache Iceberg | Delta Lake (recommended), CSV, JSON, AVRO, PARQUET, ORC, TEXT | Depends on external system |
| Data deleted on `DROP TABLE` | Yes | No | No |
| Best for | Production workloads, frequently queried data | Legacy integrations, existing data | Migration from external systems, temporary access |

## Other table types

Azure Databricks also supports specialized table types for specific use cases:

- **Streaming tables**: Lakeflow pipelines datasets backed by Delta Lake with incremental processing logic
- **Materialized views**: Lakeflow pipelines datasets backed by Delta Lake that materialize query results using managed flow logic

## Legacy table types

The following legacy table types are supported for backward compatibility but aren't recommended for new development.

### Hive tables

Hive tables are managed by the legacy Hive metastore and use legacy patterns, including Hive SerDe codecs and Hive SQL syntax. By default, tables registered using the legacy Hive metastore store data in the legacy DBFS root.

Databricks recommends that you migrate all tables from the legacy HMS to Unity Catalog. See [Database objects in the legacy Hive metastore](<../06_Data_guides/hive_metastore/_index.md>).

You can optionally federate a Hive metastore to Unity Catalog, and access the tables as foreign tables in Unity Catalog. See [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<../06_Data_guides/hms_federation_concepts/_index.md>).

Apache Spark supports registering and querying Hive tables, but Hive SerDe codecs aren't optimized for Azure Databricks. Register Hive tables only when you need to support queries on data written by external systems. See [Hive table (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/hive-tables).

### Live tables

The term *live tables* refers to an earlier implementation of functionality now available as *materialized views*. Update legacy code that references live tables to use materialized view syntax. See [Spark Declarative Pipelines on Lakeflow](<../07_Data_Engineering/ldp.md>) and [Materialized views](<../07_Data_Engineering/materialized_views.md>).
