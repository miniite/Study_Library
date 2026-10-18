---
id: "TOOLS/Databricks/MS_Learn/21_Tables/change_data_feed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use change data feed on Azure Databricks

**Learn page, split into 3 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed)

<!-- explainer:start -->
> **From Microsoft Learn** - Use automatic and legacy change data feed to track row-level changes for Delta Lake and Apache Iceberg v3 tables on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed](https://learn.microsoft.com/en-us/azure/databricks/tables/features/change-data-feed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Change data feed (CDF) tracks row-level changes between versions of a Delta Lake table or Apache Iceberg v3 table. Each change record includes the row data along with metadata that indicates whether the row was inserted, updated, or deleted.

You can use change data feed for common data use cases including:

- Incremental ETL pipelines that process only the rows that changed since the last pipeline run.
- Audit trails that track data modifications for compliance and governance requirements.
- Data replication workloads that sync changes to downstream tables, caches, or external systems.

Azure Databricks supports two approaches:

- **Automatic change data feed**: Computes changes during table reads using row lineage metadata. This doesn't require individual table configuration and works on Delta Lake and Apache Iceberg v3 tables. See [Automatic change data feed](#auto-cdf).
- **Legacy change data feed**: Materializes changes during table writes. Only supports Delta Lake tables. Requires individual table configuration. See [Legacy change data feed for Delta Lake](#legacy-cdf).

## Sections (read in order)

1. [Automatic change data feed](<01_Automatic_change_data_feed.md>)
2. [Legacy change data feed for Delta Lake](<02_Legacy_change_data_feed_for_Delta.md>)
3. [Limitations](<03_Limitations.md>)
