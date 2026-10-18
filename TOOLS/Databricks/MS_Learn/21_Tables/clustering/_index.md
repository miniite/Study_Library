---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clustering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/clustering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use liquid clustering for tables

**Learn page, split into 11 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering)

<!-- explainer:start -->
> **From Microsoft Learn** - Liquid clustering replaces partitioning and Z-order for Delta Lake and managed Apache Iceberg tables, simplifying data layout and optimizing query performance. You can redefine clustering keys without rewriting existing data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/clustering](https://learn.microsoft.com/en-us/azure/databricks/tables/clustering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Liquid clustering is a data layout optimization technique that replaces table partitioning and `ZORDER`. It simplifies table management and optimizes query performance by automatically organizing data based on clustering keys.

Unlike traditional partitioning, you can redefine clustering keys without rewriting existing data. This allows your data layout to evolve alongside changing analytic needs. Liquid clustering applies to both streaming tables and materialized views.

Important

Liquid clustering is generally available for Delta Lake tables with Databricks Runtime 15.4 LTS and above, and in Public Preview for Apache Iceberg tables in Databricks Runtime 16.4 LTS and above. Databricks recommends using the latest Databricks Runtime for the best performance.

Managed Apache Iceberg v3 tables also support deletion vectors, row tracking, row-level concurrency, and automatic liquid clustering. These capabilities require Databricks Runtime 18.0 and above. See [Use Apache Iceberg v3 features](<../iceberg_v3.md>).

## Sections (read in order)

1. [When to use liquid clustering](<01_When_to_use_liquid_clustering.md>)
2. [Enable liquid clustering](<02_Enable_liquid_clustering.md>)
3. [Choose clustering keys](<03_Choose_clustering_keys.md>)
4. [Prioritize clustering keys with hierarchical clustering](<04_Prioritize_clustering_keys_with_hi.md>)
5. [Automatic liquid clustering](<05_Automatic_liquid_clustering.md>)
6. [Write data to a clustered table](<06_Write_data_to_a_clustered_table.md>)
7. [How to trigger clustering](<07_How_to_trigger_clustering.md>)
8. [Force reclustering](<08_Force_reclustering.md>)
9. [Manage clustering keys](<09_Manage_clustering_keys.md>)
10. [Use liquid clustering from an external engine](<10_Use_liquid_clustering_from_an_exte.md>)
11. [Override default feature enablement (optional)](<11_Override_default_feature_enablemen.md>)
