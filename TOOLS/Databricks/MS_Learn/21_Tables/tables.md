---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks tables

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about table types, storage formats, and management features in Azure Databricks, including managed, external, temporary, and foreign tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/](https://learn.microsoft.com/en-us/azure/databricks/tables/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports multiple table types and storage formats to meet different data management needs. For an overview of table types, storage formats, and Unity Catalog integration, see [Azure Databricks tables concepts](<tables_concepts.md>).

## Table types

Explore different table types and their capabilities for various data management scenarios.

| Table type | Description |
| --- | --- |
| [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<managed/_index.md>) | Azure Databricks manages metadata and data files for new tables that require optimized performance. |
| [Temporary tables in Databricks SQL and Databricks Runtime](<temporary_tables/_index.md>) | Session-scoped Unity Catalog managed tables for intermediate data. SQL warehouses only. |
| [Work with external tables](<external.md>) | Data stored in external systems. Unity Catalog manages metadata only. |
| [Work with foreign tables](<foreign.md>) | Read-only access to data in external systems connected through Lakehouse Federation. |

## Storage formats

Work with open table formats that support advanced data management capabilities.

| Format | Description |
| --- | --- |
| [Delta Lake](<delta/_index.md>) | Default storage format with ACID transactions, time travel, and schema enforcement for managed and external tables. |
| [Apache Iceberg](<iceberg/_index.md>) | Open table format for integration with the Iceberg ecosystem, supporting advanced metadata management. |

## Table management

Configure and optimize table behavior, structure, and performance.

| Feature | Description |
| --- | --- |
| [Table constraints](<constraints.md>) | Define and enforce data quality rules with check constraints and not null constraints. |
| [Schema enforcement](<schema_enforcement.md>) | Control how Azure Databricks handles schema changes and data type enforcement during writes. |
| [Table partitioning](<partitions.md>) | Organize data by partition keys to improve query performance and data management. |
| [Table size monitoring](<size.md>) | Monitor and analyze table storage usage and growth patterns. |
| [Convert external to managed](<convert_to_managed/_index.md>) | Migrate external tables to managed tables for improved performance and management. |
| [External partition discovery](<external_partition_discovery.md>) | Automatically discover and register partitions in external tables stored in cloud storage. |
